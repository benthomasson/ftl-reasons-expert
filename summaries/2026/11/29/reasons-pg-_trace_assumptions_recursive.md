---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: _trace_assumptions_recursive in reasons/pg.py

# `_trace_assumptions_recursive`

## Purpose
`_trace_assumptions_recursive` walks backward through the justification graph starting from `node_id` and collects the leaf nodes reachable through `antecedents`. In this codebase, a “leaf” is operationally defined as a node with **zero rows** in `rms_justifications`, i.e. a premise. The collected IDs are appended to the caller-provided `premises` list.

It exists to support:
- public assumption tracing via `trace_assumptions`
- dependency-directed backtracking via `_find_culprits_internal`, which needs to know which premises underlie each currently-IN node in a nogood.

## Contract
Preconditions:
- `cur` is an open psycopg cursor, normally inside an active transaction.
- `self.domain_id` identifies the tenant/domain to query.
- `node_id` is expected to be a hashable string node ID.
- `premises` is a mutable list.
- `visited` is a mutable set of already-processed node IDs.

Postconditions:
- Every reachable node in the `antecedents` closure is added to `visited`, except nodes skipped because they were already in `visited`.
- Any processed node with no `rms_justifications` row for `(node_id, domain_id)` is appended to `premises` if not already present.
- The function returns `None`; results are communicated through `premises`.
- `outlist`, `truth_value`, `type`, metadata, retraction state, and access tags are ignored.

Important invariants/assumptions:
- A node is a “premise” only if it has no justification rows. A node with an empty-antecedent justification is **not** treated as a premise.
- All justifications are traversed, not just currently valid ones.
- Missing or dangling antecedent IDs are treated as premises because querying `rms_justifications` for them returns no rows.
- The traversal is global with respect to `visited`; once a node is processed, it is not processed again in the same traversal.

## Parameters
- `self`: `PgApi` instance. Uses `self.domain_id`.
- `cur`: psycopg cursor. Must support `execute()` and `fetchall()`. Must return rows of shape `(type, antecedents)`.
- `node_id`: string ID of the node to trace from. May be nonexistent; if so, it will be treated as a premise.
- `premises`: mutable list accumulating premise IDs. The function only appends; it never clears or sorts. It checks `if node_id not in premises` before appending.
- `visited`: mutable set used to prevent infinite recursion and duplicate work. Callers should pass a fresh set for an independent trace. Reusing a populated set skips those nodes and their subtrees entirely.

## Return Value
Returns `None` in all cases, either explicitly via bare `return` or implicitly at the end. The effective result is the mutated `premises` list.

## Algorithm
1. If `node_id` is already in `visited`, return immediately.
2. Add `node_id` to `visited`.
3. Fetch all rows from `rms_justifications` for `(node_id, self.domain_id)`, selecting `type` and `antecedents`.
4. If no justification rows exist:
   - append `node_id` to `premises` if not already present;
   - return.
5. For each justification row:
   - ignore `type`;
   - if `antecedents` is a string, parse it with `json.loads`;
   - recursively call `_trace_assumptions_recursive` for each antecedent ID.
6. Return `None`.

## Side Effects
- Executes one `SELECT` per visited node against `rms_justifications`.
- Mutates the caller-provided `premises` list.
- Mutates the caller-provided `visited` set.
- Advances the cursor state by executing/fetching queries.
- Does not write to the database, does not commit, does not rollback, and does not log.
- Can cause deep Python recursion for long dependency chains.

## Error Handling
The function has no explicit error handling. It can raise:
- psycopg database/connection/cursor exceptions from `cur.execute` or `fetchall`
- `json.JSONDecodeError` if `antecedents` is a malformed string
- `TypeError` if `antecedents` is `None` or otherwise non-iterable
- `RecursionError` for very deep dependency chains
- `TypeError` if `node_id` is unhashable and used in `visited`

It does **not** raise for missing nodes or dangling antecedent references; those are silently treated as premises because they have no justification rows.

## Usage Patterns
Public wrapper:

```python
def trace_assumptions(self, node_id, visible_to=None):
    premises = []
    visited = set()
    with self.conn.cursor() as cur:
        self._trace_assumptions_recursive(cur, node_id, premises, visited)
    return {"node_id": node_id, "premises": premises}
```

Culprit detection in `_find_culprits_internal` calls it fresh per IN node in a nogood:

```python
premises = []
visited = set()
self._trace_assumptions_recursive(cur, nid, premises, visited)
assumptions_by_node[nid] = premises
all_premises.update(premises)
```

Caller obligations:
- Pass fresh `premises` and `visited` for an independent trace.
- Do not rely on the order of `premises`; SQL row order is unspecified and DFS order depends on database row order.
- Handle database and JSON exceptions if calling outside a controlled context.
- Be aware that `visible_to` is accepted by `trace_assumptions` but is not enforced by this helper.
- Be aware that nonexistent or dangling antecedent IDs will appear as premises.

## Dependencies
- `json.loads` for stringified JSONB antecedent values.
- `self.domain_id` for tenant filtering.
- PostgreSQL table `rms_justifications`, columns `node_id`, `domain_id`, `type`, `antecedents`.
- psycopg v3 cursor behavior for JSONB deserialization.
- Callers such as `trace_assumptions` and `_find_culprits_internal`.

## Topics to Explore
- [function] `reasons/pg.py:_find_culprits_internal` — Shows how traced premises are turned into backtracking candidates and scored by entrenchment.
- [function] `reasons/pg.py:trace_assumptions` — Public wrapper; note that `visible_to` is accepted but not applied.
- [file] `tests/test_pg.py` — Likely exercises PostgreSQL-backed tracing, propagation, and culprit behavior.
- [general] `dependency-directed-backtracking` — Explains how assumption tracing supports resolving nogoods/contradictions.
- [function] `reasons/pg.py:_propagate` — Contrasts truth-value propagation with assumption tracing.

## Beliefs
- `trace-assumptions-traverses-antecedents-only` — The function follows only `antecedents` and never traverses `outlist`.
- `missing-antecedent-ids-are-treated-as-premises` — A dangling or nonexistent antecedent ID is appended as a premise because it has no justification rows.
- `trace-assumptions-ignores-justification-validity` — The traversal walks every justification for a node without checking truth values or whether the justification is currently valid.
- `trace_assumptions-public-wrapper-ignores-visible_to` — The public `trace_assumptions` method accepts `visible_to` but does not pass or check it in this recursive helper.
- `trace-assumptions-mutates-caller-containers` — The function returns `None` and communicates results by mutating the caller-provided `premises` list and `visited` set.
