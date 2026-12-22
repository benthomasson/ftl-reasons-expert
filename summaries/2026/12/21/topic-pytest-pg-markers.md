---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Trace where `@skip_no_pg` / `@pytest.mark.pg` are actually applied across the suite to see which tests are expected to skip in the base profile

# Tracing `@skip_no_pg` / `@pytest.mark.pg` Across the Suite

## The short answer

Both markers are applied in **exactly one place** — `tests/test_pg.py:9`:

```python
pytestmark = [pytest.mark.pg, skip_no_pg]
```

`pytestmark` is a pytest convention: a module-level variable whose markers get stamped onto **every test function and class in that module**. So in the base profile (`DATABASE_URL` unset), the *entire* `test_pg.py` module is expected to report `SKIPPED` with reason `"DATABASE_URL not set"`, and **nothing else in the suite is**. Note that `@skip_no_pg` is never used as a per-test decorator anywhere — the module-level `pytestmark` is the only application.

## The skip machinery

The marker is defined at `tests/conftest.py:44–45`:

```python
pg_available = bool(os.environ.get("DATABASE_URL"))
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

Two details matter:

- `pytest.mark.skipif(cond, reason=...)` returns a reusable `MarkDecorator`, so `skip_no_pg` can be used as a decorator or dropped into `pytestmark`. Here it's only ever used the second way.
- `not pg_available` is evaluated **once, at conftest import time** (session start). The skip decision is frozen for the whole run — exporting `DATABASE_URL` mid-session changes nothing.

The literal `skip_no_pg` search is exhaustive and confirms the chain: 3 total matches — definition (`conftest.py:45`), import (`test_pg.py:7`), application (`test_pg.py:9`). No other file references it.

## `pg` is a label, not a gate

The `pg` marker is registered in `pytest_configure` (`conftest.py:9–10`) via `addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")` — that only makes it a *known* marker (no unknown-mark warnings, listed under `pytest --markers`). Meanwhile `pyproject.toml`'s `[tool.pytest.ini_options]` contains **only** `testpaths = ["tests"]` — no `addopts`, no `-m "not pg"`, no `--strict-markers`.

So the base profile is not "exclude pg tests"; pytest *collects* them and they skip themselves. The marker exists for selection (`pytest -m pg`) and documentation. All skipping behavior comes solely from the `skipif`.

## A second, independent skip path: the `pg_api` fixture

`tests/conftest.py:48–70` defines `pg_api`, which guards itself at runtime:

```python
if not pg_available:
    pytest.skip("DATABASE_URL not set")   # conftest.py:52
```

The `from reasons.pg import PgApi` import (`conftest.py:54`) is **lazy** — inside the fixture body — so collection of `test_pg.py` never needs psycopg installed. This aligns with the extras split in `pyproject.toml`: the `test` extra omits psycopg, while `pg` / `test-pg` include it. Consequence: any test *anywhere* requesting `pg_api` would also skip in the base profile, even without the module markers — but we haven't verified which tests request it (see gaps below).

## Expected base-profile behavior

- **`DATABASE_URL` unset**: every test in `test_pg.py` → `SKIPPED ("DATABASE_URL not set")`; all other modules run normally. Skips don't fail the run — the only exit-status override in the conftest is the unrelated repo-root cleanliness check in `pytest_sessionfinish` (`conftest.py:30–41`).
- **`DATABASE_URL` set**: the skipif condition is false, so `test_pg.py` runs for real — now requiring psycopg, a reachable database, and the fixture's per-`domain_id` setup/teardown against the `rms_*` tables.

## ⚠️ Two of the searches returned false negatives

- The `pytest\.mark\.pg` search reported **0 matches**, yet the literal text `pytest.mark.pg` is plainly visible at `test_pg.py:9` in the other search's output. The tool evidently matched the escaped pattern *literally* (backslashes included) rather than as a regex.
- Same for `psycopg|importorskip|PG_URI|REASONS_PG|skipif` → 0 matches, despite `skipif` appearing at `conftest.py:45` and `psycopg` in `pyproject.toml`'s extras.

Treat both zero counts as "search unavailable," not "absent." We therefore can't *independently* rule out `pytest.importorskip(...)` calls or stray `@pytest.mark.pg` decorators elsewhere — though the reliable `skip_no_pg` search plus the absence of any marker filtering in pytest config strongly indicates `test_pg.py` is the only PG-gated module.

## What the observations don't cover

- **The body of `tests/test_pg.py`** — how many tests exist, their names, and whether the blanket module-level skipif over-skips pure-logic tests that happen to live there.
- **`pg_api` usage sites** — no search for which tests request the fixture; the runtime skip could affect modules beyond `test_pg.py`.
- **CI/scripts defining the "base profile"** — no workflow files were observed; we don't know how the base run (no `DATABASE_URL`, `test` extra) vs. the pg run (`test-pg` extra, `DATABASE_URL` set) is wired.
- **Nested conftest files** — whether `tests/` subdirectories have their own conftest.py.

---

## Topics to Explore

- [file] `tests/test_pg.py` — Enumerate the tests covered by the module-level `pytestmark` and check whether any of them don't actually need a live database (potential over-skipping).
- [function] `tests/conftest.py:pg_api` — The runtime-skip fixture and its schema lifecycle (`init_db`, per-`domain_id` DELETE cleanup across the `rms_*` tables); trace every test that requests it.
- [general] `pg-marker-selection` — Check whether CI, Makefile, or docs ever invoke `pytest -m pg` / `-m "not pg"`, since pytest config itself defines no marker filtering.
- [file] `reasons/pg.py` — The `PgApi` implementation backing the fixture; confirms why its import is deferred to fixture runtime and what schema it expects.
- [general] `ci-base-profile` — Locate CI workflow files to see how the base run (no `DATABASE_URL`, `test` extra) and the pg run (`test-pg` extra with `DATABASE_URL`) are configured.

## Beliefs

- `skip-no-pg-applied-only-in-test-pg` — `skip_no_pg` has exactly one application site: the module-level `pytestmark` at `tests/test_pg.py:9`, which stamps both `pg` and the skipif onto every test in that module.
- `pg-available-frozen-at-session-start` — `pg_available` is evaluated once at conftest import from the `DATABASE_URL` env var, so the skip decision is fixed for the entire session.
- `pg-marker-carries-no-filtering` — The `pg` marker is registered in `pytest_configure` purely as a selectable label; `pyproject.toml`'s pytest config contains no `-m`/`addopts` filtering, so base-profile skipping comes solely from the `skipif` condition.
- `pg-api-fixture-skips-independently` — The `pg_api` fixture calls `pytest.skip("DATABASE_URL not set")` at runtime, so any test requesting it skips in the base profile even without module markers.
- `base-profile-needs-no-psycopg` — psycopg is imported only inside the `pg_api` fixture (via `reasons.pg`), so base-profile collection and execution require no database driver; the `test` extra omits psycopg while `pg`/`test-pg` include it.
