---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Search external repositories, PyPI dependents, or GitHub code search for `from reasons_lib.api import` to confirm real downstream usage.

## Explanation

The requested step is not a code change; it is an evidence-gathering step to verify whether the legacy import path `from reasons_lib.api import ...` is actually used by downstream consumers. The observations you provided are **all internal to this checkout**. They contain internal grep results, package metadata, shim files, README search results, tests, and CI layout, but **no GitHub code search results, PyPI dependent list, or external repository hits**. Therefore, based on these observations alone, we **cannot confirm real downstream usage**.

What the observations do show:

- Internal grep for `from reasons_lib\.api import` returned `total_count: 0` in `find_internal_api_imports`.
- Broader internal grep for `from reasons_lib import|import reasons_lib` also returned `total_count: 0` in `find_other_reasons_lib_imports`.
- Tests do not reference `reasons_lib`: `inspect_tests_for_api_usage` returned `total_count: 0`.
- `reasons_lib/api.py:1-2` is explicitly a backwards-compatibility shim: its docstring says to use `from reasons.api`, and line 2 does `from reasons.api import *  # noqa: F401,F403`.
- `reasons_lib/__init__.py:1-2` is the same pattern for `import reasons`.
- `pyproject.toml` publishes `ftl-reasons` at version `0.59.0` and includes both top-level packages: `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]`. This means the legacy import path remains installable.
- `README.md:20` only mentions `pip install ftl-reasons`; it does not mention `reasons_lib`.
- The only observed workflow is `.github/workflows/tests.yml`; there is no observed publishing or dependency-search workflow.

So the internal evidence supports this claim: **the legacy shim exists and is shipped, but this repository does not use it internally.** That does not prove or disprove external use. A package can ship a compatibility module specifically for external users while never importing it itself.

To actually confirm real downstream usage, you would need external evidence such as:

1. **GitHub code search** for exact and broad variants:
   - `"from reasons_lib.api import"`
   - `"reasons_lib.api"`
   - `"from reasons_lib import"`
   - `"import reasons_lib"`
   - Add filters such as `language:Python` and exclude the current repository if visible.
   - GitHub code search only covers indexed public repos and may require authentication; `grep.app` or Sourcegraph are useful alternatives.

2. **PyPI dependent searches** for the distribution name `ftl-reasons`, not the import path. PyPI itself does not provide a direct reverse-dependency list, so use tools such as Libraries.io or deps.dev. A PyPI dependent would confirm package-level dependency, but not necessarily use of `from reasons_lib.api import ...`; you would still need to inspect that dependent’s source.

3. **Context inspection** of any hits: check whether the import is in runtime code versus tests/docs, whether it is vendored, which version of `ftl-reasons` it targets, and whether the repo is active.

Absence of results is weak evidence: private repositories, unindexed repos, notebooks, dynamic imports, and generated code may not appear in searches.

## Topics to Explore

- [general] `github-code-search-reasons-lib-api` — Run exact and broad external code searches for `from reasons_lib.api import`, `reasons_lib.api`, and `from reasons_lib import`, then inspect any non-test downstream hits.
- [repo] `ftl-reasons-pypi-dependents` — Use Libraries.io or deps.dev to find packages that depend on the `ftl-reasons` distribution and inspect their source for legacy imports.
- [file] `reasons/api.py` — Determine exactly which symbols `reasons_lib/api.py` re-exports via `from reasons.api import *`.
- [file] `.github/workflows/tests.yml` — Check whether the compatibility shim is covered by tests or whether it is completely untested.
- [general] `reasons-lib-deprecation-policy` — Review release history or changelog material for when `reasons_lib` was introduced and whether removal is planned.

## Beliefs

- `reasons-lib-api-is-backward-compatibility-shim` — `reasons_lib/api.py` re-exports `reasons.api` and its docstring says to use `from reasons.api` instead.
- `ftl-reasons-ships-reasons-and-reasons-lib` — `pyproject.toml` includes both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `internal-checkout-has-no-reasons-lib-imports` — Internal searches for both `from reasons_lib.api import` and broader `reasons_lib` imports returned zero matches.
- `external-downstream-usage-unconfirmed-by-observations` — The provided observations contain no GitHub code search, external repository, or PyPI dependent results.
- `readme-does-not-document-reasons-lib` — `README.md:20` documents `pip install ftl-reasons` only and does not mention `reasons_lib`.
