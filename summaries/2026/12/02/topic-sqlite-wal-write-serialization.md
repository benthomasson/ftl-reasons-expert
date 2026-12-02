---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Decide whether `Storage` needs explicit `busy_timeout`/retry behavior so the loser gets a non-pending conflict instead of `database is locked`.

# Decision

**Short answer:** As currently written, `Storage` should **not** be given generic `busy_timeout`/retry behavior as the mechanism for producing a non-pending proposal conflict. `Storage` is a snapshot-persistence wrapper for `Network`; it defines the `proposals` schema but does not implement proposal acceptance/status-transition methods.

The behavior you want is a domain-level compare-and-set on the proposal row:

```sql
UPDATE proposals
SET status = 'accepted', ...
WHERE id = ? AND status = 'pending'
```

Then the loser inspects `rowcount == 0`, re-reads the current status, and reports “already accepted / stale / conflict.” A `database is locked` error is a transport/transaction error; retrying it blindly does not itself define a conflict outcome.

## What the observations show

- `class Storage` is at `reasons/storage.py:123`.
- `Storage.__init__` opens SQLite with `sqlite3.connect(str(self.db_path))` and enables `PRAGMA journal_mode=WAL` and `PRAGMA foreign_keys=ON`. It does **not** set an explicit `PRAGMA busy_timeout` or pass a project-specific `timeout=` value. Python’s `sqlite3.connect` does have a default timeout, commonly 5 seconds, but the code does not document or configure it.
- `Storage.save()` is a full-network replacement transaction using `with self.conn:`. It deletes and reinserts nodes, justifications, nogoods, metadata, repos, and propagation log. Retrying this would tend toward last-writer-wins snapshot behavior, not a proposal conflict.
- `PROPOSALS_SCHEMA` is defined in `reasons/storage.py:94-119`, and the status constraint at `reasons/storage.py:107-108` allows only:
  `pending`, `accepted`, `rejected`, `withdrawn`, `stale`.
  There is no `conflict` status in the schema.
- The likely acceptance path is referenced at `reasons/mcp_server.py:485`: “Accept a pending proposal — applies the change after drift re-validation.” The observations only include that docstring line, not the function body, so we cannot verify whether that code already does a conditional `UPDATE ... WHERE status='pending'`.
- `tests/test_storage.py` exercises save/load round-trips but does not test concurrent connections, lock timeouts, or proposal-status races.

## Recommendation

Do **not** add retry logic to generic `Storage.save()` just to turn lock errors into proposal conflicts. Instead:

1. Keep `Storage` responsible for connection setup. It is reasonable to make the SQLite timeout explicit, e.g. a configurable `timeout=` or `PRAGMA busy_timeout`, because `WAL` still permits only one writer at a time.
2. Put proposal conflict semantics in the proposal-acceptance layer, likely around `reasons/mcp_server.py:485` or wherever `PROPOSALS_SCHEMA` is used from `reasons/api.py`.
3. Implement proposal acceptance as a conditional state transition and return a non-pending result when `rowcount == 0`.
4. If using read-then-write logic, consider `BEGIN IMMEDIATE` or equivalent to acquire the write lock before validating state. In WAL mode, a stale read followed by a write can produce `SQLITE_BUSY_SNAPSHOT`, which a plain busy timeout does not always solve; rollback and retry the whole transaction, then re-check status.

The observations are sufficient to conclude that `Storage` as defined does not currently contain the proposal conflict mechanism. They are **not** sufficient to confirm what `mcp_server.py:485` actually does. Missing: the body of the accept-proposal function and the proposal-update methods in `reasons/api.py`.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Inspect the actual accept/reject proposal implementation around line 485 to see whether it uses a conditional `UPDATE ... WHERE status='pending'`, checks `rowcount`, and maps that to a conflict result.
- [file] `reasons/api.py` — See how `Storage` is instantiated at lines 134 and 211, where `PROPOSALS_SCHEMA` is applied, and whether proposal transitions or SQLite error handling live there; line 3301 catches SQLite errors but context is missing.
- [function] `reasons/storage.py:Storage.__init__` — Confirm the current SQLite connection timeout and decide whether an explicit configurable `busy_timeout` belongs at connection creation.
- [function] `reasons/storage.py:Storage.save` — Evaluate whether concurrent full-network saves are a supported use case; retrying this method risks overwriting newer network snapshots.
- [general] `sqlite-wal-locking-and-busy-snapshot` — Understand how `BEGIN IMMEDIATE`, `busy_timeout`, and `SQLITE_BUSY_SNAPSHOT` interact for compare-and-set proposal updates.

## Beliefs

- `storage-relies-on-default-sqlite-timeout` — `Storage.__init__` calls `sqlite3.connect(str(self.db_path))` without an explicit `timeout` argument or `PRAGMA busy_timeout`, so it relies on Python’s default SQLite wait behavior rather than a project-configured value.
- `storage-defines-proposals-schema-but-no-proposal-methods` — `PROPOSALS_SCHEMA` creates the `proposals` table, but the observed `Storage` class defines only network persistence methods such as `save`, `load`, and `close`; it has no proposal accept/transition method.
- `storage-save-is-whole-network-replacement-transaction` — `Storage.save()` wraps a full delete-and-reinsert of nodes, justifications, nogoods, metadata, repos, and log in one transaction via `with self.conn:`.
- `proposals-status-check-excludes-conflict` — The `proposals.status` CHECK constraint allows `pending`, `accepted`, `rejected`, `withdrawn`, and `stale`; it does not include a distinct `conflict` status.
- `storage-tests-lack-concurrency-coverage` — `tests/test_storage.py` covers save/load round-trips but contains no test for concurrent connections, lock timeouts, or proposal status races.
