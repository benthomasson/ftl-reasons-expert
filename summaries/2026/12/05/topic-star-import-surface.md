---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Check whether `reasons/__init__.py` defines `__all__`; if not, `reasons_lib.dataclass` and `reasons_lib.field` are unintentionally exposed.

## Check: Does `reasons/__init__.py` Define `__all__`?

**Answer: No — and that is the root cause of the unintended exposure.**

### 1. Evidence that `__all__` is missing

- The `find_all_declarations` scan for `__all__` returned `total_count: 0` and `matches: []`.
- Manually inspecting the 58 lines returned from `reasons/__init__.py` confirms there is no `__all__ = [...]` statement anywhere. The file only contains:
  - line 2: `from dataclasses import dataclass, field`
  - three `@dataclass`-decorated classes: `Justification`, `Node`, `Nogood`.
- The codebase-wide search for `reasons_lib.(dataclass|field)` returned `0` matches, so nothing currently *consumes* those attributes — but they exist.

### 2. How the exposure happens

Python's `from <module> import *` semantics are the key:

- When a module **does not** define `__all__`, `import *` exports every name in the module's namespace that **does not start with an underscore**.
- Because `reasons/__init__.py` performs `from dataclasses import dataclass, field` at its top level (line 2), both `dataclass` and `field` are now module-level attributes of the `reasons` package.
- Consequently, `reasons_lib/__init__.py` — whose entire body is `from reasons import *` (line 1, with `# noqa: F401,F403`) — pulls those two imported names into `reasons_lib`'s namespace as well.

So after those two imports, the following holds at runtime:

```python
import reasons_lib
reasons_lib.dataclass   # -> dataclasses.dataclass
reasons_lib.field       # -> dataclasses.field
```

This is not the author's intent: `dataclass` and `field` are internal helpers used only to *build* `Justification`, `Node`, and `Nogood`. They are implementation detail, not part of the public API of the `reasons` or `reasons_lib` packages.

### 3. Why this is a latent problem, not a live bug

- The `find_reasons_lib_dataclass_or_field_usage` scan found **zero** call sites, so no downstream code currently relies on `reasons_lib.dataclass` / `reasons_lib.field`. The exposure has not yet caused failures.
- The `# noqa: F401,F403` comment in `reasons_lib/__init__.py` suppresses linters that would normally flag the wildcard import, which means tooling will *not* warn about the pollution.
- The defect is a **surface-area bug**: any future `from reasons_lib import *` or `reasonlib.dataclass(...)` call will silently resolve to `dataclasses.dataclass`, and anyone trying to refactor `reasons/__init__.py` (e.g., moving the `dataclass` import into a submodule) will break code in a non-obvious way.

### 4. How to verify / fix (suggested follow-up)

- **Verification** (runtime): assert that `dataclass` and `field` appear in `dir(reasons_lib)` today; they will. After a fix, they should disappear.
- **Fix at the source**: add an explicit public API in `reasons/__init__.py`, e.g.
  ```python
  __all__ = ["Justification", "Node", "Nogood"]
  ```
  Then `from reasons import *` in `reasons_lib` will only re-export those three names. Alternatively (or additionally) alias the internal import in `reasons/__init__.py` to `_dataclass` / `_field`, or move it inside the class bodies if feasible.
- **Fix at the consumer**: change `reasons_lib/__init__.py` from `from reasons import *` to an explicit `from reasons import Justification, Node, Nogood` — this is the safer pattern regardless of `__all__`.

### Summary

| Check | Result |
|---|---|
| `__all__` defined in `reasons/__init__.py`? | **No** (`find_all_declarations` → 0 matches; 58-line content has none) |
| Are `dataclass` / `field` module-level in `reasons`? | **Yes** (line 2 of `reasons/__init__.py`) |
| Does `reasons_lib` wildcard-export them? | **Yes** (`reasons_lib/__init__.py` line 1) |
| Is any code currently using `reasons_lib.dataclass` / `reasons_lib.field`? | **No** (`find_reasons_lib_dataclass_or_field_usage` → 0 matches) |
| Risk level | Latent API-surface pollution, not an active runtime error |

## Topics to Explore

- [file] `reasons/__init__.py` — Add a `__all__ = ["Justification", "Node", "Nogood"]` (or alias the `dataclasses` import privately) to close the leak at its source.
- [file] `reasons_lib/__init__.py` — Replace `from reasons import *` with explicit re-exports of the three intended public names so future leaks are prevented at the consumer boundary too.
- [general] `public-api-surface` — Decide whether `reasons_lib` is meant to mirror `reasons` (in which case `__all__` should be propagated) or to expose a narrower façade.
- [general] `wildcard-import-policy` — Audit other packages in the repo for `from X import *` followed by `# noqa: F401,F403`, since the same `dataclass`/`field` style leak will exist wherever the upstream module lacks `__all__`.
- [general] `lint-rule-f403-suppression` — Check whether project-wide lint config allows `F403`; if so, consider narrowing that suppression to specific files rather than accepting it as a pattern.

## Beliefs

- `reasons-init-lacks-all` — `reasons/__init__.py` does not define `__all__`; the repo-wide scan returned zero declarations.
- `reasons-init-reexports-dataclass-field` — `reasons/__init__.py` line 2 does `from dataclasses import dataclass, field`, making both names module-level attributes of the `reasons` package.
- `reasons-lib-wildcard-import-exposes-helpers` — `reasons_lib/__init__.py` line 1 uses `from reasons import *`, which by Python's default `import *` rules re-exports `dataclass` and `field` as `reasons_lib.dataclass` and `reasons_lib.field`.
- `unintended-exports-are-unused` — No current code references `reasons_lib.dataclass` or `reasons_lib.field`; the exposure is latent, not yet relied upon.
- `all-definition-prevents-reexport-leak` — Adding `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py` is sufficient to prevent the `dataclass`/`field` re-export, because `from X import *` honors `__all__` when present.
