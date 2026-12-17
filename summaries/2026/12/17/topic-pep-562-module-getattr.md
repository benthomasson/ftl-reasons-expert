---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The pattern most likely to be used if lazy submodule resolution is introduced; understanding it clarifies which packaging failures are detectable at build time vs. runtime.

## Likely lazy pattern: PEP 562 module `__getattr__`

The observations show **no lazy submodule resolver today**: `reasons/__init__.py` eagerly imports `dataclass`/`field` and defines `Justification`, `Node`, and `Nogood`; the only `importlib` matches are `importlib.metadata.version` in `reasons/metadata.py:17` and `reasons/cli.py:13`. There is no `__getattr__`, `__dir__`, or `importlib.import_module` usage in the observed search results.

If lazy submodule resolution is introduced, the most likely pattern is a **module-level `__getattr__` in `reasons/__init__.py`**, backed by `importlib.import_module`, with `__all__` and probably `__dir__`. This is the standard-library approach for Python `>=3.10` (`pyproject.toml` line 11) and requires no new dependency.

Roughly:

```python
# reasons/__init__.py
from importlib import import_module

__all__ = ["Justification", "Node", "Nogood", "cluster", ...]

_LAZY_SUBMODULES = {
    "cluster": "reasons.cluster",
    "mcp_server": "reasons.mcp_server",
    # ...
}

def __getattr__(name):
    try:
        target = _LAZY_SUBMODULES[name]
    except KeyError:
        raise AttributeError(f"module {__name__!r} has no attribute {name!r}") from None

    module = import_module(target)
    globals()[name] = module
    return module

def __dir__():
    return sorted(set(globals()) | set(__all__))
```

This makes `reasons.cluster` or `from reasons import cluster` import `reasons.cluster` only on first access. The resolved module is usually cached in `globals()` so later accesses are normal attribute lookups.

## Why this matters for build-time vs runtime failures

The build backend is setuptools (`pyproject.toml` lines 2–3). Setuptools packages what is configured in `[tool.setuptools] packages` (`pyproject.toml` line 31):

```toml
packages = ["reasons", "reasons_lib"]
```

It does **not** execute `reasons.__getattr__` or resolve lazy import strings during a normal wheel build. Therefore many lazy-import packaging problems are **runtime failures**, not build failures.

| Failure | Detectable at build time? | Runtime symptom |
|---|---:|---|
| Typo in a lazy mapping such as `"cluster": "reasons.clusterr"` | No | `ModuleNotFoundError`/`ImportError` on first attribute access |
| Lazy target is a subpackage not included in `packages = [...]` | Usually no; the wheel can build successfully while omitting it | `ModuleNotFoundError` or an `AttributeError` raised by `__getattr__` |
| Lazy target is a plain module file inside `reasons/` | Usually yes, because `reasons` itself is packaged | Works if the file is in the wheel |
| Optional dependency missing from an extra in `pyproject.toml` lines 14–24 | No build failure; extras are metadata | `ImportError` when the lazy path or console script imports it |
| Console script target missing, e.g. `reasons.cli:main` (`pyproject.toml` lines 27–28) | No; setuptools emits the script from a string | Script fails when executed |
| Malformed `pyproject.toml` or invalid package configuration | Yes | Build/install fails before runtime |

Two important observed details:

1. `reasons_lib/__init__.py:2` does `from reasons import *`. If `reasons.__all__` later includes lazy submodules, importing `reasons_lib` will force resolution of every name in `__all__` at shim-import time, partially defeating laziness. If `__all__` omits lazy submodules, `reasons_lib` will not reexport them. Today, because `reasons/__init__.py` has no `__all__`, the star import also reexports imported names such as `dataclass` and `field`.
2. A lazy target that is a **subpackage** like `reasons/foo/__init__.py` must be included in packaging. With the explicit `packages = ["reasons", "reasons_lib"]` list at `pyproject.toml:31`, a new subpackage is not automatically included merely because lazy code references it by string.

The observations are insufficient to enumerate exact future failures because they do not show the intended lazy-name map, whether `reasons` has subpackages, the final `__all__`, or the contents of a built wheel. The pattern and the build/runtime boundary are clear, but the concrete lazy targets are not.

## Topics to Explore

- [file] `reasons/__init__.py` — The PEP 562 `__getattr__`/`__dir__`/`__all__` implementation would live here and define lazy export behavior.
- [file] `reasons_lib/__init__.py` — The star-import shim may eagerly resolve lazy names or fail to preserve compatibility.
- [file] `pyproject.toml` — The explicit package list, extras, and console-script targets define what is packaged versus what only fails at runtime.
- [general] `wheel-contents-audit` — Build a wheel and inspect its contents to confirm lazy subpackages are actually included.
- [general] `lazy-import-smoke-tests` — Test lazy imports and console entry points in a clean install with and without optional extras.

## Beliefs

- `reasons-init-has-no-lazy-hook` — `reasons/__init__.py` eagerly defines its public dataclasses and the observations show no `__getattr__`, `__dir__`, or `importlib.import_module` usage.
- `reasons-lib-reexports-via-star-import` — `reasons_lib/__init__.py:2` runs `from reasons import *`, so its behavior depends on `reasons.__all__` and can force lazy attributes at shim import.
- `setuptools-packages-list-is-explicit` — `pyproject.toml:31` explicitly packages only `reasons` and `reasons_lib`, so lazy subpackages must be added or otherwise discovered to appear in a wheel.
- `console-script-targets-are-declared-as-strings` — `pyproject.toml:27-28` declares `reasons.cli:main` and `reasons.mcp_server:main`; setuptools does not import those targets while building scripts.
- `optional-dependencies-are-metadata-not-runtime-imports` — `pyproject.toml:14-24` defines extras as installation metadata; missing optional packages surface only when runtime code imports them.
