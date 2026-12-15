---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Enumerate `dir(reasons_lib.X)` vs. `dir(reasons.X)` for every shim module and list the delta; this is the actual measure of the "namespace leak"

# Enumerate `dir(reasons_lib.X)` vs `dir(reasons.X)` — measuring the namespace leak

## The measurement, in principle

The "namespace leak" for a shim module `reasons_lib.X` is the extra public names that appear in `reasons_lib.X` that are **not** part of `reasons.X`'s intended public surface — typically because the shim uses `from reasons.X import *` and `reasons.X` has **no `__all__`**, so `*` copies every non-underscore name in `reasons.X.__dict__`, including its own imports (`copy`, `json`, `logging`, `Path`, `Storage`, `Network`, …).

The precise delta you want is:

```python
delta_added_by_shim = set(dir(reasons_lib.X)) - set(dir(reasons.X))
delta_missing_from_shim = set(dir(reasons.X)) - set(dir(reasons_lib.X))
```

- `delta_missing_from_shim` catches private names that `*` skips (`_network_cache`, `_with_network`, `_Ctx`, `_is_visible`, `_filter_by_tags`, `_resolve_namespace`, `_get_node_tags`, `_pg_dispatch`, `_network_cache`, …). Those are **fine**; `*` intentionally drops them.
- `delta_added_by_shim` catches the real leak. If `reasons_lib/api.py` is literally `from reasons.api import *`, then `delta_added_by_shim` is **empty by construction** — every name it exposes is a name `reasons.api` already exposes. The leak is *not* that the shim adds names; the leak is that `reasons.api` itself already leaks its imports, and the shim inherits the leaks wholesale instead of sanitising them with an explicit re-export list.

So the correct answer to "what's the delta" for a `from X import *` shim is: **the delta is empty, and that's exactly the bug.** A properly written shim has an explicit import list (or `__all__`) so its public surface is *narrower* than the source module's.

You can verify the shim is star-import-based by checking whether `getattr(reasons_lib.X, 'copy') is copy` and `getattr(reasons_lib.X, 'Storage') is reasons.storage.Storage` — if yes, the whole raw namespace is being passed through.

## What we can actually compute from the observations

### Case A — `reasons_lib` vs `reasons` (the package `__init__`)

This is the **only** case the observations fully cover.

- `reasons/__init__.py` (59 lines) does exactly two things at module scope:
  - `reasons/__init__.py:3` — `from dataclasses import dataclass, field`
  - `reasons/__init__.py` ~line 6 onwards — `@dataclass class Justification`, `@dataclass class Node`, `@dataclass class Nogood`
  - No `__all__`; no `from . import …` submodule imports; no other assignments.
- `reasons_lib/__init__.py` (3 lines):
  - `reasons_lib/__init__.py:2` — `from reasons import *  # noqa: F401,F403`
  - No `__all__`.

Given `reasons/__init__.py` defines no `__all__`, `from reasons import *` copies every non-underscore name in `reasons.__dict__` **at the time the shim is imported**:

```
public names of reasons after import:
    Justification, Node, Nogood, dataclass, field
```

So:

- `delta_added_by_shim = ∅` (by name, since all public names are copied and no `__all__` restricts anything).
- The "leaked" names — and this is the important bit — are `dataclass` and `field`. They are in `reasons` because `reasons/__init__.py:3` imported them for decorator use, and they survive into `reasons_lib` because `reasons_lib/__init__.py:2` did `import *`. A user doing `from reasons_lib import dataclass` gets the stdlib function — that's the namespace leak, and it pre-exists in `reasons` itself. Fixing only the shim doesn't help; the fix is `__all__ = ["Justification", "Node", "Nogood"]` in `reasons/__init__.py`.
- The shim can also pick up submodule references **if** `reasons.api`, `reasons.network`, etc. happened to have been imported into `reasons` before the shim import ran (Python attaches submodules to their parent package on import). Since `reasons/__init__.py` does not itself import any submodule, this depends on process ordering — meaning `dir(reasons_lib)` is **not deterministic** across programs that import the two packages in different orders. That non-determinism is itself part of the leak story.
- By-name delta in the other direction (`delta_missing_from_shim`) is also empty: `*` copies `Justification`, `Node`, `Nogood`, `dataclass`, `field` (all non-underscore). Only dunder attributes (`__name__`, `__file__`, `__path__`, `__package__`, `__spec__`, `__loader__`, `__cached__`) differ **by value**, not by name, so they don't show up in a name-set delta. `__name__` will be `'reasons'` vs `'reasons_lib'`; `__file__` and `__path__` point to different directories.

**Bottom line for Case A:** `set(dir(reasons_lib)) - set(dir(reasons)) == set()` and vice versa (at shim-import time, in a clean process). The shim exposes `Justification`, `Node`, `Nogood` (good) plus `dataclass`, `field` (leak, inherited).

### Case B — submodule shims (`reasons_lib.api`, `reasons_lib.network`, …)

**Cannot be computed from these observations.** What the observations actually contain is `reasons/api.py` mislabelled as `"read_representative_shim"` — but its content (`reasons/api.py:1` docstring, `reasons/api.py:10-18` the imports `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`; `reasons/api.py:22-26` the relative imports of `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`; `reasons/api.py:29` `logger = …`; `reasons/api.py:31` `DEFAULT_DB`; `reasons/api.py:33` `_network_cache`) is clearly the **real functional API module**, not a shim. There is no `reasons_lib/api.py` in the observations at all.

If `reasons_lib/api.py` is indeed `from reasons.api import *`, then the leak *would* be massive (every one of the imports above plus every `def` in 6,702 lines gets re-exported), and the delta `set(dir(reasons_lib.api)) - set(dir(reasons.api))` would again be `∅` while the shim's *public surface* is hundreds of names wide. But we cannot assert this from the data provided.

## Why the observations are insufficient

Concretely, we are missing:

1. **Any file under `reasons_lib/` other than `__init__.py`.** The task enumerates "every shim module", but only `reasons_lib/__init__.py` is present. `reasons_lib/api.py`, `reasons_lib/network.py`, `reasons_lib/storage.py`, `reasons_lib/metadata.py`, `reasons_lib/pubsub.py`, `reasons_lib/pg.py`, etc. are never shown — we don't even know whether they exist or are symlinks/single-file shims.
2. **The contents of `reasons/api.py` beyond line 200.** 6,502 lines are unread; any `__all__` defined later in the file would change everything, and we cannot count the `def` names in the actual public surface.
3. **Any actual `dir()` output.** No cell executed `dir(reasons.api)` or `dir(reasons_lib.api)`, so we are reasoning indirectly from source.
4. **The grep results are unreliable and contradict the source.** `grep_reasons_lib_imports` (pattern `^(import|from) `) returns `total_count: 0` — but `reasons_lib/__init__.py:2` is literally `from reasons import *  # noqa: F401,F403`. That line **must** match `^from `. Either the grep was run against a path that excludes `__init__.py`, or against a non-recursive glob that mismatched, or the pattern's whitespace handling is off. The other three `grep_reasons_lib_*` counts being 0 is consistent with "the shim `__init__.py` has no defs/classes/assignments", but is *not* consistent with the import count. Until that grep is re-run correctly, the observation set is not trustworthy for a "measure".
5. **No `__all__` anywhere** in any module shown — which is actually the *finding* here (the reason the leak is total), but it means the leak cannot be bounded by declared intent, only measured at runtime.

## How to actually produce the numbers

You need a runnable probe, not static reading. Something like:

```python
import importlib, pkgutil, reasons, reasons_lib

def public(mod):
    return {n for n in dir(mod) if not n.startswith("_")}

# package root
print("reasons_lib \\ reasons:", public(reasons_lib) - public(reasons))
print("reasons \\ reasons_lib:", public(reasons) - public(reasons_lib))

# every submodule in both packages
for info in pkgutil.iter_modules(reasons.__path__):
    try:
        r = importlib.import_module(f"reasons.{info.name}")
        l = importlib.import_module(f"reasons_lib.{info.name}")
    except ModuleNotFoundError:
        print(f"reasons_lib.{info.name}: MISSING")
        continue
    added   = public(l) - public(r)
    missing = public(r) - public(l)
    if added or missing:
        print(f"{info.name}: +{sorted(added)} -{sorted(missing)}")
```

Expected output for a `from reasons.X import *` shim with no `__all__` in `reasons.X`:

- `added` = `∅` (star import copies everything public)
- `missing` = every name starting with `_` in `reasons.X` (`_network_cache`, `_with_network`, `_Ctx`, `_is_visible`, `_get_node_tags`, `_filter_by_tags`, `_resolve_namespace`, `_pg_dispatch`, …)

Which means: **the fair "leak" metric is not the symmetric difference on `dir()`; it's the size of `public(shim)` vs the intended public API.** Star-imports make the shim *look* transparent while actually exposing `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, `logger`, `DEFAULT_DB` (all from `reasons/api.py:10-31`) directly off `reasons_lib.api`.

That is the actual measure of the namespace leak: **the shim's public surface = the source module's entire module-level namespace, imports included, minus only underscore-prefixed names.**

## Topics to Explore

- [file] `reasons_lib/api.py` — Not present in the observations; needed to know whether the submodule shim is `from reasons.api import *` or an explicit re-export list.
- [function] `reasons/__init__.py:Justification` — The only legitimate public export today; contrast the three-dataclass surface with what `reasons_lib` actually exposes.
- [file] `reasons_lib/network.py` and `reasons_lib/storage.py` — Same question for the other shim submodules the task asks about; none of these files were provided.
- [general] `grep-path-mismatch` — Re-run `grep '^(import|from) ' reasons_lib/__init__.py`; the 0 result contradicts line 2 and invalidates the grep evidence.
- [general] `__all__-strategy` — Decide whether the fix belongs in each `reasons/*.py` (declare `__all__`) or in each `reasons_lib/*.py` (declare explicit re-exports); this determines whether the leak is fixed at the source or only at the boundary.

## Beliefs

- `reasons-lib-shim-uses-star-import` — `reasons_lib/__init__.py:2` is exactly `from reasons import *`, and no `__all__` exists in either package, so `reasons_lib` re-exports every non-underscore name in `reasons.__dict__`.
- `reasons-package-leaks-dataclass-and-field` — `reasons/__init__.py:3` imports `dataclass` and `field` at module scope with no `__all__`, so both `reasons.dataclass` and `reasons_lib.dataclass` resolve to `dataclasses.dataclass`.
- `namespace-leak-is-inherited-not-introduced` — The delta `set(dir(reasons_lib.X)) - set(dir(reasons.X))` is empty for a `from X import *` shim; the leak is that `reasons.X` itself has a wide public surface and the shim does not narrow it.
- `api-module-exposes-its-imports` — `reasons/api.py:10-31` binds `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, `logger`, `DEFAULT_DB` in the module namespace, so any shim doing `from reasons.api import *` re-exports all of them.
- `grep-evidence-is-contradicted` — `grep_reasons_lib_imports` reports 0 matches for `^(import|from) `, but `reasons_lib/__init__.py:2` contains `from reasons import *`, so the grep was run against the wrong path or pattern.
