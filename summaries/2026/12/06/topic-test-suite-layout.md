---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Confirms where new tests belong and how pytest/unittest is configured.

# Test Location & pytest Configuration

## Where new tests belong

All tests live in the top-level `tests/` directory. This is declared explicitly in `pyproject.toml` via `[tool.pytest.ini_options] testpaths = ["tests"]` (the block is at the end of the 35-line file, immediately after `[tool.setuptools]`). Because `testpaths` is set, running bare `pytest` from the repo root discovers **only** files under `tests/` — there is no need to pass a path.

Naming follows default pytest discovery, since the config defines **no** `python_files`, `python_functions`, or `testpaths` overrides beyond the directory. So new files should be named `test_<feature>.py` and test functions `test_<behavior>()`. Existing examples listed in `CLAUDE.md`'s Project Structure (`tests/test_network.py`, `tests/test_storage.py`, `tests/test_backtracking.py`, `tests/test_dialectical.py`, etc.) follow agree-on-one-file-per-feature convention — new tests are expected to be added as a new `test_<feature>.py` module (or appended to a related one), **not** inline in `reasons/`.

`CONTRIBUTING.md` restates this directly:

> "Tests live in `tests/`. The project uses pytest with no additional plugins beyond pytest-cov."

## How pytest is configured

There is exactly one pytest config file: `[tool.pytest.ini_options]` in `pyproject.toml`.

- **`testpaths = ["tests"]`** — limits collection to `tests/`.
- No `addopts` — no default flags (no `-v`, no `--cov`) are forced by config.
- No `python_files` / `python_functions` / `python_classes` — pytest defaults apply.
- No `markers` list in the ini; instead the custom `pg` marker is registered programmatically in `tests/conftest.py:9` inside `pytest_configure(config)`:

  ```python
  config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
  ```

  This prevents `PytestUnknownMarkWarning` for `@pytest.mark.pg`-tagged tests.

**Test dependency groups** (in `pyproject.toml`): `test = ["pytest", "pytest-cov", "pyyaml"]`, plus `test-pg` which adds `psycopg[binary]>=3.1` for PostgreSQL tests. `pytest-cov` is installed, but no `addopts = --cov` is configured — coverage must be requested explicitly (e.g., `pytest --cov=reasons`) if desired.

## Shared fixtures (`tests/conftest.py`)

- `config.addinivalue_line("markers", "pg: ...")` at **line 9** — registers the `pg` marker.
- `pg_available = bool(os.environ.get("DATABASE_URL"))` at **line 13** — feature gate for DB tests.
- `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")` at **line 14** — reusable skip marker postgres tests should apply.
- `pg_api` fixture at **line 17** — yields a live `PgApi` with a fresh UUID `domain_id`; skips when `DATABASE_URL` is absent; cleans up `rms_*` rows in `finally` after yield.

New tests that touch Postgres should either accept the `pg_api` fixture or apply `skip_no_pg`, so they run in the `test-pg` CI job when `DATABASE_URL` is set and skip cleanly otherwise.

## How the suite is run

Two equivalent invocation paths exist:

- **Local, per `CONTRIBUTING.md`:** `pip install -e ".[test]"` then `pytest`.
- **uv-based, per `CLAUDE.md:86` and CI (`.github/workflows/tests.yml:26`):**
  ```bash
  uv run --extra test pytest tests/ -v
  ```
  This is the command the GitHub Actions workflow actually executes on every push, so it is the canonical way to match CI. `CLAUDE.md` notes the suite is "211 tests covering all features."

`.gitignore:6` excludes `.pytest_cache/`, confirming normal pytest usage locally.

## Role of `unittest`

`unittest` is **not** used for test structure — there is no `unittest.TestCase`, no `python -m unittest`, and no unittest config anywhere in the grep results. The single occurrence is `tests/test_ask.py:7`:

```python
from unittest.mock import patch
```

i.e., `unittest.mock.patch` is used as a mocking utility inside ordinary pytest functions. All test classes/functions and fixtures are pytest-native (`import pytest`, `@pytest.fixture`, `pytest.raises`).

## What's missing / worth confirming

- Exact line numbers inside `pyproject.toml` for each ini key weren't individually isolated (only the full 35-line content), but the `[tool.pytest.ini_options]` block is definitively the final section.
- The grep pattern didn't target `@pytest.mark.pg` specifically, so I can't confirm from the observations which test files actually apply the `pg` marker — worth grepping `pytest.mark.pg` to see DB-test coverage.
- There is no `pytest.ini`, `tox.ini`, or `setup.cfg` in the observations; if any of those exist, they weren't shown. Based on the evidence, `pyproject.toml` is the single source of pytest config.

## Topics to Explore

- [file] `pyproject.toml` — Single source of pytest config (`testpaths`, marker/dependency groups); confirm exact line numbers of the `[tool.pytest.ini_options]` block and dependency groups.
- [file] `tests/conftest.py` — Shared fixtures and the `pg_api`/`skip_no_pg` pattern new DB tests should reuse.
- [file] `.github/workflows/tests.yml` — The canonical CI test command and how the `test`/`test-pg` extras are wired into the workflow.
- [general] `pg-test-marking-convention` — Grep `pytest.mark.pg` to see which test modules gate on `DATABASE_URL` and validate the marker/fixture pattern.
- [general] `test-suite-inventory` — Enumerate `tests/test_*.py` to understand the one-file-per-feature layout and where a new feature's tests should land.

## Beliefs

- `pytest-discovery-scoped-to-tests-dir` — `pyproject.toml` sets `[tool.pytest.ini_options] testpaths = ["tests"]`, so bare `pytest` collects only files under `tests/`.
- `pytest-config-has-no-addopts` — The `[tool.pytest.ini_options]` block contains no `addopts`, so no verbose or coverage flags are applied by default; `pytest-cov` must be invoked explicitly.
- `pg-marker-registered-in-conftest` — The `pg` marker is registered programmatically in `tests/conftest.py:9` via `pytest_configure`, not via a `markers` list in `pyproject.toml`.
- `pg-tests-skip-without-database-url` — `tests/conftest.py:13-14` makes `skip_no_pg` skip PostgreSQL tests whenever `DATABASE_URL` is unset.
- `unittest-usage-limited-to-mock` — The only `unittest` import in the observations is `from unittest.mock import patch` at `tests/test_ask.py:7`; no `unittest.TestCase` structure is used.
- `ci-requires-test-extra` — `.github/workflows/tests.yml:26` runs `uv run --extra test pytest tests/ -v`, so the `test` optional-dependency group (pytest, pytest-cov, pyyaml) is a CI prerequisite.
