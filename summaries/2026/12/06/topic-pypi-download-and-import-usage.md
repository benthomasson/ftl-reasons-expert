---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Estimate external import of `reasons_lib` (download stats, `pip` reinstall tests against pre-v0.3.0 code) before publishing a removal.

# Estimate external import of `reasons_lib` before removal

**Short answer:** The supplied observations are not sufficient to estimate external `reasons_lib` usage. The repo contains a compatibility shim and still packages it, but there are no download/statistics inputs, no reinstall/upgrade CI, no tests importing `reasons_lib`, and no pre-v0.3.0 release artifacts to test against.

## What the observations do show

- `reasons_lib/__init__.py` lines 1–2 is the entire observed shim: it says it is a backwards-compatibility shim and does `from reasons import *`.
- `pyproject.toml` line 31 still includes `reasons_lib` in `[tool.setuptools] packages = ["reasons", "reasons_lib"]`. A removal would therefore need to remove both the package directory and this packaging entry.
- `CHANGELOG.md` line 136 documents that the 0.1.0 Python API layer was `reasons_lib.api`. That is the key historical import surface to estimate.
- `CHANGELOG.md` lines 106–110 identify 0.3.0 as the rename/PyPI publication boundary: “Renamed from `rms` to `reasons`” and “Published to PyPI as `ftl-reasons`”.
- Pre-v0.3.0 releases are 0.1.0 (`CHANGELOG.md` lines 126–137) and 0.2.0 (`CHANGELOG.md` lines 112–124). However, `CHANGELOG.md` line 115 says 0.2.0 added PyPI packaging while line 110 says 0.3.0 was published to PyPI as `ftl-reasons`. You need to verify whether 0.1.0/0.2.0 were ever actually available on PyPI before designing a pip reinstall test against them.
- `.github/workflows/tests.yml` is the only workflow. The workflow-content search for `pip install|pip.*reinstall|pypistats|download|pre-v0.3.0|0.3.0` returned zero matches, so no existing CI job gathers download stats or tests old-version reinstall compatibility.
- The test import-path scan for `^\s*(from|import)\s+(reasons|reasons_lib)` returned zero matches. There is no observed test coverage exercising either import root.
- The repo-wide `reasons_lib` content search returned zero matches, which is inconsistent with `pyproject.toml` line 31 containing `reasons_lib`. Re-run that search with file paths and package data before trusting it.

## Important compatibility caveat

The observed shim only does:

```python
from reasons import *
```

`CHANGELOG.md` line 136 says the old API was `reasons_lib.api`. The supplied observations do not show a `reasons_lib/api.py` module. That means the shim as shown may support `import reasons_lib` or `from reasons_lib import X`, but it is not proven to support the historically documented `from reasons_lib.api import X` path. Any reinstall test must cover the exact old import forms, not just top-level `import reasons_lib`.

## How to estimate before publishing a removal

1. **Get package/version download stats.** Use `pypistats` or PyPI BigQuery data for `ftl-reasons`, comparing 0.1.0/0.2.0 downloads against later versions. This is only a proxy: PyPI does not expose module-level import stats.
2. **Inspect old release artifacts.** Download the 0.1.0, 0.2.0, and 0.3.0 wheels/sdists if they exist. Confirm whether `reasons_lib.api` was shipped and what import paths external code could have used.
3. **Search downstream code.** Use GitHub code search, Sourcegraph, or similar for `import reasons_lib`, `from reasons_lib`, and `reasons_lib.api`. This is a stronger signal than download counts.
4. **Add a reinstall/upgrade CI test.** In a clean venv, install an old version, run old-style import snippets, then `pip install --force-reinstall` or upgrade to the candidate release and re-run the snippets:
   - `python -c "import reasons_lib"`
   - `python -c "from reasons_lib.api import something"`
5. **If usage is non-zero, deprecate first.** Add a `DeprecationWarning` in `reasons_lib/__init__.py`, publish a release, wait, then remove only after observed usage drops or downstream projects migrate.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirm the exact compatibility surface, especially whether `reasons_lib.api` is supported.
- [file] `CHANGELOG.md` — Review 0.1.0, 0.2.0, and 0.3.0 entries for historical API names and PyPI publication status.
- [general] `pypistats-ftl-reasons` — Query version-level download statistics for pre-v0.3.0 releases.
- [general] `downstream-code-search` — Search GitHub/Sourcegraph for `reasons_lib` and `reasons_lib.api` imports.
- [file] `.github/workflows/tests.yml` — Add or inspect a CI matrix for old-version install and upgrade/reinstall tests.

## Beliefs

- `reasons-lib-is-packaged-as-backward-compat-shim` — `pyproject.toml` line 31 packages `reasons_lib`, and `reasons_lib/__init__.py` lines 1–2 define it as a backwards-compatibility shim.
- `reasons-lib-api-existed-in-0-1-0` — `CHANGELOG.md` line 136 documents the 0.1.0 Python API layer as `reasons_lib.api`.
- `v0-3-0-is-the-rename-boundary` — `CHANGELOG.md` lines 106–110 mark 0.3.0 as the rename from `rms` to `reasons` and the PyPI publication as `ftl-reasons`.
- `repo-lacks-pip-reinstall-ci` — The only workflow is `.github/workflows/tests.yml`, and the workflow search for pip reinstall/download/pypistats patterns returned zero matches.
- `tests-do-not-import-reasons-or-reasons-lib` — The test import-path scan for `from|import reasons|reasons_lib` returned zero matches.
