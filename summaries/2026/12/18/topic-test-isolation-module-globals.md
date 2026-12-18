---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Covers patterns for resetting module-level caches between tests.

## Explanation

The observed tests use an **explicit custom cache-reset helper**, not `functools.cache_clear`, `monkeypatch`, or `delattr`.

The cache under test is the in-memory network cache imported from `reasons.api` as `_network_cache`, along with its reset helper `clear_network_cache`:

- `tests/test_network_cache.py:6-16` imports `_network_cache`, `_with_network`, and `clear_network_cache`.
- Tests inspect the cache directly, e.g. `db in _network_cache` at `tests/test_network_cache.py:33`, and `_network_cache[db][0]` / `_network_cache[db][1]` at lines `89`, `99`, `139`, and `149`.

### 1. Module-level pytest setup hook clears the whole cache before each test

The main reset pattern is:

```python
def setup_function():
    clear_network_cache()
```

at `tests/test_network_cache.py:19-20`.

Pytest calls this before each test function in that module, so every test starts with an empty `_network_cache`. This is the primary “reset the module-level cache between tests” pattern in the observed code.

### 2. Individual tests also clear the cache after arranging database state

Several tests intentionally call `clear_network_cache()` after creating a database and adding nodes, so the following read/write operation starts from a known uncached state:

- `test_read_populates_cache` at `tests/test_network_cache.py:28`
- `test_cached_read_skips_storage` at line `42`
- `test_write_loads_fresh` at line `58`
- `test_write_updates_cache` at line `74`
- `test_search_uses_cache` at line `158`
- `test_show_node_uses_cache` at line `173`

This prevents setup operations like `init_db()` / `add_node()` from warming the cache in a way that would invalidate the behavior being tested.

### 3. The reset API itself is tested for targeted and global clearing

`test_clear_cache_specific_path` at `tests/test_network_cache.py:102-116` verifies path-specific reset:

```python
clear_network_cache(db1)
assert db1 not in _network_cache
assert db2 in _network_cache
```

`test_clear_cache_all` at `tests/test_network_cache.py:119-129` verifies global reset:

```python
clear_network_cache()
assert len(_network_cache) == 0
```

So the supported reset patterns are:

- `clear_network_cache(db_path)` for one cache key
- `clear_network_cache()` for the entire module-level cache

### 4. `conftest.py` does not reset the network cache

The shared `pg_api` fixture at `tests/conftest.py:48-70` handles PostgreSQL isolation by creating a unique `domain_id` and deleting rows for that domain after the test. That is database cleanup, not cache cleanup.

The network cache reset lives entirely in `tests/test_network_cache.py` via `setup_function()` and explicit `clear_network_cache()` calls.

### 5. The grep result is a false negative for cache reset patterns

`find_cache_reset_patterns_in_tests` returned no matches, but the suite clearly resets the cache. The search pattern looks for `cache_clear`, `clear_cache`, `cache =`, etc., but the actual helper name is `clear_network_cache`, which does not match those alternatives.

Similarly, the reported grep for module-level caches in `reasons/` returned no matches, yet tests import `_network_cache` from `reasons.api`. The observations therefore do not include the actual implementation of `_network_cache`, `_with_network`, or `clear_network_cache`.

### What is missing

To fully explain the implementation, the observations would need:

- the definition of `_network_cache` in `reasons/api.py` or `reasons/network.py`
- the implementation of `clear_network_cache`
- the implementation of `_with_network`, especially how it stores `(mtime, network)` entries
- whether the cache is guarded by locks or is process-local only

`reasons_lib/network.py` is only a compatibility shim:

```python
"""Backwards-compatibility shim — use ``from reasons.network`` instead."""
from reasons.network import *  # noqa: F401,F403
```

at `reasons_lib/network.py:1-3`, so it does not contain reset logic.

## Topics to Explore

- [file] `reasons/api.py` — Contains the actual `_network_cache`, `_with_network`, and `clear_network_cache` implementation not included in the observations
- [function] `reasons/api.py:clear_network_cache` — Confirms exact semantics for no-argument global clear versus path-specific clear
- [function] `tests/test_network_cache.py:setup_function` — The module-level pytest hook that resets the cache before every test in the cache test module
- [file] `tests/test_network_cache.py` — Exercises cache population, bypass, targeted clearing, global clearing, and exception safety
- [general] `module-cache-isolation-strategy` — Compare this custom reset helper with `functools.cache_clear`, fixture-based resets, and monkeypatch/delattr patterns

## Beliefs

- `network-cache-is-module-level` — `_network_cache` is a module-level cache imported from `reasons.api` and inspected directly by tests.
- `setup-function-clears-all-cache-before-each-test` — `tests/test_network_cache.py` defines `setup_function()` to call `clear_network_cache()` before every test function in that module.
- `clear-network-cache-supports-targeted-and-global-reset` — `clear_network_cache(db1)` removes one database-path key while `clear_network_cache()` empties the whole cache, as tested at `tests/test_network_cache.py:102-129`.
- `tests-clear-cache-after-setup-to-force-fresh-reads` — Several tests call `clear_network_cache()` after `init_db()` and `add_node()` so `_with_network` is exercised from an uncached state.
- `conftest-pg-cleanup-is-database-scoped` — The `pg_api` fixture deletes PostgreSQL rows by unique `domain_id` but does not reset `_network_cache`.
