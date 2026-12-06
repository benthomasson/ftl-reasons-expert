---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Decides whether `dataclass` and `field` should remain publicly exported.

## Decision

`dataclass` and `field` should **not remain publicly exported**. They are implementation details used to define the domain data model, not part of the reason-maintenance API.

The public API of `reasons/__init__.py` should be the domain classes:

- `Justification`
- `Node`
- `Nogood`

## Why

- `reasons/__init__.py` imports `dataclass` and `field` at module scope:

  ```python
  from dataclasses import dataclass, field
  ```

  Because the file does **not** define `__all__`, a star import from `reasons` exports every non-underscore module global, including `dataclass` and `field`.

- `reasons_lib/__init__.py` is a backwards-compatibility shim and re-exports everything from `reasons` on line 2:

  ```python
  from reasons import *  # noqa: F401,F403
  ```

  So the accidental `dataclass` / `field` exports also leak through `reasons_lib`.

- The searches found **no** public imports, tests, or docs referencing `reasons.dataclass`, `reasons.field`, `reasons_lib.dataclass`, or `reasons_lib.field`. That means there is no in-repo evidence these names are intended as public API.

- No `__all__` declaration exists anywhere in the observed searches, so Python's default star-import behavior is currently defining the public surface implicitly.

One note: the search `find_dataclass_and_field_in_package_inits` returned zero matches, but the direct read of `reasons/__init__.py` clearly contains `from dataclasses import dataclass, field`. The direct file read is authoritative here; the search may have been scoped oddly.

## Recommended Change

At minimum, add an explicit public API declaration in `reasons/__init__.py`:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

This prevents `dataclass` and `field` from being exported by `from reasons import *`, which also fixes the shim in `reasons_lib/__init__.py`.

If the goal is stricter encapsulation so `reasons.dataclass` and `reasons.field` are not accessible at all, alias the imports:

```python
from dataclasses import dataclass as _dataclass, field as _field
```

Then update the decorators and default factories to use `_dataclass` and `_field`. This is more invasive but makes it impossible for downstream code to treat them as public module attributes.

## Topics to Explore

- [file] `reasons/__init__.py` — Confirm the intended public API and whether `__all__` should be added.
- [file] `reasons_lib/__init__.py` — Check how the backwards-compatibility shim re-exports names and whether it needs its own `__all__`.
- [general] `public-api-policy` — Decide whether explicit imports like `from reasons import dataclass` are supported, or only star-import exports matter.
- [general] `backward-compatibility` — Assess whether downstream consumers outside this repo may rely on `reasons.dataclass` or `reasons.field`.
- [general] `dataclass-import-aliasing` — Evaluate the `_dataclass` / `_field` aliasing pattern for preventing accidental module-level exports.

## Beliefs

- `reasons-init-imports-dataclass-and-field` — `reasons/__init__.py` imports `dataclass` and `field` at module scope from `dataclasses`.
- `reasons-init-has-no-all` — `reasons/__init__.py` does not define `__all__`, so star imports export all non-underscore globals.
- `reasons-lib-star-imports-reasons` — `reasons_lib/__init__.py` line 2 uses `from reasons import *`.
- `dataclass-field-have-no-in-repo-consumers` — Searches for public imports, tests, and docs referencing `dataclass` or `field` from `reasons` or `reasons_lib` returned zero matches.
- `public-data-model-classes-are-justification-node-nogood` — The domain classes defined in `reasons/__init__.py` are `Justification`, `Node`, and `Nogood`.
