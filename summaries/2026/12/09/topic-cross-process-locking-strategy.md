---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Determine whether any lock would need to be cross-process/file-based rather than only a `threading.Lock`, and how cache validation would be performed inside that lock.

## Locking assessment

Based on the observations, there is **no existing lock that clearly needs to become cross-process/file-based**. The codebase has exactly one explicit thread lock:

- `reasons/llm.py:57` — `_cost_lock = threading.Lock()`

There are **no observed file-lock mechanisms** (`fcntl`, `flock`, `filelock`, `portalocker`, `msvcrt`, `lockf`) anywhere in the search results.

The relevant caches are process-local, in-memory structures:

- `reasons/api.py:33` — `_network_cache: dict[str, tuple[float, Network]] = {}`
- `reasons/cluster.py:34,41` — `ClusterCache` stores embeddings in `self._cache = {}`

So, as currently implemented:

- `_cost_lock` only matters if cost state is shared in-process. If cost state is only in memory, `threading.Lock` is enough. If cost accounting is later persisted to a shared file/DB, that would change.
- `ClusterCache` is per-instance, in-memory, and has no observed persistence or cross-process sharing. It does not currently need a file lock.
- `_network_cache` is a module-level dict inside each Python process. A file lock would not make that dict shared across processes; each process still has its own cache. A process-local `threading.Lock` is the right tool for protecting the dict itself.

A cross-process/file-based lock becomes necessary only if one of these is true:

1. Multiple processes can write the same SQLite DB file and the application needs stronger coordination than SQLite itself provides, especially around app-level read-validate-write flows.
2. `_network_cache` or `ClusterCache` is later persisted to a file and shared across processes.
3. The mtime-based validation must be atomic relative to external writers, i.e. you need to prevent another process from modifying the DB between cache validation and reload/cache update.
4. `_cost_lock` protects a shared on-disk cost ledger, not just in-memory counters.

Given the current tests, writes already bypass the cached `Network` and load fresh: `test_write_loads_fresh` asserts that `_with_network(db, write=True)` returns a different object than the read-cached one. That reduces the need for a file lock around ordinary cache use.

## How cache validation should work inside the lock

For `_network_cache`, the observed contract is mtime-based validation:

- `reasons/api.py:33` stores `(mtime, Network)` per `db_path`.
- `reasons/api.py:130` reads the cached entry.
- `reasons/api.py:164` updates the cache with `(mtime, self.network)`.
- `reasons/api.py:172-181` clears cache entries by path or globally.

The tests confirm the intended behavior:

- `test_cached_read_skips_storage` expects repeated reads to return the same cached object.
- `test_external_modification_invalidates_cache` modifies the DB mtime with `os.utime` and expects the cached mtime to change.
- `test_write_loads_fresh` expects write contexts to bypass the cached object.
- `test_write_exception_does_not_poison_cache` expects a failed write not to replace or corrupt the cached network.

So validation inside a process-local lock should be conceptually:

1. Acquire the cache lock.
2. Determine the current DB file mtime, e.g. `os.stat(db_path).st_mtime`.
3. Look up `_network_cache.get(db_path)`.
4. If an entry exists and its stored mtime equals the current mtime, reuse the cached `Network`.
5. Otherwise, load a fresh `Network` from storage and replace `_network_cache[db_path]` with `(current_mtime, fresh_network)`.
6. For `write=True`, do not trust the cache. Load fresh, perform the write, and only after a successful save update `_network_cache[db_path]` with the new mtime and network. If the write context raises, leave the cache untouched, matching `test_write_exception_does_not_poison_cache`.

If a file-based lock is introduced because multiple processes can write the same DB, the validation and write should happen **inside the file lock**, otherwise another process can write between your mtime check and your reload/save. For example, the write path would acquire the file lock, then stat/load/write/update cache. The read path can often stay process-local and mtime-validated, but if strict cross-process coherence is required, it should also take a shared file lock around stat + reload.

The observations do **not** include the implementation of `_with_network`, so the exact current lock placement and validation order cannot be verified. The tests strongly imply mtime validation and write-bypass behavior, but the actual `reasons/api.py` lines around `_with_network` are missing.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The implementation is not in the observations; inspect it to confirm whether validation happens before/after cache lookup and whether any lock is used around `_network_cache`.
- [file] `tests/test_network_cache.py` — The tests encode the expected cache invalidation, write-bypass, and exception-safety semantics.
- [function] `reasons/cluster.py:ClusterCache.embed` — Confirms whether the embedding cache is purely in-memory or has any persistence/sharing that could require a file lock.
- [file] `reasons/llm.py` — Inspect what `_cost_lock` protects and whether cost state is process-local or persisted.
- [general] `multi-process-write-safety` — Determine whether multiple CLI/API processes are expected to write the same SQLite DB concurrently; that decides whether SQLite’s own locking is sufficient or an app-level file lock is needed.

## Beliefs

- `network-cache-is-process-local` — `reasons.api._network_cache` is a module-level dict mapping DB paths to `(mtime, Network)` and is not a file-backed cache (`reasons/api.py:33`, `130`, `164`).
- `network-cache-validation-uses-mtime` — Cache validation compares the stored mtime against the DB file’s current mtime; `test_external_modification_invalidates_cache` changes mtime and expects invalidation.
- `write-context-bypasses-network-cache` — `_with_network(db, write=True)` is expected to load a fresh network and update the cache only on success, per `test_write_loads_fresh` and `test_write_exception_does_not_poison_cache`.
- `only-thread-lock-is-llm-cost-lock` — The observed codebase has exactly one explicit `threading.Lock`, `_cost_lock` at `reasons/llm.py:57`, and no file-lock mechanisms.
- `cluster-cache-is-in-memory` — `ClusterCache` stores embeddings in `self._cache = {}` keyed by text hash and has no observed file persistence or file locking (`reasons/cluster.py:34`, `41`, `59`, `68`).
