---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Determine whether tests are allowed to import `reasons`/`reasons_lib` and under what conditions, especially optional PostgreSQL paths.

## Direct Answer

**Yes — tests are allowed to import `reasons` and `reasons_lib`, and in fact `tests/test_pg_dispatch.py` does so at module top level.** The key is that importing the PG modules is deliberately safe even when `psycopg` / PostgreSQL is unavailable; only *using* them requires the optional dependency.

### Supporting evidence

1. **`reasons_lib` is a thin shim over `reasons`.**
   - `reasons_lib/pg.py` (3 lines) contains `from reasons.pg import *`. Importing `reasons_lib.pg` is therefore equivalent in surface area to importing `reasons.pg`. Tests may use either, and no test currently does (`test_import_patterns_reasons_reasons_lib` reports 0 matches — but see the caveat below).

2. **`reasons.pg` defers the `ImportError`.**
   - `reasons/pg.py` lines ~10–14 wrap `import psycopg` in `try/except ImportError` and set `psycopg = None` on failure.
   - `_require_psycopg()` (around line 88) is the only place that raises (`ImportError: psycopg is required for PostgreSQL support…`), and it is called from `PgApi.__init__`.
   - Net effect: `import reasons.pg` and `import reasons_lib.pg` **do not require `psycopg`**. Only `PgApi(...)` construction does.

3. **Top-level test imports are therefore safe.**
   - `tests/test_pg_dispatch.py` line 9–14:
     - `from reasons.api import (_pg_dispatch, export_markdown, import_json, ...)`
     - `from reasons.cli import _backend_kwargs, _require_sqlite`
   - These import fine with the base `test` extra, because `reasons.api._pg_dispatch` is *mocked* in the tests via `patch("reasons.pg.PgApi")`, so `_require_psycopg()` is never invoked.

4. **Real PostgreSQL paths are gated by the `pg_api` fixture.**
   - `tests/conftest.py`:
     - `pg_available = bool(os.environ.get("DATABASE_URL"))`
     - `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")`
     - Inside `pg_api`: `if not pg_available: pytest.skip("DATABASE_URL not set")`, then `from reasons.pg import PgApi` (lazy import), then `PgApi(conninfo, domain_id)`.
   - So any test that actually exercises PostgreSQL must either use the `pg_api` fixture or explicitly opt in with `@skip_no_pg`. Both will `skip` when `DATABASE_URL` is unset.

5. **The optional dependency profile separates the two worlds.**
   - `pyproject.toml` `[project.optional-dependencies]`:
     - `test = ["pytest", "pytest-cov", "pyyaml"]` — **no psycopg**.
     - `test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]` — psycopg and test tooling.
   - `CLAUDE.md` documents running the suite with `uv run --extra test pytest tests/ -v` (211 tests), i.e., the non-PG profile. That profile must not require psycopg at import time, which is exactly what `reasons/pg.py` guarantees.

### Caveat not covered by the observations

`pg_available` checks **only** `DATABASE_URL`; it does **not** verify that `psycopg` is importable. So:

- `DATABASE_URL` unset → `pg_api` skips. ✔
- `DATABASE_URL` set + psycopg installed → runs. ✔
- `DATABASE_URL` set + psycopg **missing** → the fixture's `PgApi(conninfo, domain_id)` call raises `ImportError` from `_require_psycopg()` rather than skipping. This is a hard error, not a skip. To be safe, either keep `DATABASE_URL` unset for the base `test` profile, or install `test-pg` when setting it.

### Data-quality caveats about the observations

- `test_import_patterns_reasons_reasons_lib` reports `matches: []` / `total_count: 0`, but `tests/test_pg_dispatch.py` visibly contains `from reasons.api import ...` and `from reasons.cli import ...`. The search output contradicts the file content; treat that aggregated regex result as unreliable.
- `optional_postgres_test_conditions` also reports `0` matches despite `tests/conftest.py` containing `DATABASE_URL`, `pytest.skip`, `PostgreSQL`, and `pg_available`. Same issue — the search scope/engine appears to be missing these files.
- **What would help fill in the gaps:** an explicit grep for `from reasons` / `from reasons_lib` across all `tests/*.py`, plus reading `reasons/api.py` and `reasons/cli.py` to confirm whether they import `reasons.pg` lazily or eagerly at module import time. The current observations don't show those two files.

## Topics to Explore

- [file] `tests/conftest.py` — Houses the `pg_api` fixture, `skip_no_pg` marker, and `DATABASE_URL` gate that determine whether real PostgreSQL paths run or skip
- [function] `reasons/pg.py:_require_psycopg` — The single choke point that turns a missing optional dependency into an error, called only from `PgApi.__init__`
- [file] `pyproject.toml` — Defines the `test` vs `test-pg`/`pg` extras that decide which environment (psycopg present or not) the suite runs against
- [file] `tests/test_pg_dispatch.py` — Demonstrates the mocking strategy (`patch("reasons.pg.PgApi")`) that lets PG dispatch tests run without a live database
- [general] `pytest-pg-markers` — Trace where `@skip_no_pg` / `@pytest.mark.pg` are actually applied across the suite to see which tests are expected to skip in the base profile

## Beliefs

- `pg-module-import-does-not-require-psycopg` — `reasons/pg.py` catches the `psycopg` `ImportError` at module load and defers raising to `_require_psycopg()`, so importing `reasons.pg` succeeds without psycopg installed.
- `reasons-lib-re-exports-reasons-pg` — `reasons_lib/pg.py` only performs `from reasons.pg import *`, so `reasons_lib.pg` exposes the same surface as `reasons.pg`.
- `pg-api-fixture-requires-database-url` — `tests/conftest.py:pg_api` skips unless `DATABASE_URL` is set, and otherwise constructs a real `PgApi`.
- `pg-dispatch-tests-use-mocking-not-real-pg` — `tests/test_pg_dispatch.py` patches `reasons.pg.PgApi` with a `MagicMock`, so those tests pass without a live DB or a local psycopg install.
- `pg-available-check-ignores-psycopg-installation` — `pg_available` only tests `DATABASE_URL`, so a set `DATABASE_URL` without `psycopg` produces an `ImportError`, not a skip.
- `pytest-testpaths-defaults-to-tests-dir` — `pyproject.toml` sets `testpaths = ["tests"]` with no `-m` marker filter, so PG-affected tests are collected by default and rely on runtime skip guards.
