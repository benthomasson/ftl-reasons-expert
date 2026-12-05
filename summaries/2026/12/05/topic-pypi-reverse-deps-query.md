---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Run `libraries.io/api/pypi/ftl-reasons/dependents` and cross-reference with a GitHub code search for `reasons_lib`, since the local evidence cannot answer the consumer question

## Explanation

The local repository can establish **what the package is and how `reasons_lib` is intended to work**, but it cannot establish **who actually consumes `ftl-reasons` or `reasons_lib` externally**. That is why the two external probes are needed:

1. **Libraries.io `/api/pypi/ftl-reasons/dependents`** — answers the package-level question: which published packages declare a dependency on `ftl-reasons`?
2. **GitHub code search for `reasons_lib`** — answers the source-level question: which public repositories import or reference the `reasons_lib` compatibility package?

### What the local evidence establishes

- `pyproject.toml` line 6 defines the distribution name as `ftl-reasons`, and line 7 sets version `0.59.0`. So the Libraries.io query must use `ftl-reasons`, not `reasons_lib`.
- `pyproject.toml` line 31 lists both `reasons` and `reasons_lib` as packages:
  ```toml
  packages = ["reasons", "reasons_lib"]
  ```
- `CLAUDE.md` line 24 says `reasons/` is importable as `import reasons` and is “also aliased as reasons_lib for backwards compat.”
- `CLAUDE.md` line 35 describes `reasons_lib/` as a “backwards-compat shim — re-exports from reasons/.”
- `reasons_lib/__init__.py` line 2 confirms the shim behavior:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
- `CHANGELOG.md` line 136 mentions a Python API layer `reasons_lib.api` returning dicts for CLI and tool-call consumers. However, the provided observations only include `reasons_lib/__init__.py`; they do not include a `reasons_lib/api.py` file or prove how that API surface is exposed.

### Important terminology collision

The word **“dependents”** appears heavily in this codebase, but it means something different from PyPI dependents:

- `reasons/__init__.py` line 38 defines:
  ```python
  dependents: set[str] = field(default_factory=set)  # reverse index
  ```
  This is the belief-network reverse index: which belief nodes depend on another node.
- `reasons/network.py` line 27 defines `_rebuild_dependents()`, which rebuilds that internal reverse index from justifications.
- `tests/test_dependents_integrity.py` tests that internal index, including `assert_clean()` calling `net.verify_dependents()`.

So the observed `dependents_code_references.total_count: 353` is **not** evidence of external PyPI consumers. It is mostly internal reasoning-network code and tests.

### Why the two external probes must be cross-referenced

- **Libraries.io dependents** are dependency-declaration-level. A package can declare `ftl-reasons` as a dependency without directly importing `reasons_lib`; it may import canonical `reasons`.
- **GitHub code search** is source-level. It can find repos that import `reasons_lib` but are not published packages, have undeclared dependencies, or are not indexed by Libraries.io.
- Neither source is complete: Libraries.io will miss private consumers and source-only users; GitHub search will miss private repos, non-GitHub code, dynamic imports, and code using canonical `import reasons`.
- The observed local `reasons_lib` grep has `total_count: 4`, all repo-local docs/config references (`CHANGELOG.md`, `CLAUDE.md`, `pyproject.toml`). There is no external consumer evidence in the observations.

### What is missing

The observations do **not** include:

- the actual JSON response from `https://libraries.io/api/pypi/ftl-reasons/dependents`
- the actual GitHub code-search results for `reasons_lib`
- whether `reasons_lib.api` exists as a real submodule
- whether consumers use `import reasons_lib`, `from reasons_lib import ...`, or canonical `import reasons`
- private-registry or private-repo consumer data

Therefore, the consumer question remains unanswered by the provided evidence. The correct next step is to run both external probes and reconcile package-level dependents with source-level import sites.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms exactly what the compatibility shim re-exports and whether it exposes only top-level names or also submodules like `reasons_lib.api`.
- [function] `reasons/network.py:_rebuild_dependents` — Shows the internal belief-network dependents index, which must not be confused with PyPI package dependents.
- [general] `libraries-io-dependents-response` — The actual endpoint JSON is missing and is the package-level evidence needed to answer who depends on `ftl-reasons`.
- [general] `github-code-search-reasons_lib` — The actual GitHub result set is missing and is the source-level evidence needed to find import sites outside this repo.
- [file] `pyproject.toml` — Package name, version, and package list determine the correct Libraries.io endpoint and the correct import names to search.

## Beliefs

- `ftl-reasons-is-the-pypi-distribution-name` — `pyproject.toml` line 6 sets `name = "ftl-reasons"`, so Libraries.io must be queried under `ftl-reasons`, not `reasons_lib`.
- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py` line 2 executes `from reasons import *`, and `CLAUDE.md` lines 24/35 call it a backwards-compat shim.
- `node-dependents-is-internal-reverse-index` — `reasons/__init__.py` line 38 defines `dependents` as a `set[str]` reverse index on belief nodes, not as PyPI consumers.
- `rebuild-dependents-repairs-internal-index` — `reasons/network.py` line 27 defines `_rebuild_dependents()`, which rebuilds the internal `Node.dependents` reverse index from justifications.
- `local-reasons-lib-search-cannot-identify-external-consumers` — The observed `reasons_lib` search has 4 repo-local matches and no external consumer data.
