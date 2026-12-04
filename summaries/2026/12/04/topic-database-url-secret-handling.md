---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Determine whether `DATABASE_URL` is supplied as a CI secret, a local opt-in variable, or both.

## Determination

Based on the available evidence, `DATABASE_URL` is a **local opt-in variable**, not a checked-in CI secret.

- The only CI workflow is `.github/workflows/tests.yml`, and `search_database_url_in_workflows` found **0 matches** for `DATABASE_URL`. There is no evidence in the workflow that CI maps a secret such as `${{ secrets.DATABASE_URL }}` into the test environment.
- `tests/conftest.py` explicitly treats `DATABASE_URL` as an environment-based opt-in:
  - line 9 documents the marker as `"pg: requires PostgreSQL (set DATABASE_URL)"`.
  - line 12 sets `pg_available = bool(os.environ.get("DATABASE_URL"))`.
  - lines 19–20 skip the `pg_api` fixture when it is not set.
  - line 24 reads the actual connection string via `os.environ["DATABASE_URL"]`.
- `pyproject.toml` also treats PostgreSQL support as optional via the `pg` and `test-pg` extras around lines 14–16, rather than as a default test requirement.

So the conclusion is: **local opt-in only, not both**. If `DATABASE_URL` is not exported locally, PostgreSQL tests are skipped. If CI were meant to run them, the workflow would need to inject `DATABASE_URL` via an `env` block or equivalent; the observations show no such reference.

Two caveats:
- The full contents of `.github/workflows/tests.yml` are not shown, only the search result. A line-by-line read would be needed to prove there is no indirect injection from a reusable workflow or external setup.
- There is an inconsistency in the observations: `search_database_url_in_python` reports 0 matches, but `tests/conftest.py` clearly contains `DATABASE_URL`. I would trust the direct file read over that search result.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Verify whether any `env`, matrix, reusable workflow, or container setup injects `DATABASE_URL` indirectly.
- [function] `tests/conftest.py:pg_api` — Shows the opt-in skip behavior and cleanup path when `DATABASE_URL` is present.
- [file] `pyproject.toml` — Defines the optional `pg` and `test-pg` dependency groups required for PostgreSQL tests.
- [function] `reasons/pg.py:PgApi.__init__` — Confirms that the `DATABASE_URL` value is passed as psycopg connection info.
- [general] `database-url-ci-secret-policy` — Decide whether CI should intentionally skip PostgreSQL tests or inject `DATABASE_URL` from GitHub Secrets.

## Beliefs

- `database-url-is-local-opt-in` — `tests/conftest.py` uses `os.environ.get("DATABASE_URL")` as the enablement switch for PostgreSQL tests.
- `ci-workflow-does-not-reference-database-url` — The workflow search found zero `DATABASE_URL` matches, so the checked-in CI config does not explicitly inject it.
- `missing-database-url-causes-skip` — When `DATABASE_URL` is absent, `pg_available` is false and the `pg_api` fixture skips rather than fails.
- `database-url-passes-to-psycopg-connect` — `tests/conftest.py` reads `os.environ["DATABASE_URL"]` and passes it to `PgApi`, whose constructor forwards string conninfo to `psycopg.connect`.
- `postgres-tests-require-optional-pg-extra` — `pyproject.toml` lists `psycopg[binary]>=3.1` under optional `pg` and `test-pg` dependencies, not default dependencies.
