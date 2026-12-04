---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Test whether `reasons_lib.Node is reasons.Node` and whether rebinding attributes on `reasons_lib.api` affects `reasons.api`.

## Direct answer

**`reasons_lib.Node is reasons.Node` → `True`.**
**Rebinding attributes on `reasons_lib.api` → does *not* affect `reasons.api`.**

Below is the reasoning, with the caveats that matter for a real test.

---

## 1. `reasons_lib.Node is reasons.Node`

The chain is short:

- `reasons/__init__.py:27` defines the class once:
  ```python
  @dataclass
  class Node:
      id: str
      text: str
      ...
  ```
- `reasons_lib/__init__.py:1` is literally:
  ```python
  from reasons import *  # noqa: F401,F403
  ```

Python's `from X import *` does not copy classes. It binds each exported name in the importing module's namespace to the **same object** that exists in `X`. As a result:

```python
import reasons, reasons_lib
assert reasons_lib.Node is reasons.Node   # True
assert reasons_lib.Justification is reasons.Justification  # True (same reason)
```

Two nuances to be aware of:

- **Star-import decides what is exported.** `reasons/__init__.py` does *not* appear to define `__all__` in the returned content (lines 1–58 of 59). If `__all__` exists on line 59 (the one line not returned), it could restrict the export set. But `Node` is a top-level class and would almost certainly be included. If it isn't, `reasons_lib.Node` would raise `AttributeError` rather than be a different object — the identity check is still the right test.
- **The import must actually run.** `import reasons_lib` alone is enough to trigger `from reasons import *`, so `reasons_lib.Node` will exist without a separate `import reasons_lib.Node`.

---

## 2. Rebinding on `reasons_lib.api` does not affect `reasons.api`

`reasons_lib/api.py:1` is:

```python
from reasons.api import *  # noqa: F401,F403
```

This is a **module shim**. When `reasons_lib.api` is first imported:

1. `reasons.api` is imported once and cached in `sys.modules["reasons.api"]`.
2. `from reasons.api import *` creates a *new* module object, `reasons_lib.api`, whose `__dict__` is populated with references to the names exported by `reasons.api`.
3. After that, `reasons_lib.api` and `reasons.api` are two distinct module objects with distinct `__dict__`s.

Therefore:

```python
import reasons.api, reasons_lib.api

original = reasons.api.init_db
reasons_lib.api.init_db = lambda *a, **k: {"patched": True}

assert reasons.api.init_db is original        # True — untouched
assert reasons_lib.api.init_db is not original # True — rebound locally
```

And in the other direction, adding a brand-new name to `reasons.api` after `reasons_lib.api` was imported does **not** propagate to `reasons_lib.api` (star-import is a snapshot at import time).

### Important caveat: point mutations are visible from both sides

The modules share **references**, not copies, until a name is rebound. So:

```python
# If reasons.api ever exposes a mutable object at top level…
reasons.api._network_cache["x.db"] = (0.0, None)
# …the same dict object is visible via reasons_lib.api._network_cache
```

That is a shared-object effect. It is *not* a rebinding effect. If the test is specifically "does `reasons_lib.api.foo = bar` change `reasons.api.foo`?", the answer is no.

---

## 3. What the observations do not fully settle

- **`reasons/api.py` is 6,316 lines, but only 200 were returned.** We cannot see whether it defines `__all__`. If it does, the star-import in `reasons_lib/api.py` imports only the listed names — the identity/rebinding reasoning is unchanged, but the exact set of aliases differs.
- **`reasons/__init__.py` is 59 lines, and only lines 1–58 were returned.** Line 59 is missing; if it contains `__all__`, it affects the `from reasons import *` in `reasons_lib/__init__.py`.
- **The search result `reasons_lib_imports_reasons` shows `total_count: 0`**, which contradicts the file content (`reasons_lib/__init__.py:1` is `from reasons import *`). This looks like a search-tool artifact (e.g., `__init__.py` excluded, or pattern anchoring). Do not trust that zero; trust the file content.
- **`reasons_imports_reasons_lib` shows 0 matches and is consistent with the file contents** — nothing under `reasons/` imports from `reasons_lib`. The aliasing dependency is one-way.

### Minimal test to run

```python
import reasons, reasons_lib
import reasons.api, reasons_lib.api
from unittest import mock

# 1. Identity
assert reasons_lib.Node is reasons.Node

# 2. Rebinding isolation
with mock.patch.object(reasons_lib.api, "init_db", return_value={"patched": True}):
    assert reasons.api.init_db is not reasons_lib.api.init_db
    # and the original is still importable/callable
    assert callable(reasons.api.init_db)
```

Note that `import reasons_lib` and `import reasons_lib.api` are two different statements — the submodule is *not* attached to the package automatically here, because neither `reasons_lib/__init__.py` nor `reasons/__init__.py` imports its `api` submodule.

---

## Topics to Explore

- [file] `reasons/api.py` — The 6,316-line real API surface; check whether it defines `__all__`, which determines exactly what `reasons_lib.api` re-exports.
- [file] `reasons_lib/api.py` — The one-line `from reasons.api import *` shim; consider whether an `import reasons.api as api` re-export would be safer than a star-import snapshot.
- [function] `reasons/__init__.py:Node` — The target of the identity test; confirm there is no `__all__` on line 59 that could exclude it.
- [general] `python-star-import-semantics` — Why `from X import *` binds names to shared objects but is itself a snapshot at import time.
- [file] `reasons_lib/__init__.py` — The one-line package-level star-import, and the reason `reasons_lib.Node is reasons.Node`.

## Beliefs

- `reasons-lib-node-is-reasons-node` — `reasons_lib.Node is reasons.Node` evaluates to `True` because `reasons_lib/__init__.py:1` does `from reasons import *`.
- `reasons-lib-api-rebinding-is-isolated` — Rebinding a top-level name in `reasons_lib.api` does not change the corresponding name in `reasons.api`; the two modules have distinct `__dict__`s.
- `reasons-lib-api-is-a-snapshot` — `reasons_lib/api.py` is populated by `from reasons.api import *` at first import, so names added or rebound in `reasons.api` afterward are not reflected automatically.
- `star-import-shares-object-references` — `from X import *` shares references, so point-mutating a mutable object reachable through both modules is visible in both; only rebinding the name is isolated.
- `reasons-does-not-depend-on-reasons-lib` — No file under `reasons/` imports `reasons_lib`, so the alias relationship is strictly one-way.
