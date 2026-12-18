---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: get_status in reasons/pg.py

## `PgApi.get_status` — Explanation

### 1. Purpose

`get_status` produces a **read‑only snapshot** of every node in the current domain: its id, text, current truth value (`IN`/`OUT`), and how many justifications support it. It also returns two aggregate counters (`in_count`, `total`) so callers can render dashboards, "N in / M total" summaries, or feed CLI status output without manually walking the node list.

It exists as a lightweight, non-paginated status view — as opposed to `list_nodes`, which supports filtering, pagination, `premises_only`, `label` filters, etc. `get_status` is the simplest "give me everything currently visible" read from the PG backend, replacing what the in-memory / SQLite backends would do by walking their `Network` object.

### 2. Contract

**Preconditions**
- `self.conn` is a live `psycopg` connection (managed by the caller / context manager).
- `self.domain_id` is set (assigned in `__init__` as `str(domain_id)`).
- The schema (`rms_nodes`, `rms_justifications`) exists in the connected database.
- `rms_nodes.metadata` is JSONB, and if it contains `access_tags`, it is a JSON array of strings.

**Postconditions**
- **No DB mutations, no commit, no rollback.** This method must never be treated as a transaction boundary.
- `total == len(returned_nodes)` **after** visibility filtering.
- `in_count <= total`.
- Returned nodes are ordered by `n.id` ascending.
- For every returned node, `justification_count` equals the number of `rms_justifications` rows whose `(node_id, domain_id)` matches that node.

**Invariants**
- Only nodes belonging to `self.domain_id` are ever read (the `WHERE n.domain_id = %s` clause).
- Nodes with no `access_tags` are always visible (see `_is_visible`); visibility only *removes* nodes, it never alters their fields.

### 3. Parameters

| Name | Type | Meaning | Edge cases |
|------|------|---------|-----------|
| `visible_to` | `Optional[Iterable[str]]` (default `None`) | If supplied, nodes with `access_tags` are kept **only** when every tag is contained in this collection. | `None` ⇒ no filtering. `[]` (empty list) ⇒ **hides** every node that has non-empty `access_tags`, but still shows untagged nodes. Passing a single string (instead of a collection) will do a **substring check** in `_is_visible` — silently wrong; caller must pass a set/list/tuple. |

The `domain_id` is not a parameter — it is read from `self.domain_id` set in the constructor and used as the sole scoping key.

### 4. Return Value

Always returns a `dict`:

```python
{
    "nodes": [
        {"id": str, "text": str, "truth_value": "IN"|"OUT", "justification_count": int},
        ...  # sorted by id, post-visibility-filter
    ],
    "in_count": int,   # len([n for n in nodes if n["truth_value"] == "IN"])
    "total": int,      # len(nodes) — post-filter total
}
```

- If the domain is empty, or every node is filtered out by `visible_to`, returns `{"nodes": [], "in_count": 0, "total": 0}`.
- The `nodes` entries **omit** metadata, source, justification details, timestamps, etc. — those require `show_node(node_id)`.
- **`justification_count` is the count of justifications *for* this node**, not the count of dependents (nodes that reference it). See the "Assumptions" section — this is a common source of confusion.

### 5. Algorithm

1. **Capture scoping** — `pid = self.domain_id`.
2. **Single SQL query** — one `SELECT` with a correlated subquery:
   ```sql
   SELECT n.id, n.text, n.truth_value, n.metadata,
          (SELECT COUNT(*) FROM rms_justifications j
             WHERE j.node_id = n.id AND j.domain_id = n.domain_id) AS jcount
   FROM rms_nodes n
   WHERE n.domain_id = %s
   ORDER BY n.id
   ```
   The correlated subquery runs once per outer row (`O(N)` subqueries). It is cheap given `idx_rms_justifications_node(node_id, domain_id)`. `ORDER BY n.id` gives deterministic ordering for CLIs / tests.
3. **Cursor scope** — the whole query is inside `with self.conn.cursor() as cur`. The cursor is closed as soon as the `with` block exits (before processing). Because no commit is called, this leaves an **idle read transaction** open from the caller's perspective; responsibility for committing/rolling back belongs to the caller/context manager.
4. **Iterate** — unpack `(nid, text, tv, meta, jcount)`. If `meta` is a `str`, run `json.loads`. Psycopg v3 normally maps JSONB → `dict`, so this is a **defensive fallback** (useful for test doubles and old drivers).
5. **Visibility filter** — `if visible_to is not None and not self._is_visible(meta, visible_to): continue`. `_is_visible` returns `True` for `access_tags=[]`, else requires every tag ∉ `visible_to` to be false.
6. **Build entry dict** — strip everything except `id/text/truth_value/justification_count`.
7. **Aggregate** — `in_count` computed over the *filtered* set (so an inaccessible `IN` node does not inflate the count). `total = len(nodes)`.
8. **Return** the dict.

### 6. Side Effects

- **Reads** from `rms_nodes` and via subquery from `rms_justifications`.
- **No** `INSERT`/`UPDATE`/`DELETE`.
- **No** `self._log(...)` call — this op is not logged.
- **No** `self.conn.commit()` / `rollback()`.
- **Memory**: `fetchall()` loads all rows at once — `O(N)` for the domain. This is not streamed; on very large domains this is the memory ceiling.

### 7. Error Handling

| Failure | Behavior |
|---------|----------|
| `psycopg` not installed | Would have already failed in `__init__`/`_require_psycopg`; not this method's concern. |
| Connection lost / query fails | `psycopg.OperationalError` / `psycopg.errors.*` propagates **uncaught**. |
| `self.conn is None` | `AttributeError` propagates. |
| `self.domain_id` contains something that isn't a valid UUID string | Postgres raises `DataError`/`InvalidTextRepresentation`; propagates. |
| Malformed JSON in `metadata` column (would require schema/backdoor manipulation) | `json.JSONDecodeError` from the defensive `json.loads`. |
| `visible_to` is a single `str` | Silent bug: `_is_visible` uses `t in visible_to`, which is substring matching — no exception raised, wrong results. |
| `visible_to` contains non‑hashable objects when compared in `all(...)` | Only `in` membership is used; fine for lists/sets/tuples. |

Nothing is caught or swallowed — all errors are the caller's responsibility.

### 8. Usage Patterns

- **Dialect dispatch** — the CLI/API layer calls this on the PG backend when the user asks for a status overview, mirroring the SQLite/in‑memory backend's `get_status`.
- **Read‑only safe** — callers can invoke this without worrying about committing or rolling back. Because it does not commit, calling it inside a larger transaction is safe; calling it in autocommit‑off mode will leave a read transaction open — closing the connection or a subsequent commit will end it.
- **Not for details** — if a caller needs antecedents, dependents, timestamps, or metadata, use `show_node` instead.
- **Not for paging** — for large domains, prefer `list_nodes(limit=..., offset=...)` for pagination.
- **Access gating** — a Web/CLI layer serving multi‑tenant views should pass `visible_to` derived from the authenticated user's tags; omitting it means "show everything" (this method trusts the caller to have authorized the request upstream).
- **Tests** — exercised through `tests/test_pg.py` and `tests/test_pg_dispatch.py` (dispatch layer equivalence between PG and SQLite backends).

### 9. Dependencies

| Dependency | Role |
|------------|------|
| `psycopg` (optional import at module top) | DB driver. If missing, `PgApi.__init__` raises before `get_status` runs. |
| `json` (stdlib, module top) | Fallback for `metadata` returned as a string. |
| `self.conn` | Live connection (own or borrowed — controlled by `_owns_conn`). |
| `self.domain_id` | Scoping key. |
| `self._is_visible(metadata, visible_to)` | Access‑tag gate — subset of metadata `access_tags` must be in `visible_to`. |
| Schema: `rms_nodes`, `rms_justifications`, index `idx_rms_justifications_node(node_id, domain_id)` | Required for correctness and performance. |

### Assumptions (not enforced by the type system)

1. **`justification_count` ≠ "dependents".** The subquery counts *justifications attached to this node*. If you want nodes that *reference* this node, you need `_find_dependents` / a reverse lookup — the field name is misleading.
2. **`visible_to` is an iterable of strings**, not a single string. `_is_visible` uses `t in visible_to`, so a bare string silently performs substring matching.
3. **`metadata` is a dict (or its JSON string)**. `_is_visible` calls `.get("access_tags", [])` — a JSONB array or object survives, but if the schema drifts to a JSONB scalar (e.g., `42`), this would break (`int` has no `.get`).
4. **`truth_value ∈ {"IN", "OUT"}`** — enforced by the `CHECK` constraint in the schema, and assumed by the `in_count` sum.
5. **`fetchall()` is acceptable in memory** — the method is not designed for streaming or paginating very large domains; `list_nodes` is the paginated analogue.
6. **`domain_id` refers to a live/valid PG UUID** — passed as a string in `__init__`; a malformed value raises only at query time.

---

## Topics to Explore

- [function] `reasons/pg.py:list_nodes` — The paginated, filterable sibling of `get_status`; compare how the WHERE-clause is built and how `count` (pre-filter total) differs from `total` here (post-visibility-filter).
- [function] `reasons/pg.py:_is_visible` — The single gate that decides access; note that nodes with no `access_tags` are always visible regardless of `visible_to`.
- [function] `reasons/pg.py:show_node` — The full-detail read for a single node; use this when you need antecedents, outlist, timestamps, or metadata that `get_status` drops.
- [file] `tests/test_pg.py` — Concrete expectations for `get_status`, including ordering (`ORDER BY n.id`) and visibility filtering.
- [general] `pg-vs-sqlite-parity` — How `PgApi` and the SQLite/in-memory backend expose isomorphic status/list/search contracts so the dispatch layer can swap them transparently.

## Beliefs

- `get-status-is-read-only` — `get_status` issues only `SELECT`s and never calls `commit()` or `rollback()`; it must never be relied on as a transaction boundary.
- `get-status-orders-by-node-id` — `get_status` returns nodes sorted ascending by `n.id` due to `ORDER BY n.id`, giving deterministic output for tests and CLIs.
- `justification-count-is-not-dependents` — `justification_count` counts `rms_justifications` rows whose `node_id` is this node; it is the number of justifications for the node, not the number of dependent nodes.
- `visible-to-empty-list-hides-tagged-nodes` — Passing `visible_to=[]` hides every node whose `metadata.access_tags` is non-empty, while untagged nodes remain visible (`_is_visible` returns `True` when `tags` is empty).
- `get-status-in-count-is-post-filter` — `in_count` is computed **after** the `visible_to` filter, so hidden `IN` nodes do not contribute to the reported `in_count`.
