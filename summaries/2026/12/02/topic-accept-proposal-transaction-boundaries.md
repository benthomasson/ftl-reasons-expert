---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Determine whether the status transition and `add_nogood()` side effects are atomic.

## Short answer

**No — the proposal status transition and `add_nogood()` side effects are not atomic as a single unit.**

There are two separate atomicity scopes:

1. **Inside `add_nogood()`**, the node/truth-value changes and nogood insertion are persisted atomically per backend:
   - SQLite: `reasons/storage.py:Storage.save` wraps the full network rewrite in `with self.conn:`, so the saved network state is one SQLite transaction. The module docstring explicitly states ACID transactions ensure propagation cascades are atomic.
   - PostgreSQL: `reasons/pg.py:PgStorage.add_nogood` has its own `self.conn.commit()` at `reasons/pg.py:2080`, so its side effects are committed before it returns.

2. **Across proposal acceptance**, the status update is separate:
   - `reasons/api.py:6197` calls `nogood_result = add_nogood(nogood_node_ids, db_path=db_path)`.
   - Later, `reasons/api.py:6206-6208` runs `UPDATE proposals SET status = 'accepted', ... WHERE id = ? AND status = 'pending'`.

There is no observed transaction marker spanning both the `add_nogood()` call and the proposal `UPDATE`. For PostgreSQL, `PgStorage.add_nogood` commits internally at `reasons/pg.py:2080`; for SQLite, `api.add_nogood` goes through the network save path and `Storage.save` commits its own transaction. The proposal status update is not part of that transaction.

So the status transition and `add_nogood()` side effects are **not atomic together**. If the proposal status update fails or affects zero rows, the `add_nogood()` side effects may already be committed. Conversely, if `add_nogood()` fails, the status update is not reached because it is called first at `reasons/api.py:6197`.

The `WHERE id = ? AND status = 'pending'` guard at `reasons/api.py:6208` is an optimistic concurrency check for the proposal row, but it does **not** roll back or compensate for already-committed `add_nogood()` side effects.

## Topics to Explore

- [function] `reasons/api.py:accept_proposal` — Inspect the exact transaction boundaries around `add_nogood()` and the proposal status `UPDATE`.
- [function] `reasons/pg.py:add_nogood` — Confirm where the PostgreSQL transaction is opened and committed, and whether it can participate in a caller-managed transaction.
- [function] `reasons/api.py:_pg_dispatch` — Determine whether PostgreSQL calls share a connection/transaction or each dispatch commits independently.
- [file] `reasons/storage.py` — Review `Storage.save` and the `with self.conn:` transaction scope for SQLite atomicity.
- [general] `proposal-acceptance-concurrency` — Explore the race where multiple acceptors call `add_nogood()` before the `status = 'pending'` guard is evaluated.

## Beliefs

- `add-nogood-is-internally-atomic-per-backend` — `add_nogood()` side effects are committed within a single SQLite `Storage.save` transaction or a PostgreSQL `PgStorage.add_nogood` transaction.
- `proposal-status-update-is-separate` — `accept_proposal` calls `add_nogood()` at `reasons/api.py:6197` before issuing the proposal status `UPDATE` at `reasons/api.py:6206-6208`, with no observed shared transaction marker.
- `pg-add-nogood-commits-internally` — `PgStorage.add_nogood` calls `self.conn.commit()` at `reasons/pg.py:2080`, so its effects are committed before returning to the caller.
- `sqlite-save-wraps-network-persist-in-transaction` — `Storage.save` uses `with self.conn:` in `reasons/storage.py`, making the full network snapshot save atomic for SQLite.
- `pending-guard-does-not-rollback-nogood` — The `WHERE id = ? AND status = 'pending'` guard at `reasons/api.py:6208` prevents duplicate proposal transition but does not undo already-committed `add_nogood()` side effects.
