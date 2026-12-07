---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: When `pytest_configure` runs relative to conftest loading and test collection.

## When `pytest_configure` runs

The only `pytest_configure` implementation in this snapshot is in `tests/conftest.py:9`.

```python
def pytest_configure(config):
    config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
```

Under pytest’s normal lifecycle, this hook runs at **configuration time**, in this order:

1. Pytest starts and parses command-line options.
2. Pytest loads **initial** `conftest.py` files, including `tests/conftest.py` because `pyproject.toml` sets `testpaths = ["tests"]`.
3. Importing `tests/conftest.py` executes its module-level code, including:
   - `pg_available = bool(os.environ.get("DATABASE_URL"))` at `tests/conftest.py:13`
   - `skip_no_pg = pytest.mark.skipif(...)` at `tests/conftest.py:14`
4. Pytest calls registered `pytest_configure` hooks. The implementation at `tests/conftest.py:9` runs and registers the `pg` marker at line 10.
5. Pytest starts the session and begins **test collection**.
6. During collection, test modules under `tests/` are imported and inspected. The `pg` marker is already registered by this point.

So for this codebase: `tests/conftest.py` is imported before `pytest_configure` runs, and `pytest_configure` runs before test modules are collected.

One nuance: pytest can load additional nested `conftest.py` files during collection as it descends into subdirectories. The snapshot only shows `tests/conftest.py`, which is under the configured `testpaths`, so it is loaded as an initial conftest before `pytest_configure`. No other conftest files or lifecycle hooks are observed here.

## Topics to Explore

- [file] `tests/conftest.py` — Contains the only `pytest_configure` hook and the `pg_api` fixture; check module-level `pg_available` behavior.
- [general] `pytest-conftest-loading-order` — Understand the difference between initial conftest loading and collection-time nested conftest loading.
- [general] `pytest-hook-call-order` — Verify the ordering of `pytest_configure`, `pytest_sessionstart`, and `pytest_collection`.
- [file] `pyproject.toml` — `testpaths = ["tests"]` affects which conftest files pytest loads as initial conftests.
- [function] `tests/conftest.py:pg_api` — Fixture behavior depends on `pg_available`, which is computed at conftest import time.

## Beliefs

- `pytest-configure-registers-pg-marker` — `tests/conftest.py:9-10` defines `pytest_configure` and calls `config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")`.
- `tests-conftest-has-single-lifecycle-hook` — The observed conftest defines only `pytest_configure`; no `pytest_collection`, `pytest_sessionstart`, or other lifecycle hooks are present.
- `pg-availability-is-computed-at-conftest-import` — `tests/conftest.py:13` sets `pg_available` from `DATABASE_URL` during conftest import, before `pytest_configure` executes.
- `testpaths-limits-default-collection-to-tests` — `pyproject.toml` sets `[tool.pytest.ini_options] testpaths = ["tests"]`, constraining default collection to the `tests` directory.
- `pg-api-fixture-depends-on-pg-available` — `tests/conftest.py:pg_api` skips when `pg_available` is false, so fixture behavior depends on the environment at conftest import time.
