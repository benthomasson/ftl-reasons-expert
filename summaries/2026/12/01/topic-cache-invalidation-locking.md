---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Evaluate a `threading.Lock` around `_network_cache` (or per-`db_path` `RLock`) as the minimal fix

## Verdict

A `threading.Lock` around `_network_cache` is the **smallest band-aid** if the failure is concurrent access to the cache dictionary itself. It is **not a complete thread-safety fix** for the API, because `_network_cache` stores mutable `Network` objects and `_with_network` is a multi-step load/mutate/save/publish transaction.

The key facts:

- `_network_cache` is a module-global dict at `reasons/api.py:33`.
- It is read at `reasons/api.py:130`, written at `reasons/api.py:164`, cleared at `reasons/api.py:179`, and popped at `reasons/api.py:181`.
- There is no locking around those accesses in the observed code.
- `Network` is mutable: `add_node`, `retract`, `assert_node`, `_propagate_access_tags`, etc. mutate `nodes`, `metadata`, `log`, and related state in `reasons/network.py`.
- The observed codebase has **no** `RLock`, `Lock`, or `threading` usage in `reasons/network.py`.

So the correct evaluation is:

- **Global `threading.Lock` around `_network_cache`**: minimal, low-risk, and sufficient for protecting the cache map and simple get/set/pop/clear races.
- **Per-`db_path` `RLock` around the `_with_network` transaction**: much better if concurrent writes/read misses are possible, because it serializes work for one database path without blocking unrelated paths.
- **Neither alone makes `Network` thread-safe**. A lock around the cache dict does not prevent two threads from receiving the same cached `Network` and mutating it.

## What a global cache lock would protect

A module-level lock, e.g. near `reasons/api.py:33`, should wrap every production access to `_network_cache`:

- `reasons/api.py:130`: `cached = _network_cache.get(db_path)`
- `reasons/api.py:164`: `_network_cache[db_path] = (mtime, self.network)`
- `reasons/api.py:179`: `_network_cache.clear()`
- `reasons/api.py:181`: `_network_cache.pop(db_path, None)`

That is enough to prevent cache-map-level races such as concurrent mutation while another thread is reading or clearing the dict. In CPython the GIL makes individual dict operations less likely to corrupt memory, but it does not make compound operations atomic. For example, a “check mtime, load network, then cache it” sequence at `reasons/api.py:130` through `reasons/api.py:164` is not atomic just because each individual dict access is atomic.

However, if you only lock the `.get` and assignment separately, you can still get this race:

1. Thread A misses cache or sees stale cache and starts loading.
2. Thread B writes the database and updates `_network_cache[db_path]`.
3. Thread A finishes loading older data and writes `_network_cache[db_path]`, overwriting the newer entry.

A plain global lock around only individual dict calls does not fix that. You need either:
- hold the lock across the whole cache-check/load/publish sequence, or
- use a per-`db_path` `RLock` around that transaction.

## Where a global cache lock is insufficient

### 1. Shared mutable `Network` objects

`_network_cache[db_path] = (mtime, self.network)` at `reasons/api.py:164` stores a live `Network` object. Other calls can retrieve that same object through `_with_network`. Tests explicitly rely on read contexts sharing the same instance:

- `tests/test_network_cache.py::test_cached_read_skips_storage` asserts `net1 is net2`.

That means a cache lock does not protect `Network.nodes`, `Network.log`, `Network.metadata`, etc. If one thread mutates a cached `Network` while another reads it, the lock around `_network_cache` is irrelevant unless it is held for the entire use of the `Network`.

### 2. Concurrent writes to the same `db_path`

`_with_network(db, write=True)` is tested by `tests/test_network_cache.py::test_write_loads_fresh` to produce a fresh network rather than the cached read instance. The write path presumably loads fresh, mutates, saves, then publishes at `reasons/api.py:164`. A global cache lock around that publish does not serialize two writers to the same database path. They can both load the same base state, apply different changes, and the last cache publish wins.

A per-`db_path` `RLock` around the whole write context is the right minimal in-process fix for that class of bug.

### 3. Read-miss races

If a read misses the cache and loads from storage, it can race with a writer for the same path. A global lock around only the final assignment at `reasons/api.py:164` does not prevent an older load from being cached after a newer write. Again, a per-`db_path` lock around the load/cache-publish sequence is needed.

### 4. Cross-process access

A `threading.Lock` or `RLock` only protects threads in one Python process. If SQLite files can be accessed by multiple processes, you still need SQLite transaction/locking behavior or file-level coordination. The observations do not show the storage layer, so this cannot be fully evaluated.

## Recommended minimal shape

If the immediate symptom is cache-dict corruption or simple concurrent get/set/clear, do this first:

- Add one module-level lock in `reasons/api.py` near `_network_cache` at line 33.
- Wrap all production `_network_cache` accesses at lines 130, 164, 179, and 181.
- Keep the existing write-exception behavior: `tests/test_network_cache.py::test_write_exception_does_not_poison_cache` requires that a failed write context does not publish the dirty network.

If concurrent writes or read misses are in scope, use a per-`db_path` `RLock` instead of relying only on the global cache lock:

- Maintain a guarded registry of `db_path -> threading.RLock`.
- Acquire the per-path `RLock` before checking `_network_cache` at line 130.
- Hold it through load/save/cache-publish for that path.
- Release it on both success and exception.
- Use `RLock`, not plain `Lock`, if the same thread can re-enter `_with_network` for the same path or call `clear_network_cache` while inside a context.

The trade-off is that holding a per-path lock across the yielded context can serialize all operations for that database, including reads. That is safe but may reduce concurrency. If read performance matters, consider immutable snapshots or copy-on-read, but note that `tests/test_network_cache.py::test_cached_read_skips_storage` currently assumes read contexts return the same cached instance.

## Missing observations

The observations are not sufficient to choose the final lock scope with confidence. Needed next:

- The full implementation of `_with_network` around `reasons/api.py:100-170`, especially the mtime check, load/save sequence, and `__exit__` behavior.
- The storage layer: whether writes are transactional, whether mtime is updated atomically, and whether multi-process access is possible.
- The implementations of `search`, `show_node`, `what_if_retract`, and `what_if_assert`, to confirm which operations mutate a `Network` and which only read.
- Whether any API call nests `_with_network` for the same path in one thread, which determines whether `RLock` is required.
- The actual concurrency failure being fixed: dict mutation, stale cache, lost writes, or corrupt `Network` state. Each implies a different minimal fix.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The context manager around the cache check, load, write, save, and cache publish; its exact scope determines whether a global lock or per-path `RLock` is sufficient.
- [file] `reasons/network.py` — Mutable `Network` methods such as `add_node`, `retract`, and `_propagate_access_tags`; these are not internally locked.
- [file] `tests/test_network_cache.py` — Existing cache contracts, especially `test_cached_read_skips_storage`, `test_write_loads_fresh`, and `test_write_exception_does_not_poison_cache`.
- [general] `storage-transaction-boundaries` — Whether database writes and mtime updates are atomic, and whether multi-process access needs separate locking.
- [general] `concurrency-failure-mode` — Identify whether the reported bug is cache-map mutation, stale cache publication, lost write, or shared mutable `Network` access.

## Beliefs

- `network-cache-is-module-global-and-unsynchronized` — `_network_cache` is a module-level dict in `reasons/api.py:33` accessed at lines 130, 164, 179, and 181 without locking.
- `network-instances-are-mutable-and-unsynchronized` — Cached `Network` objects are mutable, and `reasons/network.py` contains no observed `RLock`, `Lock`, or `threading` usage.
- `global-cache-lock-protects-map-not-network-state` — A `threading.Lock` around `_network_cache` can serialize cache dictionary access but does not serialize reads or writes of the stored `Network` objects.
- `per-db-rlock-requires-a-cache-lock-registry` — A per-`db_path` `RLock` design still needs a guarded lock registry and coordination with global `clear_network_cache`.
- `write-context-must-not-publish-dirty-network-on-error` — Existing tests require that a failed `_with_network(write=True)` context does not replace the cached network with the dirty in-memory instance.
