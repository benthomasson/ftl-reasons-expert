---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Research how long external WAL commits remain invisible to the main file's mtime and how to force a checkpoint with `PRAGMA wal_checkpoint(TRUNCATE)`.

## WAL commits vs. main-file mtime — why a stale cache can persist

### The mechanics in this codebase

The relevant code paths are:

- **WAL is enabled per connection**, not per database file:
  - `reasons/storage.py:131` — `self.conn.execute("PRAGMA journal_mode=WAL")` inside `Storage.__init__`
  - `reasons/api.py:5608` — the same pragma in the API's connection setup

- **Cache invalidation is driven by the main file's mtime**, not by WAL state:
  - `reasons/api.py:127` — `mtime = os.path.getmtime(db_path)`
  - `reasons/api.py:131` — cache is reused only when `cached[0] == mtime and not write`
  - `reasons/api.py:163-164` — after an in-process write, mtime is re-read and the cache is updated

In SQLite's WAL mode, **writes are appended to `<db>-wal`, not to `<db>`**. The main database file's mtime only advances when a checkpoint copies WAL frames back into the main file. Until then, `os.path.getmtime(db_path)` at `api.py:127` returns the *pre-commit* timestamp, so the `(db_path, mtime)` cache key at `api.py:131` does not change — even though a second process has committed. This is exactly the scenario the docstring at `api.py:119` and the test at `tests/test_network_cache.py:83` claim to guard against, but the design hinges on the assumption that an external write bumps the main file's mtime.

### How long the blindness lasts

There is no single timeout — the main-file mtime is updated only at one of these events:

1. **Auto-checkpoint threshold** — by default `PRAGMA wal_autocheckpoint = 1000` pages (~4 MB at default page size). A small external commit stays invisible until the WAL creeps past that size.
2. **Last connection closes** — SQLite checkpoints on the final `sqlite3_close()`. Because `Storage` holds `self.conn` open (see `storage.py:130`), a long-lived process prevents this.
3. **Explicit checkpoint** — `PRAGMA wal_checkpoint(...)`.

So for the common case here — a `Storage` object kept alive in a worker while a second process commits a few hundred KB — the main file's mtime will **not change at all** until the WAL crosses ~1000 pages or the writer's connection closes. If `wal_autocheckpoint` is even disabled, the mtime can be stale indefinitely.

`find_wal_checkpoint_usage.total_count == 0` and `find_checkpoint_symbol.count == 0` confirm that **nothing in this repo currently calls a checkpoint**. The only path that reliably refreshes the main-file mtime today is process exit.

### Forcing a checkpoint with `PRAGMA wal_checkpoint(TRUNCATE)`

Add the pragma on the connection that owns the writes (for example, right after `Storage.save()` completes, or at the top of the `reasons/api.py` read path before `os.path.getmtime` is consulted):

```python
self.conn.execute("PRAGMA wal_checkpoint(TRUNCATE)")
```

Semantics worth knowing:

- `TRUNCATE` = checkpoint all WAL frames **and** truncate the WAL file to zero bytes after completion. This is what will actually bump the main-file mtime.
- It returns a single row `(busy, log_pages, checkpointed_pages)`. If any read snapshot is open against the WAL, `busy == 1` and the truncate step is skipped — so `TRUNCATE` is **not guaranteed** to succeed under concurrent readers. `PRAGMA wal_checkpoint(RESTART)` is the more tolerant variant; `PASSIVE` is a no-op under contention.
- The pragma needs a live connection to the database — it is a property of a session, not a file. So it can be issued from `Storage.__init__` (before schema work) or from `Storage.save()`/`Storage.close()`.
- If you want deterministic mtime-based invalidation without checkpointing on every write, an alternative is to make the cache key include the WAL file's mtime:

  ```python
  mtime = max(
      os.path.getmtime(db_path),
      os.path.getmtime(str(db_path) + "-wal"),
  )
  ```
  This still isn't bulletproof because WAL files rotate, but it is cheaper than forcing a `TRUNCATE` after each writer.

### What the observations do not show

- The body of `tests/test_network_cache.py` around line 83 is not included; it is not clear whether the "external modification" test uses an actual SQLite connection (which would auto-checkpoint on close and hide the bug) or `os.utime`. Either way, the test does not prove WAL-only invisibility.
- Whether `reasons/api.py:5608` uses a short-lived connection (auto-checkpoint on close) or a long-lived one alongside `Storage` is not visible; that determines how bad the staleness window is in practice.
- `Storage.close()` is referenced in tests but its implementation is not shown — if `close()` is called between external writes and cache reads, the bug is less severe.

### Recommendation summary

1. Call `PRAGMA wal_checkpoint(TRUNCATE)` at the end of `Storage.save()` (or in `Storage.close()` if you can guarantee it runs) so the main file's mtime tracks committed state.
2. Alternatively, extend the cache key at `api.py:127` to fold in the `-wal` file's mtime.
3. Add a regression test that opens a second `Storage` connection, commits a small write, leaves it open, and verifies `api.py`'s cache is invalidated — that will fail today.

## Topics to Explore

- [function] `reasons/storage.py:Storage.save` — Confirm no checkpoint runs today and where a `PRAGMA wal_checkpoint(TRUNCATE)` would slot in cleanly.
- [file] `tests/test_network_cache.py` — Read lines 80-110 to see whether the "external modification" test exercises the WAL-blind path or masks it.
- [file] `reasons/api.py` — Inspect the code around line 5608 to see whether the API connection is long-lived (WAL stays open) or short-lived (auto-checkpoint on close).
- [function] `reasons/storage.py:Storage.close` — Determine whether close is guaranteed between external writes and reads; if not, forced checkpoints are required.
- [general] `sqlite-wal-checkpoint-modes` — Compare `PASSIVE`, `RESTART`, and `TRUNCATE` behavior under concurrent readers before adopting one.

## Beliefs

- `wal-mode-is-set-per-connection` — WAL is enabled by executing `PRAGMA journal_mode=WAL` on each connection at `storage.py:131` and `api.py:5608`, not globally on the database.
- `mtime-cache-is-keyed-only-by-main-db-file` — The cache lookup at `api.py:127` reads `os.path.getmtime(db_path)` and ignores the `-wal` file, so WAL-only commits do not invalidate the cached `Network`.
- `no-checkpoint-is-currently-invoked` — Neither `find_wal_checkpoint_usage` nor `find_checkpoint_symbol` finds any checkpoint call in the repository, so the main file's mtime advances only on auto-checkpoint or connection close.
- `explicit-checkpoint-requires-live-connection` — `PRAGMA wal_checkpoint(TRUNCATE)` must be executed on an open connection (like `Storage.conn`) and can return `busy=1` when readers hold a WAL snapshot.
- `storage-holds-connection-open` — `Storage` stores `self.conn` in `__init__` (`storage.py:130`) and does not close it after `save()`, which prevents the on-close auto-checkpoint from firing between writes.
