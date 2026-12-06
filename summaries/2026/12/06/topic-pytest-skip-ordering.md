---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Verify in this project’s pytest version when `skipif` is evaluated relative to fixture setup and teardown.

## Explanation

The observations are **not sufficient to verify a version-specific pytest behavior** for this project, because the project does not pin pytest. In `pyproject.toml`, the test extras declare:

- `test = ["pytest", "pytest-cov", "pyyaml"]`
- `test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]`

There is no version constraint such as `pytest>=8,<9`, and no lockfile or installed-version output was provided. So we cannot say “in this project’s pytest version” without checking the actual environment with `pytest --version` or inspecting the lock/venv.

What we can say from the code:

- `tests/conftest.py:8-9` only registers a `pg` marker in `pytest_configure`; it does not customize skip or fixture ordering.
- The hook search found no `pytest_runtest_setup`, `pytest_runtest_call`, `pytest_runtest_teardown`, or `@pytest.hookimpl` matches, so there is no project-level hook overriding pytest’s default ordering.
- `tests/conftest.py:12-13` computes `pg_available` and defines `skip_no_pg = pytest.mark.skipif(...)` at conftest import time. The condition is therefore fixed when `conftest.py` is imported.
- `tests/conftest.py:16-37` defines the `pg_api` fixture. If `DATABASE_URL` is absent, `tests/conftest.py:19-20` calls `pytest.skip(...)` during fixture setup, before the fixture reaches `yield api` at `tests/conftest.py:29`. Therefore the teardown block at `tests/conftest.py:31-37` is not reached for that fixture instance when it skips.
- If a test were decorated with `@skip_no_pg`, standard pytest behavior is that the `skipif` condition is evaluated during test setup before the test’s fixtures are set up. A skipped test therefore does not set up or tear down its fixtures. However, the exact hook ordering should still be confirmed against the installed pytest version/source.
- The search results are internally inconsistent: `find_skipif_usages` reports 0 matches even though `tests/conftest.py` contains `pytest.mark.skipif` at line 13; `find_fixture_definitions_with_yield` reports 0 even though `pg_api` contains `yield`; and `find_pytest_config` reports 0 even though `pyproject.toml` contains `[tool.pytest.ini_options]`. So those zero-match searches should not be treated as authoritative.

Bottom line: the code shows **two separate skip mechanisms**:

1. A reusable `skip_no_pg` marker, evaluated by pytest during test setup if used.
2. An imperative `pytest.skip(...)` inside `pg_api`, evaluated during fixture setup before `yield`.

To verify the exact ordering for this project, inspect the installed pytest version and its `_pytest/skipping.py` / `_pytest/runner.py` implementation, or run a minimal test that combines `@skip_no_pg` with `pg_api` and observe whether fixture setup/teardown runs.

## Topics to Explore

- [file] `pyproject.toml` — Shows that `pytest` is unpinned in both `test` and `test-pg` extras, so exact version behavior must come from the environment or lockfile.
- [file] `tests/conftest.py` — Contains the `skip_no_pg` marker definition and the `pg_api` fixture skip-before-yield path.
- [function] `tests/conftest.py:pg_api` — Demonstrates that `pytest.skip` inside a fixture before `yield` prevents that fixture’s teardown block from running.
- [general] `installed-pytest-version` — Run `pytest --version` or inspect the environment lockfile to verify the actual pytest implementation used.
- [general] `pytest-skipif-hook-order` — Inspect pytest’s `pytest_runtest_setup` and skipping plugin source to confirm when `skipif` runs relative to fixture setup.

## Beliefs

- `pytest-version-unpinned` — `pyproject.toml` declares `pytest` without a version constraint in the `test` and `test-pg` optional dependencies.
- `skip-no-pg-is-module-global` — `tests/conftest.py` computes `pg_available` and `skip_no_pg` at conftest import time, so the skipif condition is fixed at import.
- `pg-api-skips-before-yield` — `pg_api` calls `pytest.skip` before constructing `PgApi` and before `yield`, so its teardown body is not reached when it skips.
- `no-custom-runtest-hooks` — No project-level `pytest_runtest_setup`/`teardown` or `@pytest.hookimpl` matches were found, so the project does not override pytest’s default skip/fixture ordering.
- `skipif-search-contradicts-conftest` — The automated `skipif` search reports zero matches while `tests/conftest.py` contains `pytest.mark.skipif`, so the search results are incomplete for this question.
