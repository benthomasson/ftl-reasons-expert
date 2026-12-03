---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: understand OS/filesystem mtime resolution and how same-tick writes can defeat mtime caching.

## What the code assumes

`reasons/api.py` implements a process-local cache for `Network` objects. The comment at `reasons/api.py:119` says the cache is keyed by `(db_path, mtime)`. On read, the code does:

- `mtime = os.path.getmtime(db_path)` at `reasons/api.py:127`
- cache hit only if `cached[0] == mtime` and `not write` at `reasons/api.py:131`
- after a write, refresh cache with `_network_cache[db_path] = (mtime, self.network)` at `reasons/api.py:163-164`

So the cache treats filesystem mtime as a version token: “if the DB file’s mtime is unchanged, the cached `Network` must still be current.”

That assumption is weaker than it looks.

## OS/filesystem mtime resolution

`os.path.getmtime()` returns a float seconds timestamp derived from the file’s `st_mtime`. The actual resolution depends on the OS and filesystem:

- ext4, APFS, and some modern filesystems often expose nanosecond timestamps
- NTFS commonly uses 100 ns ticks
- HFS+ uses 1 second
- FAT can use 2 seconds
- many network filesystems have coarse or inconsistent timestamp granularity
- Python’s float representation of epoch seconds also cannot preserve every nanosecond

The code does not use `os.stat().st_mtime_ns`, `st_mtime_ns`, a content fingerprint, file size, inode, or SQLite’s own change tracking. The search for `st_mtime_ns|mtime_ns|stat(|fingerprint|file_signature` returned zero matches. The only invalidation signal here is `os.path.getmtime(db_path)`.

## How same-tick writes defeat the cache

A same-tick write is a write whose timestamp lands in the same filesystem timestamp granularity as the previous write. The failure sequence is:

1. Process A loads the DB and caches `(mtime0, network0)`.
2. An external process, or another API instance, writes new content to the DB.
3. The filesystem records the new mtime as `mtime0` again because both writes happened in the same tick, or because the timestamp resolution is coarse enough.
4. A later read-only call in process A computes `os.path.getmtime(db_path)` and gets `mtime0`.
5. `reasons/api.py:131` sees `cached[0] == mtime` and `not write`, so it returns `network0`.
6. `Storage.load()` is never called, so the external write is invisible to the reader.

This is specifically dangerous for external writers or multiple processes. If the same API instance performs the write, `reasons/api.py:163-164` refreshes the cache with the new `self.network`, so that instance remains consistent. But the cache’s contract for “someone else modified the DB” depends on mtime changing, and same-tick writes break that contract.

## SQLite WAL makes it worse

`reasons/storage.py`’s `Storage.__init__` sets:

```python
self.conn.execute("PRAGMA journal_mode=WAL")
```

and `Storage.save()` commits transactions. In SQLite WAL mode, committed changes may live in the `-wal` file while the main `db_path` file’s mtime remains unchanged until a checkpoint occurs. The API cache only stats `db_path` at `reasons/api.py:127`; it does not stat `db_path-wal` and does not use SQLite’s `PRAGMA data_version`.

So even with a high-resolution filesystem, `os.path.getmtime(db_path)` may not change on every committed write. The cache can be stale for reasons unrelated to timestamp tick granularity.

## Test coverage gap

`tests/test_network_cache.py:83` documents the intended behavior: “If the db file is modified externally, mtime changes and cache is bypassed.” The test captures `cached_mtime` at line 89 and asserts it differs after the external write at line 99.

That test assumes mtime changes. It does not show a sleep, a forced timestamp tick boundary, or `st_mtime_ns` checks. On a coarse filesystem, or if both writes occur quickly enough, the assertion at line 99 can fail or the cache can remain stale. The test therefore does not cover the same-tick failure mode.

## Topics to Explore

- [file] `reasons/api.py` — Contains the `(db_path, mtime)` cache, read hit condition, and post-write cache refresh at lines 119-164.
- [file] `tests/test_network_cache.py` — The external-modification test assumes mtime changes and lacks same-tick coverage.
- [function] `reasons/storage.py:Storage.__init__` — Enables SQLite WAL mode, which can decouple the main DB file’s mtime from committed writes.
- [general] `sqlite-cache-invalidation-signals` — Compare `PRAGMA data_version`, WAL metadata, `st_mtime_ns`, file size/inode, and content fingerprints for cache invalidation.

## Beliefs

- `mtime-cache-uses-os-path-getmtime` — The cache compares `cached[0]` against `os.path.getmtime(db_path)` at `reasons/api.py:131`, not `st_mtime_ns`.
- `mtime-cache-hit-requires-read-only` — The cached `Network` is reused only when `write` is false and the mtime equals the cached mtime at `reasons/api.py:131`.
- `same-tick-external-write-can-return-stale-network` — An external write that leaves `db_path` mtime unchanged can cause a read-only call to return the old cached `Network` without calling `Storage.load()`.
- `storage-uses-sqlite-wal` — `Storage.__init__` sets `PRAGMA journal_mode=WAL`, so committed writes may be in `db-wal` before `db_path` mtime changes.
- `network-cache-test-assumes-mtime-changes` — `tests/test_network_cache.py` asserts the cached mtime differs after an external write at lines 89 and 99, so it does not validate same-tick behavior.
