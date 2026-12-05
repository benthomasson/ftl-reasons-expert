---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Decide the explicit key symbols per shim; this prevents equality tests from missing symbol removals.

## What this instruction is asking

> "Decide the explicit key symbols per shim; this prevents equality tests from missing symbol removals."

This is a **design rule for the `reasons_lib` compatibility layer**: don't let a shim's export surface be defined implicitly by `from reasons.X import *`. Instead, freeze a per-shim list of the symbols that shim is contractually obligated to re-export. That frozen list is what a test can compare against — otherwise the "shim equals real module" test is stuck in a symmetric equilibrium and can never observe upstream deletions.

## Context in this codebase

- There are **47 shim modules** in `reasons_lib/` matching the pattern (see `find_shim_references`, `total_count: 47`), each with a docstring like `"Backwards-compatibility shim — use ``from reasons.api`` instead."` — e.g., `reasons_lib/api.py:1`, `reasons_lib/ask.py:1`, `reasons_lib/network.py:1`.
- The top-level shim `reasons_lib/__init__.py:2` re-exports with `from reasons import *  # noqa: F401,F403`.
- `reasons/__init__.py` (58 lines shown) defines `Justification`, `Node`, `Nogood` — and **no `__all__`**. So its own `import *` surface also leaks incidental module-level names like `dataclass` and `field` imported at line 2.
- Crucially: `find_reasons_lib_usages_in_tests` returns **zero matches**. Nothing today imports, exercises, or asserts anything about `reasons_lib`. All test imports go through `reasons` (e.g., `from reasons import api` in `tests/test_roundtrip.py:3`, `from reasons import Justification` in `tests/test_access_tags.py:5`). The shims are completely unverified.

## The failure mode the instruction targets

Consider the naive shim test you might write to catch drift:

```python
# naive — symmetric, silently passes on removal
assert set(dir(reasons_lib.api)) == set(dir(reasons.api))
```

The problem: if `reasons.api` deletes a symbol `foo`, the shim's `from reasons.api import *` also drops `foo` from its namespace. Both sides of `==` shrink together. The test **never fails** — it happily confirms "the shim still equals the real thing" while a symbol silently disappeared from the public surface.

The same applies to any test of the form `for name in dir(reasons.api): assert hasattr(reasons_lib.api, name)`. When the source of truth shrinks, the "expected" set shrinks with it.

## What "explicit key symbols per shim" means

For each of the 47 shim modules under `reasons_lib/`, declare the exact symbols the shim must expose, independent of what `reasons.X` happens to define at import time:

```python
# reasons_lib/api.py
from reasons.api import *  # noqa: F401,F403

__all__ = [
    "add_node", "add_nogood", "init_db", "retract_node",
    "show_node", "derive_node", "load_network",  # ... finalize the list per shim
]
```

Doing this has three effects:

1. **The shim's public surface becomes deterministic.** Right now, because `reasons/__init__.py` has no `__all__`, `from reasons import *` at `reasons_lib/__init__.py:2` exports `dataclass` and `field` (imported at `reasons/__init__.py:2`) alongside `Justification`, `Node`, `Nogood`. That's an incidental leak the explicit list removes.
2. **The test becomes asymmetric and thus observable.** The contract is a static, hand-curated set that doesn't move when `reasons.X` moves:

   ```python
   EXPECTED_SHIM_EXPORTS = {
       "reasons_lib.api":          {"add_node", "show_node", "retract_node", "add_nogood", "init_db", ...},
       "reasons_lib.network":      {"Network", ...},
       "reasons_lib.import_beliefs": {"import_into_network", "parse_beliefs", ...},
       # ...one entry per shim
   }

   @pytest.mark.parametrize("shim, expected", EXPECTED_SHIM_EXPORTS.items())
   def test_shim_preserves_expected_symbols(shim, expected):
       mod = importlib.import_module(shim)
       missing = expected - set(dir(mod))
       assert not missing, f"{shim} no longer re-exports: {missing}"
   ```

   If `reasons.api` drops `add_nogood`, the frozen expectation still lists it, so `missing == {"add_nogood"}` and the test fails. That's the whole point: **anchor one side of the equality to a snapshot that does not shrink with the source.**
3. **Removal surfaces at import time too.** If `reasons_lib/api.py` declares `__all__ = [..., "add_nogood", ...]` and `reasons.api` no longer defines `add_nogood`, a strict test that iterates `shim.__all__` and does `getattr(shim, name)` will raise `AttributeError` for the dead symbol. Either path catches the regression.

## Why this matters for this specific tree

Three concrete risks the current setup exposes:

- **Silent deprecation leakage.** No test imports `reasons_lib` at all (`find_reasons_lib_usages_in_tests.total_count == 0`). The 47 shims could rot entirely undetected. A shim whose upstream module renames a function would still "pass" any symmetric check, and no test would otherwise notice.
- **Wildcard pollution.** `reasons/__init__.py` has no `__all__`, so `from reasons import *` in `reasons_lib/__init__.py:2` also re-exports `dataclass` and `field` (from `reasons/__init__.py:2`). Explicit `__all__` per shim closes that hole and makes the shim surface match its docstring promise.
- **The contract is currently undefined.** The docstrings say "use `from reasons.api` instead" (`reasons_lib/api.py:1`), but nothing states *which* names `reasons_lib.api` is preserving. That list is the artifact the instruction says must be decided.

## What the observations don't tell us

The observations give us the shim inventory, the star-import at `reasons_lib/__init__.py:2`, the absence of `__all__` in `reasons/__init__.py`, and the absence of `reasons_lib` tests. They do **not** show:

- The actual contents of individual shim files like `reasons_lib/api.py`, `reasons_lib/network.py`, `reasons_lib/import_beliefs.py` — we don't know whether they already declare `__all__` or use `from reasons.X import *`.
- The public surface of the mirrored modules in `reasons/`, so we cannot finalize the per-shim lists here.
- Whether there is any existing CI check (e.g., an `import all modules` smoke test) that would at least catch a shim failing to import.

Deciding the explicit list per shim requires reading each of the 47 pairs; the observations are enough to justify the policy but not enough to enumerate the symbols.

## Topics to Explore

- [file] `reasons_lib/api.py` — Representative shim; read it to see whether it already has `__all__` and to draft the first per-shim symbol list.
- [file] `reasons/__init__.py` — Its lack of `__all__` is the root cause of wildcard pollution via `reasons_lib/__init__.py:2`; adding an explicit `__all__` here is a prerequisite for a clean shim contract.
- [general] `shim-export-contract-tests` — Design an asymmetric pytest parametrization over a frozen `EXPECTED_SHIM_EXPORTS` dict, mirroring the pattern used in `tests/test_roundtrip.py` for round-trip assertions.
- [general] `reasons_lib-shim-inventory` — Enumerate all 47 `reasons_lib/*.py` shims and, for each, the symbols it must preserve; this inventory is the artifact the instruction asks you to produce.
- [file] `reasons/mcp_server.py` — Line 23 (`from reasons import api`) shows the modern import style that all shims should point at; useful for confirming which module each shim is meant to proxy.

## Beliefs

- `reasons-lib-init-uses-star-import` — `reasons_lib/__init__.py:2` re-exports via `from reasons import *  # noqa: F401,F403`, making its surface implicit.
- `reasons-init-has-no-all` — `reasons/__init__.py` defines no `__all__`; its star-import surface includes incidental names `dataclass` and `field` imported at line 2.
- `reasons-lib-has-no-tests` — `find_reasons_lib_usages_in_tests` returns 0 matches; no test currently imports or asserts on `reasons_lib`.
- `shim-count-is-47` — The codebase contains 47 backwards-compatibility shim modules under `reasons_lib/`, each documented as pointing at a module in `reasons`.
- `equality-tests-require-frozen-expectation` — Comparing `dir(shim)` to `dir(real)` is symmetric and cannot detect simultaneous symbol removal; an explicit per-shim `__all__` (or frozen expected list) is required to make removal observable.
