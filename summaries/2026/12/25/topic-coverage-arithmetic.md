---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Whether the reports need `--cov=reasons_lib` added for full-package coverage

# Does the coverage report need `--cov=reasons_lib`?

**Verdict:** Only under a strict "everything we ship must appear in the report" interpretation — and even then, a `[tool.coverage.run]` entry in `pyproject.toml` is the right mechanism, not a CLI flag. Practically, `reasons_lib` is a three-line shim, so the flag would measure exactly one executable statement. More importantly, the observations show there is **no coverage invocation checked into this repo at all**, so "adding the flag" currently has no in-repo target.

(All line numbers below are 1-based.)

## 1. First problem: the reports aren't produced by anything tracked in the repo

- The repo-wide `--cov` search returned **zero matches** (`cov_flag_usages.total_count: 0`).
- `pyproject.toml` has no `[tool.coverage.*]` section, and `[tool.pytest.ini_options]` (lines 33–34) contains only `testpaths = ["tests"]` — no `addopts`.
- Yet coverage is clearly *expected* to be run from the repo root: `tests/conftest.py` whitelists `.coverage`, `coverage.xml`, and `htmlcov` in `_TOOL_ARTEFACTS` (lines 17–18), and `_root_entries()` (lines 21–23) additionally ignores anything starting with `.coverage.` — the parallel data files `coverage combine` produces. Without those exemptions, `pytest_sessionfinish` (line 30) would fail the whole run for "leaving new entries in the repository root."
- `pytest-cov` is a declared dev dependency (`pyproject.toml` lines 15 and 17: `test` and `test-pg` extras), confirming coverage is part of the intended workflow.

So whatever generates "the reports" — presumably something like `pytest --cov=... --cov-report=xml --cov-report=html` — is typed by hand or lives in `.github/workflows/tests.yml`, whose **content was not captured**. Note the `coverage|pytest` docs/CI search also returned 0 matches, which is suspicious given the repo's only workflow is named `tests.yml`; either that search didn't actually cover the workflow file, or CI doesn't invoke pytest by name. This is the biggest gap in the observations.

## 2. What `--cov=reasons_lib` would actually measure

`reasons_lib/__init__.py` is the entire package as far as we can see:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""  # line 1
from reasons import *  # noqa: F401,F403                                # line 2
```

Coverage mechanics:

- `--cov=reasons` resolves to the `reasons` package **directory**. Coverage does not prefix-match siblings, so `reasons_lib/__init__.py` is structurally invisible in that report — it never appears, not even at 0%.
- Adding `--cov=reasons_lib` makes exactly **one executable line** visible. Because it's an explicitly named source, coverage reports it even if never imported:
  - Something in the run does `import reasons_lib` → line 2 executes → the package reports 100%.
  - Nothing imports it → the package reports 0%.
- Either number is information-free. The star import has no branches or logic, and its *side effect* — executing `reasons/__init__.py` — is already attributed to `reasons` and measured under `--cov=reasons`.

The failure mode the shim actually guards against is a broken compat surface: `from reasons import *` only re-exports the public names `reasons/__init__.py` defines (respecting `__all__` if present). If a refactor drops or renames an export, the shim silently breaks — and a coverage percentage cannot see that. A smoke test can:

```python
def test_reasons_lib_shim_reexports():
    import reasons_lib, reasons
    assert reasons_lib.Node is reasons.Node  # pin whatever the canonical export is
```

That test executes the shim *and* asserts the aliasing is live — strictly more signal than the flag.

## 3. Two readings of "full-package coverage"

- **Distribution reading:** `pyproject.toml`'s `[tool.setuptools]` section (line 31) ships `packages = ["reasons", "reasons_lib"]`. If the report must cover everything the install contains, then yes, `reasons_lib` has to be a coverage source — but configure it once, so scope stops depending on who typed the command:

  ```toml
  [tool.coverage.run]
  source = ["reasons", "reasons_lib"]
  ```

  That section doesn't exist today.

- **Logic reading:** all real code is in `reasons`. The console scripts (`pyproject.toml` lines 27–28) point at `reasons.cli:main` and `reasons.mcp_server:main`; nothing references `reasons_lib` except the setuptools package list. Under this reading the flag is cosmetic.

**Bottom line:** `--cov=reasons_lib` is correct-but-low-value. The higher-leverage moves are (a) centralize coverage `source` in `pyproject.toml`, and (b) add a shim smoke test, because a back-compat alias is exactly the kind of thing that rots silently.

## 4. What the observations leave open

1. **`.github/workflows/tests.yml` content** — if CI generates the reports, this is where any change lands.
2. **Whether `reasons_lib/` has modules beyond `__init__.py`** — no directory listing was captured. If legacy modules live there, section 2's "one executable line" conclusion is wrong and the flag matters far more.
3. **Whether any test imports `reasons_lib`** — determines whether the flag yields 100% or 0% out of the box.
4. **Search-scope inconsistencies** — `reasons_lib_references_in_config` returned 0 matches even though `pyproject.toml` line 31 verbatim contains `reasons_lib`. Re-verify the `--cov` and `coverage|pytest` zero-match results with explicit scopes before trusting "no coverage wiring exists."

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; its content is uncaptured and it's the most likely home of the actual test/coverage invocation behind "the reports."
- [file] `reasons/__init__.py` — Defines the public surface (`__all__` or non-underscore names) that `from reasons import *` re-exports; determines what a shim smoke test should pin.
- [general] `reasons-lib-inventory` — List the `reasons_lib/` directory to confirm it contains only the 3-line shim; if legacy modules exist, coverage scoping changes materially.
- [general] `coverage-configuration` — Whether to replace ad-hoc `--cov` flags with a `[tool.coverage.run] source = [...]` section (plus report settings) in `pyproject.toml`.
- [function] `tests/conftest.py:pytest_sessionfinish` — The repo-root cleanliness guard that pre-whitelists coverage artifacts; explains which artifacts local coverage runs are expected to emit.

## Beliefs

- `distribution-contains-reasons-lib` — `pyproject.toml`'s `[tool.setuptools]` section (line 31) ships both `reasons` and `reasons_lib`, so "full-package" coverage nominally spans two packages.
- `reasons-lib-maps-to-reasons` — `reasons_lib/__init__.py`'s only executable statement is `from reasons import *`, so every public name reachable via `import reasons_lib` is the identical object from `reasons`.
- `cov-reasons-prevents-shim-reporting` — A report scoped with `--cov=reasons` resolves to the `reasons` package directory and never includes `reasons_lib/__init__.py`, even at 0%.
- `conftest-allows-coverage-artifacts` — `_TOOL_ARTEFACTS` in `tests/conftest.py` (lines 17–18) exempts `.coverage`, `coverage.xml`, and `htmlcov` from the repo-root cleanliness failure, anticipating coverage runs from the repo root.
- `coverage-invocation-lives-outside-tracked-config` — No tracked file contains a `--cov` flag and `pyproject.toml` has neither `[tool.coverage.*]` nor pytest `addopts`, so the reports are produced by a command not checked into the repo's captured configuration.
