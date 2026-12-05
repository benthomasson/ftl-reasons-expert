---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Check whether any caller relies on `from reasons.api import *` or `from reasons_lib.api import *`, because adding `__all__` becomes a breaking change for those callers.

## What the search actually found

The codebase was searched for three star-import patterns into `reasons.api` / `reasons_lib.api`:

| Pattern | Matches |
|---|---|
| `from reasons.api import *` | **1** — `reasons_lib/api.py:2` |
| `from reasons_lib.api import *` | **0** |
| `from .api import *` (relative) | **0** |

So, **inside this repository, the only caller that relies on `from reasons.api import *` is the compatibility shim itself**, and **no in-repo caller relies on `from reasons_lib.api import *`**.

Concretely:

- `reasons_lib/api.py` is a 3-line backwards-compatibility shim (`reasons_lib/api.py:1-3`). Its entire body is:
  ```python
  """Backwards-compatibility shim — use ``from reasons.api`` instead."""
  from reasons.api import *  # noqa: F401,F403
  ```
  It does **not** define its own `__all__`, so its exported namespace is whatever the `import *` from `reasons.api` places on it (all non-underscore names in `reasons.api`'s namespace).
- `reasons_lib/__init__.py` similarly does `from reasons import *`, but that is a different shim and not part of the question.
- `reasons/__init__.py` only defines the three dataclasses `Justification`, `Node`, and `Nogood` (lines 5–59 in the returned snippet), so `from reasons import *` is narrow.

## Why adding `__all__` is a breaking change

The semantics of `import *` are: **use `__all__` if defined; otherwise, import every name that doesn't start with `_`.** For `reasons.api`, no `__all__` is visible in the first 200 lines of the 6,318-line file (`read_reasons_api`), though it could still be defined later — that needs to be verified.

That means the current transitive star export chain is:

```
reasons.api  ──(no __all__)──▶  reasons_lib.api  ──(no __all__)──▶  external callers
     │                                    │
     └─ exports everything non-underscore ─┘
        e.g. os, sys, json, copy, logging, re, sqlite3,
             DEFAULT_DB, Network, Storage, Justification,
             init_db, clear_network_cache, _with_network (excluded)
```

Adding `__all__` to `reasons.api` shrinks this **transitively**:

1. **Direct breakage** — any external code that does `from reasons.api import *` and then references a name that is *not* in the new `__all__` will now raise `NameError` when the import is evaluated or when the symbol is used.
2. **Transitive breakage via the shim** — because `reasons_lib/api.py` has no `__all__` of its own, its exported set is exactly what it received from `reasons.api`. If `__all__` omits a name (say `DEFAULT_DB` or `Justification`), then that name disappears from `reasons_lib.api`'s namespace, breaking:
   - `from reasons_lib.api import DEFAULT_DB` (explicit import — a common backwards-compat usage), and
   - `from reasons_lib.api import *` followed by `DEFAULT_DB`.
3. **Non-breakage** — `from reasons.api import <Name>` (explicit) is **not** affected by `__all__`. So most well-behaved callers that import specific symbols are safe either way.

Note: the `os`, `sys`, `json`, `Justification`, `Network`, `Storage`, `pubsub`, etc. names currently leak out of `reasons.api` because it has module-level imports but no `__all__`. Adding `__all__` will intentionally or accidentally prune these — either outcome is technically a **behavior change** to the star-import contract.

## So is it a breaking change?

- **For in-repo callers: no**, other than making sure `reasons_lib/api.py` still re-exports what it needs to. Since the shim only does `import *`, it will keep working as long as `reason.api.__all__` includes every public name the shim is expected to forward.
- **For external callers: potentially yes**, because:
  - We can't see external code from this repo search.
  - The shim's own re-export set will passively narrow.
  - Any name currently exposed by `reasons.api import *` but omitted from `__all__` will silently vanish from `reasons_lib.api`.

**Pragmatic recommendation:** before adding `__all__`, generate it from the current observable public surface of `reasons.api` (i.e., `[n for n in dir(reasons.api) if not n.startswith("_")]` excluding imported stdlib modules), or add an explicit `__all__` to `reasons_lib/api.py` that mirrors it. Also decide whether the shim should switch from `import *` to an explicit list or a `__getattr__`-based lazy re-export, which is a cleaner long-term pattern.

## What's missing from the observations

- The **full contents of `reasons/api.py`** (only lines 0–200 of 6,318 were returned). There could be an `__all__` defined later, or additional exports whose omission would matter.
- **Exhaustive search for explicit imports** of symbols that would fall outside a proposed `__all__` — e.g., `from reasons_lib.api import <name>`, `from reasons.api import <name>`, and `import reasons_lib.api as ...; reasons_lib.api.<name>`. This is the real signal for whether adding `__all__` breaks the shim's consumers.
- **External callers** of `reasons_lib.api` / `reasons.api` are invisible to a repo-local search. If this is a published library, treat the shim's current export set as the public contract.

## Topics to Explore

- [file] `reasons/api.py` — Confirm whether an `__all__` already exists further down the 6,318-line file, and enumerate the current public surface that a proposed `__all__` must cover.
- [file] `reasons_lib/api.py` — The 3-line `import *` shim; the natural place to add an explicit `__all__` (or replace the star import) if you want to preserve the current contract.
- [function] `reasons/api.py:init_db` — Representative public API function whose inclusion in any `__all__` must be guaranteed, since callers of the shim depend on it.
- [general] `star-import-surface-audit` — A wholesale `dir(reasons.api)` diff before/after adding `__all__`, to prove no previously exported public name disappears.
- [general] `external-caller-audit` — Search outside the repo (docs, integration tests, downstream packages) for `from reasons_lib.api import *` and `from reasons.api import *` before finalizing the change.

## Beliefs

- `reasons-lib-api-shim-reexports-star-from-reasons-api` — `reasons_lib/api.py:2` is the only in-repo caller of `from reasons.api import *`.
- `reasons-lib-api-has-no-in-repo-star-callers` — No file in the searched repo does `from reasons_lib.api import *`.
- `reasons-api-has-no-visible-all` — No `__all__` is defined in the first 200 lines of `reasons/api.py`; the star-import surface is therefore currently "every non-underscore name."
- `adding-all-narrows-transitive-star-exports` — Adding `__all__` to `reasons.api` would silently shrink the namespace re-exported by `reasons_lib.api` for any name omitted from it.
- `explicit-imports-are-not-affected-by-all` — `from reasons.api import X` continues to work for any `X` defined in the module regardless of `__all__`; only `import *` is affected.
- `reasons-lib-api-shim-does-not-declare-its-own-all` — `reasons_lib/api.py` has only 3 lines and no `__all__`, so its export set is fully determined by the upstream `import *`.
