---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: How `import pkg.sub` executes `pkg/__init__.py` first and then uses `pkg.__path__` to locate `pkg/sub.py`, and how that interacts with names imported by `from pkg import *`.

## Import resolution for `pkg.sub`

For a normal package import such as `import pkg.sub`, Python does roughly this:

1. Import the parent package `pkg` first, if it is not already in `sys.modules`.
2. Execute `pkg/__init__.py` in the `pkg` module namespace.
3. Because `pkg` is a package, the import machinery sets `pkg.__path__` to the package search locations.
4. Use that `pkg.__path__` to find and load `pkg/sub.py` — or `pkg/sub/__init__.py` if `sub` is itself a package.
5. Bind `sub` as an attribute on `pkg`, so `pkg.sub` refers to the loaded submodule.

If `pkg` is already loaded, step 2 is skipped because the package is cached in `sys.modules`; only the submodule lookup happens.

## In this codebase

`reasons/__init__.py` is a package initializer. It imports `dataclass` and `field` at `reasons/__init__.py:2`, then defines the public dataclasses `Justification`, `Node`, and `Nogood` beginning around lines 5–6, 25–26, and 51–52. The observations do not show any submodule imports inside `reasons/__init__.py`.

The only observed import of a `reasons` submodule is:

- `tests/test_llm.py:10` — `import reasons.llm as llm_module`

That statement first ensures `reasons` is imported, which executes `reasons/__init__.py` if needed. Then the import system uses the package’s `reasons.__path__` to locate `reasons/llm.py` or `reasons/llm/__init__.py`. The repository has no source-level references to `__path__` itself — `find_dunder_path_usage` found 0 matches — so `__path__` is being used by Python’s import machinery, not by application code.

## Interaction with `from pkg import *`

`reasons_lib/__init__.py:2` contains:

```python
from reasons import *  # noqa: F401,F403
```

This first imports `reasons`, which executes `reasons/__init__.py` if `reasons` is not already loaded. It then copies the package’s star-importable names into `reasons_lib`.

It does **not** search `reasons.__path__` for submodules. `from reasons import *` does not automatically import `reasons.llm`; submodules become available only if they are explicitly imported somewhere, such as the `import reasons.llm as llm_module` at `tests/test_llm.py:10`.

The repository has no `__all__` definitions — `find_dunder_all_definitions` found 0 matches. Therefore, Python’s default star-import behavior applies: names in the `reasons` package namespace that do not start with `_` are exported. After `reasons/__init__.py` runs, that includes:

- `dataclass`
- `field`
- `Justification`
- `Node`
- `Nogood`

So `reasons_lib` currently re-exports those names, including the imported `dataclass` and `field` helpers. It does not re-export `reasons.llm` unless `reasons/__init__.py` explicitly imported `llm`, which is not observed.

Also note the caching nuance: if `reasons_lib` is imported first, the `from reasons import *` causes `reasons/__init__.py` to execute. A later `import reasons.llm as llm_module` will reuse the cached `reasons` package and only load the `llm` submodule.

The observations do not show `reasons/llm.py`, so we cannot determine what that submodule imports or whether it depends on names defined in `reasons/__init__.py`. They also returned only 58 of 59 lines from `reasons/__init__.py`, though the repository-wide search found no `__all__`.

## Topics to Explore

- [file] `reasons/__init__.py` — Review the full package initializer, including the one line not returned, and confirm which names are intentionally public.
- [file] `reasons/llm.py` — Inspect the submodule imported at `tests/test_llm.py:10` and see whether it relies on package-level state or names.
- [file] `reasons_lib/__init__.py` — Confirm the wildcard re-export and decide whether `__all__` should be added to avoid leaking `dataclass` and `field`.
- [file] `tests/test_llm.py` — See the concrete `import reasons.llm as llm_module` usage and surrounding test setup.
- [general] `python-import-machinery` — Deepen understanding of `sys.modules`, package `__path__`, and `from package import *` semantics.

## Beliefs

- `reasons-init-defines-public-dataclasses` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` as public dataclasses.
- `reasons-lib-wildcard-import-exposes-dataclass-and-field` — Because `reasons_lib/__init__.py:2` uses `from reasons import *` and no `__all__` exists, `dataclass` and `field` are currently public re-exports.
- `star-import-does-not-import-reasons-llm` — `from reasons import *` in `reasons_lib/__init__.py:2` does not cause `reasons.llm` to be imported.
- `reasons-llm-import-requires-package-init` — `import reasons.llm as llm_module` at `tests/test_llm.py:10` requires `reasons/__init__.py` to execute before `reasons/llm.py` is loaded, unless `reasons` is already cached.
- `no-explicit-dunder-path-usage` — The codebase contains no source-level references to `__path__`; submodule lookup relies on Python’s package import machinery.
