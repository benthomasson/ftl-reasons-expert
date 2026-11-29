---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: pytest_configure in tests/conftest.py

## Explanation

### Purpose

`pytest_configure` is a pytest hook implementation. Pytest calls it automatically during session configuration. Its only job is to register the custom marker `pg` with pytest:

```python
config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
```

This makes `@pytest.mark.pg` a known marker, so pytest can list it under `pytest --markers` and avoid `PytestUnknownMarkWarning` when tests use it. It does **not** skip tests, check `DATABASE_URL`, or create any fixture. The actual PostgreSQL availability logic is elsewhere in the file via `pg_available`, `skip_no_pg`, and `pg_api`.

### Contract

- **Preconditions**
  - Pytest invokes the hook with a valid pytest `Config` object.
  - The `config` object supports `addinivalue_line`.
  - Tests using `@pytest.mark.pg` are collected in a scope where this `conftest.py` has been loaded.

- **Postconditions**
  - The marker definition `pg: requires PostgreSQL (set DATABASE_URL)` has been appended to pytest's in-memory `markers` configuration.
  - `@pytest.mark.pg` is recognized for this pytest session within the conftest scope.

- **Invariants**
  - The function does not read environment variables.
  - The function does not connect to PostgreSQL.
  - The function does not change test selection or skipping behavior.
  - The function does not persist anything to disk; it only mutates pytest's in-memory config.

### Parameters

- `config`
  - Expected type: `_pytest.config.Config`, passed by pytest.
  - Meaning: the active pytest configuration object for the session.
  - Edge cases:
    - If called manually with `None` or an object lacking `addinivalue_line`, it raises `AttributeError`.
    - If the marker is already registered, this call appends another marker definition; there is no deduplication here.
    - The marker string itself is not validated or parsed by this function; malformed content would surface later when pytest processes markers.

### Return Value

- Returns `None` implicitly.
- Pytest hook return values for `pytest_configure` are not used by callers in a meaningful way.
- Callers should not rely on this function returning anything.

### Algorithm

1. Pytest creates its session configuration.
2. Pytest discovers and calls `pytest_configure` from `tests/conftest.py`.
3. The function calls:
   ```python
   config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
   ```
4. Pytest appends that marker line to its in-memory `markers` list.
5. Pytest can now recognize `@pytest.mark.pg` and display its description in `pytest --markers`.
6. The function exits with no further action.

### Side Effects

- Mutates pytest's in-memory configuration by adding a marker definition.
- Affects marker validation for `@pytest.mark.pg`.
- Affects output of `pytest --markers`.
- Does **not**:
  - Read `DATABASE_URL`.
  - Skip tests.
  - Initialize or close database connections.
  - Modify fixtures.
  - Write to `pytest.ini`, `pyproject.toml`, or any other file.

### Error Handling

- There is no explicit error handling.
- If `config` does not provide `addinivalue_line`, calling this function raises `AttributeError`.
- If pytest's configuration processing rejects the marker line, the failure happens within pytest's configuration/marker handling, not in this function's own logic.
- Exceptions are not swallowed; they propagate to pytest and can abort session startup.

### Usage Patterns

- This function is normally **not called directly**. Pytest calls it automatically.
- Tests can then use:
  ```python
  @pytest.mark.pg
  ```
- Registering `pg` does not make the test require PostgreSQL. To actually skip when `DATABASE_URL` is absent, tests must use one of:
  - `@skip_no_pg`
  - `@pytest.mark.skipif(not pg_available, ...)`
  - the `pg_api` fixture, which internally calls `pytest.skip(...)`
- If tests outside the directory tree of this `tests/conftest.py` use `@pytest.mark.pg`, they may not see this marker registration unless a root-level conftest or config also registers it.

### Dependencies

- `pytest`
  - The hook name `pytest_configure` is part of pytest's plugin API.
  - `config.addinivalue_line` is a pytest `Config` method.
- No internal application modules are imported or used by this function.

### Assumptions Not Enforced by the Type System

- `config` is assumed to be a pytest `Config` instance, not an arbitrary object.
- The marker line is assumed to follow pytest's expected `marker_name: description` format.
- The marker is assumed to be only metadata; nothing enforces that tests marked `pg` are actually skipped without a database.
- `DATABASE_URL` is not checked here; that check is done separately at module import time via `pg_available`.
- Pytest is assumed to load this conftest before collecting tests that use `@pytest.mark.pg`.

## Topics to Explore

- [file] `tests/conftest.py` — Shows how marker registration, environment gating, and PostgreSQL fixture cleanup fit together.
- [function] `tests/conftest.py:pg_api` — The actual PostgreSQL fixture that initializes `PgApi` and cleans up test data.
- [general] `pytest-markers` — How marker registration, `--markers`, and unknown-marker warnings work in pytest.
- [general] `pytest-hook-order` — When `pytest_configure` runs relative to conftest loading and test collection.
- [general] `environment-gated-tests` — Common patterns for skipping integration tests when an environment variable is absent.

## Beliefs

- `pytest-configure-registers-pg-marker` — `pytest_configure` appends the `pg` marker definition to pytest's in-memory `markers` option.
- `pg-marker-is-metadata-only` — Registering `pg` does not skip tests or read `DATABASE_URL`.
- `pg-availability-is-import-time` — `pg_available` and `skip_no_pg` are evaluated when `tests/conftest.py` is imported, not inside `pytest_configure`.
- `pg-marker-registration-prevents-unknown-marker-warning` — Using `@pytest.mark.pg` under this conftest will not produce `PytestUnknownMarkWarning`.
- `pg-tests-need-explicit-skip` — Tests marked `pg` must also use `skip_no_pg` or the `pg_api` fixture to be skipped when `DATABASE_URL` is unset.
