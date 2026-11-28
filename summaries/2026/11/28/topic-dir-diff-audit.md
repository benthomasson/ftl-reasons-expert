---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Run `python -c "import reasons, reasons_lib, reasons_lib.api; import json; print(json.dumps({m: sorted(n for n in dir(eval(m)) if not n.startswith('_')) for m in ['reasons','reasons_lib','reasons_lib.api']}, indent=2))"` to see the actual sym-diff rather than inferring it

## What the command does

```python
import reasons, reasons_lib, reasons_lib.api; import json; \
print(json.dumps({
    m: sorted(n for n in dir(eval(m)) if not n.startswith('_'))
    for m in ['reasons','reasons_lib','reasons_lib.api']
}, indent=2))
```

Line-by-line:

1. **`import reasons, reasons_lib, reasons_lib.api`** — loads three module objects in a fixed order. This is not neutral: `reasons_lib`'s `__init__.py` snapshots `reasons`' namespace *at that moment* via a star import, and only *afterwards* does importing `reasons_lib.api` force `reasons.api` (and its transitive submodules) to load.
2. **`eval(m)`** — converts the string `'reasons_lib.api'` into the actual module object. The dict body is keyed by the name string, but the values come from `dir()` of the real module.
3. **`dir(...)` + filter `_`** — shows the public surface of each module as Python's import machinery sees it, including auto-attached submodules that were loaded as a side effect of the imports above.
4. **`sorted(...)` + `json.dumps(..., indent=2)`** — deterministic, diffable output. You can paste three runs (before/after a refactor) side-by-side.

## Why it's necessary here (rather than "inferring" the diff)

Static reading is genuinely ambiguous in this repo because of three interacting facts:

- **No `__all__` anywhere.** `find_explicit_all_exports` returned **0 matches**. Without `__all__`, `from X import *` (used in both shims) re-exports *every* name in `X`'s module dict that doesn't start with `_` — **including names that `X` imported for its own use**.
- **`reasons/__init__.py` (59 lines) leaks two imports.** Line 3 is `from dataclasses import dataclass, field`. Those are lowercase, non-underscore, so `from reasons import *` in `reasons_lib/__init__.py:2` will copy `dataclass` and `field` into `reasons_lib` as public names. They are *not* part of the RMS data model.
- **`reasons_lib/api.py:2` does `from reasons.api import *` against a 6316-line module.** Earlier in `reasons/api.py` (lines ~10–24) there are imports of `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, plus `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`. With no `__all__`, *all* of these become public names of `reasons_lib.api` — along with `logger` and `DEFAULT_DB`. So the "sym-diff" you'll see is not just the API functions (`init_db`, `add_node`, `retract_node`, …) but the entire import footprint of `reasons/api.py`.

You cannot reliably predict the output from the observations alone because **import order matters and submodules auto-attach**:
- `import reasons` first (loads only `Justification`, `Node`, `Nogood`, `dataclass`, `field`).
- `import reasons_lib` snapshots those six names.
- `import reasons_lib.api` then triggers `reasons.api` → `reasons.pubsub`, `reasons.metadata`, `reasons.network`, `reasons.storage`. After that, `reasons` itself acquires `api`, `pubsub`, `metadata`, `network`, `storage` as attributes, but `reasons_lib` does **not** (its snapshot already happened).

## What to look for in the output

- **`reasons_lib` is a strict subset of `reasons` (at snapshot time).** Expect `Justification`, `Node`, `Nogood`, `dataclass`, `field`. If anything more appears, the shim picked up extra state from a prior import in the same process — a strong hint that the shim isn't hermetic.
- **`reasons` gains `api`, `pubsub`, `metadata`, `network`, `storage` after `reasons_lib.api` is imported.** Note that `reasons/__init__.py` never mentions `api` — this is pure import side-effect.
- **`reasons_lib.api` will be enormous.** Most names are accidental. Compare against `reasons.api`'s intended public functions. Any name that isn't a documented API function (e.g. `sqlite3`, `combinations`, `PROPOSALS_SCHEMA`) is leakage from `reasons/api.py`'s own imports.
- **`dataclass` / `field` in both `reasons` and `reasons_lib`.** This is the clearest signature that star-imports without `__all__` are being used. If a future refactor adds `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py`, this command should show those two names disappear.

## Caveats about the command itself

- It only inspects the three names in the list; it does not enumerate submodules like `reasons.api` (the module) — only `reasons_lib.api`. To inspect `reasons.api` directly, add `'reasons.api'` to the list.
- It's order-dependent: `eval('reasons_lib')` reflects `reasons_lib`'s namespace *after* `reasons_lib.api` was imported, which is why `api` appears in `dir(reasons_lib)` even though `reasons_lib/__init__.py` doesn't import it — the submodule simply became an attribute of the package during `import reasons_lib.api`.
- For a true diff, run it on two worktrees/commits and diff the JSON. That's the intended use: it's a diagnostic, not a test.

## Topics to Explore

- [file] `reasons/__init__.py` — The only place `Justification`, `Node`, `Nogood` are defined; check line 3 for the `dataclass`/`field` leak and confirm there's no `__all__`.
- [function] `reasons/api.py:init_db` — First public function of the 6316-line module; confirms the "intended" public API surface you should see stand out amid the leakage.
- [general] `star-import-leakage` — Enumerate which names in `reasons_lib.api` are genuine API functions vs. inherited imports (`sqlite3`, `combinations`, `PROPOSALS_SCHEMA`, etc.).
- [file] `pyproject.toml` — `[tool.setuptools]` packages lists only `["reasons", "reasons_lib"]`; any new top-level module won't be packaged, which affects what `import *` sees downstream.
- [general] `import-order-sensitivity` — Re-run the command with imports swapped (`import reasons_lib.api` before `import reasons_lib`) and diff the output to see how much the shim's "surface" depends on load order.

## Beliefs

- `no-all-defined` — Neither `reasons/__init__.py` nor `reasons_lib/__init__.py` defines `__all__`, so every star import uses Python's default "all non-underscore names" rule.
- `reasons-lib-is-snapshot` — `reasons_lib`'s public namespace is a snapshot of `reasons`' namespace at the moment `reasons_lib/__init__.py` executes `from reasons import *`, and does **not** track later submodule imports triggered by `reasons_lib.api`.
- `reasons-lib-api-contains-import-footprint` — `reasons_lib.api` re-exports the full import footprint of `reasons/api.py` (including `sqlite3`, `json`, `copy`, `combinations`, `Path`, `PROPOSALS_SCHEMA`, `logger`, `DEFAULT_DB`) because that module defines no `__all__`.
- `dataclass-field-leak` — `dataclass` and `field` are public names in both `reasons` and `reasons_lib` as a direct consequence of `from dataclasses import dataclass, field` at `reasons/__init__.py:3` combined with the star import in `reasons_lib/__init__.py:2`.
- `submodule-import-causes-attribute-attachment` — `import reasons_lib.api` causes `reasons.api` (and transitively `pubsub`, `metadata`, `network`, `storage`) to become attributes of the `reasons` module, but not of `reasons_lib` (which snapshot earlier).
