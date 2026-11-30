---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Evaluate replacing mtime-only invalidation with a stronger token such as inode, size, schema version, or an explicit generation counter.

## Evaluation

The current API cache is keyed only by file mtime. In `reasons/api.py:119-131`, read-only calls compare `os.path.getmtime(db_path)` against the cached mtime, and in `reasons/api.py:163-164` writes refresh `_network_cache[db_path] = (mtime, self.network)`. `tests/test_network_cache.py:83-99` explicitly asserts that an external DB modification changes mtime and bypasses the cache.

That design works as a cheap filesystem-level invalidation signal, but it is weaker than the cache contract appears to require.

### Why mtime alone is weak

- **Timestamp granularity and same-second writes.** Two writes within the same filesystem timestamp tick can leave the same `mtime`, so the cache can return stale data.
- **Preserved mtimes.** Tools such as `shutil.copy2`, backup restores, or explicit `os.utime` can change DB contents while preserving or restoring `mtime`.
- **SQLite WAL mode.** `reasons/storage.py:Storage.__init__` sets `PRAGMA journal_mode=WAL`. In WAL mode, commits may land in the `-wal` sidecar and not immediately update the main `db_path` mtime. A cache that stats only `db_path` can miss external writes.
- **Race after load.** The write path at `reasons/api.py:163-164` stats the file after loading the network. If another writer commits between the load and the `getmtime`, the cache can store an old `Network` with a new mtime token.
- **False invalidations.** mtime can change when content is logically identical, causing unnecessary reloads, though that is less serious than stale reads.

### Candidate token evaluation

| Token | What it catches | What it misses | Verdict |
|---|---|---|---|
| `st_ino` | File replacement, rename, path swap | In-place edits to the same inode; unreliable on some platforms/filesystems | Not sufficient alone |
| `st_size` | Growth/truncation | Same-size content edits; SQLite page updates can preserve size | Not sufficient alone |
| `schema_version` | Schema/migration compatibility | Ordinary content updates; it is not a per-write version | Useful compatibility guard, not a replacement |
| explicit generation counter | Every cooperating write, including same-size, same-mtime, and WAL commits | Direct external writes that do not increment the counter | Best primary token if writers cooperate |
| content hash | Any content difference | Expensive on every read; must account for WAL/checkpointing | Accurate but likely overkill for API cache |

`SCHEMA_VERSION` is defined in `reasons/metadata.py:SCHEMA_VERSION` and written into `network_meta` at `reasons/storage.py:195` and `reasons/storage.py:326`. It changes when the schema changes, not when ordinary nodes or justifications change. Replacing mtime with only `schema_version` would not satisfy the intent of `tests/test_network_cache.py:83-99` unless every external modification also changed the schema version, which is not the case.

The project already has stronger content invalidation elsewhere: `reasons/check_stale.py:hash_file` computes SHA-256, and `reasons/check_stale.py:check_stale` compares source hashes to detect stale sources. That pattern is appropriate for source-file staleness, but hashing the entire SQLite DB on every API read would be expensive and would also need WAL handling.

### Recommendation

Use an **explicit generation counter** as the primary cache invalidation token, with `schema_version` as a compatibility component.

Concretely:

1. Add a `generation` key to `network_meta` or a dedicated column/table. `network_meta` already exists in `reasons/storage.py` and stores `schema_version`, `project_name`, `created_at`, and `updated_at`.
2. Increment `generation` inside `Storage.save` in the same SQLite transaction as the data rewrite. Do not rely on `updated_at` at `reasons/storage.py:326`; it is an ISO timestamp with second precision, not a monotonically increasing per-write counter.
3. Change the cache token from `mtime` to something like `(generation, schema_version)`.
4. Replace `os.path.getmtime(db_path)` at `reasons/api.py:127` and `reasons/api.py:163` with a helper that reads the generation token.
5. Read the token in the same read transaction/snapshot as `Storage.load`, or read before and after load and only cache if unchanged. This avoids the current stat-after-load race.
6. If direct non-cooperating external writes must be detected, add a fallback such as checking `db_path` plus `db_path + "-wal"` stat data, or use SQLite’s `PRAGMA data_version`. The explicit generation counter alone only catches writers that increment it.

A low-risk intermediate improvement would be `(st_mtime_ns, st_ino, st_size)` from `os.stat` instead of `os.path.getmtime`, plus WAL sidecar checks. That catches more cases without schema changes, but it still cannot guarantee detection of same-size, same-mtime in-place edits.

### Missing observations

The observations do not show the full `reasons/api.py` cache lookup/write flow, the complete `Storage.load` transaction behavior, the exact external-modification mechanism in `tests/test_network_cache.py`, or whether `reasons/pg.py` participates in the same API cache. Those details matter for implementing the token and preserving cross-backend behavior.

## Topics to Explore

- [file] `reasons/api.py` — Full cache lookup/write path around lines 119-164 and how the `Storage` connection is opened and closed
- [function] `reasons/storage.py:Storage.save` — Where a generation counter should be incremented atomically with the data rewrite
- [general] `sqlite-wal-cache-invalidation` — How WAL sidecar files and `PRAGMA data_version` interact with external writes and cache invalidation
- [file] `tests/test_network_cache.py` — Existing external-modification test and where to add same-mtime, WAL, and generation-counter tests
- [general] `postgres-cache-parity` — Whether `reasons/pg.py` storage needs the same generation/schema token if the API cache supports PostgreSQL

## Beliefs

- `network-cache-key-is-mtime-only` — `_network_cache` stores `(os.path.getmtime(db_path), network)` and read cache hits require the cached mtime to equal the current mtime (`reasons/api.py:127-131`, `reasons/api.py:163-164`).
- `storage-enables-wal` — `Storage.__init__` configures SQLite with `PRAGMA journal_mode=WAL`, so main-database mtime alone can miss commits that remain in the `-wal` sidecar (`reasons/storage.py:Storage.__init__`).
- `schema-version-does-not-track-content-changes` — `SCHEMA_VERSION` is a constant written to `network_meta` and is not incremented on ordinary node/justification updates (`reasons/metadata.py:SCHEMA_VERSION`, `reasons/storage.py:195`, `reasons/storage.py:326`).
- `check-stale-uses-sha256-not-mtime` — Source staleness is detected by comparing stored `source_hash` values against full SHA-256 hashes via `hash_file`, not by mtime (`reasons/check_stale.py:hash_file`, `reasons/check_stale.py:check_stale`).
- `explicit-generation-counter-is-absent` — The observed `network_meta` data includes `updated_at` but no explicit `generation` counter (`reasons/storage.py:326`).
