---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Check release history, package consumers, and support issues to determine whether external users may still import `reasons_lib`.

## Assessment

Short answer: **external users may still import `reasons_lib`, and the current package intentionally keeps a shim for that, but the observations do not prove whether anyone actually does.** The stronger compatibility risk is that the observed shim only supports `import reasons_lib` / `from reasons_lib import *`; it does **not** visibly preserve the old `reasons_lib.api` submodule path.

### Release history

`CHANGELOG.md` shows the relevant rename timeline:

- In `[0.1.0]`, the project added a “Python API layer (`reasons_lib.api`)”.
- In `[0.3.0]`, it says: “Renamed from `rms` to `reasons` (CLI, library, package)” and “Published to PyPI as `ftl-reasons`”.

That means code written against versions before `0.3.0` had a plausible reason to import from `reasons_lib`, especially `reasons_lib.api`. After `0.3.0`, the canonical import path became `reasons`.

### Package consumers in the current tree

The current package still ships `reasons_lib`:

- `pyproject.toml:31`: `packages = ["reasons", "reasons_lib"]`
- `reasons_lib/__init__.py:1-3`:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```

So the current distribution is intentionally structured so that `import reasons_lib` can still resolve. That is evidence maintainers wanted to preserve some backwards compatibility.

However, there are **no internal consumers or tests**:

- `all_reasons_lib_references.total_count` is `0`.
- `tests_importing_reasons_lib.total_count` is `0`.

So the shim is not exercised by the project’s own source search or test suite. That means we cannot rely on CI to catch breakage in `reasons_lib`.

`README.md` only documents the `reasons` CLI and package usage; it does not advertise `reasons_lib`, so new users are not being directed to it.

### Support issues

The observed `.github` directory only contains:

- `.github/workflows/`
- `.github/workflows/tests.yml`

There is no observed issue-template data, FAQ, migration guide, or support-issue search result mentioning `reasons_lib`. Therefore the observations are **insufficient to determine whether external users have reported import problems** or are still actively using `reasons_lib`.

### Important compatibility risk

The old API path mentioned in the changelog is `reasons_lib.api`. The observed shim is only:

```python
from reasons import *
```

There is no observed `sys.modules` alias and no observed `reasons_lib/api.py`. Unless another file exists that was not included in the observations, code doing:

```python
import reasons_lib.api
```

or:

```python
from reasons_lib.api import something
```

may not work, even though:

```python
import reasons_lib
```

does work.

### Inconsistency / missing data

- `CHANGELOG.md` only goes up to `[0.18.0]`, while `pyproject.toml` declares version `0.58.0`. The changelog appears incomplete or out of sync.
- We do not have PyPI download stats, reverse-dependency data, GitHub code-search results, GitHub issue search results, or a full listing of `reasons_lib/`.
- We cannot confirm actual external usage or whether `reasons_lib.api` has a compatibility shim elsewhere.

**Conclusion:** Treat `reasons_lib` as a shipped backwards-compatibility surface that external users *may* still rely on, especially users from pre-`0.3.0` releases. Do not remove it without checking PyPI/reverse dependency usage and verifying whether the old `reasons_lib.api` path still works.

## Topics to Explore

- [file] `reasons_lib/` — List all files to determine whether `reasons_lib/api.py` or another submodule shim exists.
- [function] `reasons/__init__.py:__all__` — Check what `from reasons import *` actually exports and whether it covers old `reasons_lib` public names.
- [general] `PyPI reverse dependencies` — Search PyPI/library usage data and GitHub code search for real `reasons_lib` imports.
- [general] `GitHub issue search for reasons_lib` — Look for migration reports, import failures, or support requests mentioning `reasons_lib` or `rms`.
- [file] `CHANGELOG.md` — Cross-check whether any later release notes mention deprecation or removal of `reasons_lib`.

## Beliefs

- `reasons-lib-is-shipped-as-a-package` — `pyproject.toml:31` includes `reasons_lib` in `[tool.setuptools] packages`.
- `reasons-lib-init-re-exports-reasons` — `reasons_lib/__init__.py:1-3` imports all names from `reasons`.
- `reasons-lib-was-the-pre-rename-python-api` — `CHANGELOG.md` `[0.1.0]` documents `reasons_lib.api`; `[0.3.0]` records the rename to `reasons`.
- `reasons-lib-has-no-internal-test-coverage` — The gathered searches found `0` `reasons_lib` references and `0` test imports.
- `reasons-lib-shim-does-not-obviously-alias-api-submodule` — The observed shim contains only a star import and does not itself provide a `reasons_lib.api` alias.
