---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Grep `pytest.mark.pg` to see which test modules gate on `DATABASE_URL` and validate the marker/fixture pattern.

# Auditing `pytest.mark.pg` and the `DATABASE_URL` gating pattern

## What the grep actually returned (and why you can't trust it)

The terminal report shows:

- `find_pg_marker_usages` → **0 matches** for `pytest\.mark\.pg`
- `find_database_url_gating` → **0 matches** for `DATABASE_URL`

But the file contents returned alongside them contradict both results:

- `tests/test_pg.py:10` literally contains `pytestmark = [pytest.mark.pg, skip_no_pg]`.
- `tests/conftest.py` contains `DATABASE_URL` at least four times (lines 9–10 in the marker description, 45, 49, and 55).

So the grep results are **inconsistent with the files that were read**. Possibilities: the grep was scoped to `reasons/` rather than `tests/`, hidden/binary filtering swallowed `tests/`, or the pattern was applied through a `pytest -k` style filter. Regardless, **do not rely on those counts to conclude "nobody uses the marker."** The authoritative evidence is the file contents below.

## The gating pattern, end to end

The marker and the fixture are deliberately layered across two files. There are three independent gates, and they're redundant by design.

### 1. Marker registration — `tests/conftest.py:9-10`

```python
def pytest_configure(config):
    config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
```

`pytest_configure` is the canonical place to register custom markers. This is why the suite doesn't emit `PytestUnknownMarkWarning` for `pg`. Note that `pyproject.toml` declares `[tool.pytest.ini_options]` with only `testpaths = ["tests"]` (line 33–35) — **no `strict-markers` and no marker list in config**. So the `addinivalue_line` call here is the *only* thing legitimizing the marker.

### 2. Shared skip predicate — `tests/conftest.py:45-46`

```python
pg_available = bool(os.environ.get("DATABASE_URL"))
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

This is evaluated **at conftest import time**, i.e. during collection. That's fine for the normal shell-driven workflow (`DATABASE_URL=... pytest`), but it means:
- Patching `os.environ["DATABASE_URL"]` inside a test will *not* flip this predicate.
- Any subtests that try to `patch.dict` the env (like `test_pg_dispatch.py` does for `REASONS_PG_CONNINFO`) would be misled if they used `DATABASE_URL` the same way. Fortunately `test_pg_dispatch.py` does not use `DATABASE_URL`; it uses `REASONS_PG_CONNINFO`.

### 3. The fixture's own runtime skip — `tests/conftest.py` (`pg_api`, ~line 49+)

```python
@pytest.fixture
def pg_api():
    if not pg_available:
        pytest.skip("DATABASE_URL not set")
    from reasons.pg import PgApi
    conninfo = os.environ["DATABASE_URL"]
    domain_id = str(uuid.uuid4())
    api = PgApi(conninfo, domain_id)
    api.init_db()
    yield api
    # rollback, then DELETE by domain_id from:
    # rms_propagation_log, rms_justifications, rms_nogoods, rms_network_meta, rms_nodes
    api.conn.commit()
    api.close()
```

Key properties:
- **Isolation via a per-test UUID** (`domain_id = str(uuid.uuid4())`). Every test gets its own logical namespace in the shared DB; cleanup deletes only rows for that UUID. This is what makes a real-Postgres suite safe to run in parallel against a shared database.
- **Teardown is defensive**: it calls `api.conn.rollback()` before the deletes, so a test whose final transaction was left open doesn't poison the cleanup.
- **Cleanup list is hard-coded**: five `rms_*` tables. Any future table keyed by `domain_id` that is not added here will silently leak rows across runs.

### 4. Module-level application — `tests/test_pg.py:7-10`

```python
from tests.conftest import skip_no_pg

pytestmark = [pytest.mark.pg, skip_no_pg]
```

`pytestmark` applies both marks to **every** test in the module. So for `tests/test_pg.py`:
- Every test carries the `pg` marker (`pytest -m pg` selects the whole module, `pytest -m "not pg"` excludes it).
- Every test inherits `skip_no_pg`, so when `DATABASE_URL` is unset they are **skipped** rather than fail.
- And every test also requests `pg_api`, whose own `pytest.skip` is a third guard.

**Validate the pattern:** the triple-layer is redundant but harmless. The practical consequence is that `pg_api`'s internal skip is dead code whenever the module's `skip_no_pg` fires first — pytest will short-circuit at the mark and never instantiate the fixture. Both skips point at the same reason string, so behavior is consistent. If someone later removes `pytestmark` from a module but keeps using `pg_api`, the fixture skip still saves them. That's the point of the redundancy.

## Which test modules gate on `DATABASE_URL` (from what's visible)

| File | Gates on `DATABASE_URL`? | How |
|---|---|---|
| `tests/test_pg.py` | ✅ Yes | `pytestmark = [pytest.mark.pg, skip_no_pg]` (line 10) + `pg_api` fixture |
| `tests/test_pg_dispatch.py` | ❌ No | Mocks `reasons.pg.PgApi` via `patch(...)`; uses `postgresql://...` strings only as opaque conninfo args. Tests `REASONS_PG_CONNINFO` / `REASONS_PROJECT_ID` env fallback, not `DATABASE_URL` |

That distinction matters: `test_pg_dispatch.py` exercises `_pg_dispatch`, `_backend_kwargs`, and `_require_sqlite` purely as **unit tests** against mocks. It runs green with no Postgres and no `DATABASE_URL`, which is why it doesn't need the marker. If you add a module that spins up a real connection, it must adopt `pytestmark = [pytest.mark.pg, skip_no_pg]` (or import `pg_api`), otherwise it will fail rather than skip on a dev box without Postgres.

## What's missing to complete the audit

The observations are insufficient for the stated question ("which test modules gate on `DATABASE_URL`"):

1. **`tests/test_pg.py` is 1335 lines but only the first 200 were returned.** The `pytestmark` at line 10 covers the module, so this is not a correctness gap here — but the file body can't be audited for stray per-test `@pytest.mark.pg` decorators or `pg_api` usage.
2. **No directory listing of `tests/`.** Other modules could import `skip_no_pg` from `tests.conftest`, use `pg_api`, or define their own marker. The broken `DATABASE_URL` grep can't rule that out.
3. **No working grep.** Both `find_pg_marker_usages` and `find_database_url_gating` returned zero despite literal matches in `test_pg.py` and `conftest.py`. Re-run explicitly against `tests/` (e.g. `rg 'pytest\.mark\.pg|DATABASE_URL' tests/`) to get the true usage map.
4. **No CI config.** Whether `DATABASE_URL` is actually injected in CI determines whether these tests skip in practice or always run; that's the difference between "gated suite" and "always-on suite."

## Topics to Explore

- [file] `tests/test_pg.py` — Full 1335-line module: confirm `pytestmark` at line 10 remains the only `pg` marker and that no test overrides the skip.
- [file] `tests/test_pg_dispatch.py` — Verify the mock-vs-real boundary: `patch("reasons.pg.PgApi")` vs `pg_api`, and how `REASONS_PG_CONNINFO` differs from `DATABASE_URL`.
- [function] `tests/conftest.py:pg_api` — Trace `init_db`, teardown `DELETE ... WHERE domain_id = %s`, and the hard-coded table list for leak risk.
- [repo] `ci-workflow-database-url` — Where (and whether) CI sets `DATABASE_URL`, since `pg_available` is frozen at conftest import time.
- [general] `pytest-marker-registration` — Compare `pytest_configure` + `addinivalue_line` in `conftest.py` against `[tool.pytest.ini_options]` in `pyproject.toml`; note the absence of `strict-markers`.

## Beliefs

- `pg-marker-requires-manual-registration` — The `pg` marker is valid only because `tests/conftest.py` registers it via `pytest_configure`/`addinivalue_line`; `pyproject.toml` does not list markers or enable `strict-markers`.
- `database-url-check-is-import-time` — `pg_available = bool(os.environ.get("DATABASE_URL"))` is evaluated once at conftest import, so the `skip_no_pg` decision cannot be changed by in-test `patch.dict`.
- `pg-api-fixture-is-uuid-isolated` — `pg_api` creates a fresh `uuid4()` `domain_id` per test and deletes only rows for that UUID across `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes`.
- `test-pg-gates-via-module-level-pytestmark` — `tests/test_pg.py:10` applies both `pytest.mark.pg` and `skip_no_pg` to every test in the module, before `pg_api`'s own `pytest.skip` can run.
- `test-pg-dispatch-does-not-require-database-url` — `tests/test_pg_dispatch.py` uses `patch("reasons.pg.PgApi")` and tests `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID`, so it runs without a live Postgres or `DATABASE_URL`.
- `pg-marker-grep-contradicts-file-contents` — The reported zero-match greps for `pytest.mark.pg` and `DATABASE_URL` are inconsistent with matches present in `tests/test_pg.py:10` and `tests/conftest.py`, so the grep scope must be re-checked.
