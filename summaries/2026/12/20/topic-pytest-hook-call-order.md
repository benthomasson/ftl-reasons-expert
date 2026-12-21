---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Verify the ordering of `pytest_configure`, `pytest_sessionstart`, and `pytest_collection`.

# Verifying the Order: `pytest_configure` → `pytest_sessionstart` → `pytest_collection`

## Short answer

The order is **guaranteed by pytest itself**, not by anything in this repo: `pytest_configure` runs first (after command-line parsing, before the `Session` exists), then `pytest_sessionstart` (immediately after the `Session` is created), then `pytest_collection`, then the test run, then `pytest_sessionfinish`. Two observations let you verify this applies cleanly here:

1. `locate_pytest_hook_definitions` found **exactly three** hook definitions, all in `tests/conftest.py`: `pytest_configure` (line 9), `pytest_sessionstart` (line 26), and `pytest_sessionfinish` (line 30). **There is no `pytest_collection` hook anywhere** — collection uses pytest's built-in default implementation.
2. `check_hook_ordering_markers` found **zero** occurrences of `hookimpl`, `tryfirst`, or `trylast`. No custom ordering is in play, so pytest's canonical sequence applies unmodified.

## The canonical sequence

Since `find_ordering_docs` returned 0 matches, the ordering is not documented anywhere in the repo — it's a framework contract. In pytest's own runtime (`_pytest/main.py`, `wrap_session` / `_main`), the chain is:

```
pytest_cmdline_parse
  → pytest_configure          # config._do_configure(), before Session exists
  → pytest_cmdline_main
      → Session created
      → pytest_sessionstart   # "before performing collection and entering the run test loop"
      → pytest_collection
      → pytest_runtestloop    # per-test: setup / call / teardown
      → pytest_sessionfinish
      → pytest_unconfigure
```

## Why each hook's position matters in this conftest

**1. `pytest_configure` (line 9) must precede collection for the marker to exist.**
It registers the `pg` marker via `config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")`. Marker validation and `PytestUnknownMarkWarning` emission happen during collection, when test modules are imported and their decorators processed. Because configure provably runs first, any module using `@pytest.mark.pg` resolves against a registered marker. Note that `pyproject.toml`'s `[tool.pytest.ini_options]` contains only `testpaths = ["tests"]` — no `--strict-markers` — so today this prevents warnings rather than hard errors, but it also makes strict mode safe to enable later.

**2. `pytest_sessionstart` (line 26) must precede collection for the baseline to be clean.**
`session.config._root_entries_before = _root_entries()` snapshots the repo root (helper defined at line 21, exclusions in `_TOOL_ARTEFACTS` at lines 17–18). `pytest_sessionstart` is the *last* hook before `pytest_collection`, so the snapshot is taken as late as possible in startup while still predating all collection- and test-time writes. Choosing `sessionstart` over `configure` is also deliberate-looking: files created by plugins between configure and sessionstart get absorbed into the baseline rather than flagged as violations. Meanwhile, the `_TOOL_ARTEFACTS` set (`.pytest_cache`, `__pycache__`, `.venv`, `uv.lock`, `.coverage`, `coverage.xml`, `htmlcov`) whitelists what the toolchain — note `pytest-cov` is in the `test` extras in `pyproject.toml` — writes *after* the baseline. The author clearly reasoned about the write timeline relative to these hooks.

**3. `pytest_collection` — deliberately absent.**
Nothing in this codebase runs during collection. The practical consequence for maintenance: if someone later adds a `pytest_collection` hook that writes to the repo root, it executes *after* the line-26 snapshot and could trip the sessionfinish check.

**4. `pytest_sessionfinish` (line 30) is the ordering-dependent bookend.**
It reads the baseline with `getattr(session.config, "_root_entries_before", None)` — a guard making it tolerant of `pytest_sessionstart` never having run (e.g., interrupted startup). If the baseline exists and `_root_entries() - before` is non-empty, it reports in red via the `terminalreporter` and forces `session.exitstatus = pytest.ExitCode.TESTS_FAILED` — overriding the passed-in `exitstatus`, so even an otherwise-green run exits 1. The entire mechanism is only sound because sessionstart provably precedes all test side effects and sessionfinish provably follows them.

## What's missing for full empirical verification

- **Pytest version**: `[project.optional-dependencies]` pins `pytest` unversioned. The order has been stable for years, but `pytest --version` (or the lockfile) closes the loop.
- **Where `@pytest.mark.pg` is actually applied**: the conftest registers the marker, but the observations contain no test modules, and the conftest's own `skip_no_pg` uses `skipif`, not the `pg` marker.
- **A runtime trace**: cheap ways to confirm — `pytest --markers | grep pg` proves configure ran; `pytest --collect-only -q` exercises configure → sessionstart → collection → sessionfinish without running tests; a throwaway test that writes a file to the repo root demonstrates the sessionfinish failure path end-to-end.

## Topics to Explore

- [general] `pytest-hook-lifecycle` — pytest's documented hook reference and the `wrap_session`/`_main` implementation in `_pytest/main.py`; this is the actual source of the ordering guarantee the conftest relies on
- [function] `tests/conftest.py:pytest_sessionfinish` — The enforcement half of the repo-cleanliness invariant, including how the `session.exitstatus` override interacts with the `exitstatus` parameter and `terminalreporter`
- [file] `pyproject.toml` — The minimal `[tool.pytest.ini_options]` section; adding `--strict-markers` via `addopts` would make configure-time marker registration load-bearing instead of merely documentation
- [general] `hookimpl-ordering-controls` — `tryfirst`, `trylast`, `hookwrapper`, and LIFO registration order; absent here (0 matches), which is why default ordering holds — worth understanding before adding a second conftest or plugin
- [function] `tests/conftest.py:pg_api` — The per-test fixture that pairs with the session hooks; shows the split between session-scoped cleanliness checks and per-test PostgreSQL cleanup

## Beliefs

- `pytest-configure-precedes-collection` — `pytest_configure` (tests/conftest.py:9) always runs before the collection phase, so the `pg` marker is registered before any test module's markers are validated
- `pytest-sessionstart-precedes-collection` — `pytest_sessionstart` (tests/conftest.py:26) always runs before `pytest_collection`, so the `_root_entries_before` snapshot predates every collection- and test-time write to the repo root
- `conftest-has-no-pytest-collection-hook` — The codebase defines no `pytest_collection` implementation (only configure, sessionstart, sessionfinish), so collection behavior is entirely pytest's default
- `no-explicit-hook-ordering` — Zero `hookimpl`/`tryfirst`/`trylast` usages exist in the repo, so every hook runs exactly once, in pytest's default order
- `sessionfinish-overrides-exitstatus-on-new-entries` — `pytest_sessionfinish` (tests/conftest.py:30) forces `ExitCode.TESTS_FAILED` when new repo-root entries appear, and silently skips the check if the sessionstart baseline was never set
