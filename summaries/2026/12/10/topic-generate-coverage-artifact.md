---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Run `pytest --cov=reasons --cov-report=xml --cov-report=json` to create the missing machine-readable files.

## What the command does

`pytest --cov=reasons --cov-report=xml --cov-report=json` is three things combined:

| Part | Effect |
|---|---|
| `pytest` | Runs the test suite. `pyproject.toml` sets `[tool.pytest.ini_options].testpaths = ["tests"]`, so you don't need to pass `tests/` — it's collected automatically. (The README/CLAUDE/CONTRIBUTING examples still pass `tests/ -v` explicitly.) |
| `--cov=reasons` | Tells `pytest-cov` to measure line coverage for the importable package `reasons` (the package defined by `reasons/__init__.py`). |
| `--cov-report=xml` | Emits a Cobertura-style `coverage.xml` report. |
| `--cov-report=json` | Emits a `coverage.json` report. |

These reports are the "machine-readable" artifacts: `coverage.xml` (for tools like Codecov, Sonar, GitLab MR coverage widgets) and `coverage.json` (coverage.py's structured output). Both are written to the **current working directory** by default — no `:path` suffix was given.

The binary accumulation store, `.coverage`, is also created (or updated) in the cwd; it is what the report plugins read from.

## Prerequisites

`pytest-cov` is **not** a hard dependency. `pyproject.toml` declares it only under `[project.optional-dependencies]`:

```toml
test = ["pytest", "pytest-cov", "pyyaml"]
```

So in a clean environment the bare `pytest …` invocation fails with `unrecognized arguments: --cov=...`. The project-recommended way to get the extra installed is the pattern shown in `README.md` line 236 and `CLAUDE.md` line 86:

```bash
uv run --extra test pytest --cov=reasons --cov-report=xml --cov-report=json
```

(`CONTRIBUTING.md` lines 19–23 confirm "The project uses pytest with no additional plugins beyond pytest-cov.")

## Where the files land, and two traps in the repo

### Trap 1 — `tests/conftest.py` guards the repo root

`tests/conftest.py` defines a session-finish guard:

```python
_TOOL_ARTEFACTS = {".pytest_cache", "__pycache__", ".venv", "uv.lock",
                   ".coverage", "coverage.xml", "htmlcov"}   # lines 16-17

def _root_entries():
    return {name for name in os.listdir(_REPO_ROOT)
            if name not in _TOOL_ARTEFACTS and not name.startswith(".coverage.")}  # lines 20-22

def pytest_sessionfinish(session, exitstatus):
    ...
    new = sorted(_root_entries() - before)
    if new:
        # writes a red terminal line and sets exitstatus = TESTS_FAILED
```

What that means concretely:

- `coverage.xml`, `.coverage`, `htmlcov`, and anything matching `.coverage.*` are **whitelisted** — they will not fail the session.
- `coverage.json` is **not** in `_TOOL_ARTEFACTS` and does not start with `.coverage.`. If `coverage.json` did not exist before the run and the report plugin writes it before this hook runs, `pytest_sessionfinish` will flag it as a stray root entry and force the exit code to `TESTS_FAILED`. In practice `pytest-cov` typically writes reports in a `trylast` session-finish hook, so the ordering usually saves you — but the safe patterns are to write outside the repo (e.g. `--cov-report=json:build/coverage.json`) or add `coverage.json` to `_TOOL_ARTEFACTS`.

### Trap 2 — `.gitignore` only covers `.coverage`

`.gitignore` lists `.coverage` (line ~12) but **not** `coverage.xml`, `coverage.json`, `htmlcov/`, or `.coverage.*`. So after running this command the two report files will show up as untracked in `git status`. The conftest guard deliberately whitelists them, so the "not ignored" state is consistent with the "safe to leave in the tree" state — but it's worth knowing if you plan to commit after a coverage run.

### Scope note — `reasons_lib` is not measured

`--cov=reasons` covers only `reasons`. `pyproject.toml` `[tool.setuptools].packages = ["reasons", "reasons_lib"]` shows there is a second package. If the downstream tool consuming the machine-readable file needs whole-package coverage, you would need `--cov=reasons --cov=reasons_lib`.

## What the observations don't tell us

The observations do **not** identify:

- **What** is consuming the "missing machine-readable files". The CI search `coverage|cov-report|pytest` returned zero matches, and the only workflow `.github/workflows/tests.yml` was listed but not read. So it's unclear whether these files are meant for CI, a PR-review bot, or a local dashboard.
- Whether `coverage.xml` / `coverage.json` already exist in the repo root (which would affect the conftest guard described above).
- Whether `pytest-cov` is currently installed in the user's environment.

If the goal is "make CI/another tool stop complaining about missing reports", reading `.github/workflows/tests.yml` next would settle whether those files are actually consumed.

## Topics to Explore

- [file] `pyproject.toml` — Defines the `test` extra (`pytest-cov`) and `testpaths` that shape this invocation
- [file] `tests/conftest.py` — Contains the `_TOOL_ARTEFACTS` whitelist and `pytest_sessionfinish` stray-file guard that interacts with coverage output
- [file] `.github/workflows/tests.yml` — The only CI workflow; will reveal whether coverage.xml/coverage.json are consumed downstream
- [general] `coverage-arithmetic` — Whether the reports need `--cov=reasons_lib` added for full-package coverage
- [function] `tests/conftest.py:pytest_sessionfinish` — The hook that can turn untracked coverage artefacts into a failing pytest run

## Beliefs

- `pytest-cov-is-test-extra` — `pytest-cov` is declared only in `[project.optional-dependencies].test` of `pyproject.toml`, so `--cov` only works after installing the `test` extra.
- `testpaths-enables-bare-pytest` — `[tool.pytest.ini_options].testpaths = ["tests"]` makes `pytest` without positional args collect from `tests/`.
- `cov-report-xml-produces-coverage-xml` — `--cov-report=xml` writes `coverage.xml` to the current working directory by default.
- `cov-report-json-produces-coverage-json` — `--cov-report=json` writes `coverage.json` to the current working directory by default.
- `conftest-allows-coverage-xml` — `tests/conftest.py::_TOOL_ARTEFACTS` lists `.coverage`, `coverage.xml`, and `htmlcov`, so those do not trip the session-finish stray-file guard.
- `conftest-does-not-allow-coverage-json` — `_TOOL_ARTEFACTS` and the `.coverage.` prefix filter in `_root_entries` do not whitelist `coverage.json`, so leaving it in the repo root risks `pytest_sessionfinish` failing the run.
- `cov-reasons-excludes-reasons-lib` — `--cov=reasons` measures only the `reasons` package; the sibling `reasons_lib` package from `[tool.setuptools].packages` is not measured.
