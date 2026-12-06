---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Distinguish package-level declared dependents from code-level `reasons_lib` imports.

The observations show two different meanings of “dependents” that should not be conflated:

1. **Package-level declarations** in `pyproject.toml`
2. **Code-level imports / domain-level dependency tracking** in the `reasons` package

## 1. Package-level declaration: `reasons_lib` is a shipped compatibility package

`pyproject.toml` explicitly declares both packages:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

This appears at `pyproject.toml` line 31. That means `reasons_lib` is part of the distribution artifact — it will be included when the project is built/packaged. It does **not** mean internal code imports `reasons_lib`, and it does **not** mean `reasons_lib` is a dependency of `reasons`.

The file `reasons_lib/__init__.py` confirms its role:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

So `reasons_lib` is a compatibility facade that re-exports the public API from `reasons`. Documentation agrees:

- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and “also aliased as reasons_lib for backwards compat”
- `CLAUDE.md:35` describes `reasons_lib/` as a “backwards-compat shim — re-exports from reasons/”
- `CHANGELOG.md:136` references the older `reasons_lib.api` Python API layer

Also note `pyproject.toml:12` has `dependencies = []`, and `pyproject.toml:14` starts `[project.optional-dependencies]`. Those are package metadata and extras, not evidence of internal `reasons_lib` imports.

## 2. Code-level `reasons_lib` imports: none found

The observation `grep_reasons_lib_in_python` reports:

```json
"matches": [],
"total_count": 0
```

So there are **no literal `reasons_lib` references in Python source files** in the searched codebase. Internal Python code uses `reasons`, not `reasons_lib`. The shim exists for external/backwards-compatible consumers.

This is the key distinction: `reasons_lib` is **declared as a package** in `pyproject.toml`, but it is **not imported by code in this repository**.

## 3. “Dependents” inside the codebase usually means belief-network dependents

The broad grep for `dependents?` returns 460 matches, but many are domain-specific. The clearest example is in `reasons/__init__.py:38`:

```python
dependents: set[str] = field(default_factory=set)  # reverse index
```

That is `Node.dependents`, a reverse index of belief-node IDs in the reason-maintenance network. It is not a package dependency list.

Other examples confirm this domain meaning:

- `reasons/compact.py:44` sorts nodes by `len(n.dependents)`
- `reasons/compact.py:146` computes `dep_count = len(node.dependents)`
- `reasons/import_agent.py:31` defines `_fixup_dependents(network)`
- `reasons/import_agent.py:37` calls `network._rebuild_dependents()`
- `reasons/build_wiki.py:146` reads `node_detail.get("dependents", [])`

So when auditing package dependencies, do not count `Node.dependents` as package dependents. When auditing reasoning graph behavior, `Node.dependents` is the relevant reverse index.

## Summary

- `reasons_lib` is **declared as a package** in `pyproject.toml:31`.
- `reasons_lib/__init__.py:2` shows it is a shim re-exporting `reasons`.
- There are **zero code-level `reasons_lib` imports** in Python source (`grep_reasons_lib_in_python.total_count == 0`).
- The many `dependents` matches are mostly about `Node.dependents`, the belief-network reverse index, e.g. `reasons/__init__.py:38`, not package dependencies.
- Therefore, package metadata and runtime import graphs answer different questions here.

## Topics to Explore

- [file] `pyproject.toml` — Full package metadata, optional dependency extras, and the declared package list.
- [file] `reasons_lib/__init__.py` — The complete backwards-compatibility shim and what it re-exports.
- [function] `reasons/__init__.py:Node` — Defines the `dependents` reverse-index field used by the reason-maintenance system.
- [general] `package-metadata-vs-import-graph` — Why declared packages in build config are not the same as runtime import dependencies.
- [general] `dynamic-import-audit` — Check whether any dynamic or string-based imports of `reasons_lib` exist outside the literal grep.

## Beliefs

- `pyproject-declares-reasons-lib-package` — `pyproject.toml` line 31 lists `reasons_lib` in `[tool.setuptools] packages`.
- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py` line 2 re-exports the public API of `reasons` with `from reasons import *`.
- `code-has-no-literal-reasons-lib-imports` — The Python source grep for `reasons_lib` returns zero matches.
- `node-dependents-is-reverse-index` — `Node.dependents` at `reasons/__init__.py:38` is a set of belief-node IDs, not package dependents.
- `pyproject-runtime-dependencies-empty` — `pyproject.toml` line 12 declares `dependencies = []`; optional dependencies are separate extras.
