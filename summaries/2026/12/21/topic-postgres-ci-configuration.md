---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Determine whether CI sets `DATABASE_URL`, installs `psycopg`, and actually runs `-m pg`.

# Does CI actually exercise the PostgreSQL backend?

**Verdict: 1 of 3 confirmed.** CI definitively sets `DATABASE_URL` (`.github/workflows/tests.yml:56`). Whether it installs `psycopg` and whether it runs `-m pg` **cannot be determined from these observations** — the workflow's install and run steps were never captured. Here's the evidence chain.

## The probe missed the workflow body

The "likely CI workflow" read targeted `.github/workflows/ci.yml`, which doesn't exist — the directory listing shows the repo's **only** workflow is `.github/workflows/tests.yml`. Everything we know about `tests.yml` comes from two greps: one positive hit (line 56) and one negative result (no `psycopg` matches). We have line-level snippets and negative space, but not the actual steps.

## 1. Does CI set `DATABASE_URL`? — **Yes**

`tests.yml:56`:

```yaml
DATABASE_URL: postgresql://test:test@localhost:5432/test_reasons
```

This is the only occurrence in the workflow. Two implications:

- The `localhost:5432` host strongly suggests a GitHub Actions `services:` Postgres container, but that block isn't in the observations — that's inference, not fact.
- This env var is the **master switch** for pg tests. `tests/conftest.py:44-45` computes `pg_available = bool(os.environ.get("DATABASE_URL"))` and derives `skip_no_pg` from it; line 52 has a fixture-level `pytest.skip("DATABASE_URL not set")`. So with line 56 active in the test step's environment, pg tests **run** — they are not skipped.

## 2. Does CI install `psycopg`? — **Cannot confirm; the design implies it must**

Negative-space evidence: the `psycopg` grep matched only `reasons/pg.py` and `pyproject.toml` — **zero hits in `tests.yml`**. So the workflow never names psycopg literally. If it installs psycopg, it's via an extra — `pip install ".[pg]"` or `".[test-pg]"` (`pyproject.toml:16-17`) — strings the grep wouldn't catch. Note the plain `test` extra (`pyproject.toml:15`: `["pytest", "pytest-cov", "pyyaml"]`) **omits psycopg**, so `pip install ".[test]"` alone would leave pg tests broken.

Why it *must* be installed for a green build: conftest's skip gate keys **only** on `DATABASE_URL` — there is no psycopg-availability check anywhere in `tests/` (the grep confirms zero conftest hits). Meanwhile `reasons/pg.py` hard-guards: `PgApi.__init__` calls `_require_psycopg()` (line 105), which raises `ImportError` if the module-level try/except import (lines 16-19) failed. So "DATABASE_URL set but psycopg missing" produces a **hard test error, not a skip**. Either CI installs an extra containing psycopg, or the pg job is red — the observations can't distinguish.

## 3. Does CI actually run `-m pg`? — **Cannot confirm; disambiguate the flag first**

- **`python -m reasons.pg` (module-as-script): effectively ruled out.** The `python -m` grep found only `CONTRIBUTING.md:11` (`python -m venv .venv`) — no hits in `tests.yml` at all. And `reasons/pg.py` is a library module (`PgApi` class, no `__main__` guard in the visible 300 lines); pyproject's console scripts are only `reasons` and `reasons-mcp`.
- **`pytest -m pg` (marker selection): almost certainly the intent — but invisible to the probes.** `conftest.py:10` registers the marker: `pg: requires PostgreSQL (set DATABASE_URL)`. However, the `python -m` grep was the wrong probe: it would never match a bare `pytest -m pg` or `pytest` command.

What we *can* say: pyproject's `[tool.pytest.ini_options]` sets `testpaths = ["tests"]`, so even a plain `pytest` collects `tests/test_pg.py` — and given `DATABASE_URL` is exported, those tests execute rather than skip. Whether CI explicitly passes `-m pg` is unknown.

## What's missing

1. Full `.github/workflows/tests.yml` — especially the `services:` block, the `pip install` line, and the test-run command.
2. The scope of line 56's `DATABASE_URL` (step-level `env:` vs. job/workflow level) — this determines whether the test step actually sees it.
3. `tests/test_pg.py`'s marker wiring (e.g., module-level `pytestmark`) to confirm how `pg` and `skip_no_pg` are applied.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The single file that answers both open questions: the Postgres `services:` container implied by the localhost:5432 URL, the pip install line (which extras), and the exact pytest invocation.
- [file] `tests/conftest.py` — The full marker/fixture machinery around lines 44-56: how `skip_no_pg` is applied, what the fixture at line 52 guards, and confirmation there's no psycopg-based check.
- [function] `reasons/pg.py:_require_psycopg` — The ImportError guard (lines 90-95) and its call site in `PgApi.__init__` (line 105); defines the failure mode when `DATABASE_URL` is set but psycopg isn't installed.
- [file] `tests/test_pg.py` — How the `pg` marker and skip decorators are attached, and what a CI run without psycopg would look like (collection success vs. runtime failure).
- [general] `pytest-m-vs-python-m` — The two meanings of "-m": `pytest -m pg` selects by the marker registered at conftest.py:10, while `python -m reasons.pg` would run the module as a script (which pg.py has no `__main__` support for). The greps rule out the latter but not the former.

## Beliefs

- `ci-workflow-sets-database-url` — The repo's sole workflow, `.github/workflows/tests.yml`, sets `DATABASE_URL: postgresql://test:test@localhost:5432/test_reasons` at line 56.
- `pg-tests-require-database-url` — `tests/conftest.py` gates pg tests solely on the `DATABASE_URL` env var (lines 44-45, 52); it never checks whether psycopg is importable.
- `pgapi-requires-psycopg` — `reasons/pg.py:PgApi.__init__` calls `_require_psycopg()` (line 105), raising `ImportError` when psycopg is absent (lines 90-95), so a missing install turns pg tests into hard failures rather than skips.
- `pg-support-requires-extra-install` — psycopg is excluded from core dependencies (`dependencies = []` in pyproject.toml); it is available only via the `pg` (line 16) or `test-pg` (line 17) extras, and the `test` extra (line 15) omits it.
- `default-pytest-run-includes-pg-tests` — With `testpaths = ["tests"]` in pyproject.toml, even a bare `pytest` invocation collects `tests/test_pg.py`; those tests skip only when `DATABASE_URL` is absent from the test step's environment.
