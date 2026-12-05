---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Search external repos or existing notebooks/scripts for `from reasons_lib` to know whether the shim can safely be removed.

## What the observations tell us

The survey found **no internal consumers of the `reasons_lib` package** in the scanned codebase:

- `from reasons_lib` — 0 matches (pattern `from reasons_lib`)
- `import reasons_lib` — 0 matches
- `reasons_lib` inside tests — 0 matches

The only references to `reasons_lib` are **documentation**, and none of them are imports:

- `CHANGELOG.md:136` — describes the historical purpose: *"Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers"*
- `CLAUDE.md:24` — states the package is *"also aliased as `reasons_lib` for backwards compat"*
- `CLAUDE.md:35` — *"`reasons_lib/` — backwards-compat shim — re-exports from `reasons/`"*

The shim itself is minimal:

- `reasons_lib/__init__.py` (2 non-docstring lines) does `from reasons import *`.
- `reasons_lib/api.py` (1 line) does `from reasons.api import *`.
- `pyproject.toml` explicitly ships both packages: `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]`.

So *internally* the shim is dead weight — nothing in this repo imports it, and nothing in the tests references it.

## Why the observations are insufficient to remove it

The goal was to **"search external repos or existing notebooks/scripts"**, and the observations do **not** contain evidence of that search. The reported matches are entirely from this repository. That leaves several safety gaps:

1. **No external search results.** There is no listing of GitHub code-search hits, PyPI dependents, or third-party notebooks. `CHANGELOG.md:136` indicates `reasons_lib.api` was a documented public API layer, so external consumers are plausible even if this repo has none.
2. **Notebooks/scripts may be unscanned.** The observation patterns (`from reasons_lib`, `import reasons_lib`) don't indicate whether `.ipynb` files, shell scripts, or non-Python file types were included. If the scan was Python-only, that's a coverage gap.
3. **Dynamic imports aren't covered.** `importlib.import_module("reasons_lib")`, `__import__("reasons_lib")`, and string references in configs would not match the literal patterns.
4. **Submodule path is separate.** `reasons_lib/api.py` means consumers could use `from reasons_lib.api import ...` even if they never import the top-level shim. Removing only `__init__.py` is not sufficient; both must be evaluated.
5. **Only file-level evidence is given.** We only know that `reasons_lib/__init__.py` and `reasons_lib/api.py` exist. Other files in `reasons_lib/` (e.g., `py.typed`, additional submodule shims) are not listed, so a full inventory of the shim is missing.
6. **No metadata about install distribution.** Whether `ftl-reasons` is widely downloaded or vendored in other projects is unknown; local code search alone cannot establish that.

## Practical recommendation

Do **not** remove the shim on the strength of the current data. Instead:

- Run a literal search across external sources (GitHub code search / dependencies) for both patterns, and **also** for `reasons_lib.api`.
- Confirm the shim inventory (`ls reasons_lib/` fully) before deletion.
- Prefer a **deprecation path**: keep the shim, emit a `DeprecationWarning` from `reasons_lib/__init__.py`, remove in a major version bump, and update `pyproject.toml`, `CLAUDE.md:24`, `CLAUDE.md:35`, and `CHANGELOG.md:136` in the same change.
- If removal goes ahead, drop `"reasons_lib"` from `pyproject.toml`'s `packages` list and delete both `reasons_lib/__init__.py` and `reasons_lib/api.py`.

## Topics to Explore

- [file] `pyproject.toml` — Package inclusion lists both `reasons` and `reasons_lib`; removal requires editing this line.
- [file] `reasons_lib/api.py` — The submodule shim; separate removal concern from `__init__.py`.
- [file] `CLAUDE.md` — Documents the intentional backwards-compat alias at lines 24 and 35.
- [general] `external-consumer-scan` — Search GitHub code search / PyPI dependents for `reasons_lib` and `reasons_lib.api` before removal.
- [general] `deprecation-policy` — Better to deprecate with warnings than to cut the shim in a patch release.

## Beliefs

- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/__init__.py` exists solely to re-export `reasons` for backwards compatibility.
- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py` contains exactly `from reasons import *`.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py` contains exactly `from reasons.api import *`.
- `package-config-ships-reasons-lib` — `pyproject.toml` lists `reasons_lib` in `[tool.setuptools] packages`, so the shim is distributed.
- `no-internal-reasons-lib-imports` — The scanned local codebase contains zero `from reasons_lib` / `import reasons_lib` matches and zero test references.
