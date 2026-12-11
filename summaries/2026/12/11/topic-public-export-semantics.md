---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Decide whether “public” means `__all__`, non-underscore `dir()`, or a curated compatibility API list.

## What “public” actually means here

Short answer: **none of the three options is defined explicitly — the codebase ships no `__all__` and no curated compatibility list, so “public” is whatever falls out of the default star-import set = every non-underscore name in the module namespace.** That is *closest* to the “non-underscore `dir()`” option, but not identical to `dir()`, and it is certainly not `__all__` or a curated list.

### Evidence

1. **No `__all__` exists anywhere.**
   The `find_explicit_all_exports` search over the whole repo returned `total_count: 0`. So the first option is ruled out entirely — nothing in `reasons/__init__.py`, `reasons/api.py`, `reasons_lib/__init__.py`, or `reasons_lib/api.py` declares an explicit export list.

2. **No curated compatibility list exists.**
   `find_compatibility_or_public_api_docs` only hits prose: `CLAUDE.md` line 35 (“backwards-compat shim — re-exports from `reasons/`”), `CHANGELOG.md` line 136 (“Python API layer (`reasons_lib.api`)”), and a few README/CODE_OF_CONDUCT lines. There is no file that enumerates a stable public surface. The “compat” contract is documented in words, not code.

3. **`reasons_lib` is defined by star-imports, not by a list.**
   - `reasons_lib/__init__.py:2` — `from reasons import *` (3 lines total).
   - `reasons_lib/api.py:1` — `from reasons.api import *` (3 lines total).
   
   Because neither `reasons/__init__.py` nor `reasons/api.py` defines `__all__`, these star imports use Python’s default rule: **export every name in the target module’s namespace that does not start with `_`**.

4. **`reasons/__init__.py` leaks imported symbols into that namespace.**
   The file imports `from dataclasses import dataclass, field` at the top and only defines `Justification`, `Node`, and `Nogood`. With no `__all__`, `from reasons import *` re-exports `dataclass` and `field` as “public” names — and `reasons_lib/__init__.py` inherits them. So today `reasons_lib.dataclass` exists even though it is obviously not part of any intended API.

5. **`reasons/api.py` has the same leak problem.**
   It imports `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Path`, `Callable`, `datetime`, `timezone`, `combinations`, `Network`, `Storage`, `PROPOSALS_SCHEMA`, `build_meta`, `pubsub`, `Justification`, and `logger`. Under default star-import semantics, all of those become part of `reasons_lib.api`. So `from reasons_lib.api import Path` currently “works,” but nobody would call that public. The intended public functions — `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `retract_node`, `assert_node`, `propagate`, `show_node`, `explain_node`, `get_status`, `get_belief_set`, `add_nogood`, `clear_network_cache`, etc. — sit alongside them with no distinction.

### What “public” means in practice

The only place a stable contract is actually exercised is the test suite: `tests/test_api.py` does `from reasons import api` and calls `api.init_db`, `api.add_node`, `api.retract_node`, etc. That is the *de facto* public API. And `CLAUDE.md` / `CHANGELOG.md` name the same functions when describing `reasons_lib.api`. But this contract lives in docs and tests, **not** in `__all__` or a list.

So the layering is:

| Channel | Enforced by | What it includes |
|---|---|---|
| Curated compat list | Nothing written | ∅ (only prose intent in `CLAUDE.md`/`CHANGELOG.md`) |
| `__all__` | None exists | ∅ |
| Default star-import (what `reasons_lib` actually uses) | Python’s fallback rule | Every non-underscore name in `reasons` and `reasons.api`, including accidental leaks (`dataclass`, `field`, `Path`, `Network`, `Storage`, …) |
| `dir()` | n/a | Broader still — includes dunders and leading-underscore internal names |

### Practical takeaway

If you want “public” to mean anything stable in this package, you need to pick one of the three and encode it. The `reasons_lib` shim currently **does not** — it is a live mirror of `reasons`’ runtime namespace. Any symbol added to `reasons/api.py` (or any import added to `reasons/__init__.py`) becomes part of the compatibility surface automatically, including symbols meant to stay private. If backward compatibility matters, the fix is to add `__all__` to `reasons/__init__.py` and `reasons/api.py` (or to the `reasons_lib` shims) listing the intended names — otherwise `reasons_lib` is a curated API in name only.

## Topics to Explore

- [file] `reasons/api.py` — Enumerate the non-underscore top-level names to see how much of the module is accidentally “public” via the shim
- [function] `reasons/api.py:init_db` — Compare the intended naming/docstring style against underscore-prefixed helpers (`_with_network`, `_pg_dispatch`, `_is_visible`) to infer the intended public boundary
- [file] `reasons_lib/__init__.py` — Confirm the 3-line `from reasons import *` shim is the entire compatibility layer and consider whether an `__all__` belongs here
- [general] `star-import-leak-surface` — Enumerate `dir(reasons)` vs `dir(reasons_lib)` at runtime to see exactly which dunders, imports, and submodules leak through
- [file] `pyproject.toml` — Verify `packages = ["reasons", "reasons_lib"]` means both names ship to consumers, so any leak in `reasons` immediately affects `reasons_lib`

## Beliefs

- `no-all-exports-defined` — The repository contains zero `__all__` declarations, so neither the main package nor the `reasons_lib` shim has an explicit export list.
- `reasons-lib-is-star-import-shim` — `reasons_lib/__init__.py` and `reasons_lib/api.py` are 3-line files whose entire compatibility contract is `from reasons import *` and `from reasons.api import *` respectively.
- `star-import-exposes-non-underscore-names` — Without `__all__`, `from reasons import *` and `from reasons.api import *` re-export every name in the module namespace that does not start with `_`, so symbols like `dataclass`, `field`, `Path`, `Network`, and `Storage` are currently part of the compatibility surface.
- `public-api-is-defined-by-tests-not-code` — The de facto public contract is the function set exercised in `tests/test_api.py` (`init_db`, `add_node`, `retract_node`, `assert_node`, `propagate`, `show_node`, `explain_node`, `get_status`, `get_belief_set`, `add_nogood`, …), not any declared export list.
- `curated-compat-list-absent' — The only “curated” description of the compat API is prose in `CLAUDE.md` (line 35) and `CHANGELOG.md` (line 136); no machine-readable list exists in the packag
