---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Search PyPI/library usage data and GitHub code search for real `reasons_lib` imports.

## What the observations actually contain

The gathered data is **local to this repository** — it does not include any PyPI download data, dependent-package metadata, or GitHub code-search results. So we can't yet answer "does anyone really import `reasons_lib`?" directly. What we *can* establish is the local situation and why the external search matters.

### `reasons_lib` is a deliberate, published shim

- `reasons_lib/__init__.py` is 3 lines (`total_lines: 3`, lines 0–3). Its docstring says: *"Backwards-compatibility shim — use `import reasons` instead."*
- Its only statement is `from reasons import *  # noqa: F401,F403` (line 2). So `reasons_lib` exposes exactly the same public surface as `reasons`.
- `pyproject.toml` (`[tool.setuptools]`, lines ~28–29) explicitly lists `packages = ["reasons", "reasons_lib"]`. This means the shim **is shipped in the built wheel** — it's not dead code that got excluded from packaging. The intent is clearly to let external users who did `import reasons_lib` keep working after the package was renamed to `reasons`.

Note the package name on PyPI is `ftl-reasons` (v0.59.0), not `reasons_lib` — so any library-usage query must be keyed on `ftl-reasons`.

### Internal usage is zero

Two local searches confirm it:

- `all_reasons_lib_references` — pattern `reasons_lib`, **0 matches**.
- `actual_import_statements` — pattern `from reasons_lib|import reasons_lib`, **0 matches**.

The README (`readme_usage_instructions`) reinforces this: every example uses the `reasons` CLI (`reasons init`, `reasons add …`, `reasons status`, …). There is no Python API example and no `import reasons_lib` anywhere in the docs. Even the entry points in `pyproject.toml` (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`) point at `reasons.*`, never `reasons_lib`.

`reasons_lib` also has no internal downstream consumers — nothing in `reasons/`, tests, or `.github/workflows/tests.yml` imports it.

### What is missing to answer the real question

The question specifically asks about **PyPI/library usage data and GitHub code search**. The observations omit all of that:

1. **PyPI usage data** — no `pypistats`, no Google BigQuery `file_downloads` extract, no `deps.dev` dependent list for `ftl-reasons`. Because downloads are per-distribution (`ftl-reasons`), not per-module, they can't even isolate `reasons_lib` usage — only overall adoption of the package.
2. **GitHub code search results** — no hits for `"from reasons_lib"`, `"import reasons_lib"`, or `"reasons_lib."` are provided. This would require an authenticated GitHub code-search request, and would only capture OSS repos where usage is committed (many downstream users install from PyPI without publishing code).
3. **Release history** — there's no changelog or git log showing when `reasons_lib` was introduced, what the pre-rename module was called, or whether removal was scheduled. Without that, you can't reason about the expected migration window.
4. **Publishing automation** — `publishing_or_pypi_references` shows **0 matches** for `pypi|twine|publish|upload|build`, and `.github/workflows` contains only `tests.yml`. So the release/publish pipeline (which would tell you how long the shim has been shipping) is not in the repo.

### How to actually run the search

Concretely, to answer the question you'd do:

- **PyPI**: query `pypistats` / BigQuery for `ftl-reasons` downloads and use `deps.dev` (`https://deps.dev/pypi/ftl-reasons/dependents`) for known dependents.
- **GitHub**: authenticated search for `"from reasons_lib import"` and `"import reasons_lib"` on `code` (unauthenticated search is heavily rate-limited and unreliable).
- **Cross-check**: for each downstream repo hit, inspect whether they pin an old `ftl-reasons` version — that tells you whether the shim is still load-bearing.

Bottom line from the data available: `reasons_lib` is a one-line re-export shim that **is** published but has **no internal consumers**, and the observations do not contain the external evidence needed to decide if it can be dropped.

## Topics to Explore

- [general] `pypi-dependent-packages` — Query `deps.dev` / BigQuery for `ftl-reasons` dependents to see who actually consumes the distribution that ships `reasons_lib`.
- [general] `github-code-search-queries` — Run authenticated GitHub code search for `"from reasons_lib import"` and `"import reasons_lib"` to find real external imports.
- [file] `pyproject.toml` — Confirm the packaging entry (`packages = ["reasons", "reasons_lib"]`) and whether release metadata/URLs hint at deprecation policy.
- [file] `reasons_lib/__init__.py` — Verify the shim's re-export semantics (`from reasons import *`) and whether `__all__` in `reasons/__init__.py` constrains what leaks through.
- [general] `reasons-lib-deprecation-plan` — Decide the removal timeline for the shim based on external usage evidence plus the package's minimum-supported-version policy.

## Beliefs

- `reasons-lib-is-a-shim` — `reasons_lib/__init__.py` consists solely of a docstring and `from reasons import *`, re-exporting the `reasons` public API with no additional code.
- `pyproject-ships-reasons-lib` — `pyproject.toml` lists `reasons_lib` in `[tool.setuptools].packages`, so the shim is included in built distributions.
- `no-internal-reasons-lib-imports` — The repository contains zero `import reasons_lib` or `from reasons_lib` statements (both local search patterns return 0 matches).
- `readme-references-reasons-cli-only` — Every usage example in `README.md` invokes the `reasons` CLI; the README never shows a Python `reasons_lib` (or `reasons`) import.
- `repo-has-no-publish-workflow` — `.github/workflows` contains only `tests.yml`, and the repo has no `twine`/`publish`/`upload` references, so the PyPI release path is not defined here.
