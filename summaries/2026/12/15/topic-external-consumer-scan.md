---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Search GitHub code search / PyPI dependents for `reasons_lib` and `reasons_lib.api` before removal.

Before removing `reasons_lib` / `reasons_lib.api`, the key question is whether anything outside this repository still imports those compatibility paths. The observations show the shim is still packaged and documented internally, but they do **not** include actual GitHub code search or PyPI reverse-dependency results. So the internal audit is clean, but the external-removal audit is incomplete.

## What the observations establish

- The shim is still shipped in the distribution. `pyproject.toml` has `[tool.setuptools] packages = ["reasons", "reasons_lib"]`, so removing `reasons_lib` requires a packaging change, not just deleting files.
- `reasons_lib` is a pure compatibility shim:
  - `reasons_lib/__init__.py` line 1: `from reasons import *`
  - `reasons_lib/api.py` line 1: `from reasons.api import *`
  - `inspect_reasons_lib_api_imports` confirms `reasons_lib/api.py` only has `from_imports: [{ module: "reasons.api", names: ["*"] }]`.
- Internal Python code does not reference `reasons_lib`: `find_reasons_lib_python_references` returned `total_count: 0`.
- Internal docs still mention it:
  - `CLAUDE.md` line 24 says `reasons` is “also aliased as reasons_lib for backwards compat”.
  - `CLAUDE.md` line 35 says `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/”.
  - `CHANGELOG.md` line 136 records the historical 0.1.0 API layer as `reasons_lib.api`.
- The project distribution name is `ftl-reasons`, from `pyproject.toml` `[project] name = "ftl-reasons"`. `reasons_lib` and `reasons_lib.api` are import paths, not separate PyPI package names. Any PyPI dependents search must therefore start from `ftl-reasons`, then inspect dependents’ source for `reasons_lib` usage.

## What is missing

The observations do not contain:

- GitHub code search results for `reasons_lib`, `import reasons_lib`, `from reasons_lib`, `reasons_lib.api`, etc.
- PyPI / reverse-dependency results for `ftl-reasons`.
- Evidence that external dependents of `ftl-reasons` were inspected for `reasons_lib` imports.

The `find_documented_dependent_removal_checks` result is noisy: it returns many matches for the domain term “dependents” in reasoning code and docs, but no actual external dependent audit. Its `total_count: 399` should not be interpreted as 399 external dependents.

## Practical removal check

Before deleting the shim, the audit should be:

1. Search GitHub code for import-form patterns:
   - `reasons_lib`
   - `import reasons_lib`
   - `from reasons_lib`
   - `reasons_lib.api`
   - `from reasons_lib.api`
2. Search PyPI/reverse-dependency metadata for `ftl-reasons`, then inspect dependent source for those import paths.
3. If both are empty, remove:
   - `reasons_lib/__init__.py`
   - `reasons_lib/api.py`
   - `"reasons_lib"` from `pyproject.toml` `[tool.setuptools] packages`
4. Update current docs in `CLAUDE.md` lines 24 and 35. Leave historical `CHANGELOG.md` line 136 intact, optionally adding a new changelog entry recording the removal.

The local evidence supports “no internal Python code uses this shim,” but it does **not** yet support “safe to remove externally.”

## Topics to Explore

- [file] `pyproject.toml` — Confirms the shim is still included in `tool.setuptools.packages` and that the distribution name is `ftl-reasons`.
- [file] `reasons_lib/__init__.py` — The top-level compatibility shim re-exporting `reasons`.
- [file] `reasons_lib/api.py` — The API compatibility shim re-exporting `reasons.api`.
- [general] `github-code-search-queries` — The exact import-form queries needed to validate external Python consumers.
- [general] `pypi-reverse-dependencies-for-ftl-reasons` — How to inspect dependents of the actual distribution name before removing import aliases.

## Beliefs

- `reasons-lib-is-packaged` — `reasons_lib` is currently included in `pyproject.toml` `[tool.setuptools].packages`.
- `reasons-lib-is-a-shim` — `reasons_lib/__init__.py` and `reasons_lib/api.py` only star-import from `reasons` and `reasons.api`.
- `internal-python-code-has-no-reasons-lib-references` — The repository Python-reference search for `reasons_lib` returned zero matches.
- `pypi-dependent-search-requires-ftl-reasons` — `reasons_lib` is an import path, while the PyPI distribution name is `ftl-reasons`.
- `external-dependent-audit-is-missing` — The observations contain no GitHub code search or PyPI reverse-dependency results for `reasons_lib` or `reasons_lib.api`.
