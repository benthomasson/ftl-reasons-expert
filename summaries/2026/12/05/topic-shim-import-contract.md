---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Verify whether each `reasons_lib/*` shim faithfully exposes the public API of its corresponding `reasons.*` module, especially if the underlying modules define `__all__`.

# Verification of `reasons_lib/*` shim API parity

## What the observations show

- `reasons_lib/__init__.py` contains only a docstring and:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
  It does **not** define `__all__`.

- `reasons_lib/api.py` contains only a docstring and:
  ```python
  from reasons.api import *  # noqa: F401,F403
  ```
  It also does **not** define `__all__`.

- `reasons/__init__.py` defines:
  - `Justification`
  - `Node`
  - `Nogood`

  It also imports `dataclass` and `field` at module scope via:
  ```python
  from dataclasses import dataclass, field
  ```
  near the top of `reasons/__init__.py`.

- No `__all__` matches were found in `reasons` or `reasons_lib`.
- No tests referencing `reasons_lib` were found.
- The `find_shim_import_pattern` result is inconsistent with the file excerpts: it reports no `^from reasons` matches even though both shim files clearly contain `from reasons... import *`. That scan should not be treated as authoritative for the shim files.

## Assessment

### `reasons_lib/__init__.py`

Because `reasons/__init__.py` does **not** define `__all__`, Python’s `from reasons import *` imports every non-underscore name in the `reasons` package namespace.

That means `reasons_lib` will expose:

- `Justification`
- `Node`
- `Nogood`
- `dataclass`
- `field`

The first three are likely the intended public API. The last two are imported implementation conveniences from `dataclasses`, not domain API. Since `reasons_lib/__init__.py` also does not define `__all__`, those leaked names are re-exported by `from reasons_lib import *` as well.

So the shim is faithful to raw `from reasons import *` semantics, but it is **not a curated public-API shim**. It over-exposes `dataclass` and `field`.

### `reasons_lib/api.py`

The same structural pattern applies:

```python
from reasons.api import *
```

If `reasons/api.py` has no `__all__`, then `reasons_lib/api.py` will expose every non-underscore name in `reasons.api`, including any helper imports that happen to be module-level names. If `reasons.api` later defines `__all__`, the shim will import exactly those names via the star import, but it will not mirror the `__all__` attribute itself unless explicitly re-exported.

However, the actual contents of `reasons/api.py` are not included in the observations. Therefore exact parity for `reasons_lib/api.py` **cannot be verified** from the available data.

### `__all__` behavior

No `__all__` is currently defined in either package. That means there is no explicit API contract. The shims are mechanical star-import re-exports, so they inherit default Python star-import behavior rather than a deliberate public surface.

If the underlying modules later add `__all__`, these shims will partially respect it through `import *`, but there is a subtle mismatch: the shims do not copy `__all__` into their own namespace. A consumer doing `from reasons_lib.api import *` will use `reasons_lib.api`’s own missing `__all__`, not `reasons.api.__all__`. For normal non-underscore names this usually works, but it is not a fully faithful mirror of the underlying module’s export metadata.

## Verdict

- `reasons_lib/__init__.py` is a simple star-import shim. It exposes the three dataclasses, but it also leaks `dataclass` and `field` because `reasons/__init__.py` has no `__all__`. It is therefore not a clean, explicit public-API shim.
- `reasons_lib/api.py` is structurally the same kind of shim, but its faithfulness cannot be confirmed without the contents of `reasons/api.py`.
- No shim parity tests were found.
- The observations are insufficient to verify “each `reasons_lib/*` shim” globally because the full list of shim files and the full contents of the underlying `reasons.*` modules are not provided.

## Topics to Explore

- [file] `reasons/api.py` — Needed to compare the actual exported names against `reasons_lib/api.py`
- [file] `reasons_lib/__init__.py` — Should likely define `__all__` to expose only `Justification`, `Node`, and `Nogood`, avoiding `dataclass`/`field` leakage
- [general] `shim-parity-tests` — No tests reference `reasons_lib`; add tests comparing `dir()` and `__all__` across shims and source modules
- [general] `python-star-import-semantics` — Important for understanding how absence of `__all__` causes imported helper names to leak
- [diff] `reasons-to-reasons-lib` — Once all shim files are known, compare public names module-by-module

## Beliefs

- `reasons-lib-init-uses-star-import` — `reasons_lib/__init__.py` exposes its API solely through `from reasons import *` and defines no `__all__`.
- `reasons-has-no-all` — No `__all__` matches were found in the `reasons` package, so default non-underscore star-import rules apply.
- `reasons-lib-init-leaks-dataclass-field` — Because `reasons/__init__.py` imports `dataclass` and `field` at module scope, `from reasons_lib import *` also exports those names.
- `reasons-lib-api-parity-unverified` — `reasons_lib/api.py` mirrors `reasons/api.py` via `from reasons.api import *`, but `reasons/api.py` content is missing from the observations.
- `shim-parity-tests-absent` — No test references to `reasons_lib` were found, so no automated shim-parity check is currently observed.
