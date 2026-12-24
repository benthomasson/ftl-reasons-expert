---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: supersede in reasons/pg.py

# `supersede(old_id, new_id)` — `reasons/pg.py`

## Purpose

`supersede` records that one belief node (`old_id`) has been replaced by a newer one (`new_id`) in a truth-maintenance network, and it does so *declaratively* rather than imperatively. Instead of just flipping `old_id` to `OUT` (which is what `retract_node` does), it rewires the justification graph so that `old_id`'s continued IN-ness is *conditional* on `new_id` being OUT. This is "the outlist mechanism": a justification is valid only when all its antecedents are IN **and** all its outlist members are OUT. By putting `new_id` into `old_id`'s outlist, `old_id` stays alive only for as long as its replacement is not itself in force.

This matters because it makes supersession *self-enforcing and reversible through the normal propagation machinery*: if `new_id` is later retracted, `old_id` automatically comes back IN; if `new_id` is later asserted, `old_id` automatically goes OUT — without anyone having to remember the relationship. The relationship is also recorded in metadata (`superseded_by` / `supersedes`) for queries, display (`compact`, `list_gated`), and round-tripping through import/export.

## Contract

**Preconditions**
- The schema is initialized and the psycopg connection is open with `autocommit=False`.
- Both `old_id` and `new_id` exist in `self.domain_id` — otherwise `KeyError`.
- Implicit (unenforced): `old_id != new_id`. Self-supersede would put a node in its own outlist and behaves oddly (see Assumptions).
- For the supersede to have an *immediate* effect, `new_id` should be IN — but this is not checked; a supersede against an OUT node is a valid, "dormant" registration.

**Postconditions** (all within one committed transaction)
- Every justification of `old_id` contains `new_id` in its outlist — or, if `old_id` was a premise, exactly one new SL justification exists with empty antecedents and outlist `[new_id]`.
- `old_id.metadata["superseded_by"] == new_id`; `new_id.metadata["supersedes"]` contains `old_id`.
- `old_id.truth_value` equals `self._compute_truth(old_id)` evaluated against post-supersede state, and all dependents have been re-propagated to a local fixpoint (BFS from `old_id`).
- A `supersede` entry exists in `rms_propagation_log` (plus `propagate` entries for any dependents that flipped).

**Invariants maintained**
- Node truth is a pure function of justification validity (no `_retracted` flag is set here, unlike `retract_node` — superseded ≠ retracted).
- Idempotency: calling it twice does not duplicate outlist entries or `supersedes` list entries.

## Parameters

| Param | Type | Meaning |
|---|---|---|
| `old_id` | `str` | The node being replaced. May be a premise (no justifications) or derived. If missing → `KeyError` before any writes. |
| `new_id` | `str` | The replacement node. Its current truth value determines the immediate effect: IN → `old_id` flips OUT now; OUT → truth values unchanged, the linkage is stored for later. |

Both are scoped to `self.domain_id` (multi-tenant key on every query). Edge cases: superseding an already-OUT node takes the "unchanged" branch (still records metadata and outlist); superseding with an OUT node is legal and dormant; `old_id == new_id` is not rejected.

## Return Value

```python
{"old_id": old_id, "new_id": new_id, "changed": changed}
```

`changed` is `[]` when `old_id`'s truth value didn't flip; otherwise it's `[old_id] + went_out + went_in` from BFS propagation — i.e., every node whose `truth_value` may have changed, `old_id` first, dependents in BFS order. Note the shape differs from `retract_node`/`assert_node`, which return separate `went_out`/`went_in` lists — callers must not assume those keys exist here. Nothing is returned to indicate the dormant-vs-active case; callers infer it from `changed == []`.

## Algorithm

1. **Fetch `old_id`** (`truth_value, metadata`), parse metadata if psycopg returned a string. `KeyError` if absent.
2. **Fetch `new_id`** (`metadata`), same treatment. `KeyError` if absent. Both checks happen before any mutation.
3. **Existence-check justifications for `old_id`** (`SELECT id, outlist FROM rms_justifications ...`). The fetched columns are never used — this is purely an insert-vs-update branch decision; per-row dedup is handled in SQL.
4. **Wire the outlist**:
   - **Derived node**: `UPDATE rms_justifications SET outlist = outlist || '["new_id"]' WHERE node_id = old_id AND domain_id = pid AND NOT outlist @> '["new_id"]'`. The `@>` JSONB containment guard makes this idempotent *per justification row* — rows already containing `new_id` are skipped. Note it hits **all** justifications of `old_id`, so no alternative justification can keep the node IN while its replacement is IN.
   - **Premise node**: `INSERT` a new SL justification with `antecedents='[]'`, `outlist=[new_id]`. Since `all([])` is vacuously true, this converts the premise into a derived node whose sole condition is "`new_id` is OUT."
5. **Metadata linkage**: set `old_meta["superseded_by"] = new_id` and append `old_id` to `new_meta["supersedes"]` (membership-checked). Both written back with full-object `SET metadata = %s` updates. Notably, `updated_at` is *not* touched (unlike `set_metadata`).
6. **Recompute truth**: `new_tv = self._compute_truth(cur, old_id)` — re-reads justifications and referenced nodes' truth from the DB.
7. **Flip or no-op**:
   - If `old_tv != new_tv` (typical case: old was IN, new is IN → old goes OUT): update `truth_value`, log, seed `changed = [old_id]`, then `self._propagate(cur, old_id)` BFS-cascades to dependents (nodes referencing `old_id` in antecedents *or* outlists), extending `changed`.
   - Otherwise: log `"... (unchanged)"` and skip propagation entirely.
8. **Commit** and return the result dict.

## Side Effects

- **`rms_justifications`**: outlist append (update) or new row (insert).
- **`rms_nodes`**: two metadata rewrites; potentially a truth_value update on `old_id`; potentially truth_value updates on arbitrary dependents via `_propagate`.
- **`rms_propagation_log`**: one `supersede` entry always, plus `propagate` entries per flipped dependent.
- One `COMMIT` at the end — the entire operation is atomic.

## Error Handling

- `KeyError(f"Node '{old_id}' not found")` / `KeyError(f"Node '{new_id}' not found")` — raised before any writes, so a failed call leaves the transaction mutation-free.
- psycopg errors (constraint violations, connection loss) propagate uncaught; the transaction is simply never committed. There's no explicit rollback in this method — it relies on the connection being closed, an external rollback, or `PgApi.__exit__` (which rolls back if the `PgApi` context manager is exited via exception). If a caller catches the exception and keeps using the connection, they inherit an open, dirty transaction.
- Nothing is swallowed; there is no error-in-return-dict path.

## Usage Patterns

Typical flow: add the replacement node (`add_node` for `new_id`), then `supersede(old_id, new_id)` — often with `new_id` IN so the flip is immediate. Because it's idempotent, retry-on-failure is safe. The `changed` list is what callers use for UI refresh/audit. The higher-level API layer (`reasons/api.py`, SQLite backend) mirrors this contract, and `tests/test_pg_dispatch.py` checks parity. Two things callers should *not* assume: that `old_id` is OUT on return (it isn't if `new_id` is OUT), and that supersession is permanent — a later chain event can resurrect it (below).

## Dependencies

- **External**: `psycopg` (v3) for the connection/cursor; `json` for JSONB serialization.
- **Internal helpers**: `_compute_truth` (SL/CP validity evaluation), `_propagate` (BFS cascade returning `(went_out, went_in)`), `_log`.
- **Schema**: `rms_nodes`, `rms_justifications`, `rms_propagation_log`; the GIN index `idx_rms_justifications_outlist` backs the `@>` containment operations.

## Assumptions Not Enforced by the Type System

1. **`old_id != new_id`** — a self-supersede puts a node in its own outlist; `_compute_truth` then makes it OUT while it's IN, but `_propagate` excludes the seed node from its own dependents (`visited = {changed_id}`), so the stored value can end up inconsistent with the justifications until a global `propagate()`.
2. **No cycle protection** — A superseded-by-B plus B superseded-by-A creates mutually-defeating outlists that can oscillate under global `propagate()` (which is capped by `max_iterations`, so it terminates, possibly without a fixpoint).
3. **Chain resurrection** — supersede is *not* transitive: if B (which superseded A) is itself superseded by C, B goes OUT, which *satisfies* A's outlist condition and flips A back IN. A is "live" again despite `superseded_by` still pointing at B. This follows directly from outlist semantics and is easy to reproduce.
4. **Concurrent-writer safety is partial** — the outlist append is atomic in SQL (`||` with a re-checked WHERE under READ COMMITTED), but both metadata updates are read-modify-write with full-object replacement (`SET metadata = %s`), so two concurrent supersede/metadata calls can silently lose each other's keys.
5. **`domain_id` string equality** — every statement filters on it; node IDs are only unique *per domain*.
6. **Metadata arrives as dict or str** — psycopg may auto-decode JSONB; the `isinstance(..., str)` fallback covers driver-configuration differences.

---

## Topics to Explore

- [function] `reasons/pg.py:_compute_truth` — Defines the SL/CP validity semantics (antecedents all IN, outlist all OUT) that determine whether a supersede actually flips `old_id`.
- [function] `reasons/pg.py:_propagate` — The BFS cascade that enforces supersede relationships over time, including the resurrection behavior when a superseding node is later defeated.
- [function] `reasons/pg.py:_challenge_internal` — The sibling defeat mechanism (challenge/defend) that uses the same outlist-append trick; compare its interaction with truth propagation versus supersede.
- [file] `reasons/api.py` — The SQLite backend counterpart; verify contract parity via `tests/test_pg_dispatch.py` and note where transaction semantics differ.
- [general] `truth-maintenance-systems` — Background on Doyle's TMS / reason maintenance: why outlists give non-monotonic, well-foundedness-sensitive behavior, and where cyclic defeat breaks it.

## Beliefs

- `supersede-implements-outlist-defeat-mechanism` — supersede adds new_id to the outlist of every justification of old_id, or creates an SL justification with empty antecedents and outlist [new_id] when old_id is a premise.
- `new-id-in-causes-old-id-out` — After supersede commits, old_id is OUT exactly while new_id is IN, so retracting new_id later restores old_id to IN via normal propagation.
- `supersede-is-idempotent` — The `NOT outlist @>` SQL guard and the `supersedes` membership check make repeated supersede calls produce no duplicate outlist or metadata entries.
- `supersede-raises-keyerror-before-mutation` — Both KeyError checks occur before any writes, so a failed supersede leaves the transaction containing no mutations.
- `supersede-chain-resurrection` — Superseding node B that previously superseded node A can flip A back to IN, because A's outlist condition (B being OUT) becomes satisfiable again.
