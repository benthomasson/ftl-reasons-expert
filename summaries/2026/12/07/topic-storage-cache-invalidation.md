---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Explore how read-only and writable network loads interact with any cached network state.

## Explanation

The observed cache API is not named `load_network` or `NetworkCache`. Both symbol searches found zero definitions. The actual cached-network behavior is exercised through `_with_network`, `_network_cache`, and `clear_network_cache`, imported from `reasons.api` in `tests/test_network_cache.py` (214 lines). The only observed network module file is a compatibility shim, `reasons_lib/network.py:1-3`, which re-exports `reasons.network`; a grep for `read_only|writable|cache` in the network modules found no matches. So the cache behavior is not implemented in the observed `network` module — it is coordinated at the API layer.

Based on the tests, the cache is an in-memory map keyed by database path. Each entry appears to be a tuple:

- `_network_cache[db][0]` — file modification time / freshness token
- `_network_cache[db][1]` — the cached `Network` object

### Read-only loads

A default `_with_network(db)` load is the read-only path.

- `test_read_populates_cache` shows that after a read-only `_with_network(db)` context, the db path exists in `_network_cache`, and `_network_cache[db][1]` contains the loaded network with node text available.
- `test_cached_read_skips_storage` shows that two consecutive read-only loads return the exact same object: `net1 is net2`. So a valid read-only load does not reload from storage; it reuses cached state.
- `test_external_modification_invalidates_cache` shows the freshness check: it captures `_network_cache[db][0]`, touches the db file with `os.utime`, then performs another read-only load and asserts that `_network_cache[db][0] != cached_mtime`. This implies the read-only path compares the db file mtime against cached mtime and refreshes the cache when it changes.
- `test_search_uses_cache` and `test_show_node_uses_cache` show that higher-level read operations such as `search` and `show_node` work correctly when the network is served from cache.

### Writable loads

A writable load is `_with_network(db, write=True)`.

- `test_write_loads_fresh` shows that a writable load bypasses the cached read object: load read-only, then load with `write=True`, and assert `net1 is not net2`. Writable contexts do not mutate the cached read-only network in place.
- `test_write_updates_cache` shows that successful write paths update cached state. It calls `add_node("b", ...)`, then asserts that `db` is still in `_network_cache` and that `"b"` is present in `_network_cache[db][1].nodes`. This implies mutation APIs like `add_node` use the writable path and publish the updated network to the cache on success.
- `test_write_exception_does_not_poison_cache` shows transactional cache behavior for writes. Inside `_with_network(db, write=True)`, the test mutates `net.nodes["a"].text = "CORRUPTED"` and raises `RuntimeError`. After the exception is caught, `_network_cache[db][1].nodes["a"].text` is still `"Original belief"`. Therefore, a failed writable context discards the dirty network and preserves the previous cached state.

### Hypothetical operations

The `what_if_*` tests show that hypothetical reasoning does not corrupt cached state.

- `test_what_if_retract_does_not_corrupt_cache`: after `what_if_retract("premise", ...)`, the cached network still has both `premise` and `conclusion` with truth value `"IN"`.
- `test_what_if_assert_does_not_corrupt_cache`: after a real `retract_node("premise", ...)` leaves the cache with `"OUT"`, `what_if_assert("premise", ...)` does not change that cached truth value.

So `what_if_retract` and `what_if_assert` operate on a copy or otherwise isolated network, not the cached network object.

### Missing implementation details

The exact implementation of `_with_network`, `_network_cache`, and `clear_network_cache` was not included in the observations. The line-level locations in the observations are mostly for the unrelated Hugging Face `download_network` path in `reasons/api.py:2383-2385`, not the cache. Therefore, the exact locking model, cache key normalization, mtime resolution, and whether read-only loads yield the cached object directly versus a shallow wrapper cannot be confirmed from the provided material.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Implements the read-only vs `write=True` cache decision and the commit/rollback semantics inferred from the tests.
- [function] `reasons/api.py:clear_network_cache` — Defines cache invalidation by specific db path and for all paths.
- [file] `tests/test_network_cache.py` — Serves as the behavioral contract for cache hits, stale mtime refresh, write commit, write exception handling, and what-if isolation.
- [general] `cache-invalidation-semantics` — Explore mtime checks, external file modifications, path normalization, and concurrency/race behavior.
- [function] `reasons/api.py:what_if_retract` — Shows how hypothetical mutations are isolated from the cached network.

## Beliefs

- `read-only-loads-share-cached-network` — Two valid read-only `_with_network(db)` loads return the same `Network` object.
- `writable-loads-bypass-cache` — `_with_network(db, write=True)` loads a fresh network distinct from the cached read-only object.
- `successful-write-updates-cache` — Successful mutation paths such as `add_node` leave the updated network in `_network_cache[db]`.
- `write-exception-preserves-cache` — If a writable `_with_network` context raises, the previously cached network remains unchanged.
- `external-mtime-change-invalidates-cache` — Changing the db file mtime causes the next read-only load to refresh `_network_cache[db][0]`.
