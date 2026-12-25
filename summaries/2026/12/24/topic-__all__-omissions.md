---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Adding `__all__` to `reasons/__init__.py` and `reasons/api.py` would stop leaking `dataclass` / `field` to `reasons_lib` consumers

# How the `dataclass` / `field` leak works, and why `__all__` fixes it

**Short version:** the claim is correct, with one refinement. The `dataclass`/`field` leak reaches `reasons_lib` through *one* path — `reasons_lib/__init__.py`'s star-import of `reasons` — so `__all__` in `reasons/__init__.py` alone stops it. `reasons/api.py`'s missing `__all__` causes a *separate and much larger* leak into `reasons_lib.api` (eight stdlib module objects, `Storage`, `Network`, `pubsub`, `logger`, ...). Both `__all__`s are worth adding, but they close two distinct holes.

## The leak mechanism, step by step

1. **`reasons/__init__.py:3`** — `from dataclasses import dataclass, field`. These are imported solely as the decorator and `default_factory` helper for the three model classes defined in the file (`Justification` at line 7, `Node` at line 27, `Nogood` at line 53). But an import is also an *assignment*: after this line executes, `dataclass` and `field` are ordinary names in the `reasons` package namespace, sitting alongside the intended exports.

2. **No `__all__` anywhere.** The full 59-line `reasons/__init__.py` contains none, and the repo grep for `__all__` found zero matches (though see caveats below about that grep's reliability).

3. **`reasons_lib/__init__.py:2`** — `from reasons import *`. Per Python's star-import semantics, when a module has no `__all__`, this binds **every module-global name not starting with `_`** — the three classes *plus* the two implementation names. After this line, `reasons_lib`'s namespace contains `Justification`, `Node`, `Nogood`, `dataclass`, `field`.

4. **Every consumer access pattern sees the leak:**
   - `import reasons_lib; reasons_lib.dataclass` → works today
   - `from reasons_lib import dataclass` → works today
   - `from reasons_lib import *` in *consumer* code → re-binds `dataclass`/`field` into the consumer's namespace, where these extremely generic names can shadow a legitimate `from dataclasses import ...` — a classic source of confusing bugs

The `# noqa: F401,F403` on the shim's line 2 suppresses flake8's star-import warnings, which is why no linter has ever flagged the re-exported surface.

## What adding `__all__` changes

`__all__` flips star-import from "everything public" to "exactly this list":

| Access pattern | Today (no `__all__`) | After `__all__` is added |
|---|---|---|
| `from reasons import *` | binds `dataclass`, `field` too | binds only the listed names |
| `from reasons import dataclass` | works | **still works** |
| `reasons.dataclass` | works | **still works** |
| `from reasons_lib import dataclass` | works | `ImportError` |
| `reasons_lib.dataclass` | works | `AttributeError` |

The one-line fix for the named leak:

```python
# reasons/__init__.py
__all__ = ["Justification", "Node", "Nogood"]
```

**Important limit:** `__all__` is an export *declaration* for `import *`, `help()`, pydoc, and Sphinx autodoc — it is **not** access control. `reasons.dataclass` remains reachable. If you wanted the names gone entirely, the idiom is `del dataclass, field` after line 58 (safe, because the `field(default_factory=...)` calls are evaluated during class-body execution). `__all__` is usually preferred because it's less surprising.

## The `reasons/api.py` half — a different, bigger leak

`reasons_lib/api.py:2` does `from reasons.api import *`, and `reasons/api.py` also lacks `__all__`. So its entire import block (lines 10–26) and module globals flow into `reasons_lib.api`:

- **Module objects:** `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys` (lines 10–16), plus `pubsub` (line 23 — `from . import pubsub` re-exports an *entire submodule*)
- **Sibling-module names:** `Callable`, `datetime`, `timezone`, `combinations`, `Path` (lines 17–20), `Justification` (line 22), `build_meta`, `Network`, `Storage`, `PROPOSALS_SCHEMA` (lines 24–26)
- **Globals:** `logger` (line 29), `DEFAULT_DB` (line 31)
- **Every public function** in the remaining ~6,600 lines (unknown — see gaps below)

Note that api.py's import block does **not** import `dataclass` or `field` — the names in the claim never flow through this path. So api.py's `__all__` isn't what stops the `dataclass`/`field` leak; it stops `reasons_lib.api.sqlite3`, `reasons_lib.api.Storage`, etc.

Also worth noting what *already* doesn't leak: `_network_cache` (line 33), `_is_visible` (line 36), `_get_node_tags` (line 49), `_filter_by_tags` (line 71). Star-import skips underscore-prefixed names even without `__all__`. The codebase already uses that convention for helpers; `__all__` extends the same discipline to module-level imports, which *can't* be underscore-prefixed.

## Gaps in the observations / risks before landing this

- **api.py's public surface is unknown.** Only 100 of 6,704 lines were read — we can see the private helpers but not the public functions the `__all__` must enumerate. Needed: `grep -n "^def [a-z]" reasons/api.py`.
- **The greps are unreliable.** The search for `from reasons` returned **zero matches**, yet both shim files contain exactly that text on line 2 — so that search was evidently scoped to the `reasons/` package only. The "no `__all__` anywhere" result should be treated with the same caution: it's confirmed for `reasons/__init__.py` by full content, but for api.py it rests on a suspect grep. We're also missing a repo-wide inventory of who imports `reasons_lib` and which names they use — that determines breakage risk when the surface shrinks.
- **Design decisions required:** does api's `__all__` include `DEFAULT_DB` (plausibly public) or `Storage` (probably not — the docstring at lines 3–5 says the API exists so callers avoid "dealing with Storage lifecycle")?
- **Future-proofing:** `reasons/__init__.py` currently holds only the data model. If someone later adds `from .api import *` to it, the api leak would compound into `reasons_lib` too. Both `__all__`s make that refactor safe.

## Quick verification

```bash
python -c "import reasons_lib as r; print(sorted(n for n in dir(r) if not n.startswith('_')))"
# before: ['Justification', 'Node', 'Nogood', 'dataclass', 'field']
# after:  ['Justification', 'Node', 'Nogood']

python -c "import reasons_lib.api as a; print(hasattr(a, 'sqlite3'), hasattr(a, 'Storage'))"
# before: True True   → after: False False (unless deliberately listed)
```

Plus the repo test suite, plus a grep for consumers using leaked names.

## Topics to Explore

- [file] `reasons/api.py` — 6,604 of 6,704 lines are unseen; enumerating its top-level public `def`s is the prerequisite for writing a correct `__all__` there
- [repo] `reasons_lib` consumers — A repo-wide search for `import reasons_lib` / `from reasons_lib` to learn which names downstream code actually relies on before shrinking the export surface
- [file] `reasons/pubsub.py` — `from . import pubsub` at `reasons/api.py:23` leaks an entire submodule through the star-import chain; check whether pubsub is intended public API
- [general] `star-import-semantics` — The exact rules `from x import *` follows with and without `__all__`, the underscore exclusion, and why explicit imports and attribute access are unaffected
- [file] `reasons_lib/__init__.py` — The shim itself has no `__all__`; explore whether the compat layer should mirror upstream export lists and how it should eventually be deprecated

## Beliefs

- `missing-reasons-init-all-causes-shim-leak` — Because `reasons/__init__.py` has no `__all__` and imports `dataclass`/`field` at line 3, the shim's `from reasons import *` at `reasons_lib/__init__.py:2` re-exports both names, making `reasons_lib.dataclass` resolvable today.
- `adding-reasons-init-all-prevents-shim-leak` — Adding `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py` restricts the shim's star-import to exactly those three names, removing `dataclass`/`field` from the `reasons_lib` namespace.
- `all-governs-only-star-imports` — `__all__` changes only `import *` behavior (plus doc tooling); `reasons.dataclass` attribute access and explicit `from reasons import dataclass` keep working after the fix.
- `api-shim-leaks-stdlib-and-storage` — `from reasons.api import *` at `reasons_lib/api.py:2` re-exports `copy`, `json`, `sqlite3`, `sys`, `pubsub`, `Storage`, `Network`, `build_meta`, `logger`, and `DEFAULT_DB` into `reasons_lib.api`, because `reasons/api.py`'s module-level import block (lines 10–26) is unguarded by `__all__`.
- `underscore-names-excluded-from-star-import` — `_network_cache`, `_is_visible`, `_get_node_tags`, and `_filter_by_tags` never reach `reasons_lib.api`, because star-import without `__all__` skips underscore-prefixed names.
