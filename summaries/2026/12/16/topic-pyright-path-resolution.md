---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Whether pyright treats `reasons` as local source or as an external library in CI

## Answer

Based on the observations, **there is no evidence that pyright runs in CI at all**, so the codebase does not establish whether pyright treats `reasons` as local source or as an external library **in CI**. The relevant CI workflow exists at `.github/workflows/tests.yml`, but the targeted search for `pyright`, `basedpyright`, `reasons_lib`, `pip install`, `uv sync`, or `poetry install` in workflow files returned **0 matches**.

The only `pyright|basedpyright` search hits are false positives: `.git/hooks/pre-rebase.sample:3`, `LICENSE:3`, and `LICENSE:12` match because the word “Copyright” contains the substring “pyright”. There is no real pyright configuration or invocation in the observed search results.

Relevant local-package evidence:

- `pyproject.toml:30-31` declares both packages locally:
  ```toml
  [tool.setuptools]
  packages = ["reasons", "reasons_lib"]
  ```
- `reasons/__init__.py` is a real local Python package containing `Justification`, `Node`, and `Nogood`.
- `reasons_lib/__init__.py:2` is only a compatibility shim:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
- A search for `reasons_lib` imports found **0 matches**, so nothing in the observed code imports that shim.

So: **pyright is not shown to be part of CI.** If pyright were run from the repository root without a non-editable install, it would normally resolve `import reasons` to the local `reasons/__init__.py` because that directory is present in the workspace and declared as a setuptools package. If CI installed `ftl-reasons` non-editably and pyright used the installed environment, it could instead resolve to the site-packages copy. But the observations do not show an install step or a pyright invocation, so that distinction cannot be confirmed.

What is missing:

- Full contents of `.github/workflows/tests.yml`
- Any indirect invocation through a `Makefile`, `tox`, `nox`, pre-commit hook, or custom action
- Any `pyrightconfig.json` or equivalent config file listing
- Whether CI uses editable install, wheel install, or no install
- Pyright execution environment / `extraPaths` / venv settings

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full CI workflow to confirm what commands actually run, including any indirect type-checking step.
- [file] `pyproject.toml` — Check for missing pyright config and confirm packaging settings at `[tool.setuptools]`.
- [file] `reasons_lib/__init__.py` — Understand whether the compatibility shim is expected to affect import resolution or type checking.
- [general] `pyright-import-resolution` — Learn how pyright resolves `import reasons` from workspace source vs installed site-packages.
- [general] `ci-install-mode` — Determine whether CI installs the project editable, non-editable, or not at all.

## Beliefs

- `no-pyright-config-in-pyproject` — `pyproject.toml` contains no `[tool.pyright]` or `[tool.basedpyright]` section among its 35 lines.
- `no-pyright-in-ci-workflow-search` — A search of `.github/workflows` for `pyright|basedpyright|reasons_lib|pip install|uv sync|poetry install` returned 0 matches.
- `reasons-is-declared-local-package` — `pyproject.toml:31` declares `reasons` and `reasons_lib` as setuptools packages.
- `reasons-lib-shim-imports-reasons` — `reasons_lib/__init__.py:2` does `from reasons import *`.
- `reasons-lib-has-no-internal-imports` — A search for `reasons_lib` found 0 matches in the codebase.
