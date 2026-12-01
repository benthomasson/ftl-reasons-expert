---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: _cascade_depth_pg in reasons/pg.py

## `_cascade_depth_pg` — `PgApi` private helper

### Purpose
`_cascade_depth_pg` computes the shortest “cascade depth” from a source node to a target node in the PostgreSQL-backed dependency graph. “Dependent” means another node whose justification references the current node in either `antecedents` or `outlist`. It exists so what-if simulations can attach a distance/depth to nodes affected by a hypothetical retract/assert and sort results by how far they are from the original change.

It is PostgreSQL-native: rather than loading a graph into memory, it repeatedly calls `_find_dependents`, which queries `rms_justifications` in the current domain.

### Contract
**Preconditions**
- `cur` is an open psycopg cursor. It should belong to the same connection/transaction as any state the caller expects to see.
- `self.domain_id` is valid and matches the rows being queried.
- `source_id` and `target_id` are expected to be node-ID strings.
- The caller normally ensures `target_id != source_id` and that the target is reachable from the source. Neither is enforced.
- The caller usually invokes this inside an active transaction. In `what_if_retract`/`what_if_assert`, it runs before the final rollback.

**Postconditions**
- Performs read-only graph traversal via `_find_dependents`.
- Returns the shortest number of dependent edges from `source_id` to `target_id` when discovered.
- Returns `0` if the target is never discovered. This also happens when `target_id == source_id`, because the source is pre-marked visited.
- A direct dependent of the source has depth `1`.
- Does not commit, rollback, write rows, or log.
- Leaves the cursor on the last result set produced by `_find_dependents`.

**Invariants**
- `visited` prevents cycles and duplicate processing.
- BFS processes nodes in nondecreasing depth order, so the first discovery of a target is its shortest structural path.
- All traversed edges are domain-scoped through `self.domain_id`.
- Both antecedent and outlist references count as dependency edges.

**Assumptions not enforced by the type system**
- `target_id` and `source_id` are hashable and JSON-serializable. Non-string/unserializable values can fail in `_find_dependents` via `json.dumps`.
- The caller should pass strings; the function has no explicit type checks.
- Missing source/target nodes do not raise `KeyError`; a missing target generally returns `0`. A missing source can still produce traversal if some justification’s JSONB `antecedents`/`outlist` references that ID.
- `target_id == source_id` is not handled specially. It returns `0` because the source is already in `visited`, which is the correct zero-distance value but is indistinguishable from “unreachable” without extra context.
- The function assumes a structural graph walk is acceptable. It does not filter to nodes whose truth value actually changed. See “Important nuance” below.
- The cursor must be usable. If the transaction is aborted, psycopg will raise.

### Parameters
- `cur`: psycopg cursor used for all `_find_dependents` queries. Must support `execute` and `fetchall`. It must be on the correct database/domain context.
- `target_id`: ID of the dependent node whose depth is being measured. Expected string. If unreachable or equal to `source_id`, the method returns `0`.
- `source_id`: ID of the node from which the cascade starts. Expected string. It is inserted into `visited` and queued at depth `0`.
- `self.domain_id` is an implicit parameter: every dependent lookup is filtered to this domain.

### Return Value
Returns an `int`:

- `1` = target directly depends on source.
- `N > 1` = shortest path of `N` dependent edges from source to target.
- `0` = target was not discovered, or `target_id == source_id`.

The caller `_collect_what_if_results` stores this as `info["depth"]` and sorts affected nodes by `(depth, id)`. The caller must treat `0` as either “not reachable” or “source itself”; in normal what-if usage the source is excluded from the changed-node list, so `0` usually indicates the target was not reachable.

### Algorithm
1. Initialize:
   - `visited = {source_id}`
   - `queue = deque([(source_id, 0)])`
2. Pop `(current_id, depth)` from the left of the queue.
3. Query immediate dependents of `current_id`:
   - `deps = self._find_dependents(cur, [current_id])`
   - This executes SQL against `rms_justifications`, returning distinct `node_id`s whose `antecedents` or `outlist` contain `current_id`, within `self.domain_id`.
4. For each dependent `dep_id`:
   - If `dep_id` is already visited, skip it. This prevents cycles and duplicate processing.
   - If `dep_id == target_id`, return `depth + 1` immediately.
   - Otherwise mark it visited and enqueue `(dep_id, depth + 1)`.
5. If the queue is exhausted without finding the target, return `0`.

Example:
- `A -> B -> C` means `B` references `A`, and `C` references `B`.
  - `depth(B) = 1`
  - `depth(C) = 2`
- If `C` also references `A` directly, BFS returns `depth(C) = 1`.
- If target is unreachable, returns `0`.
- If target is `A` itself, returns `0` because `A` is pre-visited.

### Side Effects
- Executes one or more `SELECT` queries through `_find_dependents`.
- Calls `_find_dependents` once per dequeued node. `_find_dependents` itself loops over its provided IDs; here it is always called with one ID.
- Does not write, commit, rollback, or log.
- Changes the cursor’s current result set. Callers that rely on a previous cursor result must re-execute.
- Creates only local `visited` and `queue` state, discarded on return.
- Sees uncommitted changes on the same connection/transaction, which matters because it is used inside what-if transaction before rollback.

### Error Handling
- There is no `try`/`except`. Database errors propagate, including:
  - closed cursor / aborted transaction errors,
  - invalid `domain_id` UUID errors,
  - SQL errors from `_find_dependents`,
  - `TypeError` from `json.dumps` if an ID is not JSON-serializable,
  - `AttributeError` if `cur` is invalid.
- Missing target nodes are not reported as exceptions; the method simply returns `0`.
- No `KeyError` or custom exception is raised for unreachable or absent targets.
- The method does not validate that `target_id` or `source_id` exist.

### Usage Patterns
The only current caller is `_collect_what_if_results`:

```python
depth = self._cascade_depth_pg(cur, nid, source_id)
```

It is used in `what_if_retract` and `what_if_assert` while the hypothetical mutation is still inside the transaction, before the `finally` rollback. The returned depth is attached to each changed node and used to sort retracted/restored results.

Caller obligations:
- Pass the same cursor used by the active what-if transaction.
- Pass a real source node ID and a target node ID that is expected to be in the cascade.
- Treat `0` carefully; it can mean “not reachable” or “target is source”.
- Be aware that the method recomputes the BFS from source separately for each target. `_collect_what_if_results` may call it once per changed node, potentially repeating work.

### Important Nuance: Structural Depth vs Actual Propagation Depth
`_find_dependents` returns all structural dependents, regardless of current truth values or whether those dependents actually changed during propagation. In contrast, `_propagate` only enqueues nodes whose truth value actually changed.

Therefore `_cascade_depth_pg` computes shortest distance in the static justification graph, not necessarily the exact sequence of nodes that changed during the cascade. If a target changed via one path, this BFS could find a shorter structural path through an intermediate node that did not actually change. That may or may not be acceptable depending on what the caller means by “cascade depth.” The function does include `outlist` edges, matching `_find_dependents`/`_propagate`’s notion of a dependent edge.

### Dependencies
- `collections.deque` for BFS.
- `self._find_dependents(cur, [current_id])`, defined in the same class.
- `_find_dependents` uses:
  - `self.domain_id`,
  - `json.dumps`,
  - SQL on `rms_justifications`,
  - JSONB containment (`antecedents @> %s::jsonb OR outlist @> %s::jsonb`),
  - indexes such as `idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist`.
- psycopg cursor and PostgreSQL connection.
- No external modules beyond `deque`.

## Topics to Explore
- [function] `reasons/pg.py:_find_dependents` — Defines the exact SQL/JSONB edge relation used by this BFS; inspect how antecedents and outlist are treated.
- [function] `reasons/pg.py:_propagate` — Shows the actual truth-value propagation BFS and why it may visit a different set of nodes than `_cascade_depth_pg`.
- [function] `reasons/pg.py:_collect_what_if_results` — The sole caller; shows how depth values are attached, sorted, and returned in what-if simulations.
- [file] `reasons/pg.py` — Review transaction boundaries around what-if operations, especially why this runs before rollback.
- [general] `pg-jsonb-dependency-indexing` — Explore how GIN indexes on `antecedents` and `outlist` affect dependent lookup performance and the per-node query pattern here.

## Beliefs
- `cascade-depth-is-shortest-structural-path` — `_cascade_depth_pg` returns the shortest number of dependent edges from `source_id` to `target_id` in the static justification graph, not necessarily the actual propagation path.
- `cascade-depth-returns-zero-for-unreachable` — It returns `0` when the target is not discovered from the source, without raising for missing nodes.
- `cascade-depth-uses-dependents-query` — Every BFS step calls `_find_dependents`, which queries `rms_justifications` for nodes referencing the current node in `antecedents` or `outlist`.
- `cascade-depth-does-not-write` — The method performs only read queries via `_find_dependents` and does not commit, rollback, or log.
- `cascade-depth-used-by-what-if` — It is called by `_collect_what_if_results` to populate `depth` for changed nodes in what-if retract/assert output.
