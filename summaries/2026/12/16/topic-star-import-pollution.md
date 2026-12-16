---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Consider adding explicit `__all__` to `reasons/__init__.py` and `reasons/api.py` to make the shim surface deterministic and shrink the diff.

## What the proposal is asking

Right now both `reasons_lib` shim modules re-export their source modules with a wildcard:

- `reasons_lib/__init__.py` line 2: `from reasons import *`
- `reasons_lib/api.py` line 2: `from reasons.api import *`

Since neither `reasons/__init__.py` nor `reasons/api.py` defines `__all__` (the `find_existing_all_exports` search returned **0 matches** for `__all__`), Python's `import *` semantics fall back to "everything in the module's namespace that does not start with `_`". That includes imports and re-exports from other modules — not just the things the authors intended to expose. The proposal is to declare an explicit `__all__` in each source module so that `from x import *`, and therefore the shims, resolve to a fixed, intentional set of names.

## Why the surface is currently non-deterministic

### `reasons/__init__.py`

The file imports `dataclass` and `field` from `dataclasses` at module top:

```python
from dataclasses import dataclass, field
```

Because there is no `__all__`, those two names are part of the wildcard surface. So `from reasons_lib import *` currently yields **`dataclass`, `field`, `Justification`, `Node`, `Nogood`** — five names, two of which are implementation details of the module that happen to have no leading underscore. Any future refactor that changes `dataclasses` imports (e.g., switching to `import dataclasses as _dc`) silently changes what the shim exposes.

### `reasons/api.py`

The 6,702-line module has a large top-level import block (`import copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `from collections.abc import Callable`, `from datetime import datetime, timezone`, `from itertools import combinations`, `from pathlib import Path`, plus internal ones like `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`). None of these start with `_`, so `from reasons.api import *` — and therefore `from reasons_lib.api import *` — currently re-exports **all** of them, alongside the actual API functions like `init_db`, `add_node`, `retract_node`, `assert_node`, `propagate`, `get_status`, `show_node`, `explain_node`, `add_nogood`, `get_belief_set`, etc.

Two problems follow:

1. **Order is insertion-order.** `import *` enumerates the module dict in definition order. Adding a new import at the top of `reasons/api.py` shifts the apparent ordering of exported symbols; a snapshot or comparison of the shim's `dir()` changes.
2. **Any refactor to the import block leaks through the shim.** Swapping `from datetime import datetime` for `import datetime as _dt` removes `datetime` from the shim's surface. Adding `import hashlib` to a helper adds `hashlib`. None of that is intended as a public API change, yet it all shows up in the shim's effective namespace.

## How `__all__` fixes "deterministic" and "shrink the diff"

Adding at the bottom of `reasons/__init__.py`:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

and at the bottom of `reasons/api.py` (after the function definitions so it can be a literal list of Public-name strings):

```python
__all__ = [
    "init_db", "add_node", "retract_node", "assert_node", "propagate",
    "get_status", "show_node", "explain_node", "add_nogood",
    "get_belief_set", "clear_network_cache", "DEFAULT_DB", ... 
]
```

then makes `from reasons import *` and `from reasons.api import *` — and therefore the two 3-line shim files — resolve to exactly those names.

**Deterministic** because the surface is no longer derived from "whatever non-underscore names existed at import time"; it's a literal, reviewable list. Adding `import hashlib` to `reasons/api.py`, or refactoring the `datetime` import, no longer changes the shim's surface.

**Shrinks the diff** because the only file that changes when the public API grows or shrinks is the `__all__` literal in the source module. The `reasons_lib/*.py` shims stay untouched at 3 lines forever. Without `__all__`, the shims' *effective* surface diff drifts every time imports inside `reasons.api` change, even if no caller-visible behavior changed — which shows up as noise in API snapshot tests, docs generators, or any tool that compares `dir()` of the shim.

Note the alternative — putting the explicit name list in the *shim* files instead of the source — is worse: it forces two files to be edited whenever one public function is added or removed, and the two shims would each need to enumerate the surface independently. Fixing it once, at the source, is smaller and canonical. The wildcard remains in the shims (which is what makes them shims), but the surface is now controlled by the source module.

## What's missing / not verifiable from the observations

- The full set of public symbols in `reasons/api.py`. The observation only returned the **first 200 of 6,702 lines**, so the exact `__all__` list still needs to be inventoried (a scan of top-level `def` / assigned names in the file).
- Whether `reasons_lib/__init__.py` and `reasons_lib/api.py` are generated (by a script or `diff` tooling) or hand-written. If generated, `__all__` may be used as the generator's input.
- Whether tests or docs compare `dir(reasons_lib)` / `dir(reasons.api)` against a snapshot — that would be the concrete place where the "diff" being shrunk actually appears.
- Whether downstream packages (a CLI, the `pg` backend referenced by `_pg_dispatch`) already depend on incidental names leaking through the wildcard (e.g., `from reasons.api import Storage`). If so, tightening `__all__` would be a breaking change for them.

## Topics to Explore

- [file] `reasons/api.py` — Walk the full 6,702 lines to enumerate every top-level public name so the literal `__all__` can be written.
- [function] `reasons/api.py:init_db` — A representative public function whose stable presence in `__all__` anchors the intended API surface.
- [general] `shim-generation-process` — Determine whether `reasons_lib/__init__.py` and `reasons_lib/api.py` are hand-maintained or generated, and what would consume an explicit `__all__`.
- [general] `api-surface-tests` — Search for tests or CI steps that snapshot `dir(reasons.api)` or `dir(reasons_lib)`; those are where the "diff" being shrunk actually materializes.
- [file] `reasons/__init__.py` — The smallest, highest-signal place to land the first `__all__ = ["Justification", "Node", "Nogood"]`.

## Beliefs

- `reasons-lacks-all-exports` — Neither `reasons/__init__.py` nor `reasons/api.py` currently defines `__all__` (grep returned zero matches).
- `wildcard-shim-leaks-dataclasses-imports` — Without `__all__`, `from reasons import *` re-exports `dataclass` and `field` because they are top-level non-underscore names in `reasons/__init__.py`.
- `wildcard-shim-leaks-api-imports` — Without `__all__`, `from reasons.api import *` re-exports `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, and `logger` alongside the intended functional API.
- `explicit-all-enables-stable-shim` — Declaring `__all__` in the source modules makes the two `reasons_lib` 3-line shims resolution-stable and immune to import-block refactors in the source.
- `shim-shape-is-one-wildcard-import` — Both `reasons_lib/__init__.py` and `reasons_lib/api.py` are exactly three lines: a docstring, a single `from ... import *`, and a trailing newline.
