---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Identify whether the reported bug is cache-map mutation, stale cache publication, lost write, or shared mutable `Network` access.

# Classification

Based on the observations, the reported bug is best classified as **shared mutable `Network` access**.

It is not primarily cache-map mutation, lost write, or stale cache publication. The cache intentionally stores and reuses a live `Network` instance, and `Network` is heavily mutable. If a read-path operation such as `what_if_retract` or `what_if_assert` mutates that cached instance instead of a copy, later readers see corrupted truth values.

Key evidence:

- `reasons/api.py:33` defines:
  ```python
  _network_cache: dict[str, tuple[float, Network]] = {}
  ```
- `reasons/api.py:119` documents the cache as caching the `Network` object for read-only calls.
- `tests/test_network_cache.py:test_cached_read_skips_storage` asserts:
  ```python
  assert net1 is net2
  ```
  This proves two read contexts can receive the exact same cached `Network` object.
- `reasons/network.py:17` defines `Network`, whose `__init__` owns mutable state such as `self.nodes`, `self.nogoods`, `self.repos`, `self.log`, and `self.meta`.
- `Network` exposes mutating methods including `add_node`, `retract`, and `assert_node`, which change node truth values and propagate through `dependents`.
- `tests/test_network_cache.py:test_what_if_retract_does_not_corrupt_cache` explicitly asserts that after `what_if_retract`, the cached network still has:
  ```python
  cached_net.nodes["premise"].truth_value == "IN"
  cached_net.nodes["conclusion"].truth_value == "IN"
  ```
- The parallel test `test_what_if_assert_does_not_corrupt_cache` covers the same risk for hypothetical assertion.

That test intent is the giveaway: the what-if functions must mutate a temporary copy, not the cached original. If they use the cached `Network` directly, they corrupt shared cache state.

## Why not the other categories?

- **Cache-map mutation**: There is no evidence that `_network_cache` itself is being mutated incorrectly, e.g. deleting while iterating or writing malformed entries. The cache tests `test_clear_cache_specific_path` and `test_clear_cache_all` suggest normal map operations are expected to work.
- **Stale cache publication**: This is a real separate risk and is guarded by `tests/test_network_cache.py:test_write_exception_does_not_poison_cache`. That test checks that a failed write context does not publish a dirty `Network` into `_network_cache`. But the corruption described by the what-if tests is not about publication timing; it is about sharing the already-published mutable object.
- **Lost write**: There is no concurrency or write-write conflict test in the observations that would point to a lost-write bug. The cache tests are primarily single-process lifecycle tests.

## Important caveat

The observations do not include the implementation of `reasons/api.py:_with_network`, `what_if_retract`, or `what_if_assert`. To prove the exact failure path, inspect whether those functions return the cached `Network` directly and whether the what-if helpers deep-copy or reload the network before mutating it.

## Topics to Explore

- [file] `reasons/api.py` — Contains `_network_cache` and `_with_network`; inspect the cache read/write lifecycle and copy semantics.
- [function] `reasons/api.py:_with_network` — Determines whether read contexts return the cached `Network` directly and whether write contexts publish only after successful persistence.
- [function] `reasons/api.py:what_if_retract` — Critical mutating read path; it must operate on a copy or fresh load, not the cached `Network`.
- [function] `reasons/api.py:what_if_assert` — Same risk as `what_if_retract` for hypothetical assertion.
- [file] `tests/test_network_cache.py` — Cache regression tests for shared mutable state, dirty-write publication, and mtime invalidation.

## Beliefs

- `network-cache-returns-shared-instance` — `_with_network` read paths return the same cached `Network` instance across calls, as asserted by `test_cached_read_skips_storage`.
- `network-is-mutable` — `Network` owns mutable graph state such as `nodes`, `nogoods`, `log`, and `meta`, and exposes mutating methods like `add_node`, `retract`, and `assert_node`.
- `what-if-must-operate-on-copy` — `what_if_retract` and `what_if_assert` must mutate a copy or reloaded network so the cached original remains unchanged.
- `write-exception-must-not-publish-dirty-network` — A failed write context must not replace the cached `Network` entry with the mutated dirty instance.
- `network-cache-maps-db-path-to-mtime-and-network` — `_network_cache` is keyed by database path and stores `(mtime, Network)` tuples for invalidation on external file changes.
