---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: No tests reference `reasons_lib`; add tests comparing `dir()` and `__all__` across shims and source modules

# Backwards-Compatibility Shim Testing

## What this task is about

`reasons_lib/` is a backwards-compatibility shim package. Its two modules are three lines each and simply re-export the public surface of `reasons`:

- `reasons_lib/__init__.py` (line 2): `from reasons import *`
- `reasons_lib/api.py` (line 2): `from reasons.api import *`

Because `from <module> import *` obeys Python's default rule (or the source module's `__all__` when defined), the *effective* API of every shim module is supposed to mirror its source module exactly. If a name is deleted/renamed in `reasons`, or if someone adds an `__all__` to a source module, the shim's public surface silently changes. Nobody currently guards against that: the search for `reasons_lib` across tests returns **0 matches** (`check_tests_for_reasons_lib.total_count == 0`).

The task is to add parametrized tests that verify, for every shim/source pair, that the public names produced by `dir()` (and `__all__` when present) are consistent.

## Why it matters (current state)

Neither side defines `__all__` right now:

- `find_all_in_source_package` → **0 matches** (`reasons/__init__.py` 59 lines, `reasons/api.py` 6702 lines)
- `find_all_in_shim_package` → **0 matches**

That has two consequences worth flagging:

1. `reasons/__init__.py:3` does `from dataclasses import dataclass, field`, and because `reasons_lib/__init__.py` uses `import *`, `dataclass` and `field` **leak into `reasons_lib`** as public names. It also imports module-level names like `json`, `logging`, `os`, `sqlite3`, etc. in `reasons/api.py:10-23`, which are likewise re-exported by `reasons_lib/api.py`. A `dir()` comparison test would have caught a divergence here if the intent were to *curate* the API; for now it verifies the *mechanical* parity.
2. Because the shims use `import *`, adding `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py` (lines 6-59) would automatically tighten the shim. The test should therefore be written so it works **before and after** an `__all__` is added — i.e., it compares the *effective* public API, not raw `dir()` sets.

A naive `dir(shim) == dir(source)` will fail because module dunders (`__name__`, `__file__`, `__package__`, `__spec__`, `__doc__`) differ between the shim and the source. Filter to non-underscore names.

## Test design

Add a new file such as `tests/test_compat_shims.py` that:

1. **Discovers shim modules dynamically** with `pkgutil.iter_modules` so new shims are covered without edits.
2. **Compares the effective public API**:
   - source side: `set(source.__all__)` if `__all__` is defined, else `{n for n in dir(source) if not n.startswith("_")}`
   - shim side: `{n for n in dir(shim) if not n.startswith("_")}` — because `from *` copies exactly `__all__` (when present) or all non-underscore names (when absent)
3. **Optionally asserts `__all__` consistency**: if `source.__all__` is defined, the shim's public names must equal it (this is already implied by (2), but a second assertion gives a sharper error message). Don't assert `shim.__all__ == source.__all__` — `from *` does **not** copy the `__all__` attribute itself onto the importer, so `getattr(shim, "__all__", None)` stays `None` even when the source declares one.

Example sketch:

```python
# tests/test_compat_shims.py
"""Ensure reasons_lib shims mirror reasons source modules.

reasons_lib/__init__.py and reasons_lib/api.py do `from reasons... import *`.
With no `__all__` in sources, `*` re-exports every non-underscore name. With
`__all__` defined, it re-exports exactly those names. Either way the shim's
public `dir()` must equal the source's effective public surface.
"""
import importlib
import pkgutil

import pytest

SHIM_PKG = "reasons_lib"
SOURCE_PKG = "reasons"


def _pairs():
    shim_pkg = importlib.import_module(SHIM_PKG)
    yield SHIM_PKG, SOURCE_PKG
    for info in pkgutil.iter_modules(shim_pkg.__path__):
        yield f"{SHIM_PKG}.{info.name}", f"{SOURCE_PKG}.{info.name}"


def _effective_public(mod):
    all_ = getattr(mod, "__all__", None)
    if all_ is not None:
        return set(all_)
    return {n for n in dir(mod) if not n.startswith("_")}


@pytest.mark.parametrize("shim_name,source_name", list(_pairs()))
def test_shim_public_dir_matches_source(shim_name, source_name):
    shim = importlib.import_module(shim_name)
    source = importlib.import_module(source_name)
    expected = _effective_public(source)
    actual = {n for n in dir(shim) if not n.startswith("_")}
    assert actual == expected, (
        f"{shim_name} vs {source_name}: "
        f"missing={expected - actual}, extra={actual - expected}"
    )


@pytest.mark.parametrize("shim_name,source_name", list(_pairs()))
def test_shim_all_matches_source_when_declared(shim_name, source_name):
    shim = importlib.import_module(shim_name)
    source = importlib.import_module(source_name)
    declared = getattr(source, "__all__", None)
    if declared is None:
        pytest.skip(f"{source_name} declares no __all__")
    assert set(declared) <= {n for n in dir(shim) if not n.startswith("_")}
```

This follows the existing style in `tests/test_api.py:1-24` (module-level `pytest.mark.parametrize`, fixtures where state is needed). No DB fixture is required: importing `reasons` and `reasons.api` only executes definitions (see the 200-line head of `reasons/api.py:1-200` — all module-level constants and function definitions, no I/O).

## Common pitfalls the tests should avoid

- **`__all__` is not copied by `import *`.** Do not compare `shim.__all__` to `source.__all__`; compare `shim`'s names to `source`'s declared `__all__`.
- **Module dunders differ.** Filter to names not starting with `_`.
- **Cached/imported modules differ.** `reasons/api.py` imports `json`, `os`, `logging`, `sqlite3`, `sys`, `copy`, `re`, `Path`, etc., and `reasons/__init__.py` imports `dataclass`, `field`. These are all "public" by `dir()`, so they appear on both sides today; if you later add `__all__`, the effective comparison still works.
- **One-to-one shim/source assumption.** `_pairs()` assumes every shim submodule has a source counterpart. If a shim module is ever added without one, the test will fail on import — which is the desired signal.

## Topics to Explore

- [file] `reasons/__init__.py` — The source `__init__` surface (`Justification`, `Node`, `Nogood`) that the shim currently re-exports via `import *` at line 2 of `reasons_lib/__init__.py`
- [file] `reasons/api.py` — The 6702-line public API (imports at lines 10-23, `DEFAULT_DB` near line 35, ~hundreds of top-level functions); check which names you'd actually want in an explicit `__all__`
- [file] `tests/test_api.py` — The existing test style (parametrized classes, `db_path` fixture) you should mirror for the new shim tests
- [general] `shim-discovery-strategy` — Whether to hardcode pairs or use `pkgutil.iter_modules` (recommended) to auto-cover future shims
- [general] `explicit-public-api` — Adding `__all__` to `reasons/__init__.py` and `reasons/api.py` to prevent `dataclass`/`json`/`os` leakage into `reasons_lib`, and how the new tests stay green either way

## Beliefs

- `reasons-lib-shims-use-star-import` — Both `reasons_lib/__init__.py` (line 2) and `reasons_lib/api.py` (line 2) re-export via `from ... import *`, so their public surface is derived entirely from the paired source module.
- `no-all-defined-anywhere` — Neither `reasons/__init__.py` nor `reasons/api.py` currently define `__all__`, so `import *` falls back to "all non-underscore names".
- `reasons-lib-has-zero-test-coverage` — No test in the repository references `reasons_lib` (0 pattern matches), so shim/source drift is currently unchecked.
- `import-star-does-not-copy-all` — `from source import *` does not copy the source's `__all__` attribute onto the importer; tests must compare shim `dir()` against source's declared `__all__`, not against `source.__all__`-as-an-object.
- `star-import-leaks-dataclasses-and-stdlib` — `from reasons import *` re-exports `dataclass` and `field` (imported at `reasons/__init__.py:3`), and `from reasons.api import *` re-exports `json`, `logging`, `os`, `sqlite3`, `sys`, `copy`, `re`, and `Path` (imported at `reasons/api.py:10-23`).
