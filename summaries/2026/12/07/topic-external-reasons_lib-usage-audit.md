---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search PyPI download stats and public GitHub for `import reasons_lib` to decide whether the deprecation step can be skipped or is required.

## Short answer

The observations **do not contain the PyPI download stats or public GitHub code-search results** needed to make this decision. They only contain:

1. a local codebase search for `reasons_lib`,
2. package/packaging metadata,
3. the shim implementation,
4. docs/changelog references.

From those, we can say the **internal codebase has no observed Python imports of `reasons_lib`** (`search_python_for_reasons_lib` has `total_count: 0`). But the package still ships `reasons_lib` as a backwards-compatibility shim: `pyproject.toml` lists both `reasons` and `reasons_lib` under `[tool.setuptools] packages`, and `reasons_lib/__init__.py` lines 1–2 say it is a backwards-compat shim and do `from reasons import *`.

That means the codebase evidence is consistent with **“skip deprecation only if external usage is proven zero”**, but it is **not sufficient to prove that external usage is zero**. The deprecation step is **required** if PyPI/GitHub searches show external consumers. It can be **skipped only** if public GitHub search, PyPI context, and project policy justify removing the shim without a warning window. The missing external evidence is decisive.

## What the observations establish

- `search_python_for_reasons_lib` returned no matches and `total_count: 0`. So no observed Python source in this codebase currently imports `reasons_lib`.
- `pyproject.toml` defines the distribution as `ftl-reasons` and packages both `reasons` and `reasons_lib`. So current releases still ship the shim.
- `reasons_lib/__init__.py` is only 3 lines and has no `DeprecationWarning`; it only re-exports from `reasons`.
- `CLAUDE.md` line 24 says `reasons/` is “also aliased as reasons_lib for backwards compat,” and line 35 describes `reasons_lib/` as the “backwards-compat shim — re-exports from reasons/.”
- `CHANGELOG.md` line 136 mentions `reasons_lib.api` historically, but that is an old `0.1.0` entry and is not evidence that current `reasons_lib.api` is supported by the present shim.
- The deprecation search matches are unrelated to `reasons_lib`: `reasons/api.py:4447` is a word in a list, and `reasons/cli.py:3263` / `reasons/cli.py:4093` are deprecated CLI aliases.

## What is still missing

To decide “skip vs required,” you still need:

- PyPI download stats for the actual distribution name, `ftl-reasons`. Note download counts are aggregate and do **not** prove anyone imports `reasons_lib`.
- Public GitHub code search for queries like:
  - `import reasons_lib`
  - `from reasons_lib import`
  - `reasons_lib.api`
- Some acknowledgment that public GitHub search misses private repos, vendored code, notebooks, and non-GitHub usage.

## Practical decision rule

- **Skip deprecation and remove now** only if external searches show no credible usage and project policy allows a hard removal.
- **Require deprecation first** if any external usage appears, or if you cannot rule out private consumers. In that case, add a `DeprecationWarning` in `reasons_lib/__init__.py`, document it in `CHANGELOG.md`, and set a removal version.

## Topics to Explore

- [general] `pypi-download-stats-ftl-reasons` — Query PyPI download stats for the real distribution name `ftl-reasons`; remember downloads do not prove `reasons_lib` imports.
- [general] `github-code-search-reasons_lib` — Search public GitHub for `import reasons_lib`, `from reasons_lib import`, and `reasons_lib.api`, and inspect any non-fork results.
- [file] `reasons_lib/__init__.py` — Confirm the shim has no `DeprecationWarning` and only re-exports top-level names from `reasons`.
- [file] `pyproject.toml` — Check that removing `reasons_lib` requires editing `[tool.setuptools] packages` and likely bumping the version.
- [general] `deprecation-and-removal-policy` — Decide whether the project requires a warning window before deleting a package listed in `pyproject.toml`.

## Beliefs

- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/__init__.py` lines 1–2 describe it as a backwards-compatibility shim and re-export from `reasons` with `from reasons import *`.
- `pyproject-packages-reasons-and-reasons-lib` — `pyproject.toml` `[tool.setuptools] packages` lists both `reasons` and `reasons_lib`.
- `observed-python-search-finds-no-reasons-lib-imports` — The `search_python_for_reasons_lib` result has `total_count: 0` and no matches.
- `changelog-references-reasons-lib-api` — `CHANGELOG.md` line 136 mentions `reasons_lib.api` as the historical Python API layer.
- `deprecation-search-matches-do-not-target-reasons-lib` — The only deprecation matches are in `reasons/api.py:4447`, `reasons/cli.py:3263`, and `reasons/cli.py:4093`, none of which mention `reasons_lib`.
