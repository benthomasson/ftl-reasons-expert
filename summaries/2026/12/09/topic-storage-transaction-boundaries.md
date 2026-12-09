---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Whether database writes and mtime updates are atomic, and whether multi-process access needs separate locking.

## Is DB write + mtime update atomic? Do we need a separate multi-process lock?

Short answer: **DB writes are atomic per transaction; mtime updates are not coordinated with them; and there is no application-level multi-process lock — SQLite/Postgres own locking is the only concurrency control, which is sufficient for row-level safety but not for logical lost-update protection in the SQLite `save()` path.**

### 1. Database writes: atomic per call, not across processes

**SQLite (`reasons/storage.py`)**

- `Storage.__init__` opens a connection, then issues `PRAGMA journal_mode=WAL` and `PRAGMA foreign_keys=ON`. No `busy_timeout` is set explicitly, so concurrency waits rely on the `timeout` default of `sqlite3.connect` (≈5 s).
- `Storage.save()` uses `with self.conn:` — in the stdlib `sqlite3` module that context manager **commits on success and rolls back on exception**, and the whole body of `save()` (the `DELETE`s of `node_tags`, `node_sources`, `justifications`, `nodes_fts`, `nodes`, `nogoods`, `repos`, `propagation_log`, `network_meta`, plus all the re-`INSERT`s, plus `DROP TABLE`/`CREATE` of `nodes_fts`) runs inside that one implicit transaction. So a reader sees either the old network or the new one, never a half-rewritten state.
- The trade-off: `save()` is a **full-network DELETE + INSERT rewrite**. There is no `updated_at`/version precondition, so two processes that both `load → mutate → save` will serialize at the SQLite write lock and the later committer wins — **last-writer-wins, silent lost update**. Atomicity protects against torn state, not against clobbering.
- WAL allows many readers + one writer. Concurrent writers are serialized by SQLite itself; if the default timeout expires you get `database is locked` rather than corruption. Correctness of the DB file is SQLite's job.

**PostgreSQL (`reasons/pg.py`)**

- The module docstring says "Each operation is a SQL transaction — no full-network load/save. Enables concurrent writers and multi-tenant deployment." That matches the code: every public method (`add_node`, `add_justification`, `retract_node`, etc.) opens `with self.conn.cursor()`, does its reads/writes, and calls `self.conn.commit()` (e.g. lines around `add_node`'s `self.conn.commit()`, `retract_node`'s, plus `rollback()` on the `__exit__` path and error paths around lines 474/519). Postgres MVCC handles cross-process concurrency; no app-level lock is used or needed.

### 2. mtime updates: not atomic with the DB transaction

- **There is no `os.utime` call anywhere in the observations.** The only mtime reads are `os.path.getmtime(db_path)` in `reasons/api.py:127` and `reasons/api.py:163`, used to key the `_network_cache`.
- `_get_network` (around `reasons/api.py:119–164`) does: read `mtime = os.path.getmtime(db_path)`, and if `cached[0] == mtime and not write` return the cached `Network`; after a write path it refreshes `_network_cache[db_path] = (mtime, self.network)`.
- Because mtime is a **filesystem side effect** of SQLite writing, it is not part of the transaction. There is no ordering guarantee between "commit succeeded" and "mtime observed by another process". Worse: under `journal_mode=WAL`, most of a commit lands in the `-wal` sidecar; the main `.db` file's mtime generally only advances on checkpoint. So a peer process that calls `getmtime(db_path)` may see a stale mtime after another process committed, and the mtime-keyed cache will return stale `Network` objects.
- Net: **DB rows are atomic; mtime is not, and mtime is not a reliable cross-process invalidation signal under WAL.** If you rely on it for cross-process cache coherence, you need a different signal (a monotonically increasing `network_meta.updated_at`, `PRAGMA data_version`, or the `-wal` file's mtime).

### 3. Multi-process locking

- The only lock in the whole observation set is `_cost_lock = threading.Lock()` in `reasons/llm.py:57` — a cost-accounting guard, not a DB lock.
- No `fcntl`, `flock`, `filelock`, `portalocker`, `multiprocessing.Lock`, or advisory locks appear. There is also no advisory lock in `reasons/pg.py`.
- Consequence: **you should not add a separate app-level lock just to keep the DB file consistent** — SQLite's own locking (WAL + writer serialization) and Postgres MVCC already give you that. You *would* need an app-level mutex (or optimistic-concurrency check) only if you need to prevent the **logical lost-update** in `Storage.save()`, i.e. a read-modify-write across two processes. `api.py` shows ~51 raw `sqlite3.connect(...)` sites (e.g. 51, 884, 984, 1015, …, 5993) that each rely on SQLite's built-in locking; only `reasons/api.py:5994` and `reasons/storage.py:Storage.__init__` visibly set `PRAGMA journal_mode=WAL`, so you'd want to confirm the others don't reintroduce locking surprises.

### TL;DR

- **Transaction atomicity of DB writes: yes** (`with self.conn:` in `Storage.save`; per-method `commit()`/`rollback()` in `PgApi`).
- **Atomicity of mtime vs DB commit: no** — mtime is an OS side effect, and WAL breaks the assumption that the main `.db` mtime advances on every commit.
- **Separate multi-process lock: not required for DB integrity** (SQLite/Postgres handle it), but **recommended if you need to avoid `save()`'s last-writer-wins clobbering**, and mtime-based cache invalidation in `api.py` needs a stronger signal than `getmtime(db_path)`.

## Topics to Explore

- [file] `reasons/storage.py` — Confirm the entire `save()` body is inside `with self.conn:` and inspect whether any path bypasses it (e.g. `add_tags`/`add_source` noted as "writing directly to these tables").
- [function] `reasons/api.py:_get_network` — Trace how the `db_path`/`mtime` cache is populated and invalidated, and check whether the `-wal` sidecar is considered.
- [file] `reasons/api.py` — Audit the ~51 raw `sqlite3.connect(...)` sites to see which ones set WAL / busy_timeout vs. rely on defaults.
- [file] `reasons/pg.py` — Verify the transaction-per-operation model (commit/rollback pairing) and whether any long-lived `PgApi` connection is shared across threads.
- [general] `sqlite-wal-mtime-invalidation` — Whether `os.path.getmtime(db_path)` is safe for cross-process cache invalidation under WAL, and what alternatives (`PRAGMA data_version`, `-wal` mtime, monotonic `updated_at`) exist.

## Beliefs

- `storage-save-is-transactional` — `Storage.save()` wraps the full DELETE/INSERT rewrite of all tables in a single `with self.conn:` transaction that commits or rolls back as a unit.
- `save-lacks-lost-update-detection` — `Storage.save()` performs a full-network rewrite with no version/`updated_at` precondition, so two concurrent read-modify-write callers yield last-writer-wins.
- `mtime-is-os-side-effect` — No `os.utime` call exists; mtime is set by filesystem writes, so it is not ordered atomically with the logical DB commit.
- `wal-breaks-mtime-cache-assumption` — Cache invalidation in `reasons/api.py` keys on `os.path.getmtime(db_path)`, but under `journal_mode=WAL` writes land in the `-wal` file, so the main DB mtime may not advance per commit.
- `no-application-level-db-lock` — The only lock in the observations is `_cost_lock = threading.Lock()` in `reasons/llm.py:57`; no `fcntl`/`flock`/`filelock` protections exist for the SQLite database.
