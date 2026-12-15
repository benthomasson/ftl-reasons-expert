---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Understand whether a partially-completed `save()` can drop rows added by these external writers between the `ext_*` snapshot and the delete/insert cycle.

## Answer

Short version: **A successful `save()` can drop external rows committed in the race window, but a merely “partially completed” `save()` that rolls back or crashes does not permanently drop them.**

The risky window is in `Storage.save()` in `reasons/storage.py:240`:

1. `save()` reads `ext_tags` and `ext_sources` with plain `SELECT`s before any delete. These are the snapshots of externally-added rows.
2. Then it executes `DELETE FROM node_tags` at `reasons/storage.py:256` and `DELETE FROM node_sources` at `reasons/storage.py:257`, followed by deletes for justifications, nodes, nogoods, repos, propagation log, and network meta at lines 258–265.
3. It later rewrites the network and, per the code comment, is intended to restore the `ext_tags`/`ext_sources` snapshots.

The critical point is that the `ext_*` `SELECT`s are not protected by an explicit write transaction or lock. `Storage.save()` uses `with self.conn:`, but no explicit `BEGIN IMMEDIATE` or equivalent is visible. Under Python `sqlite3`’s default transaction handling, the write transaction effectively begins at the first DML statement—here, the `DELETE FROM node_tags` at `reasons/storage.py:256`—not at the earlier `SELECT`s.

Therefore, assuming external writers use a **separate SQLite connection/process**:

- If an external writer commits an insert into `node_tags` or `node_sources` **after the `ext_*` snapshot and before the first `DELETE` acquires SQLite’s write lock**, that row is present when `DELETE FROM ...` runs, but it is not in `ext_tags`/`ext_sources`. A successful `save()` will delete it and restore only the snapshot rows. **The row is lost.**
- If the external writer tries to insert **after `save()` has begun its write transaction**, SQLite WAL mode still allows only one writer at a time. The external writer should block or get `SQLITE_BUSY` until `save()` commits. That row is not silently deleted by the current `save()`.
- If `save()` raises an exception and exits through `with self.conn:`, the transaction should roll back. That rollback undoes the `DELETE`s, so rows that existed before the transaction survive. A process crash mid-transaction is also handled by SQLite’s journal/WAL recovery, so a partial transaction does not become a permanent partial state.
- If external writers share the same `Storage.conn` object, there is no concurrent interleaving on the connection. The race requires separate connections or processes.

So the precise conclusion is:

**Yes, a committed external write in the gap between the `ext_*` snapshot and the first `DELETE` can be dropped by a successful `save()`.**  
**No, a rollback or crash in the middle of `save()` should not permanently drop those rows, because the transaction is rolled back.**

One caveat: the observed snippet cuts off inside `save()` around line 300, so I cannot verify the exact reinsertion code for `ext_tags`/`ext_sources` after the delete/insert cycle. But that does not change the race: any row not captured in `ext_tags`/`ext_sources` at snapshot time is not available to be restored. The observation also shows no tests matching `save()`, `ext_`, or `DELETE FROM` in the save-test search, so the race is not obviously covered by the observed tests.

## Topics to Explore

- [function] `reasons/storage.py:Storage.save` — Inspect the full function after line 300 to confirm exactly how `ext_tags` and `ext_sources` are reinserted and whether any additional locking is used.
- [function] `reasons/storage.py:add_tags` — Determine which connection it uses, whether it commits immediately, and whether it can run concurrently with `save()` in a separate process.
- [function] `reasons/storage.py:add_source` — Same concern as `add_tags`: verify connection ownership and commit timing for the external-writer path.
- [general] `sqlite3-transaction-isolation` — Confirm Python `sqlite3` default transaction behavior, especially that `SELECT` statements do not start the implicit write transaction in this code path.
- [file] `reasons/pg.py` — Compare the PostgreSQL implementation, which claims per-operation transactions and concurrent writers, to see how it avoids or handles this full-network rewrite race.

## Beliefs

- `save-snapshots-ext-rows-before-delete` — `Storage.save()` reads `node_tags` and `node_sources` before deleting those tables.
- `save-deletes-all-node-tags-and-sources` — `Storage.save()` executes `DELETE FROM node_tags` and `DELETE FROM node_sources` at `reasons/storage.py:256-257`.
- `save-restores-only-snapshot-ext-rows` — Any external row not present in the `ext_tags` or `ext_sources` snapshot cannot be restored by that `save()` invocation.
- `save-has-no-explicit-write-lock-before-snapshot` — No explicit `BEGIN IMMEDIATE` or equivalent lock is visible before the `ext_*` `SELECT`s in `Storage.save()`.
- `save-rolls-back-on-exception` — The `with self.conn:` context manager rolls back the transaction if `Storage.save()` raises before normal exit.
