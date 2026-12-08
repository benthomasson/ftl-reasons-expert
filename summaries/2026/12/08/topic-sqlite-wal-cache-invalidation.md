---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: How WAL sidecar files and `PRAGMA data_version` interact with external writes and cache invalidation

# How WAL sidecar files and `PRAGMA data_version` interact with external writes and cache invalidation

## Short answer

In this codebase, they **don't** interact — because `PRAGMA data_version` is never used, and no code touches the WAL sidecar files. WAL is enabled (`reasons/storage.py:154`, `reasons/api.py:5994`), but the app relies entirely on SQLite's automatic sidecar management and has no mechanism for detecting external commits or invalidating in-memory state.

## What the observations actually show

**WAL is enabled, sidecars are ignored.**
- `reasons/storage.py:154` runs `PRAGMA journal_mode=WAL` once when `Storage.__init__` builds the long-lived `self.conn` (created at `reasons/storage.py:153`).
- `reasons/api.py:5994` runs the same PRAGMA on a short-lived connection opened at `reasons/api.py:5993`.
- There are **no** references to `-wal`, `-shm`, or `wal_checkpoint` anywhere in the search results. So the application never inspects, deletes, or force-checkpoints sidecar files. Their lifecycle (`-wal` written on every transaction, `-shm` created per reader, removal on last-close) is left to SQLite defaults.

**`PRAGMA data_version` is not used.**
- `find_data_version_references.total_count == 0`. There is no code that reads, caches, or compares `data_version` values.

**There are effectively two connection populations.**
- One long-lived connection inside `Storage` (`reasons/storage.py:153`).
- Many short-lived connections opened directly across `reasons/api.py` (e.g. lines 51, 884, 984, 1015, 1039, 1066, 1086, 1898, 2335, 2871, 3625, 5993) and in other modules (`reasons/ask.py:234`, `reasons/embeddings.py:268`). Relative to `Storage.conn`, these are external writers/readers.

**No invalidation is tied to DB state.**
- `find_cache_invalidation_references` returns 683 hits, but the visible sample is dominated by `ClusterCache` in `reasons/cluster.py` (lines 41, 44, 53–74, 91, 99, 115–118, 171–174, 230–233). That cache keys embeddings by text and has nothing to do with DB commits.
- The one place that *does* deal with external writes is `Storage.save()` in `reasons/storage.py`. Its comment explains the strategy: before rewriting the tables it re-reads `node_tags` and `node_sources` from disk, because `add_tags()` / `add_source()` "write directly to these tables, bypassing the in-memory `Network`." This is a manual reconciliation, not a `data_version`-driven invalidation.

**No tests for any of this.**
- `find_storage_and_cache_tests.total_count == 0`. Nothing exercises WAL, `data_version`, external writes, or invalidation.

## How the primitives would interact, in general

To answer "how do they interact" precisely, here's the SQLite behavior the codebase currently opts out of tracking:

1. **WAL sidecars.** With `journal_mode=WAL`, committed pages go to `<db>-wal` and the shared-memory index lives in `<db>-shm`. A reader sees a stable snapshot per transaction. When the last connection closes, SQLite checkpoints `-wal` back into the main db and removes the sidecars. A long-lived `Storage.conn` therefore keeps `-wal`/`-shm` alive for the process lifetime; short-lived writers in `api.py` open and close alongside it.

2. **`PRAGMA data_version`.** It returns an integer that **changes only when another connection commits a write** to the same database file. It does *not* change for writes made on the same connection, and it does *not* change for uncommitted work. It is exactly the primitive for cross-connection cache invalidation: read it once, cache the value alongside your in-memory data, re-read it before serving cached data, and invalidate when it differs.

3. **Reading new data doesn't require `data_version`.** Because the code `sqlite3.connect`s short-lived handles and also keeps a persistent handle, any fresh `SELECT` on a new transaction (including on the persistent `Storage.conn`) will see the latest committed state — WAL readers take a new snapshot per transaction. So *data visibility* is fine. What `data_version` would buy you is *change detection*, which is only needed when the application holds a derived cache (e.g. the loaded `Network`, `ClusterCache`).

## What would be required to add `data_version`-based invalidation

- A stored `PRAGMA data_version` value captured on the persistent `Storage.conn` (the only connection whose identity is stable enough to matter — it must be the *same* connection whose writes you want to exclude).
- A re-check before returning cached data, comparing the value.
- A rule for what to invalidate: anything derived from disk (the loaded `Network`, `ClusterCache`, `Storage.save`'s pre-read snapshots).
- Awareness that `data_version` will not fire for writes this connection itself performed, so `Storage.save()` still needs to know which rows it wrote.
- Tests that simulate a second connection writing to the same db path — currently `find_storage_and_cache_tests.total_count == 0`.

## What the observations do not cover

- The bodies of the short-lived `sqlite3.connect` sites in `reasons/api.py` were not returned, so I can't confirm whether any of them apply their own caching. However, the absence of any `data_version` reference anywhere in the repo is decisive: no such cache is invalidated by commit detection.
- The presence of `find_cache_invalidation_references.total_count == 683` with a mostly-`cluster.py` sample suggests there may be other cache sites not shown. If those are also derived from DB state, they'd need the same treatment.

## Topics to Explore

- [function] `reasons/storage.py:Storage.save` — Manual external-write reconciliation (re-reads `node_tags`/`node_sources` before rewrite); the natural anchor if `data_version`-based invalidation is added.
- [file] `reasons/api.py` — Contains ~12 `sqlite3.connect(db_path)` sites that act as external writers relative to `Storage.conn`.
- [file] `reasons/cluster.py` — `ClusterCache` is the main in-memory cache; currently keyed by text and never invalidated by DB changes.
- [general] `sqlite-wal-checkpoint-policy` — How SQLite auto-checkpoints `-wal` and what a long-lived connection implies for sidecar growth.
- [general] `data-version-polling-pattern` — Standard pattern for using `PRAGMA data_version` to invalidate derived caches across connections.

## Beliefs

- `no-data-version-usage` — `PRAGMA data_version` is issued nowhere; `find_data_version_references.total_count == 0`.
- `wal-mode-set-on-storage-connection` — `PRAGMA journal_mode=WAL` runs on the persistent connection at `reasons/storage.py:154` and on a short-lived one at `reasons/api.py:5994`.
- `storage-connection-is-long-lived` — `Storage` holds one `sqlite3` connection created in `__init__` at `reasons/storage.py:153` for the instance lifetime.
- `save-preserves-external-rows` — `Storage.save()` re-reads `node_tags` and `node_sources` before clearing because `add_tags()`/`add_source()` bypass the in-memory `Network`.
- `cluster-cache-is-not-db-invalidated` — `ClusterCache` in `reasons/cluster.py` caches embeddings keyed by text and is not connected to DB state or `data_version`.
- `no-sidecar-handling` — No code references `-wal`, `-shm`, or `wal_checkpoint`; sidecar creation/checkpointing is left entirely to SQLite defaults.
- `no-tests-for-external-write-detection` — `find_storage_and_cache_tests.total_count == 0`; there is no test coverage for WAL, `data_version`, or cross-connection invalidation.
