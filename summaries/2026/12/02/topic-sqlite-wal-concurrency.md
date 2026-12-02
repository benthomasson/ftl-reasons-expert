---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Explore writer locking, `database is locked` behavior, and why no `busy_timeout` is configured here.

## Writer Locking, `database is locked`, and the Missing `busy_timeout`

### Where connections are created

There are three distinct "shapes" of SQLite connection in this codebase:

1. **The long‑lived `Storage` connection** — `reasons/storage.py:130`:
   ```python
   self.conn = sqlite3.connect(str(self.db_path))
   self.conn.execute("PRAGMA journal_mode=WAL")
   self.conn.execute("PRAGMA foreign_keys=ON")
   ```
   This is the only connection that exercises pragmas in the core persistence class.

2. **Ad‑hoc one‑shot connections in `reasons/api.py`** — created at lines 51, 884, 984, 1015, 1039, 1066, 1086, 1898, 2335, 3274, and 5607. Only one of these (`api.py:5607-5609`) sets `journal_mode=WAL` and `foreign_keys=ON`; the rest fall back to whatever the file already advertises (WAL is persistent per database file, so they inherit it).

3. **Read‑only style connections in tests / helpers**, e.g. `reasons/ask.py:234` and the `tests/*` files.

### What locking mode you're actually in

- `PRAGMA journal_mode=WAL` (`storage.py:131`, `api.py:5608`) switched the database into **rollback‑journal WAL mode**. WAL is stored in the file header, so once it's been set, every future connection sees WAL — even the ones that never run the pragma. That means *readers don't block writers and writers don't block readers*, but **there is still exactly one writer at a time**.
- No `isolation_level=` argument is passed to any `sqlite3.connect(...)` call in the observations. Python's default is `isolation_level=""`, which causes the module to open an **implicit `BEGIN DEFERRED`** transaction the first time a DML statement is seen. Deferred means the write lock is only claimed at the moment of the first `INSERT`/`UPDATE`/`DELETE` — a classic source of `SQLITE_BUSY` when two writers ratchet up simultaneously.
- No `BEGIN IMMEDIATE` or `BEGIN EXCLUSIVE` appears anywhere in the search results (`find_sqlite_connection_setup` shows no match for those patterns), so there's no early lock acquisition to reduce deadlock windows.

### How long the writer lock is held

The heavy hitter is `Storage.save()` (`reasons/storage.py`, read from `save()` onwards). It is wrapped in `with self.conn:`, which is Python's *transaction* context manager (commit on success, rollback on exception) — but because the isolation level is the default `DEFERRED`, the actual write lock only lands on the first `DELETE`:

```
DELETE FROM node_tags
DELETE FROM node_sources
DELETE FROM justifications
DROP TABLE IF EXISTS nodes_fts
CREATE VIRTUAL TABLE nodes_fts ...
DELETE FROM nodes
DELETE FROM nogoods
DELETE FROM repos
DELETE FROM propagation_log
DELETE FROM network_meta
```

…followed by a **full re‑insertion of every node, justification, tag, and source**. The write lock is therefore held for the entire rewrite of the network, not just a single row update. For small networks this is fine; on a large database it can easily exceed several seconds, which is exactly when "database is locked" starts to bite.

### Why there is no `busy_timeout` PRAGMA

Two things are going on, and both are "silent defaults":

1. **The `busy_timeout` PRAGMA is truly absent.** The search pattern `busy_timeout|journal_mode|WAL|PRAGMA|isolation_level` returned only `journal_mode`, `foreign_keys`, and `table_info` matches — no `busy_timeout` anywhere. So the codebase never tunes lock backoff.

2. **But you're not actually running with a zero busy timeout.** Python's `sqlite3.connect(database, timeout=5.0, ...)` passes `timeout` down to `sqlite3_busy_timeout()` in the C library. Since every call in this codebase (`storage.py:130`, all of `api.py`, `ask.py:234`) omits `timeout=`, **each connection inherits a 5‑second busy timeout by default**. That's why nothing has exploded yet: a writer that briefly collides waits up to 5 seconds before `sqlite3.OperationalError: database is locked` is raised.

So "no `busy_timeout` is configured" is strictly true at the pragma level, but functionally there *is* a 5 s timeout courtesy of `sqlite3.connect`'s default. The gap is that **nobody chose 5 s** and nobody validated that `save()` can finish inside it under real contention.

### What happens when the timeout expires

- Any write that hits an already-held write lock after 5 seconds raises `sqlite3.OperationalError: database is locked`.
- `find_locked_error_handling` shows only **one** place that could catch this: `reasons/ask.py:255`, an undifferentiated `except (sqlite3.OperationalError, sqlite3.DatabaseError):`. There is no retry loop, no jitter, and no dedicated "database is locked" branch anywhere else. Most callers of `Storage.save()` and the ad‑hoc `api.py` connections don't catch `OperationalError` at all — it will propagate to the caller.
- Combined with the `save()` full‑rewrite strategy, the failure mode is: a long-running writer pushes a concurrent writer past 5 s, that writer raises loudly, and the caller (often a request handler) has no built-in recovery.

### Why nobody wrote a `busy_timeout` (plausible reading of the evidence)

- **No concurrency tests exist.** `find_storage_lock_tests` returned 0 matches, and `tests/test_storage.py` contains only round-trip and save/load tests on isolated tmp files — so `save()` was never exercised against a second writer holding a lock.
- **Single-process assumption.** The connection is stored as `self.conn` on `Storage` and reused via `with self.conn:`; the design reads as "one process owns one writer". Multi-writer scenarios (CLI + MCP server + API) that share a db path aren't stress-tested here.
- **WAL was bought as the answer.** Setting `journal_mode=WAL` at `storage.py:131` and `api.py:5608` suggests the developer believed WAL alone solves contention. It solves reader/writer contention; it does **not** solve writer/writer contention. That's the misconception the missing `busy_timeout` inherits.

### What's missing from the observations

- The result of `PRAGMA busy_timeout` at runtime isn't shown (we're inferring 5 s from `sqlite3.connect`'s default).
- Only a 300-line slice of `reasons/storage.py` was returned; whether `close()`/`__enter__`/`__exit__` change transaction semantics, or whether any method outside `save()` uses `BEGIN IMMEDIATE`, is not visible.
- The `find_connection_symbols` query for `def .*connect|class .*Storage|...` returned 0 matches even though `Storage` clearly exists at `storage.py` — that regex run is unreliable and other `connect` helpers elsewhere in the tree may be hidden.

## Topics to Explore

- [function] `reasons/storage.py:Storage.save` — Full rewrite is the longest writer-lock window; model whether `save()` can exceed the 5 s default on realistic network sizes.
- [file] `reasons/api.py` — Eleven separate `sqlite3.connect(db_path)` call sites (lines 51, 884, 984, 1015, 1039, 1066, 1086, 1898, 2335, 3274, 5607) create competing writers with no shared configuration.
- [function] `reasons/ask.py:255` — The only place catching `sqlite3.OperationalError`; verify whether "database is locked" is swallowed, retried, or re-raised.
- [general] `python-sqlite3-default-timeout` — Confirm Python's `sqlite3.connect(..., timeout=5.0)` default is the effective busy timeout here, and how it maps to `sqlite3_busy_timeout()` in C.
- [file] `tests/test_storage.py` — Currently no concurrency or lock tests; add a two-connection stress test to reveal the actual `database is locked` behavior.

## Beliefs

- `storage-relies-on-default-busy-timeout` — `reasons/storage.py:130` calls `sqlite3.connect(str(self.db_path))` without a `timeout=` argument or `PRAGMA busy_timeout`, so the connection uses Python's default 5‑second busy handler.
- `wal-mode-persists-per-database-file` — `PRAGMA journal_mode=WAL` at `reasons/storage.py:131` and `reasons/api.py:5608` is a persistent header setting, so later connections inherit WAL without re-running the pragma.
- `save-holds-write-lock-for-full-rewrite` — `Storage.save` performs DELETE/DROP/CREATE plus full reinsertion inside one `with self.conn:` transaction, holding the write lock for the entire rewrite.
- `no-immediate-transaction-used` — No `BEGIN IMMEDIATE`/`BEGIN EXCLUSIVE` and no `isolation_level=` appears anywhere in the observations, so all writes use Python's default deferred isolation.
- `only-operational-error-caught-in-ask` — `reasons/ask.py:255` is the sole handler of `sqlite3.OperationalError`; no other targeted "database is locked" handling exists.
- `no-concurrency-tests-exist` — `tests/test_storage.py` and `find_storage_lock_tests` show zero tests exercising concurrent writers or lock contention.
