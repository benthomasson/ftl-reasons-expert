---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Understand how `PgApi` tests are set up, skipped, or isolated in this repo.

## How `PgApi` tests are set up, skipped, and isolated

The `PgApi` class lives in `reasons/pg.py:98`. Its test coverage is split across two files with **two very different strategies**: real-database integration tests and mock-based dispatch tests. The wiring lives in `tests/conftest.py`.

### 1. Skip mechanism (env-var gate)

`tests/conftest.py` defines the entire skip policy at module import time:

- **Marker registration** (lines 4-6): `pytest_configure` registers a `pg` marker (`"requires PostgreSQL (set DATABASE_URL)"`), so `-m pg` / `-m "not pg"` works and pytest won't warn about unknown marks.
- **Availability check** (line 9): `pg_available = bool(os.environ.get("DATABASE_URL"))` — the *only* signal that Postgres is available. There is no connection probe, no driver check, no fixture-scoped test.
- **Skip marker** (line 10): `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")`.

`tests/test_pg.py` applies this to the whole module at line 10:

```python
pytestmark = [pytest.mark.pg, skip_no_pg]
```

So every test class/function in that 1,313-line file (`TestAddNode`, `TestRefIntegrity`, `TestRetractNode`, `TestAssertNode`, `TestPropagation`, and the rest beyond line 200) is **skipped automatically** when `DATABASE_URL` is unset, and **tagged with `pg`** for selective running.

### 2. Setup & per-test isolation via the `pg_api` fixture

`tests/conftest.py` (lines 13-40) defines the fixture that all of `test_pg.py` uses:

1. **Guard**: `if not pg_available: pytest.skip("DATABASE_URL not set")` — a second belt-and-suspenders skip for direct fixture use.
2. **Lazy import**: `from reasons.pg import PgApi` happens *inside* the fixture, so test collection never imports `psycopg`.
3. **Unique domain per test**: `domain_id = str(uuid.uuid4())` — every test gets its own `domain_id`, which is the primary isolation key (see the `PRIMARY KEY (id, domain_id)` in `reasons/pg.py`'s `SCHEMA`, lines ~28-46). Tests never collide even against a shared database.
4. **Schema bootstrap**: `api.init_db()` runs before yield (the method isn't in the excerpted 120 lines of `pg.py`, but this is where `SCHEMA`/`INDEXES` get applied per fixture).
5. **Deterministic cleanup** (lines 36-40): after yield, the fixture:
   - calls `api.conn.rollback()` first — cleaning up any aborted transaction a failing test left behind,
   - `DELETE FROM <table> WHERE domain_id = %s` for `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, `rms_nodes`,
   - commits, then `api.close()`.

This means tests are isolated **by domain_id**, not by database or schema — they share one `DATABASE_URL` and one schema, but each test owns a UUID namespace that is fully torn down.

### 3. The mock-based tests: `tests/test_pg_dispatch.py`

This 573-line file deliberately does **not** import `skip_no_pg` and does **not** set a `pytestmark`. Instead it isolates `PgApi` by mocking it:

- **`TestPgDispatch`** patches `reasons.pg.PgApi` with `unittest.mock.MagicMock`, wires `__enter__`/`__exit__` (matching `PgApi.__enter__`/`__exit__` at `reasons/pg.py:~118`), and asserts the dispatch layer passes kwargs through — e.g. `test_dispatch_passes_kwargs` checks `mock_pg.show_node.assert_called_once_with(node_id="a")`. No real connection is ever opened.
- **`TestBackendKwargs` / `TestRequireSqlite`** isolate the *configuration* surface instead: `patch.dict("os.environ", ..., clear=True)` strips `REASONS_PG_CONNINFO` / `REASONS_PROJECT_ID` so env-var resolution is hermetic; `test_pg_set_exits` / `test_env_pg_exits` assert `SystemExit` when `_require_sqlite` sees any PG config.
- **`TestExportMarkdownPgPath`** patches `reasons.api.export_network` to return a canned `EXPORT_DATA` dict — exercising the PG branch of `export_markdown` with zero database involvement.

So dispatch/config/markdown paths run **always**, on any machine, and the only thing they require is that `psycopg` be importable enough for `reasons.pg` to be imported as a patch target (see caveat below).

### 4. Caveats and gaps in the setup

- **Grep inconsistency**: `grep_pg_skip_marks` and `grep_pg_fixtures` both returned 0 matches, yet `tests/conftest.py` clearly contains `skipif`, `pg_api`, `DATABASE_URL`, and `pytest.mark.pg`. The grep output is almost certainly scoped to a directory that excludes `tests/` (or the pattern was applied to non-test paths). Treat the `read_*` observations as authoritative.
- **`DATABASE_URL` is the only skip signal, not `psycopg`**. `PgApi.__init__` calls `_require_psycopg()` (`reasons/pg.py:~99-105`), which raises `ImportError` if `psycopg is None`. If someone sets `DATABASE_URL` but hasn't installed `psycopg`, the `pg_api` fixture will *error* rather than skip. That's a real risk in CI if the env var is inherited from a parent shell.
- **`init_db()` runs per test**, not per session. With `CREATE TABLE IF NOT EXISTS` it's idempotent but adds DDL overhead (and potential lock contention) under parallel test runners like `pytest-xdist`. There's no `conftest`-level session fixture hoisting `init_db`.
- **No autouse cleanup guard**: if the fixture's `yield` raises before yield (e.g. `PgApi.__init__` succeeds but `init_db()` fails), the teardown path isn't executed — residual rows could accumulate for that `domain_id`.

### Summary table

| File | Runs without `DATABASE_URL`? | Uses real DB? | Isolation mechanism |
|---|---|---|---|
| `tests/test_pg.py` | No — module-level `skipif` | Yes | `pg_api` fixture + per-test UUID `domain_id` + targeted `DELETE` |
| `tests/test_pg_dispatch.py` | Yes (env-var tests use `patch.dict(clear=True)`) | No | `MagicMock` around `reasons.pg.PgApi`; patched `reasons.api.export_network` |

## Topics to Explore

- [file] `tests/conftest.py` — The whole skip/fixture policy lives here; confirm the `DATABASE_URL`-only gate and consider adding a `psycopg` availability check
- [function] `reasons/pg.py:PgApi.init_db` — Not shown in the 120-line excerpt; verify whether schema creation is idempotent and safe for parallel runs
- [function] `reasons/pg.py:_require_psycopg` — The ImportError path that fires when `psycopg` is missing; determines whether `DATABASE_URL`-set-but-driver-missing becomes a skip or an error
- [file] `tests/test_pg_dispatch.py` — Full 573 lines; check for any test beyond the excerpted 200 that accidentally hits the real DB
- [general] `pytest-xdist-parallel-pg-compatibility` — How per-test UUID domains behave under parallel workers; whether `init_db()` DDL causes lock contention

## Beliefs

- `pg-test-skip-requires-database-url` — Every test in `tests/test_pg.py` is skipped unless `DATABASE_URL` is set, gated by `skip_no_pg` in `tests/test_pg.py:10`.
- `pg-fixture-isolates-by-domain-id` — The `pg_api` fixture isolates each test by generating a fresh `uuid.uuid4()` `domain_id` and deleting rows filtered by that ID on teardown.
- `pg-dispatch-tests-do-not-use-real-database` — `tests/test_pg_dispatch.py` never opens a real connection; it mocks `reasons.pg.PgApi` and `reasons.api.export_network`.
- `pg-api-requires-psycopg` — `PgApi.__init__` calls `_require_psycopg()`, which raises `ImportError` if `psycopg` is not installed, independent of whether `DATABASE_URL` is set.
- `pg-fixture-rolls-back-before-cleanup` — The fixture executes `api.conn.rollback()` before issuing `DELETE` statements so a test that left an aborted transaction still tears down cleanly.
- `pg-marker-registered-in-conftest` — The `pg` marker is registered via `pytest_configure` in `tests/conftest.py`, enabling `-m pg` / `-m "not pg"` selection.
