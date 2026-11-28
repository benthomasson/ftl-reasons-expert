---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Explore patterns for explicitly aliasing child modules in `sys.modules` if compatibility requires `reasons_lib.foo` to resolve to `reasons.foo`.

# Aliasing `reasons_lib.foo` → `reasons.foo` via `sys.modules`

## What the codebase currently does

The compatibility shim today is entirely **file-based**, not alias-based:

- `reasons_lib/__init__.py:1-3` — docstring plus `from reasons import *`. Because `reasons/__init__.py` (lines 1-59) does **not** import `reasons.api` and does not define `__all__`, star-importing it exposes only `Justification`, `Node`, `Nogood` (and incidentally `dataclass`, `field`). It does **not** put `api` into `reasons_lib`.
- `reasons_lib/api.py` — an explicit per-module shim: `from reasons.api import *`. This is the current idiom for one child module.
- `pyproject.toml` line ~30 — `packages = ["reasons", "reasons_lib"]` explicitly lists both, so any new shim must live inside one of those two directories (or the build config must change).
- Searches for `sys.modules`, `__path__`, `__getattr__`, `ModuleType`, and `import_module` all report **zero matches** — no dynamic import hooks or aliasing machinery exist yet.

So there are three compatibility guarantees a consumer might need, and they are not equivalent:

1. `import reasons_lib.foo` succeeds.
2. `import reasons_lib; reasons_lib.foo` (attribute access) succeeds.
3. `reasons_lib.foo is reasons.foo` (module identity — same object, same class/function identities, same `__spec__`).

The current per-file shim satisfies only (1), and only for modules that have an explicit shim file. The patterns below are ordered by how many of these guarantees they satisfy.

## Pattern 1 — per-child shim files (current baseline)

```python
# reasons_lib/api.py
from reasons.api import *
```

- Satisfies `import reasons_lib.api` only.
- Creates a **second module object** whose `__name__` is `"reasons_lib.api"`. Classes/functions it re-exports keep identity with `reasons.api`, but any module-level state (globals, singleton instances created in `reasons/api.py`) is duplicated or, worse, silently shares instances from the real module because of the star-import.
- Does not scale: one shim file per compatibility target. `reasons_lib/__init__.py` does *not* discover children, so `from reasons import *` is useless for adding more children.

## Pattern 2 — eager `sys.modules` registration in `reasons_lib/__init__.py`

```python
# reasons_lib/__init__.py
import importlib, sys
from reasons import *           # keep existing top-level re-exports

for _name in ("api", "store", "cli"):   # explicit list
    sys.modules[f"reasons_lib.{_name}"] = importlib.import_module(f"reasons.{_name}")
```

- Satisfies (1), (2), **and (3)**: `reasons_lib.api is reasons.api` is true; `reasons_lib.api.__name__ == "reasons.api"`.
- Safe with `importlib.reload(reasons_lib.api)` — it reloads `reasons.api`, which is the intent.
- The trick that makes this work: when Python sees `import reasons_lib.foo`, it first imports `reasons_lib` (running `__init__.py`) *before* looking for `reasons_lib.foo` in `sys.modules`. So the registration in `__init__.py` is guaranteed to happen first.
- Limitations: the list of child modules is hard-coded. If `reasons/` gains a `cache.py` and the shim list needs `cache`, that's a manual update — easy to forget, and any consumer of `import reasons_lib.cache` then gets `ModuleNotFoundError`. Also, `reasons_lib/api.py` should be deleted to avoid a shadowing conflict (if both exist, `import reasons_lib.api` prefers `sys.modules['reasons_lib.api']` after the `__init__.py` side effect, so the shim file would be dead code — confusing).

## Pattern 3 — lazy `MetaPathFinder` / import hook

```python
# reasons_lib/__init__.py
import importlib, importlib.abc, importlib.util, sys
from reasons import *

_PREFIX = "reasons_lib."

class _AliasLoader(importlib.abc.Loader):
    def __init__(self, target):
        self._target = target
    def create_module(self, spec):
        return importlib.import_module(self._target)
    def exec_module(self, module):
        pass

class _AliasFinder(importlib.abc.MetaPathFinder):
    def find_spec(self, fullname, path=None, target=None):
        if not fullname.startswith(_PREFIX) or fullname == _PREFIX.rstrip("."):
            return None
        target_name = "reasons." + fullname[len(_PREFIX):]
        try:
            importlib.util.find_spec(target_name)
        except (ImportError, ModuleNotFoundError):
            return None
        return importlib.util.spec_from_loader(fullname, _AliasLoader(target_name))

sys.meta_path.insert(0, _AliasFinder())
```

- Satisfies (1) for arbitrary children without maintaining a list; also works for nested names (`reasons_lib.foo.bar`).
- Satisfies (3) for the object returned by `import_module` — the `create_module` return value is registered in `sys.modules[fullname]`, so `reasons_lib.foo is reasons.foo`.
- Caveat: `importlib._bootstrap` sets `module.__spec__ = spec` after `create_module` returns, which **overwrites** the target module's `__spec__` so it now points at `reasons_lib.foo`. That can break `importlib.reload(reasons.foo)` and any code that reads `module.__spec__.origin` or `module.__name__`. A more careful loader must either (a) restore `__spec__` in `exec_module`, or (b) go through `find_and_load` for the target and then just assign `sys.modules[fullname]` before returning a no-op spec — but Python already checked `sys.modules` before invoking the finder, so (a) is the usual approach:
  ```python
  def exec_module(self, module):
      spec = importlib.util.find_spec(self._target)
      module.__spec__ = spec
  ```
- Also worth guarding: `find_spec` is invoked for *every* import across the interpreter, so the string-prefix check must be cheap and correct (`fullname.startswith("reasons_lib.")` is fine, but note `reasons_libfoo` would also be excluded — good).

## Pattern 4 — reusing `reasons.__path__`

```python
# reasons_lib/__init__.py
import reasons
__path__ = list(reasons.__path__)
from reasons import *
```

- Makes `import reasons_lib.foo` find `reasons/foo.py` via the normal `PathFinder`, so (1) holds for arbitrary children with no loop.
- **Fails (3)** — the imported module is registered as `reasons_lib.foo` and is a *distinct object* from `reasons.foo`. Class identity is preserved only if the module re-exports from `reasons` (which it won't — it *is* the code path, executed twice). Any module-level singleton is duplicated. This is generally the wrong tool.

## Pattern 5 — PEP 562 `__getattr__` (top-level attribute access only)

```python
# reasons_lib/__init__.py
import importlib
from reasons import *

def __getattr__(name):
    return getattr(importlib.import_module("reasons"), name)
```

- Satisfies (2) — after `import reasons_lib`, attribute access like `reasons_lib.api` works, lazily.
- Also satisfies `from reasons_lib import api` (that form falls back to `__getattr__` if `api` is not a submodule).
- **Does not** satisfy `import reasons_lib.api` — the import system does not call the parent's `__getattr__` to resolve a submodule. Combined with Pattern 3, you can cover both import styles.

## Recommendation

For a friendliness-first approach with a small, known set of child modules: **Pattern 2** (explicit `sys.modules` list in `reasons_lib/__init__.py`), and delete the per-child shim files (`reasons_lib/api.py`) so there is only one import mechanism. It's a few lines, easy to audit, and gives identity guarantees. Add a test asserting `importlib.import_module("reasons_lib.api") is importlib.import_module("reasons.api")` for each aliased name.

If child modules are expected to proliferate or be dynamically generated (which is not the case for the dataclass-only `reasons/__init__.py` visible here), **Pattern 3** is the right general tool — but it must handle the `__spec__` overwrite carefully.

## What the observations don't tell us

- The full list of `reasons/` child modules (only `reasons.api` is observable via `reasons_lib/api.py`, and `reasons/__init__.py` shows none are imported at the top level).
- Whether any external consumer actually does `import reasons_lib.foo` today, or only `from reasons_lib import X` — this determines whether Pattern 2 suffices or whether dynamic discovery is required.
- Whether `module.__name__` / pickling / `isinstance` behavior matters to consumers (the identity-vs-shim-file choice hinges on this).
- Whether tests exist that assert either identity or double-object semantics; the `reasons_lib` package being in `pyproject.toml` but unreferenced in the repo suggests the shim is for out-of-tree users.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The only place a `sys.modules` loop or `MetaPathFinder` could be installed at package import time; check whether the `from reasons import *` on line 2 already shadows the name `api`.
- [file] `reasons_lib/api.py` — The existing per-child shim; candidate for deletion if an alias loop is introduced, and a template for how many children currently need shimming.
- [general] `reasons-child-module-inventory` — Enumerate every `reasons/*.py` to know which names a `sys.modules` registration list would need to cover.
- [general] `downstream-consumer-import-styles` — Confirm whether external code uses `import reasons_lib.foo` (needs alias machinery) or only `from reasons_lib import foo` (a PEP 562 `__getattr__` would suffice).
- [file] `pyproject.toml` — `packages = ["reasons", "reasons_lib"]` on the last section means new shim files must stay inside these two dirs, or the build config must be edited.

## Beliefs

- `reasons-lib-init-does-not-import-child-modules` — `reasons_lib/__init__.py` re-exports only what `reasons/__init__.py` stars out; it does not import `reasons.api`, which is why `reasons_lib/api.py` exists separately.
- `reasons-lib-has-no-sys-modules-aliasing` — No `sys.modules`, `import_module`, `__path__`, or `__getattr__` usage exists in the repository today.
- `per-file-shim-fails-module-identity` — `import reasons_lib.api` via `reasons_lib/api.py` produces a distinct module object from `reasons.api`, so class/function identity is preserved by re-export but module-level state is not.
- `pyproject-explicit-packages-requires-file-shims` — `packages = ["reasons", "reasons_lib"]` in `pyproject.toml` constrains any compatibility module to those two directories.
- `sys-modules-alias-in-init-covers-eager-imports` — Registering `reasons_lib.foo` in `sys.modules` inside `reasons_lib/__init__.py` works because the parent package is always imported before its submodules are resolved.
