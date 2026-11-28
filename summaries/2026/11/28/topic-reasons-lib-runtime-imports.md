---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Check whether anything still imports `reasons_lib` instead of `reasons`, which determines whether these shims remain necessary.

## Findings

The repository no longer has any apparent Python consumers of `reasons_lib`.

- The Python-focused search for `reasons_lib` returned **0 matches**:
  - `find_reasons_lib_references_in_python.matches = []`
- The test-focused search for `reasons_lib` also returned **0 matches**:
  - `find_reasons_lib_in_tests.matches = []`
- The broader all-file search found **17 matches**, but they are documentation, packaging, or generated metadata references:
  - `CHANGELOG.md:136` mentions `reasons_lib.api` historically
  - `CLAUDE.md:24` says `reasons/` is “also aliased as reasons_lib for backwards compat”
  - `CLAUDE.md:35` describes `reasons_lib/` as a “backwards-compat shim”
  - `pyproject.toml:31` still packages `reasons_lib`
  - `.forge/proposed-entries.json:2-14` contains generated documentation entry names
- The dynamic-import scan found only three `__import__` uses, all in `tests/test_pg_dispatch.py:43`, `:59`, and `:85`, and all are `__import__("os")`. None involve `reasons_lib`.

The shim itself is small and unambiguous:

- `reasons_lib/__init__.py:1` documents it as a backwards-compatibility shim.
- `reasons_lib/__init__.py:2` performs `from reasons import *`.

So within this repository, **nothing still imports `reasons_lib` instead of `reasons`**. The shim is not needed for first-party code. However, the repository cannot prove that no downstream/external users import `reasons_lib`. Because `pyproject.toml:31` still includes it in `[tool.setuptools] packages`, removing it would also require a packaging change and likely a deprecation/removal decision based on external compatibility policy.

Bottom line: **the in-repo shim has no remaining internal consumers, so its necessity depends entirely on whether external callers still rely on the old `reasons_lib` import path.**

## Topics to Explore

- [file] `pyproject.toml` — Confirm whether `reasons_lib` is still intended to be shipped as part of the wheel/source package.
- [file] `CHANGELOG.md` — Look for documented deprecation, migration, or removal plans around `reasons_lib`.
- [file] `reasons/__init__.py` — Inspect the public export surface that `from reasons import *` re-exports through the shim.
- [general] `external-compatibility-policy` — Determine whether downstream users are expected to be protected from the `reasons_lib` to `reasons` rename.
- [general] `dynamic-import-audit` — Broaden the search beyond literal `reasons_lib` strings to catch computed import names or plugin loaders.

## Beliefs

- `no-python-imports-of-reasons-lib` — No Python or test files in the gathered observations reference `reasons_lib`.
- `reasons-lib-shim-reexports-reasons` — `reasons_lib/__init__.py` re-exports from `reasons` via `from reasons import *`.
- `pyproject-still-packages-reasons-lib` — `pyproject.toml:31` includes both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `docs-describe-reasons-lib-as-backwards-compat` — `CLAUDE.md:24` and `CLAUDE.md:35` describe `reasons_lib` as a backwards-compatibility alias/shim.
- `dynamic-import-scan-found-no-reasons-lib-consumers` — The only `__import__` matches are for `os` in `tests/test_pg_dispatch.py`, not `reasons_lib`.
