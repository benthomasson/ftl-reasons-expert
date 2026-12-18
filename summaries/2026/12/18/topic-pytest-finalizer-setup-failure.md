---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Add a targeted experiment where a fixture registers a finalizer and then raises during setup.

## What this change means

“Add a targeted experiment where a fixture registers a finalizer and then raises during setup” is not describing existing code — the observations show no such test or finalizer usage exists. It means adding a small, isolated regression test that proves pytest still runs a fixture’s registered finalizers when that fixture fails before `yield`.

That behavior matters because the only non-trivial fixture in `tests/conftest.py` is the yield-based `pg_api` fixture:

- `tests/conftest.py:50-71` defines `pg_api`.
- `tests/conftest.py:63` does `yield api`.
- `tests/conftest.py:65-71` performs cleanup after the yield.

If `PgApi(...)` construction or `api.init_db()` raises before the `yield`, the cleanup block after the yield never runs. A fixture that uses `request.addfinalizer(...)` can still clean up when setup fails after registration. The targeted experiment would lock down that behavior.

## Evidence from the observations

- `find_finalizer_usage` searched for `addfinalizer|finalizer` and returned **0 matches**, so there is currently no finalizer-based fixture in the repository.
- `find_experiment_references` found the word “experiment” only in test data, for example:
  - `tests/test_repair.py:46`
  - `tests/test_repair.py:310`
  - `tests/test_research.py:47`
  - `tests/test_import_beliefs.py:64`
  
  None of these are a “targeted experiment” harness.
- `find_fixture_patterns` returned **0 matches**, but that is inconsistent with `tests/conftest.py`, which clearly contains `@pytest.fixture` at line 50 and `yield api` at line 63. Treat that search result as unreliable or incomplete.
- `pyproject.toml` sets `testpaths = ["tests"]`, so any new experiment must live under `tests/` to be collected by default.
- `tests/conftest.py:32-43` defines `pytest_sessionfinish`, which fails the session if new files or directories appear in the repository root. The experiment must write only to pytest temporary locations, such as `tmp_path` or `pytester`’s temp directory.

## Proposed experiment

A self-contained test file, for example `tests/test_fixture_finalizer_setup_error.py`, using pytest’s `pytester` fixture is the cleanest way to assert this without changing production code or relying on test ordering in the outer suite.

Conceptually:

```python
import pytest


def test_finalizer_runs_when_fixture_setup_raises(pytester):
    pytester.makepyfile(
        test_inner="""
        import pytest

        EVENTS = []

        @pytest.fixture
        def boom(request):
            request.addfinalizer(lambda: EVENTS.append("finalized"))
            raise RuntimeError("setup failed")

        def test_uses_boom(boom):
            pass

        def test_finalizer_ran():
            assert EVENTS == ["finalized"]
        """
    )

    result = pytester.runpytest_inprocess("-p", "no:cacheprovider")
    result.assert_outcomes(errors=1, passed=1)
```

Expected outcome:

- `test_uses_boom` is reported as an **error**, not a normal failure, because the exception occurs during fixture setup.
- Its finalizer still runs during teardown and appends `"finalized"`.
- `test_finalizer_ran` then passes because the list contains the expected event.

If the finalizer did not run, the inner session would produce `errors=1, failed=1`, making the regression visible.

`pytester` is built into pytest but is not enabled by default. It can be enabled with a root-level `conftest.py` containing `pytest_plugins = ["pytester"]`, or by adding `-p pytester` to pytest options. The observations do not show either being configured today.

## Why use `pytester` instead of a normal test

A normal test cannot easily assert the finalizer state after a setup error inside the same test function. When a fixture raises during setup, the requesting test body never runs, and the failure is converted into a pytest “error” report. `pytester` gives the experiment its own inner pytest session, so the inner test file can use a later test to assert that finalizer state was recorded.

An alternative is to add a small conftest-level hook and share state, but that would pollute the shared test configuration in `tests/conftest.py`. A targeted experiment should stay isolated unless the behavior needs to be enforced across the whole suite.

## Caveats

- The fixture failure is an error, not a failure. Assertions should check pytest outcomes accordingly.
- Finalizers are LIFO: if multiple finalizers are registered, the last registered runs first. This experiment should register exactly one to avoid ambiguity.
- The outer `pytest_sessionfinish` guard in `tests/conftest.py:32-43` can override the session exit status if the experiment accidentally creates files in the repository root. Use `pytester` or `tmp_path`.
- The experiment should not depend on `DATABASE_URL` or `pg_api`. `pg_api` skips when PostgreSQL is unavailable via `pg_available` and `skip_no_pg` at `tests/conftest.py:46-54`.

## Topics to Explore

- [file] `tests/conftest.py` — Contains the session start/finish hooks and the existing `pg_api` yield-based fixture.
- [function] `tests/conftest.py:pytest_sessionfinish` — Enforces the repository-root artifact guard and can change the final exit status.
- [function] `tests/conftest.py:pg_api` — The only substantive fixture shown; useful contrast because its cleanup only runs after a successful `yield`.
- [general] `pytest-finalizer-teardown-order` — How `request.addfinalizer`, setup errors, and LIFO teardown interact.
- [general] `pytester-plugin` — How to enable and use pytest’s built-in `pytester` fixture for isolated inner test sessions.
- [file] `pyproject.toml` — Defines `testpaths = ["tests"]` and the available test dependencies, which constrain where and how the experiment can run.

## Beliefs

- `no-addfinalizer-usage-exists` — A search for `addfinalizer|finalizer` returned zero matches, so this experiment would introduce the first finalizer-based fixture.
- `fixture-pattern-search-is-inconsistent` — The pattern search returned zero matches even though `tests/conftest.py` contains `@pytest.fixture` around line 50 and `yield api` around line 63.
- `pg-api-cleanup-is-yield-based` — `pg_api` performs cleanup after `yield api`, so cleanup is skipped if setup fails before the yield.
- `sessionfinish-fails-on-new-root-entries` — `pytest_sessionfinish` sets `session.exitstatus` to `pytest.ExitCode.TESTS_FAILED` when new non-tool entries appear in the repository root.
- `testpaths-restricts-collection-to-tests` — `pyproject.toml` sets `testpaths = ["tests"]`, so the new experiment must be placed under `tests/`.
- `pg-fixture-skips-without-database-url` — `pg_api` calls `pytest.skip("DATABASE_URL not set")` when `pg_available` is false.
