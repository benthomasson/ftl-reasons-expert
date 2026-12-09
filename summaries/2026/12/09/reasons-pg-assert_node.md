---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Function: assert_node in reasons/pg.py

# `assert_node` — `reasons/pg.py`

## Purpose

`assert_node` is the **manual "force-to-IN"** operation on the dependency network. It explicitly flips a node's `truth_value` to `'IN'` regardless of whether its justifications currently justify it, then runs the same BFS propagation that every other mutation uses so that dependents are recomputed consistently.

It exists as the mirror of `retract_node`: `retract_node` forces a node `OUT` (marking it `_retracted`), while `assert_node` forces it back `IN` and **un-does** the `_retracted` soft-delete marker so the node is once again eligible for justification-based propagation.

## Contract

**Preconditions**
- `self.conn` is a live psycopg connection and `self.domain_id` is a valid UUID string.
- A row exists in `rms_nodes` for `(node_id, self.domain_id)`.

**Postconditions (normal path)**
- The node row has `truth_value = 'IN'`, `metadata` no longer contains `_retracted`, `retracted_at IS NULL`, and `updated_at` is set to the current UTC second.
- The BFS propagation in `_propagate` has been run starting from `node_id`.
- A commit has been issued; all changes are durable.

**Postconditions (no-op path)**
- Nothing is written. **No commit is issued** on this path (contrast with `retract_node`, which *does* commit on its no-op path because it still mutates metadata).

**Invariants maintained in the return payload**
- `set(changed) == set(went_out) | set(went_in)`.
- `went_in[0] == node_id`.
- `went_out` never contains `node_id` (the node is moving *into* the belief set, not out of it).

## Parameters

| Name | Type | Meaning |
|---|---|---|
| `node_id` | `str` | The node to assert. Scoped together with `self.domain_id` (multi-tenant key). |

- No `namespace`, no `visible_to`, no `reason` argument: this operation has **no access control** and **no audit reason**. The `pid` is captured implicitly from `self`.
- `node_id` must be an existing row; a lookup miss raises `KeyError`.

## Return Value

```python
{"changed": [...], "went_out": [...], "went_in": [...]}
```

| Key | When | Contents |
|---|---|---|
| `changed` | no-op | `[]` |
| `changed` | normal | `[node_id] + went_out + went_in` (from `_propagate`) |
| `went_out` | no-op | `[]` |
| `went_out` | normal | dependent node IDs that flipped `IN → OUT` during propagation (does **not** include `node_id`) |
| `went_in`  | no-op | `[]` |
| `went_in`  | normal | `[node_id] + went_in` (from `_propagate`) — `node_id` is prepended |

So callers can iterate `changed` to know the full set of nodes whose truth value is now different, or use `went_out`/`went_in` to render a UI showing "retracted" vs "restored" cascades.

## Algorithm

1. Capture `pid = self.domain_id`.
2. Open a cursor; `SELECT truth_value, metadata` scoped by `(id, domain_id)`.
   - If no row → `raise KeyError("Node '<id>' not found")`.
3. Normalize `metadata` — psycopg may return it as a JSON string depending on driver configuration; re-parse if it is a `str`.
4. **Short-circuit**: if `old_value == "IN"`, return the empty result dict *without* committing. (No writes occurred, so nothing to make durable — but the SELECT-triggered transaction stays open on the connection.)
5. Otherwise, strip the retraction marker: `metadata.pop("_retracted", None)`.
6. Build a fresh UTC timestamp (`isoformat(timespec="seconds")`).
7. `UPDATE rms_nodes SET truth_value='IN', metadata=?, retracted_at=NULL, updated_at=? WHERE id=? AND domain_id=?`.
8. Append an entry to `rms_propagation_log` via `self._log(cur, "assert", node_id, "IN")`.
9. Call `self._propagate(cur, node_id)` — a breadth-first walk that finds dependents (`_find_dependents`) and re-evaluates their `_compute_truth` against the *current* truth of their antecedents/outlist, cascading updates.
10. Exit the cursor block (implicit close), then `self.conn.commit()`.
11. Assemble and return the `{"changed", "went_out", "went_in"}` dict with `node_id` prepended to `went_in`.

## Side Effects

- **DB writes**: one `UPDATE` on `rms_nodes` for the target, one `INSERT` into `rms_propagation_log`, then zero or more `UPDATE` + `INSERT` pairs from `_propagate` for each cascaded dependent.
- **Transaction**: `self.conn.commit()` is called on the normal path. No rollback is attempted on failure.
- **Runtime state in `_propagate`**: a new deque, `visited` set, and `truth_cache` — all local.
- **No external I/O** (no network, no files, no LLM call).

## Error Handling

- `KeyError(f"Node '{node_id}' not found")` — the only explicitly raised error.
- Any exception from `_propagate` (e.g. malformed `antecedents` JSON, DB error) propagates up **unhandled**. Because `self.conn.commit()` hasn't been reached, the transaction remains open. The caller is responsible for rollback:
  - If invoked inside `with PgApi(...) as api:`, `PgApi.__exit__` calls `self.conn.rollback()`.
  - If invoked directly on a `PgApi` instance, the connection is left mid-transaction and must be rolled back by the caller.
- The no-op path returns a dict; it does **not** raise even though technically it also doesn't commit.

## Usage Patterns

- Called by the CLI/HTTP layer as an explicit override: "I know this was retracted, but I want it back on."
- Typically invoked after a `retract_node` or after a nogood-driven backtrack, to reverse the change.
- Caller **must** read `went_out` and `went_in` to know which downstream nodes changed — none of those were validated by the caller-side visibility rules either.
- **Caller caveat**: for *derived* nodes (those with justifications), `assert_node` is only sticky until the next full `propagate()`. A full `propagate()` recomputes `_compute_truth` from justifications, and because `assert_node` clears `_retracted`, `propagate()` will no longer skip the node — it may flip it back to `OUT`. For *premises* (no justifications), the assertion is stable because `_compute_truth` returns `"IN"` for premises.
- `assert_node` does not validate visibility. Contrast with `show_node`, `list_nodes`, and `compact`, which all consult `metadata["access_tags"]` vs. a `visible_to` set. `assert_node` accepts no `visible_to` and performs no check — anyone with a `PgApi` bound to a domain can assert any node in that domain.

## Dependencies

- **Stdlib**: `json`, `datetime`/`timezone` (imported at module top).
- **psycopg v3** — the connection/cursor objects; the `%s` placeholder syntax is psycopg's paramstyle, and `fetchone()`, `commit()`, cursor context manager come from this driver.
- **Internal**: `self._propagate` (BFS), `self._find_dependents` (JSONB containment query), `self._compute_truth` (justification evaluation), `self._log` (propagation log insert).

## Assumptions the type system does not enforce

1. **`self.domain_id` is a UUID string** compatible with the `UUID` column type. No validation is done in this method.
2. **`metadata` is a JSON-serializable dict** (or a JSON `str`). Code calls `metadata.pop(...)` and `json.dumps(metadata)` — if the DB stores a non-object JSON value (e.g. a JSON `null` or a list), this breaks.
3. **`_find_dependents` is not called before the UPDATE** — the code assumes dependents can be computed from the *existing* justifications in the DB, which `assert_node` itself doesn't modify.
4. **Concurrent writers are tolerated** — the `WHERE id = %s AND domain_id = %s` clause assumes the row still exists; a concurrent `DELETE ... CASCADE` between the SELECT and the UPDATE would silently affect zero rows, and `_propagate` would then operate on a missing node. There is no affected-row check or `RETURNING` clause to detect this.
5. **Timestamps are compared as strings** elsewhere, hence `isoformat(timespec="seconds")` — truncating microseconds avoids monotonicity complaints but means two asserts in the same second share the same `updated_at`.

## Topics to Explore

- [function] `reasons/pg.py:retract_node` — The mirror operation; note it *does* commit on the no-op path where `assert_node` does not.
- [function] `reasons/pg.py:_propagate` — The BFS that turns a single flip into the `went_out`/`went_in` cascade returned here.
- [function] `reasons/pg.py:what_if_assert` — The transactional-rollback twin used for simulation; useful for checking the return-shape contract.
- [function] `reasons/pg.py:propagate` — The full re-derivation that can revert a derived node to `OUT` after `assert_node` has run.
- [file] `tests/test_pg.py` — Covers the assert/retract/commit lifecycle and can confirm the no-op path behavior.

## Beliefs

- `assert-node-noop-skips-commit` — When the node is already `IN`, `assert_node` returns an empty result without calling `self.conn.commit()`, unlike `retract_node`.
- `assert-node-clears-retracted-metadata` — On the normal path it removes the `metadata["_retracted"]` key and sets `retracted_at = NULL`.
- `assert-node-went-in-includes-target` — The returned `went_in` list has `node_id` prepended, while `went_out` does not, so `changed == went_out ∪ went_in` holds set-wise.
- `assert-node-bypasses-visibility-checks` — Unlike `show_node`/`list_nodes`, this method accepts no `visible_to` and performs no access-tag check.
- `assert-node-can-be-reverted-by-propagate` — Asserting a derived node (one with justifications) is only sticky until the next full `propagate()`, which recomputes truth from justifications since `_retracted` was cleared.
