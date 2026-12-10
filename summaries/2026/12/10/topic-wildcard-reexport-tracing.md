---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Trace public symbols re-exported by `reasons_lib` shims back to real definitions in `reasons.*`.

# Tracing `reasons_lib` re-exports back to `reasons.*`

There are **two independent shim chains**. Each is a 3-line file whose only functional line is a wildcard `from … import *`. Because neither shim (nor its target) declares `__all__`, the public surface is governed entirely by Python's default rule: *“export every top-level name not starting with `_`.”*

---

## Chain 1 — `reasons_lib` → `reasons`

**Shim file:** `reasons_lib/__init__.py` (3 lines total)

| Line | Content |
|------|---------|
| 1 | `"""Backwards-compatibility shim — use ``import reasons`` instead."""` |
| 2 | `from reasons import *  # noqa: F401,F403` |
| 3 | (blank) |

**Target file:** `reasons/__init__.py` (59 lines total).

The observation `reasons_all_exports` confirms **0 matches for `__all__`**, so `from reasons import *` re-exports every top-level name:

| Public symbol | Real definition |
|---|---|
| `Justification` | `reasons/__init__.py` — `@dataclass` at line ~6, `class Justification:` at line ~7 |
| `Node` | `reasons/__init__.py` — `@dataclass` at line ~26, `class Node:` at line ~27 |
| `Nogood` | `reasons/__init__.py` — `@dataclass` at line ~52, `class Nogood:` at line ~53 |
| `dataclass` | leaked from `from dataclasses import dataclass, field` at line 3 |
| `field` | same import, same line |

So `reasons_lib.Justification is reasons.Justification is reasons.__init__.Justification`, and the object’s `__qualname__` is `Justification` (from `reasons`, not `reasons_lib`). Same for `Node` and `Nogood`.

⚠️ **Both `dataclass` and `field` leak into the public `reasons_lib` namespace** because no `__all__` is declared at either layer. That’s an accidental re-export, not intentional API.

---

## Chain 2 — `reasons_lib.api` → `reasons.api`

**Shim file:** `reasons_lib/api.py` (3 lines total)

| Line | Content |
|------|---------|
| 1 | `"""Backwards-compatibility shim — use ``from reasons.api`` instead."""` |
| 2 | `from reasons.api import *  # noqa: F401,F403` |
| 3 | (blank) |

Confirmed by `reasons_lib_api_imports`, which shows a single from-import: `{ module: "reasons.api", names: ["*"] }`.

**This is where the trace stops.** The observation `reasons_api_definitions` (regex `^(def|class) |^[A-Z][A-Z0-9_]*\s*=`) reports **0 matches**, and the observations provide **no content for `reasons/api.py`**. That means we cannot map any `reasons_lib.api.*` symbol to a concrete definition. Plausible reasons for the empty match:

- `reasons/api.py` is empty → `reasons_lib.api` exposes nothing.
- `reasons/api.py` only contains re-imports (e.g., `from reasons.core import X`) → regex wouldn’t match, but symbols would still pass through `import *`.
- The regex misses `async def` (which starts with `async `, not `def `) and any indented definitions.
- The file may not exist — but if so, `import reasons_lib.api` would raise `ModuleNotFoundError` at runtime, and neither the observation nor the imports would show it.

Without the file contents or an `inspect.getmembers(reasons.api)` dump, we can’t produce a symbol-level mapping for this chain.

---

## Inconsistency to flag

`reasons_lib_shim_imports` reports `total_count: 0` for the pattern `from reasons|import reasons`, yet `reasons_lib/__init__.py` line 2 literally contains `from reasons import *`. Trust the raw `content` fields over that search result — the search clearly missed `__init__.py` (or ran against a stale snapshot).

---

## Flow summary

```
call site
  └── reasons_lib.Justification
        └── reasons_lib/__init__.py:2   from reasons import *
              └── reasons/__init__.py:~7    class Justification  ✅ resolved

  └── reasons_lib.api.<symbol>
        └── reasons_lib/api.py:2        from reasons.api import *
              └── reasons/api.py        ❓ unknown — contents not observed
```

## Topics to Explore

- [file] `reasons/api.py` — Real definitions that `reasons_lib.api` re-exports; every symbol of that shim depends on this file, and its contents are not in the observations
- [file] `reasons/__init__.py` — Source of `Justification`, `Node`, and `Nogood`; anything new added here becomes public through both `reasons` and `reasons_lib`
- [general] `__all__-omissions` — Adding `__all__` to `reasons/__init__.py` and `reasons/api.py` would stop leaking `dataclass` / `field` to `reasons_lib` consumers
- [general] `legacy-importer-survey` — Who still imports `reasons_lib` / `reasons_lib.api`; the shims should exist only until those call sites migrate to `reasons.*`
- [function] `reasons/__init__.py:Justification` — The dataclass contract every shim consumer inherits (field defaults, `type`/`antecedents`/`outlist` semantics)

## Beliefs

- `reasons-lib-reexports-reasons-init` — `reasons_lib/__init__.py` is a 3-line shim whose only functional statement is `from reasons import *` on line 2, with no wrappers, subclasses, or aliases.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py` is a 3-line shim whose only from-import is `{ module: "reasons.api", names: ["*"] }`; the concrete public set depends on unobserved `reasons/api.py` contents.
- `reasons-init-defines-three-dataclasses` — `reasons/__init__.py` publicly defines exactly `Justification`, `Node`, and `Nogood` as `@dataclass` classes (at roughly lines 7, 27, and 53).
- `missing-all-causes-dataclass-field-leak` — Because neither `reasons/__init__.py` nor `reasons_lib/__init__.py` declares `__all__`, `dataclass` and `field` from `dataclasses` are re-exported to `reasons_lib` consumers.
- `reasons-lib-has-no-local-definitions` — No `def`, `class`, or top-level constant is defined inside `reasons_lib/__init__.py` or `reasons_lib/api.py`; every public name in `reasons_lib.*` resolves to a `reasons.*` object.
