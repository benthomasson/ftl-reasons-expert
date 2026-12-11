---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: `reasons_lib/__init__.py:1-3` and `reasons_lib/api.py:1-3` are shims, so importer counts must be deduplicated across the two package names when measuring library (not PyPI) exposure.

## Why these shims affect importer counts

`reasons_lib/__init__.py:1-3` and `reasons_lib/api.py:1-3` are compatibility shims. The meaningful observed line in each file is a wildcard re-export:

- `reasons_lib/__init__.py:1` — `from reasons import *`
- `reasons_lib/api.py:1` — `from reasons.api import *`

They do not implement a separate library. Importing `reasons_lib` or `reasons_lib.api` ultimately uses the canonical implementation in `reasons/__init__.py` and `reasons/api.py`. For example, `reasons/__init__.py` defines the real public types such as `Justification` and `Node`, while `reasons/api.py` contains the real API functions and helpers.

`pyproject.toml` confirms this is one PyPI distribution named `ftl-reasons` version `0.59.0`, with both import packages shipped together:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

The documentation also calls this out directly: `CLAUDE.md:24` says `reasons` is “also aliased as reasons_lib for backwards compat”, and `CLAUDE.md:35` calls `reasons_lib/` a “backwards-compat shim — re-exports from reasons/”. `CHANGELOG.md:136` references `reasons_lib.api` as the older API path.

So when measuring **library exposure** rather than **PyPI distribution exposure**:

- Count one PyPI project: `ftl-reasons`.
- Count one downstream library consumer per external project/repo, even if it imports `reasons`, `reasons_lib`, or both.
- Normalize `reasons_lib.*` imports to `reasons.*` before deduplicating.
- Exclude the shim files themselves from “importer” counts. Their `from reasons...` lines are the alias implementation, not evidence of a downstream consumer.

In other words, summing “importers of `reasons`” plus “importers of `reasons_lib`” would double-count the same library usage.

One caveat: `reasons_lib_import_patterns` in the observations reports `0` matches for `^from reasons|^import reasons`, but the shim contents clearly show `from reasons import *` and `from reasons.api import *`. That `0` looks inconsistent with the file contents and should be treated as a query artifact until verified.

## Topics to Explore

- [file] `pyproject.toml` — Confirms that `ftl-reasons` ships both `reasons` and `reasons_lib` as import packages in one distribution.
- [file] `CLAUDE.md` — Documents the backwards-compatibility alias and shim intent for `reasons_lib`.
- [file] `reasons/api.py` — Contains the canonical API implementation that `reasons_lib/api.py:1` re-exports.
- [file] `tests/test_import_beliefs.py` — Contains `test_import_counts`; check whether it deduplicates aliases when counting imports.
- [general] `exposure-counting-unit` — Decide whether exposure is measured per repo, package, importer, or import statement before applying deduplication.

## Beliefs

- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py:1` wildcard-imports from `reasons`.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py:1` wildcard-imports from `reasons.api`.
- `ftl-reasons-ships-both-import-packages` — `pyproject.toml` lists both `reasons` and `reasons_lib` under `[tool.setuptools].packages`.
- `reasons-lib-is-backwards-compat-shim` — `CLAUDE.md:35` documents `reasons_lib/` as a backwards-compat shim.
- `importer-counts-require-alias-dedup` — Downstream projects importing either or both `reasons` and `reasons_lib` must be counted once for library exposure.
