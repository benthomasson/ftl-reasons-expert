---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Measure actual pytest runtime to choose a safe `timeout-minutes` and judge the benefit of `concurrency`.

## What the observations tell us

The repo currently gives us only partial evidence:

- There is exactly one workflow file: `.github/workflows/tests.yml`.
- The search for `pytest|timeout-minutes|concurrency` returned `total_count: 0`, but the workflow file contents were not included in the observations.
- `pyproject.toml` lines 33–34 configure pytest:
  - `[tool.pytest.ini_options]`
  - `testpaths = ["tests"]`
- Test dependencies are split across optional dependency groups in `pyproject.toml`:
  - line 15: `test = ["pytest", "pytest-cov", "pyyaml"]`
  - line 17: `test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]`
- `tests/conftest.py` makes runtime environment-dependent:
  - line 12: `pg_available = bool(os.environ.get("DATABASE_URL"))`
  - lines 19–20: `pg_api` skips when `DATABASE_URL` is absent.
  - lines 22–38: when enabled, the fixture creates a `PgApi`, calls `init_db()`, deletes rows from five tables, commits, and closes the connection.

So the key answer is: **we cannot choose a numeric `timeout-minutes` or quantify the concurrency benefit from these observations alone.** We need actual CI run timing data and the contents of `.github/workflows/tests.yml`.

## How to measure actual pytest runtime

Measure the exact command CI runs, not just a generic `pytest`. The runtime should be measured separately for:

1. **No PostgreSQL path**
   - `DATABASE_URL` unset.
   - `pg_api` tests skip per `tests/conftest.py` lines 12 and 19–20.
   - This is likely the baseline non-DB runtime.

2. **PostgreSQL-enabled path**
   - `DATABASE_URL` set.
   - `pg_api` tests execute DB setup and cleanup per `tests/conftest.py` lines 22–38.
   - This path should be measured independently because DB lifecycle work can dominate.

Use commands such as:

```bash
python -m pip install -e ".[test]"
python -m pytest --durations=20
```

and, for the Postgres path:

```bash
python -m pip install -e ".[test-pg]"
DATABASE_URL=... python -m pytest --durations=20
```

Also measure the full CI job duration, because GitHub Actions `timeout-minutes` applies to the job or step, not just the pytest process. Include checkout, Python setup, dependency installation, database service startup, and any coverage flags. `pytest-cov` is listed only in optional dependencies in `pyproject.toml` lines 15 and 17, and there is no `addopts` in lines 33–34, so coverage overhead only exists if the workflow explicitly passes `--cov` or similar.

For choosing `timeout-minutes`:

- Collect several CI run durations, not one local run.
- Use the maximum recent job duration and a p95 duration.
- Add a buffer for runner variability and dependency installation.
- A practical rule is: `timeout-minutes` should exceed the observed worst-case job duration by a meaningful margin, for example 50% or several minutes, whichever is larger.
- Do not set it equal to the average pytest time; that will cause false timeouts.

Without CI timing data, there is no defensible numeric recommendation.

## How to judge the benefit of `concurrency`

`concurrency` does not make a single pytest run faster. It prevents redundant workflow runs from competing or continuing when a newer commit supersedes them.

The benefit depends on:

- Typical workflow duration `T`.
- How often pushes or PR updates trigger the workflow, `λ`.
- Whether runs overlap.
- Whether `cancel-in-progress` is used.
- Whether branch protection requires every commit’s checks to complete.

If updates arrive faster than runs finish, overlap is likely. A rough signal is whether `λ × T > 1`: if multiple workflow-triggering events happen during one test run, concurrency can save runner minutes and reduce queue pressure. If tests finish quickly relative to push frequency, the benefit is smaller.

To judge it concretely, inspect GitHub Actions run history and calculate:

- How many runs overlap.
- How many minutes are spent on superseded commits.
- How often jobs sit queued.
- Whether `cancel-in-progress: true` would cancel useful runs on protected branches.

The existing search found no `concurrency` match, but the actual `.github/workflows/tests.yml` content was not provided, so we cannot confirm whether concurrency is already configured.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Needed to see the real pytest command, triggers, matrix, `timeout-minutes`, and `concurrency` settings.
- [function] `tests/conftest.py:pg_api` — Controls Postgres setup and cleanup cost, which materially changes measured runtime.
- [function] `tests/conftest.py:pytest_configure` — Registers the `pg` marker and explains how DB-dependent tests are identified.
- [general] `github-actions-run-history` — Actual run durations, overlaps, and queue times are required to set a safe timeout and quantify concurrency savings.
- [file] `pyproject.toml` — Defines pytest collection via `testpaths` and optional test dependency groups.

## Beliefs

- `pytest-testpaths-point-to-tests` — `pyproject.toml` lines 33–34 configure pytest to collect tests from `tests`.
- `pg-tests-skip-without-database-url` — `tests/conftest.py` lines 12 and 19–20 skip `pg_api` tests when `DATABASE_URL` is unset.
- `pg-api-fixture-has-db-lifecycle-overhead` — `tests/conftest.py` lines 22–38 create a `PgApi`, initialize the DB, delete rows from five tables, commit, and close.
- `ci-workflow-settings-are-not-observed` — The provided observations do not include `.github/workflows/tests.yml` content and report zero matches for `pytest|timeout-minutes|concurrency`.
- `pytest-cov-is-not-enabled-by-config` — `pyproject.toml` lines 15 and 17 list `pytest-cov` only as an optional dependency, and lines 33–34 contain no `addopts`, so coverage must be enabled by the CI command itself.
