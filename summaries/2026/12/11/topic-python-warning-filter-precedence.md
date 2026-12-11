---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Verify that `PYTHONWARNINGS` overrides `-W` because of `sys.warnoptions` ordering, and that pytest injects `default::DeprecationWarning` by default

## Short answer

**The observations do not verify the claim.** There is no warning-related code anywhere in the provided material:

- All four searches return **zero matches**: `warnoptions`, `PYTHONWARNINGS`, `DeprecationWarning`, and `filterwarnings`.
- `tests/conftest.py` has a `pytest_configure` (lines 9–10) but it only registers a `pg` marker:
  ```python
  def pytest_configure(config):
      config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
  ```
  It touches no warning filters.
- `pyproject.toml`'s `[tool.pytest.ini_options]` table (lines 33–34) contains only `testpaths = ["tests"]` — no `filterwarnings = [...]`.

So this repository **defers entirely** to CPython's interpreter defaults and pytest's built-in defaults. The behavior the claim describes lives in the interpreter and in pytest, not in this repo.

## What the claim actually describes

The claim is true of Python/pytest generally. Here's the mechanism, so you can decide whether it applies to a run of this repo:

### 1. `PYTHONWARNINGS` vs `-W` — ordering via `sys.warnoptions`

At interpreter startup, CPython builds `sys.warnoptions` by (a) appending every `-W` option from the command line, then (b) splitting `PYTHONWARNINGS` on commas and appending those. The resulting list looks like:

```
sys.warnoptions = [ *-W options..., *PYTHONWARNINGS entries... ]
```

(see CPython `config_init_warnoptions` in `Python/pylifecycle.c`, where the `-W` loop runs before the `PYTHONWARNINGS` handling).

The `warnings` module then calls `_processoptions(sys.warnoptions)`, iterating left to right. Each option is turned into a filter via `_add_filter`, which **prepends** to the internal `_filters` list (`_filters.insert(0, item)`), not appends. Because filters are matched front-to-back, the *last* option processed ends up at index 0 and therefore has **highest priority**.

Since `PYTHONWARNINGS` entries are appended after the `-W` entries, they are processed last, land at the front of `_filters`, and thus **override `-W`**. That is the "ordering" the claim refers to.

You can confirm it on the interpreter alone:

```bash
PYTHONWARNINGS=error python -W ignore -c "import warnings; warnings.warn('boom')"
# Raises UserWarning as an error -> env var won. Without PYTHONWARNINGS it prints nothing.
```

### 2. pytest's default `DeprecationWarning` visibility

pytest intentionally surfaces deprecations that vanilla Python hides. Historically this is a module-level/`pytest_configure` call equivalent to:

```python
warnings.filterwarnings("default", category=DeprecationWarning)
```

i.e. `default::DeprecationWarning` — show the warning **once per location** rather than ignoring it. pytest layers its filters as: ini `filterwarnings` → `-W` command line → its own defaults, applied inside its per-test `catch_warnings` context (see `_pytest/warnings.py`). With this repo's empty `[tool.pytest.ini_options]`, the effective filter set is just whichever of `PYTHONWARNINGS` / `-W` you pass to the `pytest` invocation plus pytest's defaults.

> Caveat: the exact placement of pytest's default filter (and its relative precedence against ini/CLI options) has shifted across pytest majors. To pin it down for this environment, read the installed version's `_pytest/warnings.py`.

### Why you can't prove it from this repo

Neither file has anything to hook into:

- `pyproject.toml` lines 33–34 → no `filterwarnings`.
- `tests/conftest.py` lines 9–10 → `pytest_configure` only adds a marker.
- No `warnoptions` / `PYTHONWARNINGS` / `DeprecationWarning` / `filterwarnings` strings anywhere.

**What's missing to verify it here:** the actual interpreter pytest is run under, the `PYTHONWARNINGS` value in the environment, the `-W` flags in the invocation, and the installed pytest version. Those are external to the repo.

## Suggested verification steps

```bash
# 1. Show the ordering directly:
python -c "import sys; print(sys.warnoptions)"        # inspect with -W and PYTHONWARNINGS set
PYTHONWARNINGS=error python -W ignore -c "import warnings; warnings.warn('x')"   # should raise

# 2. Show pytest surfaces DeprecationWarning with no config:
python - <<'PY'
import warnings
warnings.warn("deprecated", DeprecationWarning)
PY
# run under pytest in a subdir to see the once-per-location default
```

## Topics to Explore

- [file] `pyproject.toml` — the full `[tool.pytest.ini_options]` table at lines 33–34 confirms `filterwarnings` is deliberately unset
- [function] `tests/conftest.py:pytest_configure` — the only pytest config hook here; it registers the `pg` marker but no warning filters
- [general] `sys.warnoptions` — read CPython `config_init_warnoptions` to see `-W` then `PYTHONWARNINGS` ordering and reproduction of the override
- [general] `pytest-warning-capture` — how `_pytest/warnings.py` layers `filterwarnings` ini, `-W`, and its `default::DeprecationWarning` default per test item
- [general] `python-warning-filters` — `_processoptions` / `_add_filter` prepend semantics that give "last processed wins"

## Beliefs

- `pytest-config-has-no-filterwarnings` — The `[tool.pytest.ini_options]` table in `pyproject.toml` (lines 33–34) sets only `testpaths`; it does not set `filterwarnings`.
- `conftest-configures-only-marker` — `pytest_configure` in `tests/conftest.py` (lines 9–10) registers the `pg` marker and modifies no warning filters.
- `repo-defers-warning-behavior-to-runtime-defaults` — Because no warning-related settings exist in the repo, effective filtering comes from CPython `-W`/`PYTHONWARNINGS` and pytest's built-in defaults.
- `warnings-related-search-returns-zero` — All four searches (`warnoptions`, `PYTHONWARNINGS`, `DeprecationWarning`, `filterwarnings`) return 0 matches in the observed codebase.
- `conftest-enforces-clean-root` — `pytest_sessionstart`/`pytest_sessionfinish` in `tests/conftest.py` fail the run if tests leave new entries in the repo root.
