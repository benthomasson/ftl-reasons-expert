---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: setup_function in tests/test_network_cache.py

## Explanation

### Purpose
`setup_function` is a pytest **xUnit-style module-level setup hook**. Pytest automatically calls it before each test function in `tests/test_network_cache.py`.

Its job is to reset the module-global in-memory network cache so tests do not leak cached network objects into one another. It does this by calling:

```python
clear_network_cache()
```

with no arguments, which—based on the tests—clears the entire `_network_cache`.

### Contract
- **Preconditions**
  - The test module imports successfully.
  - `clear_network_cache` is importable from `reasons.api`.
  - Pytest recognizes `setup_function` as the per-test setup hook for module-level test functions.
- **Postconditions**
  - `_network_cache` is empty at the moment the test body begins.
  - Any previously cached network objects are no longer reachable through `_network_cache`.
- **Invariants**
  - Tests should not depend on cache state from previously executed tests.
  - This hook runs before every test function in this module, not once per module.
  - It does not initialize databases or create temporary directories; individual tests do that.

### Parameters
None.

`setup_function` takes no arguments and returns no parameters. Because it is a pytest hook, pytest calls it directly with no caller-supplied arguments.

Edge case: because no path is passed to `clear_network_cache()`, this hook cannot selectively clear one database path. It always clears the whole cache.

### Return Value
Returns `None` implicitly.

Pytest ignores the return value. If called manually, the caller gets `None` after the cache-clearing side effect.

### Algorithm
1. Pytest discovers `setup_function` in the test module.
2. Before each test function in that module, pytest invokes `setup_function()`.
3. `setup_function` calls `clear_network_cache()`.
4. `clear_network_cache()` clears the global `_network_cache`.
5. `setup_function` returns, and pytest proceeds to run the test body.

There is no branching, looping, assertion, or error handling.

### Side Effects
- Mutates process-global cache state by clearing `_network_cache`.
- Releases references to cached network objects, allowing them to be garbage-collected if nothing else holds them.
- Does not perform database initialization.
- Does not create or delete temporary files.
- Does not close database connections explicitly.
- May affect any other code in the same process that uses the network cache.

### Error Handling
There is no `try`/`except`.

If `clear_network_cache()` raises an exception, that exception propagates. In pytest, this becomes a setup error, and the test body does not run.

Possible failure sources include:
- `clear_network_cache` being removed or renamed.
- `clear_network_cache` raising due to internal cache state issues.
- Import-time failure of `reasons.api`.

Errors are not swallowed or converted into returned values.

### Usage Patterns
This function is not typically called manually. It is used as a pytest hook.

In this file, tests often do one of two things:
- Rely on the setup hook to start with a cold cache, then populate the cache via API calls like `init_db`, `add_node`, etc.
- Explicitly call `clear_network_cache()` inside the test after seeding data, when the test specifically wants to verify cold-cache behavior.

The setup hook provides baseline isolation, but tests still manage their own database setup and cache state when needed.

### Dependencies
- `reasons.api.clear_network_cache` — the function that actually clears the cache.
- Indirectly, `reasons.api._network_cache` — the global cache being reset.
- `pytest` — implicitly, because pytest discovers and invokes `setup_function` by naming convention.
- No external modules such as `tempfile` or `pathlib` are used by this hook.

### Assumptions Not Enforced by the Type System
- The name `setup_function` must match pytest’s xUnit-style hook convention.
- `clear_network_cache()` with no arguments must mean “clear everything”; the type system does not enforce that semantic.
- The cache is expected to be process-local and safe to clear between tests.
- Tests are assumed not to run concurrently within the same process in a way that would race with this cache clear.
- The cache being empty at test start does not guarantee it stays empty if another thread or background task mutates it during the test.

## Topics to Explore
- [function] `reasons/api.py:clear_network_cache` — Shows exactly how `setup_function` resets `_network_cache`, including optional per-path clearing.
- [function] `reasons/api.py:_with_network` — Explains the cache lookup, mtime validation, and write-path behavior that these tests isolate.
- [file] `tests/test_network_cache.py` — Full suite demonstrating cache population, invalidation, write failure, and read-only interactions.
- [general] `pytest-xunit-style-setup` — Pytest’s discovery and invocation rules for module-level `setup_function`.
- [file] `reasons/api.py` — Defines `_network_cache` and the API functions used throughout these tests.

## Beliefs
- `setup-function-is-pytest-xunit-hook` — Pytest invokes the module-level `setup_function` before each test function in `tests/test_network_cache.py`.
- `setup-function-clears-all-network-cache` — The hook calls `clear_network_cache()` without a path argument, which clears the entire in-memory network cache.
- `setup-function-enforces-test-isolation` — By clearing the cache before every test, it prevents cached network objects from leaking from one test to the next.
- `setup-function-propagates-clear-errors` — There is no exception handling; any error from `clear_network_cache()` becomes a pytest setup error.
- `setup-function-has-no-teardown` — The file defines no `teardown_function`, so post-test cleanup is limited to whatever each test does itself.
