---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Run a one-off script that walks every `reasons/*.py`, records `__dict__.keys()` after import, and diffs against non-underscore names; this produces the actual, current export surface across all shims.

## What this script is doing

The script is an **export-surface audit**. It does not rely on `__all__` declarations; the observations report **zero `__all__` matches** in the codebase. Instead, it imports each `reasons/*.py` module, inspects the module’s runtime `__dict__`, and computes the set of names that Python would expose under a `from module import *`.

Because every observed shim is a pure star-import shim:

- `reasons_lib/__init__.py:2` — `from reasons import *`
- `reasons_lib/api.py:2` — `from reasons.api import *`

…the non-underscore names in the `reasons` module are effectively the shim’s current export surface.

### Step-by-step behavior

1. **Walk `reasons/*.py`**
   For each file, derive the import name:
   - `reasons/__init__.py` → `reasons`
   - `reasons/api.py` → `reasons.api`
   - etc.

2. **Import the module**
   Use `importlib.import_module(...)` and then inspect `module.__dict__.keys()`.
   This includes classes, functions, constants, imported modules, imported symbols, and module metadata.

3. **Compute the public surface**
   Since there is no `__all__`, Python’s star-import rule applies: names not starting with `_` are exported.
   So the script filters:
   ```python
   public = {name for name in module.__dict__ if not name.startswith("_")}
   ```

4. **Diff against the shim**
   For each `reasons.X`, import the corresponding `reasons_lib.X` shim and compare its public names against the source module’s public names.
   Differences show:
   - names missing from the shim
   - accidental names leaked by the shim
   - names only present because of star-import side effects

5. **Aggregate results**
   The output is the actual, current export surface across all shims — not the intended API.

## Concrete examples from the observations

### `reasons/__init__.py` leaks `dataclass` and `field`

At `reasons/__init__.py:3`:

```python
from dataclasses import dataclass, field
```

Because there is no `__all__`, those imported names become part of the module’s non-underscore surface. The module also defines:

- `Justification` around `reasons/__init__.py:7`
- `Node` around `reasons/__init__.py:27`
- `Nogood` around `reasons/__init__.py:53`

So the shim at `reasons_lib/__init__.py:2` does:

```python
from reasons import *
```

and therefore also re-exports `dataclass` and `field` unintentionally.

### `reasons/api.py` leaks many imported names

`reasons/api.py` imports standard-library modules around lines 10–20:

```python
import copy
import json
import logging
import os
import re
import sqlite3
import sys
from collections.abc import Callable
from datetime import datetime, timezone
from itertools import combinations
from pathlib import Path
```

It imports local symbols around lines 22–26:

```python
from . import Justification
from . import pubsub
from .metadata import build_meta
from .network import Network
from .storage import PROPOSALS_SCHEMA, Storage
```

It also defines non-underscore names such as `logger` around line 29 and `DEFAULT_DB` around line 31, while `_network_cache` around line 33 is excluded because it begins with `_`.

Since `reasons/api.py` has no `__all__`, the shim at `reasons_lib/api.py:2`:

```python
from reasons.api import *
```

will re-export all of those non-underscore names, including `copy`, `json`, `os`, `sqlite3`, `logger`, `DEFAULT_DB`, etc. That is exactly the kind of accidental surface the audit script is meant to reveal.

## What the observations do not provide

The observations are **not sufficient to enumerate the full export surface**. Missing or unreliable data includes:

- The actual one-off script is not included.
- Only a few `reasons/*.py` files are shown; the full package contents are not listed.
- `reasons/api.py` is truncated: only 200 of 6,702 lines were returned.
- No actual import output or diff output is provided.
- The `shim_import_patterns` search reports `total_count: 0`, but the supplied file contents clearly contain `from reasons import *` at `reasons_lib/__init__.py:2` and `from reasons.api import *` at `reasons_lib/api.py:2`. That search result appears unreliable or scoped incorrectly.

So the explanation above describes what the script computes and what the observed files imply, but the complete current export surface cannot be reconstructed from these observations alone.

## Topics to Explore

- [file] `reasons/api.py` — Full 6,702-line module; the first 200 lines already show many imported names that leak through the shim
- [file] `reasons_lib/__init__.py` — Backwards-compatibility shim whose star import exposes `reasons`’ non-underscore namespace
- [file] `reasons_lib/api.py` — Shim that mirrors `reasons.api` via `from reasons.api import *`
- [general] `python-star-import-semantics` — How `import *` behaves when `__all__` is absent, and why imported modules become exported names
- [general] `module-import-side-effects` — Why the audit script should isolate imports, handle optional dependencies, and avoid corrupting runtime state

## Beliefs

- `no-__all__-declarations` — The observation reports zero `__all__` declarations, so star imports fall back to non-underscore names.
- `reasons-init-exports-dataclass-and-field` — `reasons/__init__.py` imports `dataclass` and `field` at line 3, making them part of its public namespace.
- `reasons-lib-init-star-imports-reasons` — `reasons_lib/__init__.py` line 2 re-exports all non-underscore names from `reasons`.
- `reasons-api-leaks-imported-modules` — `reasons/api.py` imports standard-library modules and local symbols around lines 10–26, all of which become non-underscore export candidates.
- `reasons-lib-api-shim-mirrors-reasons-api` — `reasons_lib/api.py` line 2 uses `from reasons.api import *`, so its surface is determined by `reasons.api`’s namespace and the absence of `__all__`.
