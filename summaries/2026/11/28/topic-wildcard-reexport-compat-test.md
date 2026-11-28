---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: A pytest comparing public names in `reasons` vs. `reasons_lib` would detect wildcard re-export regressions.

## Explanation

`reasons_lib` is not an independent API. It is a compatibility shim whose entire implementation is effectively:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

That wildcard import is in `reasons_lib/__init__.py` (line 2 in a 1-based listing; the observation reports the file as 3 lines).

Neither package `__init__.py` defines `__all__`: `search_dunder_all_in_package_inits` returned `0` matches. Therefore Python’s default wildcard-import behavior applies: `from reasons import *` copies every non-underscore name from `reasons` into `reasons_lib` at import time.

That means the shim’s public surface is derived from `reasons/__init__.py`. In the observed file, that includes the classes `Justification`, `Node`, and `Nogood`, and it also includes `dataclass` and `field`, because `reasons/__init__.py` line 3 imports them publicly:

```python
from dataclasses import dataclass, field
```

So a pytest that computes public names for both modules and compares them would be testing the shim contract directly. For example:

```python
def public_names(module):
    return {name for name in dir(module) if not name.startswith("_")}

def test_reasons_lib_reexports_reasons_public_names():
    import reasons
    import reasons_lib

    assert public_names(reasons) <= public_names(reasons_lib)
```

or, more strictly, equality to catch extra accidental public names too.

This test would detect wildcard re-export regressions such as:

- `reasons_lib/__init__.py` being changed from `from reasons import *` to an explicit import list that omits `Node` or `Nogood`.
- `reasons/__init__.py` gaining an `__all__` that omits names still present in the module, while `reasons_lib` continues to rely on `from reasons import *`.
- A public class or name being added to `reasons/__init__.py` and not being re-exported by `reasons_lib`.
- `reasons_lib` gaining an `__all__` that restricts wildcard exports from the shim itself.

The current test suite does not do this. `tests/test_api.py` imports `from reasons import api` at line 5 and tests the functional API, but `search_reasons_lib_references` found `0` references to `reasons_lib`, and `search_public_name_or_parity_tests` found `0` matches for public-name/parity tests. `pyproject.toml` does ship `reasons_lib` as a package, so the shim is real distribution surface, not dead code.

One caveat: `tests/test_api.py` line 5 also imports `reasons.api`, which binds an `api` attribute onto the `reasons` package. If a parity test imports `reasons_lib` before vs. after that submodule import, the shim’s snapshot can differ. A robust parity test should control import order, or run the comparison in a fresh subprocess.

Also, the search named `search_wildcard_imports_in_package_inits` returned `0` matches even though `reasons_lib/__init__.py` visibly contains `from reasons import *`; that search result appears inconsistent with the file content. The file content should be treated as authoritative.

## Topics to Explore

- [file] `reasons/__init__.py` — Defines the public dataclasses and currently leaks `dataclass` and `field` as public imports; consider whether `__all__` should be introduced.
- [file] `reasons_lib/__init__.py` — The compatibility shim whose behavior is entirely determined by wildcard import semantics.
- [file] `tests/test_api.py` — Shows the existing API test style and imports `reasons.api`, which can affect package namespace shape.
- [general] `wildcard-import-semantics` — Python `import *` behavior with and without `__all__`, including import-time snapshot effects.
- [general] `reasons-lib-parity-test` — Design a robust parity test that compares actual module attributes and effective wildcard exports in a controlled import order.

## Beliefs

- `reasons-lib-is-wildcard-shim` — `reasons_lib/__init__.py` re-exports `reasons` via `from reasons import *`.
- `no-explicit-all-in-package-inits` — Neither `reasons/__init__.py` nor `reasons_lib/__init__.py` defines `__all__`.
- `wildcard-export-includes-incidental-public-imports` — Because `reasons/__init__.py` imports `dataclass` and `field` publicly, `from reasons import *` exposes them through `reasons_lib` as well.
- `no-existing-reasons-lib-parity-tests` — Repository search found zero references to `reasons_lib` and zero public-name/parity tests.
- `both-packages-are-published` — `pyproject.toml` lists both `reasons` and `reasons_lib` in `[tool.setuptools].packages`.
