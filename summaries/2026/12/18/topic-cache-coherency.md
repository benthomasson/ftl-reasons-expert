---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: How `_network_cache`, mtime, and cross-process writes interact; `clear_network_cache` is the escape hatch.

## How `_network_cache`, mtime, and cross-process writes interact

### The cache shape

`reasons/api.py:33` declares a module-level, per-process dictionary:

```python
_network_cache: dict[str, tuple[float, Network]] = {}
```

Each entry is `db_path -> (mtime, Network)`. There is no IPC, no shared memory, and no file-lock coordination — the cache is only meaningful inside a single Python process. Anything happening in another process has to be detected through the filesystem.

### The cache-hit condition

The read path in `_with_network` (comments at `reasons/api.py:119`) makes the hit predicate explicit:

- `reasons/api.py:127` — `mtime = os.path.getmtime(db_path)`
- `reasons/api.py:129` — `mtime = None` (fallback, presumably when the file cannot be stat'd)
- `reasons/api.py:131` — `if cached and mtime is not None and cached[0] == mtime and not write:`

So a cached `Network` is reused only when **all** of these hold:

1. An entry exists for this `db_path`.
2. The current file mtime is readable.
3. The current mtime is *exactly equal* to the mtime stored with the entry.
4. The caller is not asking for a write context.

`tests/test_network_cache.py:28-34` (`test_cached_read_skips_storage`) confirms that two consecutive read-only `_with_network(db)` calls return the *same* `Network` object (`net1 is net2`), i.e. the cache is really bypassing storage.

### Cross-process writes and mtime

Because the cache is per-process, another process writing to the same SQLite file cannot notify this process directly. The only signal is the file's mtime:

- The next read-time call recomputes `os.path.getmtime(db_path)` at `reasons/api.py:127`.
- If that value differs from the stored `cached[0]`, the `if` at line 131 fails, storage is re-opened, and the fresh `Network` replaces the stale entry.
- `tests/test_network_cache.py:83-99` (`test_external_modification_invalidates_cache`) exercises exactly this: it grabs `cached_mtime = _network_cache[db][0]`, calls `os.utime(db, None)` to bump the mtime out from under the cache, and asserts the stored mtime has changed after the next read.

Important caveats visible from the code:

- **WAL mode.** `reasons/storage.py` opens connections with `PRAGMA journal_mode=WAL`. In WAL, transactions are written to the `-wal` sidecar and the main `.db` file may not be touched until a checkpoint. `os.path.getmtime(db_path)` only looks at the main `.db` path, so the mtime is a *heuristic* for "someone committed," not a strict content digest. The test's explicit `os.utime(db, None)` is one way to side-step this ambiguity.
- **mtime resolution.** Equality (`cached[0] == mtime`) is strict. On filesystems with coarse mtime granularity, two writes inside one tick would not invalidate the cache. The test sleeps `time.sleep(0.05)` before `os.utime` (`tests/test_network_cache.py:94-96`), which suggests some awareness of resolution.
- **mtime can be preserved.** Tools that copy or archive databases preserving timestamps can defeat this check.
- The cache is **not guarded by a visible lock** in the provided snippets (only direct reads at line 130 and the write at line 164 are shown), so concurrent threads inside one process are a separate topic from cross-process coherence.

### The write path

For write contexts, `write=True` causes the predicate at `reasons/api.py:131` to fail by definition (`... and not write`), so writes **always** start from a fresh load of disk state. This is tested by `test_write_loads_fresh` (`tests/test_network_cache.py:52-58`): `net1 is not net2` when the second context is `write=True`.

After a successful write, the cache is refreshed:

- `reasons/api.py:163` — re-read `os.path.getmtime(db_path)` after `save()`.
- `reasons/api.py:164` — `_network_cache[db_path] = (mtime, self.network)`.

`test_write_updates_cache` (`tests/test_network_cache.py:61-78`) verifies the post-write entry contains the new node.

If the write *raises*, the cache must not be poisoned with the dirty in-memory network. `test_write_exception_does_not_poison_cache` (`tests/test_network_cache.py:132-153`) demonstrates the intended invariant: the previous entry for `db` still says `"Original belief"` after a failed `write=True` block. This implies the assignment at `reasons/api.py:164` lives in the success path of the context manager (after `save()` and commit succeed), not in a `finally`.

### `clear_network_cache` — the escape hatch

`reasons/api.py:172-181` defines:

```python
def clear_network_cache(db_path: str | None = None) -> None:
    ...
    _network_cache.clear()          # line 179
    _network_cache.pop(db_path, None)  # line 181, in the else branch
```

- `clear_network_cache()` evicts **everything** (`test_clear_cache_all`, `tests/test_network_cache.py:119-129`).
- `clear_network_cache(db1)` evicts only one path, leaving other db entries intact (`test_clear_cache_specific_path`, `tests/test_network_cache.py:102-116`).

It is the escape hatch for every case mtime *can't* cover:

- **Tests.** `tests/test_network_cache.py:20` calls it in `setup_function()`; many tests call it before/after to isolate state (`lines 28, 42, 58, 74, 128, 158, 173`), and `test_check_quotes.py:425` / `test_embeddings.py:83,92` use `api.clear_network_cache()`.
- **Stale-by-known-cause.** WAL lag, same-tick mtime collisions, `os.utime`-preserving copies, or in-process external writers — if you know the cache is stale, drop it explicitly rather than trusting mtime equality.
- **Filesystem swaps.** If a database file is replaced in a way that preserves mtime, only an explicit clear will evict the old `Network`.

### What's *not* shown and worth verification

The provided snippets do not include the full body of `_with_network` (roughly `reasons/api.py:110–170`), so:

- The exact `try/except` shape around the store at `reasons/api.py:163-164` is inferred from `test_write_exception_does_not_poison_cache`, not read directly.
- The `what_if_*` copy mechanism (deep copy vs. re-load) is inferred from `tests/test_network_cache.py:171-213` (`test_what_if_retract_does_not_corrupt_cache`, `test_what_if_assert_does_not_corrupt_cache`), not from the function bodies.
- No lock/mutex around `_network_cache` is visible; thread safety is unverified.

## Topics to Explore

- [file] `reasons/api.py` — Read the full `_with_network` body (roughly lines 110–170) to confirm the `try/except/finally` structure around the cache store and the `mtime = None` fallback at line 129.
- [function] `reasons/api.py:_with_network` — The only place that reads and writes `_network_cache`; verify exactly when the cache is updated relative to `Storage.save()`.
- [function] `reasons/api.py:clear_network_cache` — Confirm the branching between `clear()` and `pop(db_path)` and whether callers pass `None` or a specific path.
- [file] `reasons/storage.py` — Study `Storage.__init__`, `save()`, and WAL settings to understand how commits map (or don't map) to main `.db` mtime.
- [general] `sqlite-wal-mtime-semantics` — Understand when WAL checkpointing touches the main database file, since mtime equality is the only cross-process invalidation signal here.

## Beliefs

- `network-cache-keyed-by-db-path` — `_network_cache` maps the db path string to a `(mtime, Network)` tuple (`reasons/api.py:33`).
- `cache-hit-requires-mtime-equality-and-read-context` — A cached `Network` is reused only when `cached[0] == os.path.getmtime(db_path)` and `write=False` (`reasons/api.py:131`).
- `write-context-bypasses-and-refreshes-cache` — `_with_network(db, write=True)` always reloads from storage and, on success, replaces the cache entry with a fresh mtime from `reasons/api.py:163-164`.
- `failed-write-preserves-existing-cache` — If a `write=True` block raises, the prior cache entry is not overwritten (`test_write_exception_does_not_poison_cache`).
- `mtime-mediates-cross-process-invalidation` — Cross-process writes are detected only via file mtime comparison; there is no IPC or content-hash check.
- `clear-network-cache-evicts-one-or-all` — `clear_network_cache()` empties the dict; `clear_network_cache(db_path)` removes only that entry (`reasons/api.py:179-181`).
- `what-if-operations-do-not-mutate-cache` — `what_if_retract` and `what_if_assert` operate on a copy and leave the cached `Network` unchanged (`test_what_if_retract_does_not_corrupt_cache`, `test_what_if_assert_does_not_corrupt_cache`).
