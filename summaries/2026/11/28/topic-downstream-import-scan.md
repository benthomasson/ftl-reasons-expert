---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Search dependent repositories or package usage data for `import reasons_lib` / `from reasons_lib` before treating deletion as safe.

## Explanation

This check is a **pre-deletion compatibility gate**, not just a local cleanup check. `reasons_lib` is a shipped Python module name in the `ftl-reasons` distribution, so downstream repositories can import it even if this repository has no internal imports.

### What the observations show

- `find_reasons_lib_import_statements` searched for `(^|\s)(import|from)\s+reasons_lib\b` and returned `total_count: 0`. That means no normal `import reasons_lib` / `from reasons_lib ...` statements were found in the searched scope.
- `find_all_reasons_lib_references` searched for literal `reasons_lib` and also returned `total_count: 0`.
- `pyproject.toml:31` still ships the package: `packages = ["reasons", "reasons_lib"]`.
- `reasons_lib/__init__.py:1-2` identifies itself as a **backwards-compatibility shim** and does `from reasons import *`.
- `CLAUDE.md:24` says `reasons/` is “also aliased as reasons_lib for backwards compat”; `CLAUDE.md:35` documents `reasons_lib/` as the shim.
- `reasons/__init__.py` defines the real dataclasses (`Justification`, `Node`, `Nogood`) that the shim re-exports.
- `README.md` documents install/CLI usage but does not show Python import examples, so it cannot prove downstream import behavior either way.

### Important inconsistency

The literal `reasons_lib` reference search returned **0 matches**, but `pyproject.toml:31` and `CLAUDE.md:24/35` clearly contain the string `reasons_lib`. That means the reference search did **not** cover all repository files, or matches were filtered. Do not treat that zero count as proof that nothing references the shim.

The import-statement search is more targeted and useful for normal Python imports, but it still misses dynamic or indirect usage such as:

- `importlib.import_module("reasons_lib")`
- `__import__("reasons_lib")`
- string references in configs, docs, plugins, or tests
- downstream repositories not present in this codebase

### What is missing for deletion safety

The observations only cover local searches and file reads. They do **not** include:

- dependent-repository searches on GitHub/Sourcegraph/grep.app/etc.
- package usage or dependents data for `ftl-reasons`
- downstream tests/docs that import `reasons_lib`
- dynamic import searches
- a deprecation/release plan

### Conclusion

Local evidence suggests no in-repo Python import statements were found, but the shim is still packaged and explicitly maintained for backwards compatibility. Deletion is **not yet safe to treat as done**. Before removal, search external dependent repositories and package usage/dependents data. If deletion is approved later, also update `pyproject.toml:31` so the package list no longer includes `reasons_lib`.

## Topics to Explore

- [file] `pyproject.toml` — Verify the package list and versioning before removing `reasons_lib` from the distribution.
- [file] `reasons_lib/__init__.py` — Inspect the exact re-export surface downstream imports may rely on.
- [general] `downstream-repository-search` — Search GitHub/Sourcegraph/PyPI dependents for normal and dynamic `reasons_lib` imports.
- [general] `pypi-usage-and-dependents` — Check package download/dependency data to estimate external blast radius.
- [general] `deprecation-release-plan` — Decide whether to remove immediately, warn in release notes, or keep a deprecation window.

## Beliefs

- `reasons-lib-is-packaged` — `pyproject.toml:31` includes `"reasons_lib"` in `[tool.setuptools] packages`, so the shim is shipped in the distribution.
- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py:2` runs `from reasons import *`, making `reasons_lib` a star-import compatibility layer over `reasons`.
- `local-import-search-found-zero` — The observed import-statement search for `(^|\s)(import|from)\s+reasons_lib\b` returned `total_count: 0`.
- `literal-reference-search-has-coverage-gap` — The observed literal `reasons_lib` search returned 0 matches even though `pyproject.toml:31` and `CLAUDE.md` contain the string.
- `readme-omits-python-import-examples` — The 199-line README documents CLI usage but contains no `import reasons` or `import reasons_lib` examples, so it cannot prove downstream import behavior.
