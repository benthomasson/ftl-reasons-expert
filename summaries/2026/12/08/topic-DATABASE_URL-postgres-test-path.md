---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Understand how the PostgreSQL fixture is enabled, skipped, and used across the test suite.

## How PostgreSQL tests are enabled and skipped

PostgreSQL support is **opt-in at pytest process start** via the `DATABASE_URL` environment variable.

1. **Marker registration**
   - `tests/conftest.py:9-10` defines `pytest_configure()` and registers the `pg` marker:
     ```python
     config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
     ```
   - This only registers the marker so `-m pg` can be used cleanly; it does **not** enable or skip anything by itself.

2. **Availability detection**
   - `tests/conftest.py:44` computes:
     ```python
     pg_available = bool(os.environ.get("DATABASE_URL"))
     ```
   - `tests/conftest.py:45` creates the reusable skip decorator:
     ```python
     skip_no_pg = pytest.mark.skipif(
         not pg_available, reason="DATABASE_URL not set"
     )
     ```
   - Because `pg_available` is computed at conftest import time, `DATABASE_URL` must be set **before** pytest starts. Setting it inside a test will not update the skip marker.

3. **Module-level skip in the PostgreSQL test module**
   - `tests/test_pg.py:7` imports `skip_no_pg`.
   - `tests/test_pg.py:9` applies both the marker and skip condition to the entire module:
     ```python
     pytestmark = [pytest.mark.pg, skip_no_pg]
     ```
   - Result: if `DATABASE_URL` is not set, every test in `tests/test_pg.py` is reported as skipped before fixture setup.

4. **Fixture-level skip**
   - `tests/conftest.py:48-52` defines `pg_api` and also checks availability:
     ```python
     @pytest.fixture
     def pg_api():
         if not pg_available:
             pytest.skip("DATABASE_URL not set")
     ```
   - This is a second safety net. Even if another test module uses `pg_api` without the module-level `skip_no_pg` marker, the fixture will skip that individual test when PostgreSQL is unavailable.

5. **Package dependencies**
   - `pyproject.toml:15` defines the plain `test` extra without `psycopg`.
   - `pyproject.toml:16-17` defines `pg` and `test-pg` extras with `psycopg[binary]>=3.1`.
   - So a normal test install can run the suite with PostgreSQL tests skipped, but enabling the tests requires `psycopg` to be installed.
   - If `DATABASE_URL` is set but `psycopg` is missing, the fixture does **not** skip gracefully. It imports `PgApi` in `tests/conftest.py:54`, and `PgApi.__init__` calls `_require_psycopg()` in `reasons/pg.py:104-105`, which raises `ImportError` from `reasons/pg.py:90-95`.

## How the fixture is used

`pg_api` is the per-test gateway to the PostgreSQL backend.

- Fixture definition: `tests/conftest.py:48-70`
- It constructs `PgApi` with a fresh UUID domain:
  - `domain_id = str(uuid.uuid4())` at `tests/conftest.py:57`
  - `api = PgApi(conninfo, domain_id)` at `tests/conftest.py:58`
  - `api.init_db()` at `tests/conftest.py:59`
- It yields the API object to the test at `tests/conftest.py:61`.
- Teardown:
  - rolls back any failed transaction at `tests/conftest.py:64`
  - deletes rows for the unique `domain_id` from:
    - `rms_propagation_log`
    - `rms_justifications`
    - `rms_nogoods`
    - `rms_network_meta`
    - `rms_nodes`
    at `tests/conftest.py:65-68`
  - commits and closes at `tests/conftest.py:69-70`

This gives each test a unique tenant domain and cleans up only that domain afterward. It does not drop tables; it relies on `domain_id` isolation plus row deletion.

Example usage in `tests/test_pg.py`:
- `test_add_premise(self, pg_api)` at `tests/test_pg.py:14`
- Many tests call methods such as `pg_api.add_node(...)`, `pg_api.retract_node(...)`, `pg_api.show_node(...)`, etc.

Because `tests/test_pg.py:9` applies `skip_no_pg` at module scope, the whole file is skipped when `DATABASE_URL` is absent. When `DATABASE_URL` is present, each test receives a fresh `PgApi` fixture instance.

## Operational notes and inconsistencies

- The marker name `pg` is registered in `tests/conftest.py:9-10`, so selection such as `pytest -m pg` is valid, but the marker does not perform the skip. The skip comes from `skip_no_pg` and the `pg_api` fixture.
- `pyproject.toml:33-34` only configures `testpaths = ["tests"]`; it does not contain PostgreSQL-specific pytest options.
- The observation `find_postgres_fixture_usage_in_tests` reports zero matches for patterns like `pg_` and `DATABASE_URL`, but that is contradicted by the directly read `tests/test_pg.py`, which clearly imports `skip_no_pg` and uses `pg_api` extensively. Treat that search result as unreliable or scoped incorrectly.
- `find_postgres_in_ci_workflows` also reports zero matches. From the observations, there is no evidence that CI sets `DATABASE_URL` or starts PostgreSQL. That means PostgreSQL tests may simply be skipped in the observed CI configuration.
- The observations only include the first 200 lines of `tests/test_pg.py` and no full contents of other test modules. Therefore I cannot conclusively enumerate every module in the suite that uses `pg_api`, but the mechanism is clear from `tests/conftest.py` and `tests/test_pg.py`.

## Topics to Explore

- [file] `tests/test_pg.py` — Inspect the full module to confirm all PostgreSQL test classes and fixture usage patterns.
- [file] `tests/conftest.py` — Review the complete fixture and session hooks, including cleanup and repository-root checks.
- [file] `pyproject.toml` — Verify optional dependency groups and pytest configuration for PostgreSQL test runs.
- [function] `reasons/pg.py:PgApi.init_db` — Understand schema creation, migrations, and metadata initialization performed per fixture invocation.
- [general] `postgres-ci-configuration` — Determine whether CI sets `DATABASE_URL`, installs `psycopg`, and actually runs `-m pg`.

## Beliefs

- `postgres-tests-require-database-url` — PostgreSQL tests are skipped unless `DATABASE_URL` is set before pytest imports `tests/conftest.py`.
- `pg-marker-is-not-the-skip-mechanism` — The `pg` marker is registered for selection, while skipping is implemented by `skip_no_pg` and the `pg_api` fixture.
- `pg-fixture-uses-unique-domain-id` — Every `pg_api` fixture invocation creates a new UUID `domain_id` for test isolation.
- `pg-fixture-deletes-rows-by-domain-after-test` — Teardown rolls back, deletes rows for the test’s `domain_id` from all five PostgreSQL tables, commits, and closes the connection.
- `pg-tests-require-psycopg-when-enabled` — Setting `DATABASE_URL` without installing `psycopg` causes an `ImportError` during fixture setup rather than a skip.
