---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Add tests for `from reasons_lib.api import *`, attribute presence, and identity against the corresponding `reasons` names.

# Add tests for `from reasons_lib.api import *`

## What the change is testing

The `reasons_lib` package is a **compatibility shim** layered on top of `reasons`. Two files implement it:

- `reasons_lib/api.py` (3 lines): a docstring on line 1, then `from reasons.api import *  # noqa: F401,F403` on line 2.
- `reasons_lib/__init__.py` (3 lines): a docstring on line 1, then `from reasons import *  # noqa: F401,F403` on line 2.

There is **no `__all__` anywhere** (the `grep_all_exports_in_api_modules` search returned zero matches across both `/api.py` and `__init__.py`), so `*` follows Python's default rule: every non-underscore name bound in the source module is re-exported. In `reasons/api.py` that's more than just the public functions — it also picks up:

- Stdlib imports from lines 15–25: `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`.
- Internal imports: `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage` (lines 18–25).
- Module-level constants/helpers: `logger` (line 28), `DEFAULT_DB` (line 30), `_network_cache` (line 32, but underscore-prefixed so excluded), `_with_network`, `_get_node_tags`, etc. (also underscore-prefixed, excluded).

So the test the change adds needs to assert three things against `reasons.api` (and, by symmetry, `reasons`):

### 1. The star import produces a namespace
Exercise the actual import in an isolated namespace, e.g. via `exec("from reasons_lib.api import *", ns)`, and assert a curated list of canonical public functions lands in `ns` (`init_db`, `add_node`, `retract_node`, `assert_node`, `propagate`, `get_status`, `show_node`, `explain_node`, `add_nogood`, `get_belief_set`, …).

### 2. Attribute presence
Referencing the counterpart module directly:

```python
import reasons.api, reasons_lib.api

for name in dir(reasons.api):
    if name.startswith("_"):
        continue
    assert hasattr(reasons_lib.api, name), name
```

Because there's no `__all__`, the "public" set is operationalized as *non-underscore names in `dir()`*. That's the only defensible definition given the codebase.

### 3. Identity
Presence alone isn't enough — the shim's contract is that consumers get the **same objects**, not copies. So:

```python
for name in dir(reasons.api):
    if name.startswith("_"):
        continue
    assert getattr(reasons_lib.api, name) is getattr(reasons.api, name), name
```

This catches a future refactor that, say, re-implements a helper in `reasons_lib` or wraps a function. It also fires if someone accidentally adds `from reasons.api import *` **plus** a local shadow of the same name.

The identical pattern should be repeated for `reasons_lib/__init__.py` vs `reasons/__init__.py`, which re-export the dataclasses defined at `reasons/__init__.py:6-24` (`Justification`), `:27-49` (`Node`), and `:52-59` (`Nogood`).

## Why this gap existed

`grep_star_imports_in_tests` returned **zero matches** — no existing test exercises the shim, and `tests/test_api.py` (2349 lines) imports via `from reasons import api`, which bypasses `reasons_lib` entirely. So a regression in the shim (a typo'd module name, a `__all__` later added to `reasons.api`, a circular-import reshuffle) would currently ship silently. That's what this change closes.

## Caveats the test author has to own

- **The set is a superset, not a curated list.** `dir(reasons.api)` includes `json`, `os`, `logger`, etc. Testing them for identity passes today but documents an implicit contract that's really incidental. If the team later adds `__all__` to `reasons.api`, these "attribute presence" tests become the mechanism that pins the exported surface — the assertion logic is forward-compatible, but the curated-list variant would need updating.
- **`reasons_lib.api` and `reasons.api` are distinct module objects** in `sys.modules`. The identity check must be on the *names inside* them, not on the modules themselves.
- **`from reasons_lib.api import *` is legal even if it produces nothing** — so the star-import test in step 1 needs the assert loop; an empty namespace wouldn't otherwise fail.

## Topics to Explore

- [file] `reasons_lib/api.py` — The 3-line shim itself; the whole subject of the new tests
- [function] `reasons/api.py:init_db` — Representative public function whose identity the tests will assert
- [file] `tests/test_api.py` — Existing test style (fixtures like `db_path`, `TestXxx` classes) the new shim tests should mirror
- [file] `reasons/__init__.py` — Sibling surface that `reasons_lib/__init__.py` re-exports; the dataclasses (`Justification`, `Node`, `Nogood`) are the closest analogues
- [general] `__all__-introduction` — Adding `__all__` to `reasons/api.py` and `reasons/__init__.py` would make "public" explicit rather than "non-underscore in `dir()`", which the new tests currently rely on

## Beliefs

- `reasons-lib-api-is-a-star-shim` — `reasons_lib/api.py` line 2 is a single `from reasons.api import *` with no other code.
- `reasons-lib-init-is-a-star-shim` — `reasons_lib/__init__.py` line 2 is a single `from reasons import *` with no other code.
- `star-import-re-exports-non-underscore-names` — Because neither `reasons/api.py` nor `reasons/__init__.py` declares `__all__`, `from reasons_lib.api import *` surfaces every non-underscore name on `reasons.api`, including stdlib modules, `logger`, `Storage`, `Network`, and `pubsub`.
- `identity-holds-for-re-exported-names` — Every name surfaced by `reasons_lib.api` is the same object as the corresponding name on `reasons.api` (the shim re-imports, it does not rebind).
- `no-existing-shim-tests` — No test under `tests/` currently performs a star import or references the `reasons_lib` package (grep for `import *` returned zero matches).
