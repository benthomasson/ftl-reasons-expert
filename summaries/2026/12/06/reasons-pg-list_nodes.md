---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: list_nodes in reasons/pg.py

## Purpose

`list_nodes` is the primary paginated, filtered listing endpoint for the PostgreSQL backend. It answers the question: *"Give me a (page of) node summaries in this domain matching these conditions."* It exists to let CLI/API callers enumerate beliefs without loading the whole network, and to centralize the many filter axes (truth value, premises, namespaces, labels, access tags, dependent-status) into a single SQL query.

## Contract

**Preconditions**
- `self.conn` is an open `psycopg` connection in the same `domain_id` used for the other methods on this class.
- The `rms_nodes` / `rms_justifications` tables exist (i.e., `init_db()` was called).
- `visible_to`, if provided, is JSON-serializable (typically a list of strings).
- `limit` / `offset` are integers or `None`; `status`, `namespace`, and `label` are strings when provided.

**Postconditions**
- Returns `{"nodes": [...], "count": int}` where `count` is the total number of *matching* rows in the domain — independent of pagination.
- No writes, no commit, no rollback; the connection is left usable.
- `nodes` is deterministically ordered by `n.id` (ASC), which makes pagination stable.

**Invariants**
- The base predicate `n.domain_id = <self.domain_id>` is always present — cross-domain leakage is impossible by construction.
- All caller-supplied values are bound via `%s` placeholders; no parameter values are interpolated into the SQL.

## Parameters

| Parameter | Type | Meaning | Edge cases |
|---|---|---|---|
| `status` | `str \| None` | Filter by `truth_value` (`"IN"` or `"OUT"`; also enforced by a DB `CHECK`). | Falsy values (`""`, `None`) mean "no filter". |
| `premises_only` | `bool` | Include only nodes with **zero** justifications. | Combined with `has_dependents` is possible (a premise can be a dependent of another node). |
| `has_dependents` | `bool` | Include only nodes referenced by *any* other node's `antecedents` **or** `outlist`. | Uses `jsonb_array_elements_text` unnest; checks both arrays. |
| `namespace` | `str \| None` | Prefix filter using `n.id LIKE 'ns:%'`. | **Not escaped**: `_` in the namespace acts as a `LIKE` wildcard. Falsy means no filter. |
| `visible_to` | `list \| None` | Only return nodes whose `access_tags` are a subset (`<@`) of this list — or which are untagged/null. | `[]` restricts to untagged nodes; `None` disables the filter. See contract about array invariant. |
| `label` | `str \| None` | Filter to nodes having at least one justification whose `label` equals this value. | `EXISTS` semantics (any justification). |
| `limit` | `int \| None` | Page size. Clamped to `>= 1` via `max(1, limit)`. `None` disables paging. | Passing `0` or `-5` silently becomes `1`. |
| `offset` | `int` | Rows to skip. Clamped to `>= 0` via `max(0, offset)`. | **Only applied if `limit is not None`.** See "Algorithm" step 10. |

## Return Value

```python
{
  "nodes": [
    {"id": ..., "text": ..., "truth_value": ..., "justification_count": int},
    ...,
  ],
  "count": int,   # total matches, NOT len(nodes)
}
```

- `count` is the total matching row count from a separate `COUNT(*)` query, unaffected by `limit`/`offset`. Callers can render "page X of Y".
- Node dicts intentionally omit `metadata` — see the dead-code note in the algorithm below.

## Algorithm

1. **Clamp paging inputs.** `limit = max(1, limit)` if not `None`; `offset = max(0, offset)`.
2. **Seed the base predicate**: `conditions = ["n.domain_id = %s"]`, `params = [self.domain_id]`.
3. **Conditionally append filter SQL + bind values** (in this order):
   - `status` → `n.truth_value = %s`
   - `premises_only` → `NOT EXISTS (... rms_justifications j WHERE j.node_id = n.id AND j.domain_id = n.domain_id)`
   - `namespace` → `n.id LIKE '<ns>:%'`
   - `label` → `EXISTS (justification for this node with label = %s)`
   - `visible_to` → the composite guard:
     ```
     metadata->'access_tags' IS NULL
       OR metadata->'access_tags' = 'null'::jsonb
       OR jsonb_array_length(metadata->'access_tags') = 0
       OR metadata->'access_tags' <@ <json_list>::jsonb
     ```
     `<@` is JSONB "contained by", which precisely mirrors the Python `_is_visible` semantics (`all(t in visible_to for t in tags)`).
   - `has_dependents` → two `EXISTS` blocks: one unnests `antecedents`, one unnests `outlist`, each checking `element = n.id`. Note this appends **two** `pid` params.
4. **Join into a WHERE string**.
5. **COUNT pass**: `SELECT COUNT(*) FROM rms_nodes n WHERE <where>` with a *copy* of `params` (`count_params = list(params)`) — this protection matters because `params` gets extended below.
6. **SELECT pass**: build the projection query including a per-row `COUNT(*)` correlated subquery for `jcount`, plus `ORDER BY n.id`.
7. **Append pagination** only when `limit is not None`: `LIMIT %s OFFSET %s` with `[limit, offset]` appended to `query_params` (another fresh copy).
8. **Execute** both queries in a `with self.conn.cursor()` block.
9. **Post-process rows**: for each `(nid, text, tv, meta, jcount)` tuple, deserialize `meta` if psycopg returned it as a string, then… discard it. The `meta` variable is dead — it is never placed in the output dict. (Likely a leftover from an earlier version that returned metadata; harmless but wasteful.)
10. **Return** the pair `{"nodes": ..., "count": total}`.

### Notable behavioral quirk

`offset` is *only* honored when `limit is not None`. If a caller invokes `list_nodes(offset=10)` with no limit, the offset is silently dropped and all matching rows are returned from the beginning. This is a genuine "assumption not enforced by the type system" — there is no validation, warning, or exception.

## Side Effects

- **None on DB state** — pure `SELECT`s.
- **Connection state**: because the class is created with `autocommit=False`, psycopg3 implicitly opens a transaction on first execute and leaves it open until a subsequent `commit`/`rollback` (which this method never calls). Read-only so no locks are taken on `rms_nodes`, but a long-running transaction snapshot can hold back vacuum if another process concurrently issues writes. For CLI-shaped usage this is fine; for a long-lived `PgApi` instance this can accumulate.
- No logging is performed (unlike `_propagate`/`_log`-based ops).

## Error Handling

No explicit `try/except`. Failures propagate:

- **`psycopg.errors.*`** for SQL syntax/type mismatch, e.g., a `LIMIT` bound to a non-integer, or a corrupted `access_tags` value.
- **`psycopg.errors.InvalidParameterValue` / `DataException`** if `metadata->'access_tags'` is a JSON value that isn't an array, `null`, or missing — `jsonb_array_length` on a scalar would raise. This is a **silent assumption**: the schema does not constrain `access_tags` to be an array, so any write path that puts a scalar there will break `list_nodes` with `visible_to` set.
- **`json.JSONDecodeError`** if psycopg returns metadata as a string that isn't valid JSON (should not happen with `jsonb` columns, but is checked defensively).
- **`TypeError` from `json.dumps(visible_to)`** if the caller passes a non-serializable object (e.g., a Python `set`).

Nothing is swallowed. The caller must handle DB-layer failures.

## Usage Patterns

Typical calls:

- `list_nodes(status="OUT", limit=50, offset=0)` — paginated tally of retracted beliefs.
- `list_nodes(premises_only=True)` — inventory of user-provided premises.
- `list_nodes(namespace="alice", has_dependents=True)` — foundations of another agent's belief graph that other nodes lean on.
- `list_nodes(visible_to=session_tags, limit=100, offset=200)` — the standard tenant-scoped listing.

**Caller obligations**
- If you pass `offset`, also pass `limit`, or the offset is ignored.
- Do not mutate `nodes[i]` assuming it holds `metadata`; it does not.
- Read `count` for the true total (not `len(nodes)`), since `limit` may truncate.
- Do not assume `visible_to` array semantics are rechecked in Python; the tags are validated purely in SQL.

## Dependencies

- **`json`** — encoding `visible_to` for the `<@` bind, decoding returned metadata (dead code).
- **`psycopg`** — the connection and cursor; failure of import is guarded globally via `_require_psycopg` in `__init__`, not here.
- **`self.domain_id`** — tenant scoping.
- **`rms_nodes` and `rms_justifications`** tables from `SCHEMA`; specifically the JSONB columns `antecedents` / `outlist` unnested in `has_dependents`, and `metadata->'access_tags'`.
- Implicitly parallels `_is_visible` (Python) and `get_status` (in-process visibility filtering) — three implementations of the same visibility rule that must stay in sync.

## Assumptions not enforced by the type system

- `access_tags` is always either a JSON array or `null` (else `jsonb_array_length` errors).
- `namespace` does not require `LIKE` metacharacter escaping.
- `visible_to` tag strings never contain SQL wildcards (they don't matter for `<@`, but the mental model of "tags" is stronger than the SQL enforces).
- `limit`/`offset` are never floats or strings.
- Callers never rely on metadata being present in the returned dicts.

---

## Topics to Explore

- [function] `reasons/pg.py:get_status` — Parallel listing that applies visibility in Python via `_is_visible`; useful to check for drift with the SQL-based filter here.
- [function] `reasons/pg.py:_is_visible` — The Python definition of visibility (`all(t in visible_to for t in tags)`) that the `<@` JSONB operator mirrors; any change must happen in both places.
- [file] `tests/test_access_tags.py` — Exercises `visible_to` end-to-end and will reveal whether non-array `access_tags` values are ever expected.
- [file] `tests/test_pg.py` — Covers `list_nodes` pagination, filters, and count semantics; likely the closest thing to a spec for this method.
- [general] `pagination-offset-without-limit` — Investigate whether any caller passes `offset` without `limit`; if so, this is either a bug or relies on the silent-drop behavior.

## Beliefs

- `list-nodes-ignores-offset-when-limit-is-none` — The `OFFSET` clause is only appended when `limit is not None`; passing `offset` alone has no effect.
- `list-nodes-count-is-independent-of-pagination` — The `COUNT(*)` query is executed before pagination clauses are appended, so `count` reflects all matches, not `len(nodes)`.
- `list-nodes-deserializes-metadata-but-discards-it` — `metadata` is selected and JSON-decoded per row but never placed in the returned node dicts; the variable is dead code.
- `list-nodes-visible-to-uses-jsonb-subset-operator` — Visibility filtering in SQL uses `metadata->'access_tags' <@ <visible_to>::jsonb`, mirroring the Python `_is_visible` "all tags present" semantics.
- `list-nodes-requires-access-tags-to-be-json-array` — When `visible_to` is set, `jsonb_array_length` will raise a DB error if `access_tags` is any non-array, non-null JSON value; this is assumed at the schema level but not enforced by a `CHECK`.
