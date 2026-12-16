---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Trace `propose_retraction` → `what_if_retract` snapshot → `accept_proposal` re-validation → final UPDATE with `status='pending'` guard, to understand how concurrent state changes are reconciled.

## Trace: `propose_retraction` → `what_if_retract` snapshot → `accept_proposal` re-validation → final guarded UPDATE

### 1. `propose_retraction` creates a pending proposal

`propose_retraction` is defined at `reasons/api.py:6033`. It is exposed through the MCP wrapper at `reasons/mcp_server.py:335` and the CLI at `reasons/cli.py:2016`.

Inside the proposal path, the important call is:

```python
impact = what_if_retract(target_id, db_path=db_path)
```

at `reasons/api.py:6068`.

That means proposal creation computes a cascade/impact snapshot before writing the pending proposal. The proposal is then persisted as pending. Evidence for pending status handling is spread across the proposal code:

- `reasons/api.py:6019` filters/checks `status = 'pending'`
- `reasons/api.py:6097`, `6182`, `6259`, `6331` write/return `"status": "pending"`
- `reasons/storage.py:130-131` defines `status TEXT NOT NULL DEFAULT 'pending'` with a `CHECK` constraint allowing `pending`, `accepted`, `rejected`, `withdrawn`, and `stale`

So the proposal is created as a durable, reviewable object whose status starts as `pending`.

### 2. `what_if_retract` captures a point-in-time impact snapshot

`what_if_retract` is defined at `reasons/api.py:512`. For PostgreSQL it dispatches through `_pg_dispatch` at `reasons/api.py:524`, with the PG implementation at `reasons/pg.py:439`.

The snapshot answers: “If this node were retracted now, which dependents would go OUT, which would be restored, and how many are affected?” The formatter in `reasons/propose_update.py` expects cascade data with keys such as `retracted`, `restored`, and `total_affected`, which matches the shape produced by `what_if_retract`.

Important semantic point: this is a read-only simulation. Nothing in the observations shows it acquiring a lock or pinning the graph. Therefore the snapshot is advisory. It describes the graph at proposal time, but the graph can change afterward.

### 3. `accept_proposal` re-validates proposal liveness with an optimistic guard

`accept_proposal` is defined at `reasons/api.py:6438`. It is wrapped by MCP at `reasons/mcp_server.py:484` and the CLI at `reasons/cli.py:2189`.

The key concurrency mechanism visible in the observations is the repeated SQL pattern:

```sql
WHERE id = ? AND status = 'pending'
```

at these locations:

- `reasons/api.py:6460`
- `reasons/api.py:6488`
- `reasons/api.py:6594`
- `reasons/api.py:6637`
- `reasons/api.py:6680`

That is an optimistic compare-and-swap style guard on the proposal row. If another process has already accepted, rejected, withdrawn, or marked the proposal stale, the guarded `UPDATE` should match zero rows. The caller must then treat the proposal as no longer actionable.

This prevents:

- double-accepting the same proposal
- accepting a proposal that was concurrently rejected or withdrawn
- applying a proposal whose lifecycle state is no longer `pending`

### 4. Final UPDATE and what concurrency actually reconciles

The final proposal mutations are guarded by `status = 'pending'`, so concurrent proposal-resolution races are serialized by the database: the first successful transition away from `pending` wins, and later guarded updates fail to match the row.

However, the observed guard is on the **proposal row**, not on the target node’s state. The observations do not show `accept_proposal` re-calling `what_if_retract`, nor do they show a target-node revision/version check. That means:

- Proposal lifecycle races are reconciled by `status = 'pending'`.
- The `what_if_retract` snapshot is not obviously re-computed at accept time.
- If the graph changed between proposal creation and acceptance, the stored snapshot may be stale.
- Whether acceptance detects that stale target state depends on parts of `accept_proposal` not included in the observations.

For true atomicity, the graph mutation and the proposal status transition must occur in the same transaction. The observations show the `status = 'pending'` guards, but they do not show the surrounding `BEGIN` / `COMMIT` boundaries, so that should be verified in the full function body.

### What is missing

The observations give enough to identify the optimistic `status = 'pending'` guard and the proposal-time `what_if_retract` snapshot, but not the complete bodies of `propose_retraction` and `accept_proposal`. To fully prove how concurrent graph changes are reconciled, inspect:

- rowcount handling after the guarded `UPDATE`
- transaction boundaries around graph mutation and proposal status update
- whether `accept_proposal` recomputes cascade impact
- whether the target node has any revision/version precondition
- whether the snapshot is stored in `result_json` or another column

## Topics to Explore

- [function] `reasons/api.py:accept_proposal` — Inspect the full body for rowcount checks, transaction boundaries, and whether it recomputes or re-validates the retraction impact.
- [function] `reasons/api.py:what_if_retract` — Understand exactly how the cascade snapshot is computed and whether it runs under any isolation or locking guarantees.
- [file] `reasons/storage.py` — Review the `proposals` table schema, especially `status`, `result_json`, and indexes that affect guarded updates.
- [file] `tests/test_mcp_server.py` — Look at the `accept_proposal` tests around lines 513-558 for double-accept and non-pending proposal behavior.
- [general] `transaction-boundaries-in-accept-proposal` — Determine whether graph updates and proposal status updates commit atomically.

## Beliefs

- `propose-retraction-computes-impact-via-what-if-retract` — `propose_retraction` calls `what_if_retract` at `reasons/api.py:6068` before/while creating the pending retraction proposal.
- `what-if-retract-produces-impact-snapshot` — `what_if_retract` is a separate simulation function at `reasons/api.py:512` and `reasons/pg.py:439`, producing cascade data such as `retracted`, `restored`, and `total_affected`.
- `accept-proposal-requires-pending-status` — `accept_proposal` mutations use `WHERE id = ? AND status = 'pending'` guards at `reasons/api.py:6460`, `6488`, `6594`, `6637`, and `6680`.
- `proposal-status-is-check-constrained` — `reasons/storage.py:130-131` defines `status` with default `'pending'` and restricts it to `pending`, `accepted`, `rejected`, `withdrawn`, or `stale`.
- `pending-status-guard-does-not-obviously-cover-target-node-state` — The observed concurrency guard is on the proposal row’s `status`, not on a target node revision or a fresh `what_if_retract` check.
