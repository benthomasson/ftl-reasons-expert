---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Compare with PEP 562 `__getattr__` or `sys.modules` aliasing to see what true dynamic forwarding would require.

# Comparing the current shim with PEP 562 and `sys.modules` aliasing

## 1. What the shim does today

`reasons_lib/__init__.py` is three lines long (`total_lines: 3`, `lines_returned: 2`):

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

That is a **one-shot copy**, not a forwarder. `from reasons import *` walks the source module’s `__dict__` (or `__all__`, if present) *at the moment `reasons_lib` is imported* and rebinds each name into `reasons_lib.__dict__`. After that moment, the two module namespaces are completely decoupled.

Three consequences fall straight out of the observation data:

- **No `__all__` in `reasons/__init__.py`.** The file imports `dataclass` and `field` from `dataclasses` at module scope (line 2 of `reasons/__init__.py`, before `@dataclass class Justification`). Because there is no `__all__`, the star import also copies `dataclass` and `field` into `reasons_lib` — an unintended leak.
- **Submodules are not forwarded.** `reasons/api.py` imports `Justification`, `pubsub`, `build_meta`, `Network`, `Storage` via relative imports (`from . import Justification`, `from . import pubsub`, `from .metadata import build_meta`, `from .network import Network`, `from .storage import PROPOSALS_SCHEMA, Storage`). None of those submodules is bound in `reasons/__init__.py`, so `from reasons import *` never sees them. `from reasons import api` works because CPython’s `_handle_fromlist` falls back to importing `reasons.api` — but `from reasons_lib import api` will *not* because there is no `reasons_lib/api.py` for the fallback to find.
- **Later additions to `reasons` are invisible.** If `reasons/__init__.py` later gains a new public name (or moves to a PEP 562 `__getattr__`-based lazy loader), `reasons_lib` never picks it up during the process lifetime.

`search_dynamic_attr_forwarding` confirms the absence of any runtime forwarding mechanism: a repo-wide scan for `__getattr__|__dir__|sys\.modules` returns **0 matches**. `search_reasons_lib_references` also returns **0 matches** in source — i.e. nothing in the repo actually exercises the shim, though it is still shipped via `pyproject.toml` (`packages = ["reasons", "reasons_lib"]`).

## 2. What PEP 562 `__getattr__` would actually buy you

PEP 562 (available on Python ≥ 3.7, and `pyproject.toml` pins `requires-python = ">=3.10"`) lets a module define a module-level `__getattr__` that is consulted only when normal attribute lookup fails. A naive port of the shim would look like:

```python
import importlib
import reasons

def __getattr__(name):
    return getattr(reasons, name)

def __dir__():
    return dir(reasons)
```

What that fixes compared to `from reasons import *`:

- **Live lookup of `reasons` exports.** `reasons_lib.Justification is reasons.Justification` stays true even if `reasons/__init__.py` later swaps the binding.
- **Late-added attributes.** Anything added to `reasons` after import is visible through `reasons_lib` with no rebuild step.
- **No re-export leak.** `dataclass` and `field` only leak if `reasons` itself leaks them; `__getattr__` returns whatever `reasons` returns, so the leak is confined to `reasons`, not doubled in `reasons_lib`.

What it does **not** do:

- **`import reasons_lib.api` still fails.** The `import a.b` statement is resolved by the import machinery against `sys.modules` and `a.__path__`. It does not consult `a.__getattr__("b")`. A `__getattr__`-based forwarder needs either eager `sys.modules["reasons_lib.api"] = reasons.api` registrations or a `MetaPathFinder`.
- **`from reasons_lib import api` only works if `__getattr__` also imports submodules.** `_handle_fromlist` checks `hasattr(reasons_lib, "api")`; `hasattr` will hit `__getattr__`, which by default raises `AttributeError` because `api` is not a `reasons` attribute (it lives in `sys.modules["reasons.api"]`). The `__getattr__` must fall back to `importlib.import_module("reasons." + name)` and cache the result in `globals()`.
- **`from reasons_lib import *` misses dynamic names.** Star import reads `__all__` (or `__dict__` keys), never `__getattr__`, unless `__all__` is defined and enumerates the names. So the shim also needs `__all__` (best: mirror `reasons.__all__`, which today doesn’t exist).

## 3. What `sys.modules` aliasing would buy you

The other option is to replace the module identity outright:

```python
import sys
import reasons
sys.modules[__name__] = reasons
```

What that fixes:

- **Identity.** `import reasons_lib` returns the exact `reasons` module object. `reasons_lib is reasons`, `reasons_lib.Justification is reasons.Justification`, and any mutation of either namespace is visible from both.
- **Submodule attribute access.** `from reasons_lib import api` works because the aliased module’s `__name__` is now `"reasons"`, so `_handle_fromlist` resolves `importlib.import_module("reasons.api")` correctly.

What it does **not** fix for free:

- **`import reasons_lib.api`.** The import machinery consults `sys.modules["reasons_lib.api"]` (absent) and then `reasons_lib.__path__` (which is `reasons.__path__`, since it is the same object). It will *re-execute* `reasons/api.py` as a fresh module registered under `reasons_lib.api`, producing a duplicate module object separate from `reasons.api`. True aliasing requires pre-registering every submodule (`sys.modules["reasons_lib.api"] = sys.modules["reasons.api"]`, etc.) or installing a meta path finder that renames on the fly.
- **The `dataclass`/`field` leak.** Aliasing makes `reasons_lib` *be* `reasons`; if `reasons` doesn’t define `__all__`, `from reasons_lib import *` still leaks `dataclass` and `field`. Only adding `__all__` to `reasons/__init__.py` fixes that.
- **Introspection correctness.** After aliasing, `reasons_lib.__name__`, `__package__`, and `__spec__.name` are all `"reasons"`. `pkgutil.iter_modules`, `importlib.metadata`, and pydoc-style tools may report the shim oddly or not at all.
- **Packaging.** A physical `reasons_lib/__init__.py` stub still must be shipped for `import reasons_lib` to trigger the swap — which `pyproject.toml` already does (`packages = ["reasons", "reasons_lib"]`).

## 4. What “true dynamic forwarding” requires — a checklist

For `reasons_lib` to be a real forwarder rather than a snapshot, the minimal set is:

1. **Drop `from reasons import *`.** It is what makes the shim static; `# noqa: F401,F403` only silences linters, not the semantics.
2. **Choose a mechanism:**
   - **PEP 562 path:** `__getattr__`, `__dir__`, and — for `from reasons_lib import <submodule>` — a submodule fallback that does `importlib.import_module("reasons." + name)` and caches in `globals()`.
   - **`sys.modules` path:** `sys.modules[__name__] = reasons` *plus* pre-registered `sys.modules["reasons_lib.<sub>"] = sys.modules["reasons.<sub>"]` for every submodule (`api`, `cli`, `mcp_server`, `network`, `storage`, `pubsub`, `metadata`, …) *plus* a meta path finder if you want `import reasons_lib.api` to resolve lazily.
3. **Define `__all__` on `reasons/__init__.py`.** Today there is none, so star-import semantics — from either `reasons` or `reasons_lib` — are ill-defined and already leak `dataclass`/`field`. With `__all__` in place, both the `__getattr__` shim (`__all__ = reasons.__all__`) and the aliasing shim behave predictably under `from reasons_lib import *`.
4. **Add tests.** None of the 70 matches in `search_import_aliasing` reference `reasons_lib`; the shim is effectively untested. A forwarder needs at minimum: `from reasons_lib import Justification`, `from reasons_lib import api`, `import reasons_lib.api`, `from reasons_lib import *`, and an identity assertion (`reasons_lib.Justification is reasons.Justification`).
5. **Confirm downstream users.** `search_reasons_lib_references` returning 0 may just mean the search was scoped to non-package paths (after all, `pyproject.toml` and `reasons_lib/__init__.py` clearly contain the string). If nothing external depends on `reasons_lib`, deleting it and publishing a deprecation is cheaper than fixing it.

## 5. Gaps in the observations

- Only the first 120 lines of `reasons/api.py` are visible, so I can’t enumerate every submodule that would need `sys.modules` aliasing. The visible imports imply at least: `api`, `pubsub`, `metadata`, `network`, `storage`; `pyproject.toml` adds `cli` and `mcp_server` as entry points.
- `search_reasons_lib_references` reports 0 matches despite the string appearing in `pyproject.toml` and `reasons_lib/__init__.py`, suggesting the search scope excluded those files. Downstream usage cannot be verified from these observations alone.
- `reasons_lib/__init__.py` shows `total_lines: 3` but `lines_returned: 2` (likely a trailing blank line) — no evidence of any additional code in that file beyond the docstring and star import.
- `reasons/mcp_server.py` is visible only up to line 23 (`from reasons import api`), so its internal reliance on the package surface is not fully auditable.

## Topics to Explore

- [file] `reasons/__init__.py` — The public surface the shim snapshots; note the missing `__all__` and the `from dataclasses import dataclass, field` line that leaks into `reasons_lib` via `from reasons import *`.
- [file] `reasons_lib/__init__.py` — Where `__getattr__`/`__dir__` or `sys.modules[__name__] = reasons` would live; currently a 2-line static shim.
- [function] `reasons/api.py:_with_network` — Shows the package’s existing lazy-resource pattern (load/operate/save with caching), which is the in-package analogue of the lazy submodule forwarding a PEP 562 shim would need.
- [general] `pep-562-module-getattr` — Design exercise: submodule fallback via `importlib.import_module`, `__dir__` delegation, and `__all__` mirroring, including the `from reasons_lib import api` vs `import reasons_lib.api` asymmetry.
- [general] `sys-modules-aliasing-tradeoffs` — Identity vs. duplication, `__name__`/`__spec__` implications, per-submodule registration, and packaging impact under `[tool.setuptools] packages`.

## Beliefs

- `reasons-lib-shim-is-a-static-snapshot` — `reasons_lib/__init__.py:2` uses `from reasons import *`, copying bindings once at import time rather than forwarding lookups dynamically.
- `reasons-package-star-import-leaks-helpers` — `reasons/__init__.py` defines no `__all__`, so the star import in `reasons_lib` also re-exports `dataclass` and `field` from `dataclasses`.
- `no-pep562-or-sys-modules-forwarding-exists` — Repo-wide search for `__getattr__|__dir__|sys\.modules` returns 0 matches, confirming no dynamic forwarding primitive is implemented anywhere in the package.
- `reasons-lib-does-not-forward-submodules` — `from reasons_lib import api` fails because `api` is not bound in `reasons_lib` globals and `reasons_lib` has no `api.py` module file for the import machinery to resolve.
- `reasons-api-depends-on-eager-package-bindings` — `reasons/api.py` does `from . import Justification`, so any move of `reasons/__init__.py` to PEP 562 lazy loading must cover `Justification` (e.g., via `__all__` or `__getattr__`) to keep both `reasons.api` and the `reasons_lib` shim importing successfully.
