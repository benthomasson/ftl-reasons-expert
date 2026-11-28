---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: `from reasons import *` without `__all__` may re-export helpers like `dataclass` and `field`

## Why `from reasons import *` re-exports `dataclass` and `field`

### The mechanism

In Python, `from package import *` uses the module's `__all__` list **if it exists**. If `__all__` is missing, the fallback is: import every name bound at module top level that does **not** start with an underscore. This includes names that were *imported into* the module, not just names *defined* in it.

Looking at `reasons/__init__.py` (58 lines returned out of 59 total):

- Line 2 (first non-blank line): `from dataclasses import dataclass, field`
- Lines 5–13: `@dataclass class Justification`
- Lines 16–35: `@dataclass class Node`
- Lines 38–46: `@dataclass class Nogood`

Because there is **no `__all__`** in this file (confirmed by `find_all_declarations_in_reasons`, which searched `reasons/` and returned 0 matches), the set of names exported by `from reasons import *` is:

`{"dataclass", "field", "Justification", "Node", "Nogood"}`

— i.e., the three public dataclasses **plus** the two helper names pulled in from `dataclasses`.

### Where the leak surfaces

`reasons_lib/__init__.py` (2 lines returned of 3) is a thin facade:

```python
from reasons import *  # noqa: F401,F403
```

That single line pulls the full un-`__all__`-filtered namespace of `reasons` into `reasons_lib`. So after `import reasons_lib`, the following are all true:

- `reasons_lib.Justification` — ✅ intended
- `reasons_lib.Node` — ✅ intended
- `reasons_lib.Nogood` — ✅ intended
- `reasons_lib.dataclass` — ❌ leaked implementation detail
- `reasons_lib.field` — ❌ leaked implementation detail

The `# noqa: F401,F403` comment suppresses flake8's `F401` (imported but unused) and `F403` (wildcard import) warnings on this line, so the leak is invisible to standard Python linting. That's the key hazard: the facade looks clean, but it silently re-exports whatever `reasons/__init__.py` happens to bind at the top of the module.

### Why it matters even without `from reasons_lib import *`

Two problems compound:

1. **Surface-coupling to an implementation choice.** `reasons/__init__.py` chose `dataclasses.dataclass` for its value objects. If it migrates to `attrs`, `pydantic`, or hand-written `__init__`s, `reasons_lib.dataclass` disappears — and any downstream code doing `reasons_lib.dataclass(...)` (which it shouldn't have been able to do) breaks at import time. This is the classic reason `__init__.py` should declare `__all__` explicitly.

2. **`from reasons import *` is itself used elsewhere.** `reasons/api.py` line 20 shows `from . import Justification` — meaning callers already rely on the package namespace as an API. That works today because `Justification` is bound in `reasons/__init__.py`. If a future contributor adds `import os` or `from typing import Any` at the top of `__init__.py`, those leak too, because no `__all__` gates them. There's nothing special about `dataclass`/`field` — they're just the *current* examples.

### The fix

Add an `__all__` in `reasons/__init__.py`:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

That would make `from reasons import *` (and therefore `from reasons_lib import *`) copy exactly the three intended classes. It would also let the `# noqa: F403` on `reasons_lib/__init__.py` line 1 be dropped, since there would no longer be a wildcard-import warning — the facade becomes a legitimate re-export.

### Caveat on the observations

Two of the automated searches contradict the raw file contents:

- `find_dataclasses_imports_in_reasons` reported **0 matches** for `from dataclasses import|import dataclasses`, yet `reasons/__init__.py` line 2 contains exactly that import.
- `find_star_imports_from_reasons` reported **0 matches** for `from reasons import \*|from reasons_lib import \*`, yet `reasons_lib/__init__.py` line 1 is exactly that line.

Both searches likely ran with a scope that excluded dotted names, or with a directory filter that missed `reasons_lib/` (the star-import pattern was scoped to `reasons_lib` but the result said no match). The raw file dumps take precedence here, but anyone acting on these findings should re-run the searches with an unscoped `grep -R` to confirm.

## Topics to Explore

- [file] `reasons/__init__.py` — Add `__all__` here; also verify no other top-level imports leak (`typing`, `os`, etc.)
- [file] `reasons_lib/__init__.py` — The facade that performs the un-gated star import; removing `# noqa: F403` becomes possible once `__all__` exists
- [function] `reasons/__init__.py:Node` — The main value object whose helper imports (`field`, `dataclass`) are what leak; check other dataclass-heavy modules for the same pattern
- [general] `explicit-public-api` — General rule: every `__init__.py` that is meant as a public surface should define `__all__`
- [diff] `reasons/__init__.py` — Check git history to see whether `__all__` was ever present and removed, or never added

## Beliefs

- `reasons-init-has-no-all` — `reasons/__init__.py` defines no `__all__`, so Python's star-import fallback controls its export set.
- `reasons-init-binds-dataclass-and-field` — `reasons/__init__.py` line 2 does `from dataclasses import dataclass, field`, binding both names at module scope.
- `reasons-lib-star-import-leaks-helpers` — Because `reasons_lib/__init__.py` line 1 is `from reasons import *`, `reasons_lib.dataclass` and `reasons_lib.field` are exposed as if they were part of the `reasons_lib` API.
- `noqa-suppresses-leak-detection` — The `# noqa: F401,F403` on `reasons_lib/__init__.py` line 1 hides the wildcard-import warning that would otherwise flag the leak.
- `adding-all-fixes-reasons-lib-leak` — Declaring `__all__ = ["Justification", "Node", "Nogood"]` in `reasons/__init__.py` would stop the leak without changing `reasons_lib`.
