---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Re-run the command with imports swapped (`import reasons_lib.api` before `import reasons_lib`) and diff the output to see how much the shim's "surface" depends on load order.

# Load-order dependency in the `reasons_lib` shim

## What the two runs actually do

The base observation is that both shim files are 3-liners:

- `reasons_lib/__init__.py:2` → `from reasons import *`
- `reasons_lib/api.py:2` → `from reasons.api import *`

There is **no `__all__` anywhere** in either package (the `grep_lazy_attr` sweep for `__getattr__|__all__|__dir__|importlib|LazyModule|module_proxy` returned only two `importlib.metadata` imports in `reasons/metadata.py` and `reasons/cli.py`). That means every public name visible on the `reasons` and `reasons.api` modules at the moment the star-import runs gets copied into the shim — including names that are clearly implementation details.

## The two import orders

**Run A — `import reasons_lib` only:**

1. Python executes `reasons_lib/__init__.py`.
2. `from reasons import *` triggers `import reasons`, which runs `reasons/__init__.py` to completion. That file defines `Justification`, `Node`, `Nogood` (all dataclasses) and, at `reasons/__init__.py:3`, also binds `dataclass` and `field` from `dataclasses` at module level.
3. Because `reasons.api` has *not* been imported yet, the `reasons` module has no `api` attribute.
4. The star import therefore copies into `reasons_lib`: `Justification`, `Node`, `Nogood`, **`dataclass`, `field`** — and nothing else.

**Run B — `import reasons_lib.api` first, then `import reasons_lib`:**

1. The same step 1–4 above happens *first* — importing `reasons_lib.api` forces the parent package `reasons_lib` to initialize (`reasons_lib/__init__.py`) before `reasons_lib/api.py` is loaded.
2. Therefore `from reasons import *` still runs **before** `reasons.api` exists. `reasons_lib` still gets `Justification`, `Node`, `Nogood`, `dataclass`, `field` — identically to Run A.
3. Then Python executes `reasons_lib/api.py:2` → `from reasons.api import *`, which imports the 6318-line `reasons/api.py`. Importing `reasons.api` sets the attribute `reasons.api = <module>` on the `reasons` package, and Python sets `reasons_lib.api = <reasons_lib.api module>` on the shim package.

## What the diff shows

`dir(reasons_lib)` differs by **exactly one name**: `api`.

- Run A: no `api` attribute on `reasons_lib` (you'd need `import reasons_lib.api` to access it).
- Run B: `api` is present — but it comes from Python's normal submodule-attribute mechanism (`setattr(parent, 'api', child)`), **not** from `from reasons import *`. The star import already ran before `reasons.api` was loaded.

So the interesting conclusion is: **`from reasons import *` inside `reasons_lib/__init__.py` is *not* affected by importing `reasons_lib.api` first.** Its surface is deterministic — `Justification`, `Node`, `Nogood` plus the leaked `dataclass`/`field` — regardless of that swap. The only diff is the standard submodule attribute tacked on afterwards.

## Why this exercise is still valuable

The real load-order landmine is a *different* swap: `import reasons.api` **before** `import reasons_lib`. In that case, `reasons/__init__.py` is still the first thing that runs, but before `reasons_lib/__init__.py` ever executes, the sibling submodule `reasons.api` is fully loaded and set as an attribute on `reasons`. Then `from reasons import *` in `reasons_lib/__init__.py:2` will pick up `api` as a name — and it will bind `reasons_lib.api = reasons.api`, i.e. **the wrong module** (the `reasons.api` module, not the `reasons_lib.api` shim). Depending on what runs after, that can be silently shadowed or not, because `import reasons_lib.api` would then re-bind `reasons_lib.api` to the correct submodule.

This behavior is a direct consequence of two design choices visible in the observations:

- `reasons/__init__.py` has no `__all__`, so its namespace is whatever happened to be imported at the time.
- `reasons_lib/__init__.py` uses a bare `from reasons import *`, so it inherits that entire accidental surface.

The `dataclass`/`field` leak from `reasons/__init__.py:3` is another symptom: `from reasons import *` promotes `dataclass` and `field` onto `reasons_lib`, which is user-visible in both runs.

## What is insufficient

- We don't have the actual command or its recorded output, only the source files. To *prove* the diff, you'd want `python -c "import reasons_lib, sys; print(sorted(n for n in dir(reasons_lib) if not n.startswith('__')))"` in both orders, ideally in fresh interpreter processes.
- We only see the first 200 of 6318 lines of `reasons/api.py`. We can infer that `from reasons.api import *` leaks a lot (transitively `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, `logger`, `DEFAULT_DB`, `init_db`, …), but the full module-level name set isn't enumerated.

## Topics to Explore

- [file] `reasons/__init__.py` — The root namespace whose lack of `__all__` defines the shim's star-import surface; note the `dataclass`/`field` leakage at line 3.
- [file] `reasons_lib/api.py` — A 3-line re-export shim whose `from reasons.api import *` (line 2) transcribes many module-level names from a 6318-line module.
- [file] `reasons/api.py` — Inspect the top-level names (imports and module-level constants) that the shim will inherit via star import.
- [general] `star-import-pollution` — Consider adding explicit `__all__` to `reasons/__init__.py` and `reasons/api.py` to make the shim surface deterministic and shrink the diff.
- [diff] `import-order-reasons-api-before-reasons-lib` — Run the *other* swap (`import reasons.api` first, then `import reasons_lib`); expect `reasons_lib.api` to resolve to the wrong module (`reasons.api`) as a star-import side effect.

## Beliefs

- `reasons-lib-has-no-explicit-all` — Neither `reasons/__init__.py` nor `reasons_lib/__init__.py` defines `__all__`, so star imports are uncurated and expose implementation details.
- `reasons-init-leaks-dataclass-and-field` — `reasons/__init__.py:3` imports `dataclass` and `field` at module level, so `from reasons import *` in `reasons_lib/__init__.py:2` re-exports them on `reasons_lib`.
- `reasons-lib-init-runs-before-reasons-lib-api` — Importing `reasons_lib.api` first initializes `reasons_lib/__init__.py` (and its `from reasons import *`) before any code in `reasons_lib/api.py` executes.
- `reasons-api-requires-reasons-init-symbols` — `reasons/api.py` (e.g. `from . import Justification`, line 22) depends on `reasons/__init__.py` having already defined `Justification`; there is no lazy loader or fallback.
- `reasons-lib-api-is-a-star-import-shim` — `reasons_lib/api.py:2` re-exports everything public from `reasons.api` via `from reasons.api import *` with no `__all__` filtering.
