---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Decide whether CI should intentionally skip PostgreSQL tests or inject `DATABASE_URL` from GitHub Secrets.

## Decision

**Use intentional skipping for the normal CI job. Do not inject `DATABASE_URL` from GitHub Secrets into the everyday test workflow.** The better follow-up is a **separate, opt-in PostgreSQL CI job** that runs against an ephemeral GitHub Actions service-container Postgres instance and sets `DATABASE_URL` to a localhost DSN.

If the only two choices are “skip” or “inject a secret-backed external DB,” choose **skip** for normal CI. A secret-backed database introduces credential exposure, fork-PR limitations, network flakiness, and state-management risk. The current test suite already degrades gracefully when `DATABASE_URL` is absent.

## Evidence from the codebase

- CI currently has no PostgreSQL configuration. The only workflow is `.github/workflows/tests.yml`, and the search for `DATABASE_URL|postgres|postgresql|pytest` returned **0 matches**. So there is no evidence that CI installs PostgreSQL extras, starts Postgres, or injects `DATABASE_URL`.
- The test suite already implements explicit gating:
  - `tests/conftest.py:44-45` defines `pg_available = bool(os.environ.get("DATABASE_URL"))` and `skip_no_pg = pytest.mark.skipif(...)`.
  - `tests/conftest.py:52` skips the `pg_api` fixture when `DATABASE_URL` is unset.
  - `tests/conftest.py:56` uses `os.environ["DATABASE_URL"]` as the `PgApi` conninfo.
- `tests/test_pg.py` applies `skip_no_pg` at module scope on line 9 via `pytestmark = [pytest.mark.pg, skip_no_pg]`. That skips the entire 1,335-line PostgreSQL integration module when `DATABASE_URL` is missing.
- `tests/test_pg.py:543` also directly reads `os.environ["DATABASE_URL"]`, but it is protected by the module-level skip marker.
- `tests/test_pg_dispatch.py` tests the PostgreSQL dispatch layer using `MagicMock` and `patch`, so it does not require a real PostgreSQL database. Skipping real PG integration tests does not remove all PG-related coverage.
- `DATABASE_URL` is a test-only input in the observed code. The application CLI reads `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID`, for example at `reasons/cli.py:156`, `178`, `200`, `231`, `286`, `323`, `1386`, `1400`, and help text at `reasons/cli.py:3398`. Test fixtures use `DATABASE_URL` at `tests/conftest.py:44` and `:56`.
- Injecting `DATABASE_URL` alone is insufficient. `reasons/pg.py` defines `_require_psycopg()` around line 90, and `PgApi.__init__` calls it at lines 104-105. If `psycopg` is not installed, `PgApi` raises `ImportError`. CI would also need to install the `test-pg` optional dependency from `pyproject.toml:17`, e.g. `pip install -e ".[test-pg]"`.
- The `pg_api` fixture cleans up rows by a unique UUID `domain_id` in `tests/conftest.py:63-70`, which helps with test isolation. It does not solve CI reliability or secret-exposure concerns for an external database.

## Recommended CI shape

1. Default test job:
   - Install `.[test]`.
   - Run non-PG tests explicitly, e.g. `pytest -m "not pg"`, or rely on the existing `skip_no_pg` behavior.
   - Do not pass a real `DATABASE_URL`.

2. Dedicated PostgreSQL job:
   - Start a `postgres` service container in GitHub Actions.
   - Install `.[test-pg]`.
   - Set `DATABASE_URL` to a local service-container DSN, not a GitHub Secret.
   - Run `pytest -m pg` or the PG-specific test paths.

This gives intentional skipping in the normal job and real PostgreSQL coverage in a controlled, ephemeral job. It also avoids making fork PRs silently skip or fail because secrets are unavailable.

## What is missing from the observations

The actual contents of `.github/workflows/tests.yml` are not shown, only that the search found no `DATABASE_URL`, `postgres`, `postgresql`, or `pytest` matches. That means we cannot confirm exactly how CI invokes tests or whether it uses a wrapper script. We also do not have repository secret policy, fork-PR policy, or whether a managed PostgreSQL instance is available. Those details would affect the exact workflow, but the recommendation still follows from the test gating and missing PG CI configuration.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm the exact CI commands and whether optional dependencies are installed; the search shows no PostgreSQL or `pytest` configuration.
- [function] `tests/conftest.py:pg_api` — Understand the skip behavior, `DATABASE_URL` dependency, and UUID-based cleanup logic.
- [function] `reasons/pg.py:_require_psycopg` — Shows why setting `DATABASE_URL` is insufficient unless the `psycopg` extra is installed.
- [file] `tests/test_pg_dispatch.py` — Demonstrates which PostgreSQL-related tests run without a real database because they mock `PgApi`.
- [general] `github-actions-postgres-service` — How to provision an ephemeral PostgreSQL service container for a dedicated CI job without using GitHub Secrets.

## Beliefs

- `ci-workflow-has-no-postgres-or-pytest-configuration` — The only observed workflow, `.github/workflows/tests.yml`, has zero matches for `DATABASE_URL`, `postgres`, `postgresql`, or `pytest`.
- `pg-integration-tests-skip-without-database-url` — `tests/conftest.py:44-45` defines `skip_no_pg` from `DATABASE_URL`, and `tests/test_pg.py:9` applies it at module scope.
- `pg-api-fixture-requires-database-url` — `tests/conftest.py:52` skips `pg_api` when `DATABASE_URL` is unset, and line 56 uses that variable as the `PgApi` conninfo.
- `pg-tests-require-psycopg-extra` — `reasons/pg.py` `_require_psycopg()` raises `ImportError` when `psycopg` is absent, and `PgApi.__init__` calls it at lines 104-105.
- `database-url-is-used-only-by-tests-in-observed-code` — Application CLI code reads `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID`, while `DATABASE_URL` appears only in `tests/conftest.py` and `tests/test_pg.py:543`.
