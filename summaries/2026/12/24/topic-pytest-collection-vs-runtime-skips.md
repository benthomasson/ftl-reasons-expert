---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Clarifies why collected items can still be skipped during a full test run.

# Why Collected Items Can Still Be Skipped During a Full Run

**Short version:** In pytest, *collection* and *execution* are separate phases. Collection only discovers items — it does not validate the environment. All of the skip logic in this repo lives in `tests/conftest.py` and fires **after** collection, either when pytest evaluates a `skipif` marker during item setup, or when a fixture raises `Skipped`. Since `pyproject.toml` sets `testpaths = ["tests"]` with no `addopts` filtering (`pyproject.toml:33–34`), a bare `pytest` collects *everything* — including the PostgreSQL-dependent tests — and then skips them at runtime if `DATABASE_URL` is unset.

## Mechanism 1: A `skipif` marker frozen at conftest import time

`tests/conftest.py:44–45`:

```python
pg_available = bool(os.environ.get("DATABASE_URL"))
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

Two subtleties:

- The condition `not pg_available` is a **plain bool, not a string or callable**. It is evaluated exactly once — when `conftest.py` is imported, which happens during collection. The resulting `True`/`False` is baked into the marker for the entire session.
- A test decorated with `@skip_no_pg` is collected like any other (it appears in `pytest --collect-only`). The skip only materializes later, when pytest evaluates the marker during the item's **setup phase** and raises `Skipped`.

## Mechanism 2: A runtime `pytest.skip()` inside the `pg_api` fixture

`tests/conftest.py:48–54`:

```python
@pytest.fixture
def pg_api():
    if not pg_available:
        pytest.skip("DATABASE_URL not set")
    from reasons.pg import PgApi
    ...
```

Fixtures execute at setup time — after collection. Any test requesting `pg_api` is collected normally; when its setup begins, the fixture calls `pytest.skip(...)`, which raises `Skipped` and marks the item skipped **before the test body ever runs**.

Note the ordering: the skip guard *precedes* `from reasons.pg import PgApi`. That deferred import is why collection never touches `reasons.pg` or psycopg — even a bare environment collects the full inventory. Consequence: if `DATABASE_URL` *is* set but psycopg isn't installed, the fixture raises `ImportError` at setup → the test **errors** rather than skips. The skip path only covers the missing-env-var case.

## Why the suite is designed this way

The dependency groups in `pyproject.toml:14–17` explain the intent:

- `test = ["pytest", "pytest-cov", "pyyaml"]` — **no psycopg**
- `test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]`

A developer installing only `[test]` can never run the PG tests. The conftest makes that graceful: a full run still collects everything, keeps test counts stable, exits cleanly (skips don't affect exit status), and reports "DATABASE_URL not set" as the reason (visible with `-rs`).

`pytest_configure` at `tests/conftest.py:9–10` registers the companion marker `pg: requires PostgreSQL (set DATABASE_URL)`. That registration is **metadata only** — it suppresses unknown-mark warnings and enables selection (`-m pg` / `-m "not pg"`). Selection is a *different* mechanism from skipping: deselection removes items from the run entirely; skipping keeps them in the plan with a SKIPPED outcome. This repo deliberately skips rather than deselects, so a bare `pytest` is always "the full suite," conditioned on the environment.

For contrast, `pytest_sessionfinish` (`tests/conftest.py:30–41`) shows the other way this conftest alters outcomes: it force-fails the run (`ExitCode.TESTS_FAILED`) if tests pollute the repository root. Skips, by contrast, never change the exit status — the conftest treats "no database available" as benign but "wrote into the checkout" as a failure.

## What the observations don't establish

- All three greps (`skip`, `skipif|importorskip|pytest.mark.skip`, `getenv|environ`) returned **zero matches**, yet `tests/conftest.py` contains all of those strings — so the greps were evidently scoped to targets not shown in the output, or mis-scoped.
- **No test files were read.** We can see the skip *mechanisms* but not their *usage sites*: which tests apply `@skip_no_pg` versus request `pg_api` versus only carry `@pytest.mark.pg`, and whether tests for other optional extras (cluster, mcp, llm) use their own guards such as `pytest.importorskip`. The contents of `tests/` are needed to verify this end-to-end.

## Topics to Explore

- [repo] `tests/` — The test modules themselves weren't observed; find which tests apply `@skip_no_pg`, request the `pg_api` fixture, or carry `@pytest.mark.pg` to confirm where the skip mechanisms are actually consumed.
- [function] `tests/conftest.py:pg_api` — The full fixture lifecycle: skip guard, lazy `PgApi` import, `init_db`, and the yield-teardown that rolls back and deletes rows scoped to a unique `domain_id`.
- [file] `reasons/pg.py` — The module imported only at fixture runtime; check whether importing it requires psycopg immediately, which determines whether a set `DATABASE_URL` without psycopg yields a setup error rather than a skip.
- [general] `pytest-runtest-protocol` — How pytest's setup/call/teardown phases intercept `Skipped`, and how a skip differs from xfail, deselection via `-m`, and a collection error.
- [general] `ci-database-provisioning` — How CI is expected to set `DATABASE_URL` (e.g., a Postgres service container) so the PG tests run instead of skip; nothing in these observations shows it.

## Beliefs

- `pg-skip-condition-frozen-at-conftest-import` — `pg_available` in `tests/conftest.py` is evaluated once at module import, so the skip decision is identical for every test in a session and cannot change mid-run.
- `pg-api-fixture-skips-before-psycopg-import` — `pg_api` skips before importing `reasons.pg`, so an environment without psycopg still collects and skips cleanly when `DATABASE_URL` is unset, but errors at setup when `DATABASE_URL` is set.
- `test-extras-omit-psycopg` — The `test` extra group in `pyproject.toml` does not install psycopg; only the `pg` and `test-pg` groups do, so a base test install can never execute the PostgreSQL tests.
- `full-run-collects-entire-tests-directory` — With `testpaths = ["tests"]` and no `addopts` filtering, a bare `pytest` run collects every test item, and PostgreSQL-dependent items are skipped at runtime rather than excluded at collection.
- `pg-marker-is-selection-metadata-only` — The `pg` marker registered in `pytest_configure` suppresses unknown-mark warnings and enables `-m` selection but does not itself cause any test to skip.
