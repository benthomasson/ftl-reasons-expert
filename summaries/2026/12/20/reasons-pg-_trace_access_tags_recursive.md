---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: _trace_access_tags_recursive in reasons/pg.py

# `_trace_access_tags_recursive`

## 1. Purpose

This is the private recursive engine behind the public `PgApi.trace_access_tags` method. It walks the justification graph **upstream** — from a node toward its supporting premises, following only `antecedents` edges — and accumulates the **union** of every `access_tags` list found in node metadata along the way into a caller-owned set.

It exists because access tags are this system's information-flow control mechanism: a derived belief "contains" information from everything it transitively depends on, so viewing it should require the tags of its entire support chain. There's already a write-time mechanism (`_inherit_access_tags`) that copies tags from *immediate* antecedents when a node or justification is added — but that's a one-hop snapshot taken at write time. This function recomputes the **live transitive union** from the database at read time, making it the authoritative answer to "what tags does this node *really* require?" and a way to audit drift between the stored snapshot and the actual graph.

## 2. Contract

**Preconditions:**
- `cur` is an open, usable psycopg cursor on `self.conn`'s connection. The caller owns the transaction — this function never commits or rolls back.
- The schema exists: `rms_nodes` (with JSONB `metadata`) and `rms_justifications` (with JSONB `antecedents`).
- `all_tags` and `visited` are mutable sets owned by the caller (typically fresh/empty).

**Postconditions:**
- `all_tags` ⊇ union of `access_tags` over the start node and every node reachable via antecedent edges (within `self.domain_id`), as of the current transaction's snapshot.
- `visited` contains the start node and every antecedent ID encountered — including IDs that don't resolve to rows.
- Database state is unchanged (read-only queries only).

**Invariants:**
- Each node ID is processed at most once (the `visited` check at entry).
- The result is order-independent (set union), so traversal order is irrelevant.
- Termination is guaranteed even on cyclic justification graphs.

## 3. Parameters

| Parameter | Meaning | Edge cases |
|---|---|---|
| `cur` | psycopg cursor (duck-typed: needs `execute`, `fetchone`, `fetchall`) | Closed cursor / aborted transaction → psycopg errors propagate |
| `node_id` | str; node ID within the tenant | Already in `visited` → immediate no-op. No row (dangling antecedent or cross-domain ID) → contributes nothing, still marked visited |
| `all_tags` | set accumulator, mutated in place | Elements assumed hashable strings; if a caller pre-seeds it, results merge rather than replace |
| `visited` | set of node IDs, mutated in place | Pre-seeding it with the start node silently turns the whole call into a no-op — a footgun the wrapper avoids by always passing a fresh set |

## 4. Return Value

**`None`** — all output is via the mutated `all_tags` set. Missing nodes are not signaled; they're silently skipped. The wrapper reads the result afterward:

```python
return {"node_id": node_id, "access_tags": sorted(all_tags)}
```

Callers must handle (all of which propagate uncaught from here):
- psycopg exceptions from the executed queries.
- Potential `json.JSONDecodeError` if a JSONB column comes back as a malformed string.
- `RecursionError` on dependency chains deeper than Python's recursion limit (~1000 by default).
- `TypeError` if `access_tags` is stored as JSON `null` (see assumptions below).

## 5. Algorithm

A depth-first, pre-order traversal with shared-state cycle detection. Per node:

1. **Cycle guard** — if `node_id in visited`, return immediately. Otherwise add it. Note this happens **before** the existence query, so a dangling ID costs at most one lookup across the entire traversal.
2. **Fetch metadata** — `SELECT metadata FROM rms_nodes WHERE id = %s AND domain_id = %s`, scoped to the tenant.
3. **Dangling-ref tolerance** — no row → return. This matters: `_validate_refs` blocks dangling refs on the public write path, but `_add_node_raw` (used by all import flows) explicitly skips validation, so dangling antecedents can exist in production data.
4. **JSONB normalization** — psycopg may return JSONB pre-parsed (dict) or as a JSON string depending on adapter configuration; `isinstance(meta, str)` + `json.loads` handles both.
5. **Accumulate** — `all_tags.update(meta.get("access_tags", []))`. Missing key or `[]` is a no-op.
6. **Fetch justifications** — `SELECT antecedents FROM rms_justifications WHERE node_id = %s AND domain_id = %s`. Both SL and CP justification types are traversed (`type` isn't even selected — tag flow doesn't care). Outlist entries are **not** fetched.
7. **Recurse** — unpack each single-column row as `(ants,)`, parse if string, recurse into each antecedent. The shared `visited` set means a node reachable via multiple paths (diamond DAGs) is expanded exactly once — correct, because union is idempotent.

**Cost model:** exactly **2 queries per visited node** (one node lookup, one justifications lookup) — a classic N+1 pattern. Compare `_propagate`, which batches with `= ANY(%s)` per BFS level. Recursion depth equals the longest antecedent chain.

## 6. Side Effects

- Executes read-only SQL through `cur` (2 SELECTs per visited node).
- Mutates the caller-owned `all_tags` and `visited` sets.
- No table writes, no `_log` entries, no commit/rollback, no external I/O. Safe inside read transactions and inside what-if simulations that get rolled back.

## 7. Error Handling

- **Nothing is raised deliberately.** Missing node rows and missing `access_tags` keys are swallowed by design.
- **Propagated:** psycopg errors, `json.JSONDecodeError` on corrupt JSON strings, `RecursionError` on deep chains, `TypeError`/`AttributeError` from malformed metadata shapes (see assumptions).
- **Context from the wrapper:** `trace_access_tags` raises `KeyError` if the *root* node is missing and `PermissionError` if the root isn't visible — but that visibility check uses only the root's own *stored* tags via `_is_visible` (which requires the viewer to hold **all** of them, conjunctively). The transitive union computed here is returned as data, not enforced. Note the nuance: a caller who can see an untagged root will learn the *names* of tags required upstream, even though they can't see those nodes' content.

## 8. Usage Patterns

Exactly one caller today — `trace_access_tags` — which establishes the canonical pattern:

```python
all_tags = set()
visited = set()
self._trace_access_tags_recursive(cur, node_id, all_tags, visited)
```

inside a `with self.conn.cursor() as cur:` block. Caller obligations:
- Provide a live cursor and own all transaction boundaries.
- Pass fresh accumulator sets unless deliberately unioning multiple subgraphs (reusing both sets across calls is a legitimate extension — the visited set prevents redundant work).
- Treat the result as a point-in-time snapshot consistent with the enclosing transaction's isolation level.
- Handle sorting/serialization of `all_tags` themselves if order matters.

## 9. Dependencies

- `json` (stdlib) for defensive JSONB parsing.
- `self.domain_id` — multi-tenant scoping on every query (a node ID from another tenant simply won't match, and is treated as dangling).
- Schema: `rms_nodes.metadata` (JSONB; `access_tags` key holds a list) and `rms_justifications.antecedents` (JSONB array of node-ID strings). The point lookups use `idx_rms_justifications_node`, not the GIN index on antecedents.
- psycopg's cursor protocol, duck-typed — nothing imported inside the function.

## Assumptions Not Enforced by the Type System

1. **`access_tags` is a list (or absent).** If it's stored as JSON `null`, `meta.get("access_tags", [])` returns `None` — the default only applies when the *key is missing* — and `set.update(None)` raises `TypeError`. Notably, `list_nodes` defends against exactly this case in SQL (`n.metadata->'access_tags' = 'null'::jsonb`), suggesting nulls have occurred; this Python path does not defend.
2. **`metadata` itself is a dict or JSON string, never `None`.** If the column ever holds JSON `null`, `isinstance(None, str)` is False and `None.get(...)` raises `AttributeError`. Other functions in this file (`set_metadata`, `hash_sources`) guard falsy metadata; this one doesn't.
3. **Antecedents contain flat node-ID strings**, not nested structures.
4. **Chain depth stays well under Python's recursion limit.** No iterative fallback exists.
5. **Outlist references never gate access** — deliberate policy, consistent with `_inherit_access_tags`, but a defensible design question: a node defeated by a tagged node in its outlist doesn't pick up that node's tags.

---

## Topics to Explore

- [function] `reasons/pg.py:trace_access_tags` — The public wrapper: root-node existence check, per-node visibility enforcement, and where the computed union is consumed.
- [function] `reasons/pg.py:_inherit_access_tags` — The write-time counterpart: one-hop tag inheritance on `add_node`/`add_justification`/`summarize`; compare its snapshot semantics against this live transitive trace.
- [function] `reasons/pg.py:_trace_assumptions_recursive` — Structurally parallel DFS that collects premises instead of tags; shows the shared traversal idiom (visited set + antecedent edges) used throughout the file.
- [file] `tests/test_pg.py` — Related tests for the PgApi backend, including access-tag tracing behavior.
- [general] `recursive-cte-alternative` — How a `WITH RECURSIVE` query over `rms_justifications.antecedents` could compute the tag union server-side, eliminating the 2-queries-per-node N+1 pattern.

## Beliefs

- `trace-access-tags-follows-antecedents-only` — The traversal visits justification antecedents but never outlist entries, so defeater nodes' tags never gate access to a node.
- `trace-access-tags-tolerates-dangling-refs` — Antecedent IDs with no matching `rms_nodes` row are silently skipped, and because `visited` is updated before the existence query, each dangling ID costs at most one lookup per traversal.
- `trace-access-tags-mutates-caller-state` — The function returns `None`; all output is delivered by mutating the caller's `all_tags` set (and `visited`).
- `trace-access-tags-issues-two-queries-per-node` — Each visited node triggers one SELECT on `rms_nodes` and one on `rms_justifications`, an N+1 pattern unlike the batched lookups in `_propagate`.
- `inherit-access-tags-is-one-hop-write-time` — `_inherit_access_tags` snapshots tags only from immediate antecedents at write time, while this trace computes the live transitive union at read time, so the two can diverge when upstream tags change after a derived node is created.
