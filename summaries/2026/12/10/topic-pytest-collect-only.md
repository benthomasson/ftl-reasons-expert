---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Run `pytest --collect-only -q` to get the authoritative collected item count and see parametrization/skip effects.

## Explanation

`pytest --collect-only -q` is the authoritative way to ask pytest “what test items would you collect?” It runs pytest configuration, conftest import, collection hooks, parametrization expansion, and then prints item IDs plus the final collected count. It does **not** execute test bodies or fixtures.

In this repo, the default collection target comes from `pyproject.toml`:

- `pyproject.toml` lines 33–34 define `[tool.pytest.ini_options]` and `testpaths = ["tests"]`.
- So without command-line args overriding it, `pytest --collect-only -q` collects under `tests/`.

What matters for interpreting the count:

- **Parametrization expands collected items.** The provided grep found zero matches for `pytest.mark.parametrize`, `pytest.param`, or `pytest_generate_tests`, so no parametrization is visible in the observations. Actual test files are needed to confirm the count.
- **Skip markers do not normally remove items from collection.** They affect run outcome, not the collected item count, unless a custom collection hook or ignore removes them.
- **Runtime skips happen later.** `tests/conftest.py:pg_api` lines 49–52 calls `pytest.skip("DATABASE_URL not set")` when `DATABASE_URL` is unset. That skip happens during fixture setup in a normal run, not during `--collect-only`.
- `tests/conftest.py:44–45` computes `pg_available` and defines `skip_no_pg = pytest.mark.skipif(...)`. The provided grep for skip usage returned zero matches, but that grep pattern would not detect usage like `@skip_no_pg`, and it also conflicts with the `pytest.skip` at `tests/conftest.py:52`. So do not use that grep alone to conclude there are no skips.
- `tests/conftest.py:pytest_configure` lines 9–10 registers the `pg` marker, which prevents warnings if tests use `@pytest.mark.pg`.
- No `pytest_collection_modifyitems`, `pytest_ignore_collect`, `collect_ignore`, or `pytest_addoption` matches were found, so no custom collection filtering is visible in the observations.
- `tests/conftest.py:pytest_sessionstart` and `pytest_sessionfinish` lines 26–41 run even for collect-only sessions. The root guard can change the exit status to `TESTS_FAILED` if collection leaves new non-tool entries in the repository root. `.pytest_cache` and `__pycache__` are explicitly allowed at lines 17–18.
- `.github/workflows/tests.yml` exists, but the provided grep found no `pytest` invocation there, so the CI command/environment cannot be confirmed from these observations.

So: run the command to get the real count. The observations do not include `tests/` contents or the command output, so the numeric collected count cannot be stated from static inspection alone. If you need to see runtime skip effects, run the full suite with skip reporting, e.g. `pytest -q -rs`.

## Topics to Explore

- [file] `tests/conftest.py` — Defines pytest hooks and the `pg_api` fixture; line 52 shows a runtime skip that collect-only will not execute.
- [file] `.github/workflows/tests.yml` — CI workflow exists but no pytest invocation was observed; verify the actual test command and environment.
- [general] `pytest-collection-vs-runtime-skips` — Clarifies why collected items can still be skipped during a full test run.
- [general] `tests-directory-contents` — Actual test modules are missing from the observations and determine the collected item count and parametrization.
- [function] `tests/conftest.py:pytest_sessionfinish` — Root-directory guard can alter exit status even for collect-only runs.

## Beliefs

- `pytest-testpaths-is-tests` — `pyproject.toml` line 34 sets `testpaths = ["tests"]`, so default collection is limited to the `tests` directory.
- `conftest-registers-pg-marker` — `tests/conftest.py:pytest_configure` lines 9–10 registers the `pg` marker.
- `pg-api-fixture-skips-without-database-url` — `tests/conftest.py:pg_api` lines 51–52 calls `pytest.skip` when `DATABASE_URL` is unset; this occurs during runtime fixture setup, not collection.
- `collect-only-runs-session-hooks` — `tests/conftest.py:pytest_sessionstart` and `pytest_sessionfinish` lines 26–41 run session hooks and can override exit status if new repository-root entries appear.
- `no-parametrize-matches-observed` — The provided grep found zero matches for `pytest.mark.parametrize`, `pytest.param`, or `pytest_generate_tests`, so no parametrization is visible in the observed files.
