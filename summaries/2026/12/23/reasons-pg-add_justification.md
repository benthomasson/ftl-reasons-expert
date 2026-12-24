---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: add_justification in reasons/pg.py

# `add_justification` — `reasons/pg.py`

## 1. Purpose

Attaches one or more **justifications** to an *existing* node in a PostgreSQL-backed dependency network (a truth-maintenance system), then restores global consistency. A justification is a support rule: *"this node is IN if every antecedent is IN and every outlist node is OUT."* Adding one can flip the target's truth value (IN↔OUT), which cascades through all downstream dependents.

This is the PG-native implementation of the CLI's "add justification" operation — the error message literally references `--sl`/`--cp` flags. Per the module docstring, it exists so the operation is a **single SQL transaction** (no full-network load/save), enabling multi-tenant, concurrent deployment. It never creates nodes (that's `add_node`) and never removes existing justifications — rows are strictly appended, making a node's truth a *disjunction* over its justifications.

## 2. Contract

**Preconditions**
- `self.conn` is an open psycopg connection that is **not** in autocommit mode (required for the one-call-one-transaction guarantee; enforced only if `PgApi` constructed the connection itself).
- Target node exists in `self.domain_id` (else `KeyError`).
- At least one of `sl`/`cp` is truthy (else `ValueError`).
- Every antecedent/outlist ID — *after* namespace prefixing — names an existing node in the same domain (else `KeyError` from `_validate_refs`).

**Postconditions (success)**
- 1–2 new rows in `rms_justifications` (one for SL, one for CP if both given).
- Target's `truth_value` equals `_compute_truth(node_id)`; updated in DB if it changed.
- Downstream dependents recomputed via BFS propagation (skipping `_retracted` nodes and premises).
- Target's `metadata.access_tags` is a superset of the union of the *new* antecedents' tags.
- One `rms_propagation_log` row for the operation plus one per propagated change.
- Exactly one `conn.commit()` at the end.

**Invariants**
- Justification refs are referentially valid (eagerly validated; the DB FK only covers `node_id`, not JSONB contents).

**Assumptions not enforced by the type system**
- All string args; `sl`/`cp`/`unless` are comma-separated ID lists.
- The namespace heuristic: any ID containing `:` is assumed already fully qualified and left alone.
- SL and CP are evaluated identically (the `type` column is bookkeeping).
- `_propagate`'s `visited` set assumes each node needs **at most one truth change per call** — true for DAGs; cyclic subgraphs may not reach a fixpoint (the separate `propagate()` method exists for full fixpoints).
- No row locking (`SELECT ... FOR UPDATE` absent): concurrent calls touching the same node can read-modify-write race on `truth_value` under READ COMMITTED.

## 3. Parameters

| Param | Type | Meaning |
|---|---|---|
| `node_id` | `str` | Target node. If `namespace` is set and the ID lacks `:`, it's rewritten to `{namespace}:{node_id}` **before** the existence check — the namespaced ID is what's returned. |
| `sl` | `str` | Comma-separated antecedents for an SL justification. Whitespace trimmed, empties dropped. **Edge case:** a truthy-but-empty-after-parsing value (`" "` or `","`) creates an SL with zero antecedents — vacuously valid, i.e., an *unconditional IN rule*. |
| `cp` | `str` | Same, but inserts a `type='CP'` row. |
| `unless` | `str` | Comma-separated outlist ("defeat" condition) IDs. **Shared by both** the SL and CP justifications — you cannot give them different outlists in one call. `unless` alone with no `sl`/`cp` still raises `ValueError`. |
| `label` | `str` | Free-text label stamped on every justification from this call. |
| `namespace` | `str \| None` | Prefixes every antecedent/outlist entry lacking `:`. **Unlike `add_node`**, this method does *not* call `ensure_namespace` and does *not* inject `{namespace}:active` into antecedents — so justifications added after node creation are **not gated** by the agent trust premise. |

## 4. Return Value

```python
{
  "node_id": <possibly namespaced ID>,
  "old_truth_value": "IN" | "OUT",
  "new_truth_value": "IN" | "OUT",
  "changed": [<target if flipped>, *went_out, *went_in],
}
```

`changed` is `[]` when the truth value didn't flip. Unlike `retract_node`/`assert_node` (which return `went_out`/`went_in` separately), this flattens them. Errors are never in the return value — callers must handle exceptions. The returned `node_id` is the namespaced one; subsequent operations must use it.

## 5. Algorithm

1. **Namespace the target ID** if needed.
2. **Read current truth value** (`old_value`); `KeyError` if absent. This read is the baseline for change detection.
3. **Parse** via `_parse_justifications`: builds up to two dicts (SL if `sl` truthy, CP if `cp` truthy), each with antecedents from `sl`/`cp`, the *same* outlist from `unless`, and the *same* label. `ValueError` if empty.
4. **Prefix refs** with the namespace where they lack `:`.
5. **Validate refs** (`_validate_refs`): one batched SELECT; `KeyError` listing sorted missing IDs. *Everything so far is read-only — no rows are written on any failure path.*
6. **INSERT** each justification; antecedents/outlists are `json.dumps`-encoded into JSONB columns (matching the GIN indexes that `_find_dependents` queries with `@>` containment).
7. **Inherit access tags** (`_inherit_access_tags`): union of `access_tags` from the *new* antecedents' metadata merged into the target's metadata. Outlist nodes contribute nothing. This write happens **even if truth doesn't change**.
8. **Recompute** (`_compute_truth`): node is IN iff *any* justification has all antecedents IN and all outlist OUT (disjunction across justifications, conjunction within). Missing refs default to OUT. `type` is ignored. A node with justifications is now *derived* — a formerly-IN premise with an unsatisfied justification goes **OUT**.
9. **If flipped**: UPDATE the target, then `_propagate(node_id)` — batched BFS: find dependents via JSONB containment, batch-fetch their states and justifications, recompute each (skipping `_retracted` nodes and premises), UPDATE + log + enqueue changes. The `visited` set (seeded with the target) means each node changes **at most once per call**; the in-batch truth cache is updated as writes happen, so batches containing mutually dependent nodes can be iteration-order sensitive.
10. **Log** `"add-justification"` with the new value — written even when nothing changed.
11. **Commit** once; return the result dict.

Key behavioral consequence: propagation fires **only on truth change**. Adding a redundant justification to an already-IN node does no downstream work — correct, since dependents depend on the node's truth, not its justification list.

## 6. Side Effects

- INSERTs into `rms_justifications` (1–2 rows).
- UPDATEs on `rms_nodes.truth_value` (target + each propagated dependent).
- UPDATE on `rms_nodes.metadata` for access-tag inheritance (possibly even on a truth no-op).
- INSERTs into `rms_propagation_log` (one per change, plus the operation row).
- One `commit()`. **On exception, nothing in this method rolls back** — the transaction stays open with any writes already made. Cleanup relies on `PgApi.__exit__` (rollback on exception) or the caller.

## 7. Error Handling

All errors are raised, never returned or swallowed:

- `KeyError(f"Node '{node_id}' not found")` — target missing; raised before any writes.
- `ValueError("No justification specified (use --sl or --cp)")` — both `sl` and `cp` empty; before any writes.
- `KeyError("Referenced nodes do not exist: ...")` — from `_validate_refs`; before any writes.
- psycopg errors propagate uncaught; the FK on `(node_id, domain_id)` and the `type IN ('SL','CP')` CHECK are backstops the method's own validation should preempt.

Because all three validation failures occur before the first INSERT, a failed call leaves no partial justification rows — but the caller must still roll back the open transaction or the next successful `commit()` will pick up stray state.

## 8. Usage Patterns

Called by the dispatch layer (see `test_pg_dispatch.py`), CLI (`test_cli.py`), and MCP server (`test_mcp_server.py`). Canonical usage:

```python
with PgApi(conninfo, domain_id) as api:
    result = api.add_justification("conclusion", sl="p,q", unless="r", label="deduction")
```

The `with` form matters — it supplies rollback-on-exception. Typical flows: converting a premise into a derived node (note: this can *retract* it if the justification is unsatisfied), adding a CP alternative alongside SL, and cross-namespace references by passing fully qualified IDs (containing `:`), which skip prefixing. Repeated calls accumulate justifications; since truth is a disjunction, added justifications can only make an already-derived node *easier* to be IN.

**Gotcha:** the retraction guard is asymmetric. `_propagate` skips `_retracted` *dependents*, but `_compute_truth` for the *target* never checks `_retracted` — so adding a satisfied justification to a retracted node flips it back to IN while its metadata still says `_retracted: true`. Only `assert_node` clears that flag properly. Also, self-referencing justifications (`sl` naming the node itself) pass validation and evaluate against the node's *pre-update* truth, enabling self-supporting nodes.

## 9. Dependencies

- `psycopg` v3 (guarded import; availability enforced in `__init__` via `_require_psycopg`).
- `json` for JSONB encoding.
- Internal helpers: `_parse_justifications`, `_validate_refs`, `_inherit_access_tags`, `_compute_truth`, `_propagate` (which uses `_find_dependents`, `deque`), `_log`.
- Schema: `rms_nodes`, `rms_justifications` (FK → nodes, ON DELETE CASCADE), `rms_propagation_log`; GIN indexes on `antecedents`/`outlist` power dependent lookups.

---

## Topics to Explore

- [function] `reasons/pg.py:_propagate` — The BFS engine this method depends on; study the `visited`-set semantics, batch truth caching, and exactly when its fixpoint guarantee breaks in cyclic graphs.
- [function] `reasons/pg.py:_compute_truth` — The definition of IN/OUT semantics; explains premise defaulting, disjunction over justifications, and why missing refs default to OUT.
- [function] `reasons/pg.py:add_node` — Compare the namespace handling: `add_node` calls `ensure_namespace` and appends `{namespace}:active` to every justification's antecedents, an asymmetry `add_justification` does not replicate.
- [file] `tests/test_add_justification.py` — The behavioral contract in test form, including edge cases the code comments don't cover.
- [general] `truth-maintenance-systems` — Background on Doyle's TMS / de Kleer's ATMS: SL/CP justifications, nogoods, and dependency-directed backtracking (see `add_nogood` in this same file).

## Beliefs

- `add-justification-validates-before-mutating` — All three error paths (missing target, empty justification, missing refs) raise before the first INSERT, so a failed call leaves no justification rows behind.
- `sl-and-cp-share-outlist-and-label` — When both `sl` and `cp` are supplied, two justification rows are inserted, each receiving the same `unless`-derived outlist and the same `label`.
- `compute-truth-ignores-justification-type` — `_compute_truth` evaluates SL and CP rows identically (all antecedents IN, all outlist OUT); the `type` column is bookkeeping only in this backend.
- `add-justification-skips-active-anchor` — Unlike `add_node`, `add_justification` neither calls `ensure_namespace` nor appends `{namespace}:active` to antecedents, so post-creation justifications on namespaced nodes are not gated by the agent trust premise.
- `propagation-limits-each-node-to-one-change` — `_propagate`'s `visited` set ensures each node's truth value changes at most once per call, trading fixpoint guarantees in cyclic subgraphs for guaranteed termination.
