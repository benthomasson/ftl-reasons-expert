---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Examine whether this multi-step migration should be wrapped in an explicit transaction and how partial migration should be recovered.

## Verdict

Yes — the migration should be atomic at least **per candidate node**, and preferably implemented as an explicit transaction/savepoint around all writes for one node. A single whole-batch transaction is also valid if the CLI semantics are “all or nothing,” but the current result shape (`migrated`, `skipped`, `errors`) suggests the intended behavior is to continue after per-node errors. In that case, use **one transaction/savepoint per candidate**, not one transaction around every individual API helper call.

The observations do not show the body of `migrate_retract_to_defeaters`, so I cannot confirm its current transaction behavior. The important question is whether it uses one atomic save or several public API calls that each commit independently. If it calls helpers like the defeater-creation code around `reasons/api.py:1398-1466` plus metadata updates, those helpers may commit separately, which would make partial node migrations possible.

## What the migration changes

From `tests/test_migrate_defeaters.py`, a successful non-dry-run migration does several persistent things for one candidate:

1. Finds an `OUT` node with `retract_reason` and a satisfied justification.
2. Creates a defeater node with a deterministic ID such as `migrated-retraction-derived-j0`.
3. Adds that defeater ID to the justification’s `outlist`.
4. Clears `retract_reason` and `_retracted` from the node metadata.
5. Leaves the node `OUT` because the defeater is now in the outlist.

Relevant evidence:

- `test_basic_migration` asserts the defeater ID is `migrated-retraction-derived-j0`.
- `reasons/api.py:1443-1444` builds default defeater IDs as `f"{defeater_type}-{node_id}-j{justification_index}"`.
- `reasons/api.py:1458-1466` creates the defeater node, appends it to `justification.outlist`, and updates `defeater.dependents`.
- `test_metadata_cleared` asserts both `retract_reason` and `_retracted` are removed after migration.
- `test_reversibility` shows the defeater is the mechanism keeping the original node `OUT`; retracting the defeater restores it to `IN`.
- `test_dry_run` confirms dry-run must not modify metadata and should not include a `defeater_id`.

That is a multi-step mutation. If those steps are not atomic, a crash or exception can leave the database in a broken intermediate state.

## Why an explicit transaction is needed

Without an explicit transaction, these bad partial states are possible:

- **Defeater created but not attached to the justification outlist**  
  The node still has `retract_reason`, but an orphan defeater node exists. A rerun may attempt to create the same deterministic defeater ID again and fail, or leave duplicate logic.

- **Outlist updated but defeater missing**  
  The justification references a defeater ID that does not exist. In SQLite, `justifications.outlist_json` is JSON text, not a relational foreign key, so the database will not stop a dangling defeater reference. The schema in `reasons/storage.py` stores `outlist_json TEXT NOT NULL DEFAULT '[]'`; there is no FK enforcement on entries inside that JSON array.

- **Metadata cleared but defeater not attached**  
  This is the worst case. The retraction provenance is gone, and the node may become `IN` again because the outlist does not actually contain a defeater. A rerun may no longer select the node as a migration candidate because `retract_reason` is missing.

- **Propagation partially applied**  
  The `Storage` docstring in `reasons/storage.py` says ACID transactions ensure propagation cascades are atomic. The migration’s outlist change can affect dependent nodes, so defeater creation, outlist update, metadata update, and propagation should be in the same atomic unit.

There is also direct evidence that API methods commit at multiple points: `reasons/api.py` lines 1025, 1052, 1098, 2361, 6000, 6089, 6173, 6251, 6323, 6492, 6597, 6640, and 6683 all show `conn.commit()` calls. If `migrate_retract_to_defeaters` calls several of these public helpers in sequence, the migration is not atomic unless an outer transaction/savepoint is used or the helpers are refactored to share a cursor/transaction.

For PostgreSQL, `reasons/pg.py` documents that each operation is a SQL transaction, and `PgApi.__init__` uses `autocommit=False`. That does not automatically make multiple `PgApi` calls atomic; an outer `with self.conn.transaction():` or equivalent is still needed if migration performs multiple calls.

## Recommended transaction boundary

Use one transaction or savepoint per candidate node:

```python
for candidate in candidates:
    savepoint = conn.execute("SAVEPOINT migrate_one")
    try:
        # Re-read node and justification inside the transaction.
        # 1. Ensure the deterministic defeater exists.
        # 2. Ensure the defeater ID is in justification.outlist.
        # 3. Clear retract_reason / _retracted only after outlist is attached.
        # 4. Re-run propagation / truth-value update.
        conn.execute("RELEASE SAVEPOINT migrate_one")
    except Exception as exc:
        conn.execute("ROLLBACK TO SAVEPOINT migrate_one")
        result["errors"].append(...)
```

Implementation notes:

- Do the metadata clear **last**, after the defeater is attached to the outlist and propagation has succeeded.
- Do not call public API helpers that commit internally from inside the migration transaction unless they accept a cursor/transaction object. Otherwise each helper may commit independently.
- For SQLite, an explicit `BEGIN IMMEDIATE` or savepoint is stronger than relying on implicit transaction behavior.
- For PostgreSQL, wrap the candidate in `with conn.transaction():`.
- `dry_run=True` must not start a write transaction or commit anything. `test_dry_run` asserts metadata remains unchanged.

If the product requirement is truly “all candidates migrate or none do,” wrap the whole batch in one transaction. But then a single error must roll back all successful candidates, which conflicts with returning per-node `errors` while committing other nodes. If you want continue-on-error semantics, commit per candidate.

## How to recover a partial migration

The best recovery strategy is to make the migration **idempotent** and rerunnable.

The deterministic defeater ID is the natural idempotency key:

- `migrated-retraction-<node_id>-j<index>` is asserted in `tests/test_migrate_defeaters.py::test_basic_migration`.
- The default ID construction is visible at `reasons/api.py:1443-1444`.

On rerun, the migration should handle these cases:

1. **Defeater exists and is already in the outlist, metadata already cleared**  
   Treat as already migrated. Skip or report as no-op.

2. **Defeater exists but outlist does not contain it**  
   Add the existing defeater ID to the justification outlist, re-run propagation, then clear metadata.

3. **Outlist contains the defeater ID but the defeater node is missing**  
   Create the deterministic defeater node, attach/verify outlist membership, then clear metadata.

4. **Defeater node does not exist and outlist does not contain it**  
   Normal migration path.

5. **Metadata was cleared but no defeater/outlist entry exists**  
   This should be impossible if the transaction boundary is correct. If it happens from a previous non-atomic run, automatic rerun may not recover because the node no longer has `retract_reason`. You would need a database backup or another audit trail. The observed schema has a `propagation_log` table in `reasons/storage.py`, but no observed migration journal specifically for this operation.

Practical recovery procedure:

- Run migration with `dry_run=True` first to see current candidates.
- Run the real migration.
- If it fails mid-batch, rerun it. With per-candidate atomicity, completed nodes are skipped because their `retract_reason` is gone; failed nodes remain candidates.
- For robustness, add a test that injects a failure after defeater creation but before metadata clearing, then verifies rerun repairs the node without duplicating the defeater.
- For production safety, take a database backup before clearing metadata, since `retract_reason` is destructive provenance data once removed.

## What the observations do not tell us

The missing piece is the actual body of `migrate_retract_to_defeaters`. To confirm the current risk, inspect:

- Whether it loads a full `Network` and performs one `Storage.save(...)`, which may already be atomic.
- Whether it calls public API helpers that commit internally.
- Whether it already checks for an existing deterministic defeater ID.
- Whether PostgreSQL migration is supported, or this is SQLite-only.
- Whether `cmd_migrate_defeaters` in `reasons/cli.py:285` offers backup or dry-run safety.

## Topics to Explore

- [function] `reasons/api.py:migrate_retract_to_defeaters` — Inspect the actual implementation for commit/rollback boundaries, candidate selection, and existing-defeater handling.
- [function] `reasons/api.py:defeat_justification` — Confirm whether the defeater-creation helper commits internally; the observed lines `1398-1466` stop before any commit is shown.
- [function] `reasons/cli.py:cmd_migrate_defeaters` — See how the CLI invokes migration, whether it supports dry-run/backup, and how errors are surfaced to users.
- [general] `migration-idempotency` — Design rerun/repair behavior around deterministic defeater IDs and outlist membership checks.
- [file] `reasons/storage.py` — Review SQLite connection isolation, `PRAGMA foreign_keys=ON`, and whether `Storage.save()` provides one atomic write for the full network.

## Beliefs

- `migrate-retract-to-defeaters-produces-deterministic-defeater-ids` — A migrated retraction uses an ID like `migrated-retraction-derived-j0`, derived from the defeater type, node ID, and justification index.
- `migrate-retract-to-defeaters-clears-retraction-metadata-on-success` — Successful non-dry-run migration removes both `retract_reason` and `_retracted` from the node metadata.
- `dry-run-migration-has-no-write-side-effects` — `dry_run=True` leaves `retract_reason` in metadata and omits `defeater_id` from the result.
- `migration-candidate-requires-satisfied-justification-and-retract-reason` — Nodes with an unsatisfied antecedent or missing `retract_reason` are skipped rather than migrated.
- `sqlite-outlist-json-does-not-enforce-defeater-references` — `justifications.outlist_json` stores defeater IDs as JSON text, so SQLite foreign-key enforcement cannot prevent a dangling defeater reference.
