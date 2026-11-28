---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: What `reasons_lib.api` actually exposes when `reasons/api.py` has no `__all__` (all imported helpers included); run `dir(reasons_lib.api)` and diff against `dir(reasons.api)`

# What `reasons_lib.api` Actually Exposes

## The setup

`reasons_lib/api.py` is a 3-line shim (observed: `total_lines: 3`). Its only non-blank line is:

```python
from reasons.api import *  # noqa: F401,F403
```

The `# noqa: F401,F403` is a deliberate suppression of the "imported but unused" warning — the whole point is the side-effect of populating `reasons_lib.api.__dict__`.

Meanwhile `reasons/api.py` has **no `__all__`**. The grep for `__all__` (`find_all_declarations`) returned **zero matches across the entire codebase**, so the `from reasons.api import *` follows the default rule in the [Language Reference](https://docs.python.org/3/reference/simple_stmts.html#import):

> If `__all__` is not defined, the set of public names includes **all names found in the module's namespace which do not begin with an underscore character (`_`)**.

That "all names found in the module's namespace" is doing a lot of work here — it includes the imports at the top of `reasons/api.py`, not just the functions the file defines.

## What the imports at the top of `reasons/api.py` bind

Looking at the top of `reasons/api.py` (before `logger = logging.getLogger(__name__)`), the source imports:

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

from . import Justification
from . import pubsub
from .metadata import build_meta
from .network import Network
from .storage import PROPOSALS_SCHEMA, Storage
```

Then it defines three module-level names before the first function:

```python
logger = logging.getLogger(__name__)         # logging.Logger
DEFAULT_DB = "reasons.db"                    # str
_network_cache: dict[str, tuple[float, Network]] = {}   # private → NOT exported
SOURCE_TYPES = {"code", "document", "self-description", "derived"}   # set
```

Because none of these (except `_network_cache`) start with `_`, **all of them** are copied into `reasons_lib.api` by the star import. Concretely, `reasons_lib.api` gets:

| Category | Names leaked into `reasons_lib.api` |
|---|---|
| stdlib modules | `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys` |
| stdlib names | `Callable` (from `collections.abc`), `datetime` (**the class**, not the module!), `timezone`, `combinations`, `Path` |
| `reasons` package names | `Justification` (dataclass from `reasons/__init__.py`), `pubsub` (module), `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage` |
| module-level state | `logger`, `DEFAULT_DB`, `SOURCE_TYPES` |

Everything above is a **byproduct of writing the module**, not part of the public API. This is the classic "no `__all__`" footgun.

## What functions get exported

Because the star import targets `reasons.api`, the *public* functions defined there also cross the boundary. From the first 1000 of 6316 lines observed, that includes:

- `clear_network_cache`
- `init_db`
- `ensure_namespace`
- `list_namespaces`
- `add_node`
- `add_justification`
- `retract_node`
- `what_if_retract`
- `what_if_assert`
- `what_if_supersede`
- `assert_node`
- `propagate`
- `get_status`
- `get_stats`
- `show_node` (partially truncated at line 1000)

The remaining 5316 lines are not in the observation, so this list is almost certainly incomplete — additional public functions exist there and **would** come through too. Anything the reader wants to verify should be checked against the full file.

## What does *not* get exported

Everything beginning with `_` is skipped by star-import semantics. That means these stay private to `reasons.api`:

- `_is_visible`
- `_get_node_tags`
- `_filter_by_tags`
- `_resolve_namespace`
- `_with_network`
- `_pg_dispatch`
- `_cascade_depth`
- `_network_cache`

(The `logger` name is a slight oddity — it does **not** start with `_`, so it *is* re-exported; only things prefixed with `_` are filtered.)

## The `dir()` diff

> ⚠️ The observations don't contain a runtime `dir()` call; `find_dir_api_checks` only matched the literal `from reasons.api import *` line. The following is derived from Python semantics plus the observed source.

`dir()` on a module returns the sorted keys of `module.__dict__` based on the default `object.__dir__`, so it includes *both* public and private names present in that dict.

- `dir(reasons.api)` = `{public names} ∪ {private names} ∪ {standard dunders}`
- `dir(reasons_lib.api)` = `{public names} ∪ {standard dunders}`

So the two diffs are **asymmetric**:

```python
set(dir(reasons_lib.api)) - set(dir(reasons.api))   # ≈ ∅  (empty)
set(dir(reasons.api))    - set(dir(reasons_lib.api)) # ≠ ∅
```

The *only* names in `reasons.api` that are missing from `reasons_lib.api` are:

1. The `_`-prefixed helpers listed above (`_is_visible`, `_with_network`, `_cascade_depth`, …) plus `_network_cache`.
2. Possibly `__annotations__` — `reasons.api` has a module-level annotated assignment (`_network_cache: dict[str, tuple[float, Network]] = {}`), so its `__dict__` contains `"__annotations__"`; `reasons_lib/api.py` has no annotations, so it typically does not.

Because `reasons_lib.api` inherits every public name from `reasons.api`, and the standard module dunders (`__name__`, `__file__`, `__loader__`, `__spec__`, `__package__`, `__builtins__`, `__cached__`, `__doc__`) are populated identically by the import machinery, the reverse diff is empty. Nothing in `reasons_lib.api` is "new".

## Why this matters

1. **Introspection lies.** Tools that use `dir()` / `inspect.getmembers()` / `pydoc` will show `reasons_lib.api.datetime` and `reasons_lib.api.sqlite3` as if they were part of the public API. They aren't — they're just leftover imports.
2. **`datetime` is a class, not a module.** Because `reasons/api.py` does `from datetime import datetime`, the star-imported `reasons_lib.api.datetime` is the **class** `datetime.datetime`. Anyone who does `from reasons_lib.api import datetime` and calls `datetime.now()` gets a naive object, not the standard library module. That's a real footgun for downstream consumers.
3. **Submodule aliasing.** `reasons_lib.api.Justification` is `reasons.Justification` and `reasons_lib.api.Network` is `reasons.network.Network` — same object identity, but the module-level path in tracebacks and pickling will be the original definition site, not `reasons_lib.api`.
4. **Scope leaks deal with it for you.** Adding `__all__ = [...]` inside `reasons/api.py` is the cleanest fix; it also gives you a single place to declare the intended public surface instead of relying on the accidental underscore prefix.

The parallel issue on the sibling package: `reasons_lib/__init__.py` does the same trick (`from reasons import *`) while `reasons/__init__.py` also has no `__all__`, so `reasons_lib.dataclass` and `reasons_lib.field` are leaked there from the `from dataclasses import dataclass, field` line — same root cause, different module.

## Topics to Explore

- [diff] `dir(reasons.api) vs dir(reasons_lib.api)` — Run this in a REPL against a live install to confirm the private-name delta, including any public functions defined in the unseen lines 1000–6316 of `reasons/api.py`.
- [file] `reasons/api.py` — Read the full file to enumerate the actual public API surface (only the first 1000 of 6316 lines are in the observation) and to decide what an `__all__` should contain.
- [file] `reasons_lib/__init__.py` — The `reasons_lib` package shim has the same `from reasons import *` pattern and inherits the same `dataclass`/`field` leak from `reasons/__init__.py`.
- [general] `reasons-api-public-surface` — Design an explicit `__all__` in `reasons/api.py` that advertises only `init_db`, `add_node`, `add_justification`, `retract_node`, `assert_node`, `propagate`, `get_status`, `get_stats`, `show_node`, `what_if_*`, `clear_network_cache`, `ensure_namespace`, `list_namespaces`.
- [general] `star-import-audit` — Check whether any caller relies on `from reasons.api import *` or `from reasons_lib.api import *`, because adding `__all__` becomes a breaking change for those callers.

## Beliefs

- `reasons-lib-api-is-star-import-shim` — `reasons_lib/api.py` contains only `from reasons.api import *`, so its public namespace is entirely determined by `reasons.api`'s namespace.
- `reasons-api-lacks-all` — `reasons/api.py` defines no `__all__`, so its star-import exports every name in its module namespace that does not start with `_`.
- `reasons-api-star-exports-top-level-imports` — `reasons_lib.api` re-exports `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, `logger`, `DEFAULT_DB`, and `SOURCE_TYPES`, none of which are part of the intended API.
- `reasons-lib-api-excludes-private-helpers` — Names beginning with `_` in `reasons/api.py` (`_is_visible`, `_get_node_tags`, `_filter_by_tags`, `_resolve_namespace`, `_with_network`, `_pg_dispatch`, `_cascade_depth`, `_network_cache`) are not re-exported into `reasons_lib.api` because of default star-import filtering.
- `dir-diff-asymmetric` — `set(dir(reasons.api)) - set(dir(reasons_lib.api))` contains the private helpers plus `__annotations__`, whereas `set(dir(reasons_lib.api)) - set(dir(reasons.api))` is empty.
- `reasons-lib-api-datetime-is-class` — `reasons_lib.api.datetime` resolves to the `datetime.datetime` class, not the `datetime` module, because `reasons/api.py` uses `from datetime import datetime, timezone`.
