---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Both shim files carry "Backwards-compatibility shim" docstrings; worth verifying there is no removal plan or test coverage that pins the old import path.

## Explanation

The premise says “both shim files,” but the observations do **not** support “both.” The search found **33** files under `reasons_lib/` with the same “Backwards-compatibility shim” docstring at line 1:

- `reasons_lib/__init__.py:1`
- `reasons_lib/api.py:1`
- `reasons_lib/ask.py:1`
- `reasons_lib/build_wiki.py:1`
- …up to `reasons_lib/review_justifications.py:1`

The actual shim implementation is visible in `reasons_lib/__init__.py`:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

So the old import path `reasons_lib` still exists as a package-level re-export layer over `reasons`.

### Is there a removal plan?

The docs search did **not** find an explicit removal or deprecation plan for `reasons_lib`.

Relevant hits:

- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and is “also aliased as reasons_lib for backwards compat.”
- `CLAUDE.md:35` says `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/.”
- `CHANGELOG.md:136` mentions historical API layer usage: “Python API layer (`reasons_lib.api`) returning dicts...”

Those are documentation of the compatibility alias, not a scheduled removal. The other `search_docs_for_removal_or_deprecation_plan` matches are mostly unrelated false positives around words like “backward” and “remove.”

However, `pyproject.toml` still actively ships the shim package:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

That is important: the old import path is not merely a leftover file on disk; it is included in the built distribution. If someone removes `reasons_lib`, that packaging config must also change.

### Is there test coverage pinning the old import path?

The provided searches found **zero** matches for `reasons_lib` in both:

- `find_old_import_path_usages`
- `find_old_import_path_test_coverage`

If those searches were correctly scoped to source and test directories, then there is currently no observed test coverage that pins `reasons_lib` as an importable compatibility path.

But this is weak evidence by itself. The observations do not show:

- the actual `tests/` directory contents,
- the exact grep scope for those “zero matches” searches,
- whether packaging tests exist,
- git history or issue-tracker context for a planned removal.

### Bottom line

The concern is valid. The current evidence shows:

- `reasons_lib` is still packaged in `pyproject.toml`.
- 33 shim modules still carry backward-compatibility docstrings.
- Docs still describe `reasons_lib` as a backward-compat alias.
- No explicit removal plan was found.
- No test coverage referencing `reasons_lib` was found in the supplied searches.

So: **there is no evidence of a removal plan, but the old path is still shipped, and there appears to be no test pinning it.** Before removing it, verify the grep scopes, inspect `tests/`, and decide whether the shim should be formally deprecated, tested, or left in place.

## Topics to Explore

- [file] `pyproject.toml` — Contains `packages = ["reasons", "reasons_lib"]`; any removal of the shim must update packaging here.
- [file] `reasons_lib/__init__.py` — Shows the shim’s actual behavior: docstring plus `from reasons import *`.
- [general] `tests-search-scope` — Verify whether the zero-match searches actually covered the full `tests/` directory and packaging tests.
- [general] `deprecation-policy` — Check git history, CHANGELOG entries, and issue tracker for a scheduled removal of `reasons_lib`.
- [file] `CLAUDE.md` — Documents `reasons_lib` as a backwards-compat alias; useful for understanding intended support status.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — All observed `reasons_lib/*` modules carry a “Backwards-compatibility shim” docstring at line 1.
- `reasons-lib-re-exports-reasons` — `reasons_lib/__init__.py:2` re-exports from `reasons` via `from reasons import *`.
- `reasons-lib-is-packaged` — `pyproject.toml` includes `reasons_lib` in `[tool.setuptools] packages`.
- `no-test-coverage-for-reasons-lib-found` — The provided test-coverage search for `reasons_lib` returned zero matches.
- `no-explicit-removal-plan-found` — The docs search did not find a dated or versioned deprecation/removal plan for `reasons_lib`.
