---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Automate the `find` / `grep -RIl` comparison so this migration cannot regress.

## What this migration actually is

The rename in this repo is `rms` → `reasons`, with `reasons_lib/` kept alive as a **backwards-compat shim**. That is spelled out in two places:

- `CLAUDE.md:24` — `reasons/ # importable as 'import reasons' (also aliased as reasons_lib for backwards compat)`
- `CLAUDE.md:35` — `reasons_lib/ # backwards-compat shim — re-exports from reasons/`
- `CHANGELOG.md:136` — `Python API layer (reasons_lib.api) returning dicts for CLI and tool-call consumers`
- `pyproject.toml:31` — `packages = ["reasons", "reasons_lib"]`

So the invariant that must not regress is:

1. Every public module/symbol in `reasons/` is still reachable from `reasons_lib/` (old import paths keep working).
2. No new code inside `reasons/` starts importing `reasons_lib` (which would invert the dependency and make the shim impossible to remove later).

The manual check was almost certainly a pair of shell commands: `find reasons -name '*.py'` versus `grep -RIl 'from reasons' reasons_lib/`, plus a `grep -RIl 'reasons_lib'` to spot residual imports. The observations confirm none of those commands exist anywhere in the repo today (`find_manual_comparison_commands.matches = []`, `total_count: 0`), so the check is entirely a human ritual — exactly the kind of thing that silently regresses.

One trap to flag: **`tests/test_migrate_defeaters.py` is not this migration.** That file (145 lines) tests `api.migrate_retract_to_defeaters` — moving `retract_reason` metadata into proper defeater nodes. It's a different "migration" and provides no coverage for the `reasons_lib` shim.

## Where to automate it

Two natural attachment points, both already in place:

- `pyproject.toml` ends with `[tool.pytest.ini_options] testpaths = ["tests"]`, so any file dropped in `tests/` runs under the existing command in `CLAUDE.md` (`uv run --extra test pytest tests/ -v`).
- `.github/workflows/tests.yml` is the **only** CI workflow (`list_ci_workflows.total_entries: 1`), so anything that runs under pytest is already gated in CI without touching the workflow file.

So the lowest-friction automation is a new pytest module — say `tests/test_reasons_lib_shim.py` — not a new shell script.

### Guard 1 — shim coverage

Replace `find reasons -name '*.py'` with `pkgutil` so the check is dynamic and doesn't drift when a package becomes a namespace package:

```python
import importlib, pkgutil
import pytest
import reasons, reasons_lib

def _public_submodules(pkg):
    return {m.name for m in pkgutil.iter_modules(pkg.__path__)
            if not m.name.startswith("_")}

def test_shim_covers_every_reasons_submodule():
    expected = _public_submodules(reasons)
    actual   = _public_submodules(reasons_lib)
    missing  = expected - actual
    assert not missing, f"reasons_lib is missing shims for: {sorted(missing)}"

@pytest.mark.parametrize("name", sorted(_public_submodules(reasons)))
def test_shim_submodule_importable(name):
    reason_mod = importlib.import_module(f"reasons.{name}")
    shim_mod   = importlib.import_module(f"reasons_lib.{name}")
    # every public symbol of the real module is reachable from the shim
    public = [n for n in dir(reason_mod) if not n.startswith("_")]
    missing = [n for n in public if not hasattr(shim_mod, n)]
    assert not missing, f"reasons_lib.{name} missing {missing}"
```

`CLAUDE.md:24-48` lists the public modules (`network`, `api`, `storage`, `cli`, `import_beliefs`, `export_markdown`, `check_stale`, `merkle`, `compact`), so the parametrized test will produce a named failure per module rather than one opaque diff — which is what makes the manual command annoying to begin with.

### Guard 2 — no shim imports inside `reasons/`

Replace `grep -RIl 'reasons_lib'` with an AST scan so it catches `from reasons_lib import x` in any form, and so it can never be fooled by a comment or a docstring:

```python
import ast, pathlib, reasons

def test_reasons_never_imports_reasons_lib():
    offenders = []
    root = pathlib.Path(reasons.__file__).parent
    for py in root.rglob("*.py"):
        tree = ast.parse(py.read_text())
        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                offenders += [py for a in node.names if a.name.startswith("reasons_lib")]
            elif isinstance(node, ast.ImportFrom):
                if (node.module or "").startswith("reasons_lib"):
                    offenders.append(py)
    assert not offenders, offenders
```

The dependency direction is one-way: `reasons_lib` → `reasons`, never the reverse. This test pins that invariant.

## What's missing from the observations

The test skeletons above are templates, not verified proxies — these files were not read:

- **`reasons_lib/__init__.py`** (and any files under `reasons_lib/`). We know it "re-exports from reasons" (`CLAUDE.md:35`) but not whether it's a single `from reasons import *`, a set of module aliases, or a mirrored file tree. The Guard 1 test depends on which pattern it is.
- **`reasons/__init__.py`** — specifically whether there's an `__all__` to compare against (cleaner than `dir()` if it exists).
- **`.github/workflows/tests.yml`** — we know it exists (only workflow) but not whether it invokes `pytest tests/` (which would pick up the new test automatically) or an explicit file list (which would require editing the workflow).
- **The original manual commands** — the `find_manual_comparison_commands` search returned zero matches, so the exact invocation being replaced isn't recoverable from the repo. The two guards above are inferred from the migration's shape, not transcribed from a script.

Without `reasons_lib/__init__.py` and `tests.yml`, you can write the test but may need to adjust the module-discovery import and add a workflow edit. Everything else (package declaration, pytest paths, module list) is confirmed.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Determine whether CI invokes `pytest tests/` (auto-picks up the new test) or an explicit file list that would need editing.
- [file] `reasons_lib/__init__.py` — Read the shim to decide whether Guard 1 should compare `pkgutil` module sets, `__all__`, or `dir()`.
- [file] `tests/test_migrate_defeaters.py` — Existing migration-adjacent test for conventions (pytest + `tmp_path` + `api.*`); useful as a style template, not as coverage for this migration.
- [general] `package-parity-test-design` — How to compare two sibling packages for import-surface equality without hard-coding a module list that drifts.
- [file] `pyproject.toml` — Confirm `testpaths = ["tests"]` and `packages = ["reasons", "reasons_lib"]` are the sole declarations the test must mirror.

## Beliefs

- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/` exists only to re-export from `reasons/` for old import paths, per `CLAUDE.md:35`.
- `pyproject-declares-both-packages` — `pyproject.toml:31` ships both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `no-shim-parity-test-exists` — None of the test files listed in `CLAUDE.md:37-57` covers `reasons`/`reasons_lib` parity; `tests/test_migrate_defeaters.py` tests retract→defeater migration instead.
- `pytest-testpaths-scoped-to-tests` — `pyproject.toml` sets `testpaths = ["tests"]`, so a new test file in `tests/` runs under the documented `pytest tests/ -v` command without config changes.
- `single-ci-workflow` — `.github/workflows/tests.yml` is the only CI workflow present, so pytest-based guards are the cheapest way to gate this migration.
