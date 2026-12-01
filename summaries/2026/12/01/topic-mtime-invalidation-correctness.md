---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Whether mtime-granularity collisions can mask the race even after locking

## Explanation

Yes. A lock serializes operations, but it does **not** make `mtime` a collision-resistant version token.

The cache path in `reasons/api.py` is built around `(db_path, mtime)`:

- `reasons/api.py:127` reads `mtime = os.path.getmtime(db_path)`.
- `reasons/api.py:131` reuses the cached `Network` when `cached[0] == mtime` and `not write`.
- `reasons/api.py:163-164` refreshes the cache entry after a write path with the current mtime.

If two database states produce the same `os.path.getmtime(db_path)` value — because the filesystem timestamp resolution is coarse, because writes happened within the same timestamp tick, or because mtime was preserved/reset — then `reasons/api.py:131` can still return the cached `Network` even though the database contents changed. A lock around the read/write critical section does not help: the lock guarantees mutual exclusion, but the freshness predicate is still `cached[0] == mtime`, and that predicate can be true for a stale cache.

Concrete failure shape:

1. Process/API instance caches `(mtime=100, network_v1)`.
2. Another writer commits `network_v2` within the same mtime granularity, so `db_path` still reports `mtime=100`.
3. A read-only call evaluates `cached[0] == mtime` at `reasons/api.py:131` and returns `network_v1`.
4. If a lock was used, it only ensured steps 2 and 3 did not interleave; it did not detect that content changed.

So mtime collisions can **mask the race** in the sense that the stale cache hit makes the system appear consistent. The race is not eliminated; the invalidation signal simply fails to fire.

There is also a broader invalidation concern: `Storage.__init__` in `reasons/storage.py` enables `PRAGMA journal_mode=WAL`. In WAL mode, committed writes can go to the `-wal` file without immediately changing the main `db_path` file’s mtime. That means `os.path.getmtime(db_path)` can fail to change even when timestamp resolution is not the limiting factor. `reasons/storage.py`’s `Storage.save()` commits through the SQLite connection, but the cache in `reasons/api.py` is watching the main database file’s mtime, not a SQLite commit/version counter.

The observed locking matches do not show a lock in `reasons/api.py` or `reasons/storage.py`; the only relevant-looking lock is `_cost_lock` in `reasons/llm.py:57`, which is unrelated. The test at `tests/test_network_cache.py:83-99` checks that an external modification changes mtime and bypasses the cache, but the observations do not show coverage for two writes within one mtime tick, concurrent writers, or lock-protected cache invalidation. The separate search for race/concurrent/lock/mtime tests returned no matches, so this collision scenario appears untested.

To be fully certain about lock placement, we would need the full function around `reasons/api.py:119-164`, including whether any file/process lock wraps cache validation and whether `_network_cache` is module-global or instance-local. Even with those details, locking alone would not fix mtime collisions.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full cache/load/write path around lines 119-164, especially where `write` is set, whether `_network_cache` is global, and whether any lock wraps the mtime check.
- [function] `reasons/storage.py:Storage.save` — Review transaction/commit behavior and how SQLite WAL affects main-DB mtime, `-wal` files, and `network_meta.updated_at`.
- [file] `tests/test_network_cache.py` — Check whether the external-modification test sleeps or forces mtime changes, and whether it covers same-tick writes or multiple processes.
- [general] `sqlite-wal-cache-invalidation` — Explore better invalidation signals such as `PRAGMA data_version`, WAL file mtime, content hashing, or a monotonic version stored in `network_meta`.
- [general] `cross-process-locking-strategy` — Determine whether any lock would need to be cross-process/file-based rather than only a `threading.Lock`, and how cache validation would be performed inside that lock.

## Beliefs

- `network-cache-keyed-by-db-path-and-mtime` — `_network_cache` stores `(mtime, network)` per `db_path`, and read-only calls reuse it when `cached[0] == os.path.getmtime(db_path)` (`reasons/api.py:127-131`, `163-164`).
- `write-calls-bypass-mtime-cache` — The cache is only used when `not write` in `reasons/api.py:131`; write calls take the load/update path and refresh the cache at `reasons/api.py:163-164`.
- `sqlite-storage-uses-wal` — `Storage.__init__` executes `PRAGMA journal_mode=WAL`, so committed writes may append to the WAL file without immediately changing the main `db_path` file’s mtime.
- `mtime-collision-prevents-cache-invalidation` — If `os.path.getmtime(db_path)` is unchanged after a write, `reasons/api.py:131` returns the cached `Network` without reloading, even if database contents changed.
- `observed-locking-is-unrelated-to-network-cache` — The gathered locking matches include `_cost_lock` in `reasons/llm.py:57`, but no lock in `reasons/api.py` or `reasons/storage.py` is observed.
