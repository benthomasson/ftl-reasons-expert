---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Who still imports `reasons_lib` / `reasons_lib.api`; the shims should exist only until those call sites migrate to `reasons.*`

# Who still imports `reasons_lib`?

**Short answer: nobody in this repository.** The grep across Python sources, CI workflows, and shell scripts all returned `total_count: 0`. The in-repo migration to `reasons.*` is already complete — which means the shims have outlived their stated purpose *inside this repo*. The only remaining references are packaging config, documentation, and a changelog entry, none of which are call sites.

## The full inventory of `reasons_lib` references

| Location | Reference | Is it a call site? |
|---|---|---|
| Python sources | 0 matches | — |
| CI workflows | 0 matches | — |
| Shell scripts | 0 matches | — |
| `pyproject.toml:31` | `packages = ["reasons", "reasons_lib"]` | No — just ships the directory |
| `CLAUDE.md:24`, `CLAUDE.md:35` | prose describing the shim/alias | No — docs |
| `CHANGELOG.md:136` | "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers" | No — historical record |

A few points worth pulling out:

- **`pyproject.toml:31`** doesn't import anything. It exists so the shim gets *packaged* — i.e., so that some *other* codebase could still import it. It's the mechanism, not the consumer.
- **`CLAUDE.md:24` and `:35`** document the aliasing arrangement ("also aliased as reasons_lib for backwards compat", "backwards-compat shim — re-exports from reasons/"). Descriptive, not a dependency.
- **`CHANGELOG.md:136`** is written in stone, not executed. It tells us *why* `reasons_lib.api` originally existed (a dict-returning layer for CLI and tool-call consumers) — and notably, those consumers have moved on too: the console-script entry points in `pyproject.toml` are `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`, both targeting the new `reasons.*` namespace.

## What the shims are

Both are three-line files whose entire executable content is a star re-export:

- `reasons_lib/__init__.py` → `from reasons import *`
- `reasons_lib/api.py` → `from reasons.api import *`

Both docstrings explicitly say "use ``import reasons`` instead" — these were built to be temporary, exactly as the policy assumes. One gap worth flagging: **neither shim emits a `DeprecationWarning`**, so any lagging consumer would never receive a signal to migrate.

## So who are the shims actually protecting?

Since in-repo code has fully migrated, the shims can only be serving:

1. **External consumers of the published package.** `pyproject.toml` declares `name = "ftl-reasons"`, `version = "0.59.0"` — this is a distributable library. A grep of *this* repo cannot see downstream repos, user scripts, or notebooks that `pip install ftl-reasons` and still do `import reasons_lib`.
2. **Nobody**, if the package is internal-only — in which case the shims are pure dead weight.

This is the decisive unknown the observations cannot resolve.

## Practical implications

- **If `ftl-reasons` has external users:** keep the shims for a deprecation window, but add a `DeprecationWarning` to both files so the window actually signals anything.
- **If it doesn't:** the shim can be deleted now. The removal must be atomic — delete `reasons_lib/` **and** drop `"reasons_lib"` from `pyproject.toml:31` in the same change, because setuptools will complain about a `packages` entry with no corresponding directory.

## What's missing from the observations

- Whether `ftl-reasons` is published to PyPI or an internal index, and whether anything outside this repo still imports `reasons_lib`. This single fact determines the shims' fate.
- The exact file scope of the greps (only `.py`? all text?). A literal pattern search would catch `importlib.import_module("reasons_lib")` since it's string-based, but not dynamically constructed module names — low risk, but worth one confirmation pass.
- When the last in-repo caller migrated — git history would date the moment the shim became consumer-free, which tells you how long the deprecation window has already been running unannounced.

## Topics to Explore

- [general] `external-consumer-audit` — Determine whether `ftl-reasons` is published (PyPI/internal index) and whether downstream repos, scripts, or notebooks still `import reasons_lib`; this is the only audience the shims can still be serving.
- [diff] `git log -S "reasons_lib"` — Find the commit that migrated the last in-repo importer to `reasons.*`, dating when the shim became consumer-free.
- [file] `reasons/__init__.py` — The real package behind the shim; check its `__all__` to verify `from reasons import *` actually re-exports everything legacy consumers could have used (star imports skip underscore-prefixed names).
- [file] `pyproject.toml` — Line 31 is the only build-config coupling to the shim; any removal must edit it in lockstep with deleting `reasons_lib/`.
- [general] `deprecation-warning-strategy` — Whether and how to add `DeprecationWarning`s to the shim files so external users receive a migration signal before removal.

## Beliefs

- `reasons-lib-has-zero-in-repo-importers` — No Python file, CI workflow, or shell script in this repository references `reasons_lib` or `reasons_lib.api`; every search returned `total_count: 0`.
- `reasons-lib-shim-reexports-reasons` — `reasons_lib/__init__.py` is a 3-line file whose only statement is `from reasons import *`, so every public name in `reasons` remains importable via `import reasons_lib`.
- `reasons-lib-api-shim-reexports-reasons-api` — `reasons_lib/api.py` is a 3-line file whose only statement is `from reasons.api import *`, preserving the legacy `reasons_lib.api` import path.
- `reasons-lib-shipping-depends-on-pyproject-packages` — `pyproject.toml` line 31 lists `reasons_lib` in `[tool.setuptools] packages`, which is the sole mechanism that installs the shim into distributed wheels.
- `shims-emit-no-deprecation-warning` — Neither shim file raises or warns on import, so any remaining (external) consumer gets no signal that `reasons_lib` is deprecated.
