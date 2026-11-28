---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: The alternative to hard deletion: ship 0.59.0 with a `DeprecationWarning` in `reasons_lib/__init__.py`, then remove in 0.60.0. Worth exploring before committing to the more disruptive path.

# The Soft-Deletion Path: `DeprecationWarning` in 0.59.0, Removal in 0.60.0

## Context

The proposal is a middle ground between leaving `reasons_lib/` in place forever and hard-deleting it in the next release: **ship one release (0.59.0) that keeps the shim importable but warns on first import, then delete the package entirely in 0.60.0.**

Given what the observations show, this is a low-cost maneuver. Let's walk through what it would touch and why it's plausibly worth doing before the "more disruptive path."

## Current State of the Shim

`reasons_lib/__init__.py` is exactly three lines:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

It has **no independent logic**: everything it exposes comes from `reasons/__init__.py` (59 lines, defining `Justification`, `Node`, and `Nogood` as dataclasses). The shim is registered in `pyproject.toml` line 33 via `packages = ["reasons", "reasons_lib"]`, and the project ships as version `0.58.0` (line 5).

Crucially:

- **Zero in-repo consumers.** The search for `reasons_lib` in Python sources returned `total_count: 0`. No test, no CLI code, no module imports the shim. The only mentions are historical/instructional: `CHANGELOG.md:136` (the original 0.1.0 release note) and two lines in `CLAUDE.md` (line 24 and line 35).
- **No existing `warnings.warn` usage anywhere.** The three "deprecation"-related hits are a docstring keyword list (`reasons/api.py:4349`), a CLI help string (`reasons/cli.py:3211`), and a subcommand alias description (`reasons/cli.py:4027`). So this would be the codebase's *first* runtime deprecation warning, which is worth noting because there's no precedent to match.

## What the 0.59.0 Change Looks Like

The shim becomes:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
import warnings

warnings.warn(
    "reasons_lib is deprecated and will be removed in ftl-reasons 0.60.0. "
    "Use 'import reasons' instead.",
    DeprecationWarning,
    stacklevel=2,
)

from reasons import *  # noqa: F401,F403
```

Two implementation details matter:

1. **`stacklevel=2`** points the warning at the *caller's* `import reasons_lib` line, not at `reasons_lib/__init__.py`. Without this, the traceback is unhelpful.
2. **`DeprecationWarning` is silent by default.** Python's default warning filter hides `DeprecationWarning` outside `__main__`. So end users of the library will only see it under `python -W default`, `pytest -W error::DeprecationWarning`, or if their own code opts in. If you want it visible unconditionally, use `FutureWarning` — that's the convention for user-facing deprecations.

Since no `filterwarnings` entry exists in `[tool.pytest.ini_options]` (only `testpaths = ["tests"]`), the test suite won't catch or propagate this warning as-is. Either accept that (and rely on external consumer feedback) or add something like `filterwarnings = ["default::DeprecationWarning:reasons_lib"]` in the same release.

## What the 0.60.0 Removal Touches

Three concrete edits:

1. **Delete `reasons_lib/`** directory outright.
2. **`pyproject.toml` line 33** — drop `"reasons_lib"` from the `packages` list.
3. **`CLAUDE.md` lines 24 and 35** — remove/update the two references. `CHANGELOG.md:136` is a historical 0.1.0 entry and should be left alone.

Because the shim has no logic and no internal dependents, the removal itself is mechanical. The only risk is external downstream code that `from reasons_lib import Node` etc. — which is precisely the population the 0.59.0 warning is aimed at.

## Why This Is Worth Exploring

The "hard deletion" path (delete in one release) assumes no one is importing the old name. The repo evidence is consistent with that assumption but cannot prove it — the search only covers this repository. Publishing 0.59.0 with a warning:

- **Costs almost nothing** — three lines of code, one version bump, one CHANGELOG entry.
- **Creates a paper trail** — issues or bug reports referencing the warning confirm live consumers before you break them.
- **Follows Python ecosystem convention** — one release of warning before removal is the standard cadence (PEP 387).
- **Lets `CLAUDE.md` be updated once** in 0.60.0 rather than keeping "backwards-compat shim" language alive indefinitely.

What's missing to fully validate the approach:

- **No PyPI download / usage telemetry** in the observations. If `ftl-reasons` is available on PyPI and someone imports `reasons_lib`, no automated signal exists here to detect it.
- **No `__all__` in `reasons/__init__.py`** — the wildcard re-export relies on implicit name collection. If `reasons/__init__.py` ever adds a leading-underscore or helper name without `__all__`, the shim's public surface silently shifts. Not a blocker, but worth noting for the 0.60.0 diff.
- **Warning visibility in tests is unconfigured** (`[tool.pytest.ini_options]` only has `testpaths`), so the warning won't naturally appear in CI runs of this repo.

## Topics to Explore

- [file] `reasons/__init__.py` — The actual public API surface (Justification, Node, Nogood) that `reasons_lib` re-exports via `from reasons import *`; any addition here silently expands or shifts the deprecated shim's exposed names.
- [file] `pyproject.toml` — Version number at line 5 and the `packages` list at line 33 are the two edits required for both the 0.59.0 bump and the 0.60.0 removal; also check `[tool.pytest.ini_options]` for adding a `filterwarnings` entry.
- [file] `CHANGELOG.md` — Confirms the project follows Keep a Changelog; you'll need a `## [0.59.0]` `### Deprecated` section and a `## [0.60.0]` `### Removed` section.
- [file] `CLAUDE.md` — Lines 24 and 35 both describe `reasons_lib` as a compat shim; they need coordinated updates so downstream tooling/docs don't keep advertising a package that no longer exists.
- [general] `python-deprecation-warning-conventions` — PEP 387 ("Backwards Compatibility Policy") and Python's default warning filter behavior for `DeprecationWarning` vs `FutureWarning` — deciding which one to use determines whether external consumers actually see the 0.59.0 notice.

## Beliefs

- `pyproject-declares-both-packages` — `pyproject.toml` line 33 registers both `"reasons"` and `"reasons_lib"` in `[tool.setuptools].packages`, so both are shipped wheels.
- `current-release-is-0-58-0` — `pyproject.toml` line 5 sets `version = "0.58.0"`, meaning the deprecation release would be 0.59.0 and removal 0.60.0.
- `reasons-lib-is-pure-reexport-shim` — `reasons_lib/__init__.py` contains only a docstring and `from reasons import *  # noqa: F401,F403`; it defines no logic of its own.
- `zero-internal-reasons-lib-imports` — Searching the codebase for `reasons_lib` in source files returns zero matches; only `CLAUDE.md` (2 lines) and `CHANGELOG.md` (1 historical line) mention it.
- `no-warnings-warn-calls-exist` — The three existing "deprecation" matches are plain strings (a docstring keyword list at `reasons/api.py:4349`, CLI help at `reasons/cli.py:3211`, and a subparser alias description at `reasons/cli.py:4027`); no `warnings.warn` is used anywhere yet.
- `reasons-init-defines-public-dataclasses` — `reasons/__init__.py` lines 1–59 define `Justification`, `Node`, and `Nogood`; these are the names `from reasons import *` propagates through the shim (no `__all__` is declared).
- `pytest-has-no-filterwarnings-config` — `[tool.pytest.ini_options]` in `pyproject.toml` sets only `testpaths = ["tests"]`; adding a `filterwarnings` entry would be required for the new `DeprecationWarning` to show up in CI.
