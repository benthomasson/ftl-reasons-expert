---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: How to implement live forwarding with module-level `__getattr__` or `sys.modules` replacement.

# Implementing Live Forwarding for `reasons_lib`

## The Problem, Grounded in This Repo

`reasons_lib/__init__.py` is a **static** shim:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

(reasons_lib/__init__.py, lines 1–3)

This is *not* live forwarding. A few concrete consequences:

- Every name is **resolved once** at `reasons_lib` import time. If `reasons` later rebinds `Node` or adds a new export, `reasons_lib.Node` still points at the old object.
- `from reasons import *` (line 2) respects `__all__` only if defined. `reasons/__init__.py` does **not** define `__all__`, so the star import also leaks `dataclass` and `field` into `reasons_lib` (they appear as `from dataclasses import dataclass, field` on line 3 of `reasons/__init__.py`).
- `import reasons_lib.storage` **fails**. `pyproject.toml` line 30 declares `packages = ["reasons", "reasons_lib"]`, so there are no subpackages under `reasons_lib`. The `tests/test_api.py` code does `from reasons.storage import Storage` (line ~132 in `test_with_changes`), which would break under the alias.
- `find_reasons_lib_references` returns **0 matches** and there are **no tests** exercising `reasons_lib`. So this shim is untested — no safety net.

Neither approach the question asks about (`__getattr__` or `sys.modules` replacement) is currently implemented — both `find_module_getattr_implementations` and `find_sys_modules_replacement_usage` report `total_count: 0`. You are implementing this from scratch.

`requires-python = ">=3.10"` (pyproject.toml line 11), so PEP 562 module `__getattr__` is available.

---

## Approach 1 — Module-level `__getattr__` (PEP 562)

Define `__getattr__` in `reasons_lib/__init__.py`. It fires on **every** attribute miss on the module object, so it gives you true laziness and liveness:

```python
# reasons_lib/__init__.py
import importlib
import sys


def __getattr__(name):
    reasons = importlib.import_module("reasons")
    try:
        return getattr(reasons, name)
    except AttributeError:
        pass

    # Fallback: try as a submodule, e.g. reasons_lib.storage -> reasons.storage
    full = f"reasons.{name}"
    try:
        mod = importlib.import_module(full)
    except ImportError as exc:
        raise AttributeError(
            f"module 'reasons_lib' has no attribute {name!r}"
        ) from exc

    # Cache the submodule under the aliased name so subsequent
    # `import reasons_lib.storage` hits sys.modules directly.
    sys.modules[f"{__name__}.{name}"] = mod
    return mod


def __dir__():
    reasons = importlib.import_module("reasons")
    return sorted(set(dir(reasons)) | set(globals()))
```

**Why this is "live":**

- `reasons_lib.Node` re-reads `getattr(reasons, "Node")` on every access, so a rebind in `reasons` is visible immediately.
- No `dataclass`/`field` leakage because you only resolve the attribute that was actually requested.
- The `sys.modules[f"reasons_lib.{name}"] = mod` line is the glue that makes `import reasons_lib.storage` work *after* `reasons_lib.storage` has been touched once — see the caveat below.

**Caveats:**

1. `__getattr__` only fires on **attribute access**, not on the import system's submodule lookup. `import reasons_lib.storage` without first touching `reasons_lib.storage` as an attribute will *not* invoke `__getattr__`. The import system goes straight to `reasons_lib.__path__`, which is empty (no subpackages). **So the alias only becomes usable after attribute access.**
2. `from reasons_lib import storage` **does** work — the `from ... import ...` machinery falls back to `getattr` after trying submodule lookup¹.
3. `dir(reasons_lib)` needs an explicit `__dir__` to look complete.
4. Star-import (`from reasons_lib import *`) won't respect a `__getattr__`-only module unless you also define `__all__`.

[1] Actually `from pkg import sub` first tries `getattr(pkg, "sub")` (which hits `__getattr__`), and only then falls back to a submodule load — so line 15's fallback is what makes this work.

---

## Approach 2 — `sys.modules` Replacement

The brutally simple form:

```python
# reasons_lib/__init__.py
import sys
import reasons

sys.modules[__name__] = reasons
```

Effect: `import reasons_lib` returns the **identical** module object as `reasons`. `reasons_lib is reasons` → `True`. All attributes, all submodule paths (`reasons_lib.storage.__name__` → still `"reasons.storage"`), all identity checks work perfectly — because there is only one module object.

**Caveats — this is where naive implementations blow up:**

1. **Double-loading of submodules.** `import reasons_lib.storage` looks up `sys.modules["reasons_lib.storage"]`, misses, then uses `reasons.__path__` (which is now also `reasons_lib.__path__` via the swap) to find `storage.py`. It will load the file **a second time** as a distinct module object — so `reasons_lib.storage.Storage is not reasons.storage.Storage`. Class identity, `isinstance`, and pickling silently break. This is subtle enough that `find_reasons_lib_references` returning 0 should make you nervous: there is no test here catching this.
2. **Any code that stored a reference to the *original* module object before the swap** (e.g. an `import reasons_lib` executed mid-import) will see the stale object.
3. If `reasons_lib/__init__.py` has any code **after** the `sys.modules[__name__] = reasons` line, that code runs against the swapped slot but the *current* module frame keeps running — confusing semantics. Put the swap at the very end, or (better) don't.

A more careful alias-everything variant:

```python
# reasons_lib/__init__.py
import pkgutil
import sys
import importlib

_reasons = importlib.import_module("reasons")

# Alias the top-level package itself.
sys.modules[__name__] = _reasons

# Alias every concrete submodule.
for _info in pkgutil.walk_packages(_reasons.__path__, prefix="reasons."):
    _mod = importlib.import_module(_info.name)
    _alias = "reasons_lib." + _info.name[len("reasons."):]
    sys.modules[_alias] = _mod
```

This avoids the double-load problem but eagerly imports **every** submodule (defeating lazy loading and pulling in optional deps like `psycopg`, `mcp`, `langchain-*` that are declared as extras in pyproject.toml — see the `[project.optional-dependencies]` block). On this repo that's a real cost.

---

## Approach 3 — Meta Path Finder (the robust option, in combination)

Use `__getattr__` for attribute forwarding **and** install a `MetaPathFinder` so that *any* `import reasons_lib.X` resolves to `reasons.X` without the "touch first" requirement of Approach 1:

```python
import importlib
import importlib.abc
import importlib.util
import sys


class _ReasonsAliasFinder(importlib.abc.MetaPathFinder):
    """Map `reasons_lib.<sub>` -> `reasons.<sub>` at import time."""

    def find_spec(self, fullname, path, target=None):
        if not fullname.startswith("reasons_lib."):
            return None
        target_name = "reasons." + fullname[len("reasons_lib."):]
        if target_name not in sys.modules:
            importlib.import_module(target_name)
        sys.modules[fullname] = sys.modules[target_name]
        return importlib.util.spec_from_loader(fullname, loader=None)


sys.meta_path.insert(0, _ReasonsAliasFinder())
```

Combined with the `__getattr__` from Approach 1, this gives:

- **Liveness** — attribute reads hit `reasons` each time.
- **Importability** — `import reasons_lib.storage` works without a prior attribute touch.
- **No double-loading** — the finder returns the *same* module object.
- **No eager imports** — only the submodules that are actually imported.

---

## What I'd Recommend for This Repo

For a pure backwards-compat shim in `reasons_lib/__init__.py`, the cleanest implementation is **Approach 1 + a small meta-path finder** (sketch above). Specifically:

1. Delete the `from reasons import *` on line 2 — it leaks `dataclass`/`field` and is not live.
2. Add `__getattr__` and `__dir__`.
3. Register the alias finder on module import.
4. Add a `tests/test_reasons_lib.py` — currently `find_reasons_lib_references` returns 0, so **zero test coverage exists** for the shim. At minimum, test:
   - `import reasons_lib; reasons_lib.Node is reasons.Node`
   - `import reasons_lib.storage; reasons_lib.storage is reasons.storage`
   - rebinding on `reasons` is visible through `reasons_lib`

If you only need a docstring-level shim and are okay with the identity semantics of a full module replacement, `sys.modules[__name__] = reasons` works — but only if you also accept the double-load hazard for submodules (or eagerly walk `pkgutil`, which pulls in the optional extras declared in pyproject.toml).

---

## What the Observations Do *Not* Tell Us

- No test file touches `reasons_lib` at all. Whether downstream consumers depend on `reasons_lib.__name__`, `repr()` output, or pickled class module paths is **unknown** — this matters for Approach 2 because the class `__module__` stays `"reasons"` (good) whereas the naive submodule double-load leaves it as `"reasons"` but under a different object.
- No existing `sys.modules` reuse pattern anywhere. Confirm nothing else already swaps modules, since two swaps of the same slot conflict.
- No `__all__` defined in `reasons/__init__.py` — if you ever reintroduce `from reasons import *`, you must first add `__all__` to `reasons/__init__.py` to keep the shim clean.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The static shim being replaced; the whole change lives here.
- [file] `reasons/__init__.py` — Right now exports `Justification`, `Node`, `Nogood` without an `__all__`; adding one makes any forwarding predictable.
- [function] `tests/test_api.py:TestPropagate.test_with_changes` — Demonstrates the `from reasons.storage import Storage` pattern that the shim must keep working via submodule forwarding.
- [general] `pep-562-module-getattr` — The official spec for module-level `__getattr__`/`__dir__`; the semantics around submodule access are the subtle part.
- [general] `import-machinery-meta-path-finder` — Why `import reasons_lib.storage` does not route through `__getattr__`, and how a `MetaPathFinder` fills the gap.

## Beliefs

- `reasons-lib-is-a-static-shim` — `reasons_lib/__init__.py` re-exports `reasons` via `from reasons import *` (line 2) and defines no forwarding logic of its own.
- `module-getattr-is-not-implemented` — Neither `reasons` nor `reasons_lib` defines a module-level `__getattr__` (`find_module_getattr_implementations.total_count == 0`).
- `sys-modules-replacement-is-not-implemented` — No file in the codebase manipulates `sys.modules` (`find_sys_modules_replacement_usage.total_count == 0`).
- `reasons-lib-requires-reasons` — Every name exposed by `reasons_lib` originates from `reasons`; there is no independent definition.
- `reasons-lib-has-no-test-coverage` — `find_reasons_lib_references.total_count == 0`, so the shim is currently untested.
- `packaging-lists-reasons-lib-without-subpackages` — `pyproject.toml` line 30 sets `packages = ["reasons", "reasons_lib"]`; no `reasons_lib.*` subpackage exists, so submodule imports must be forwarded synthetically.
