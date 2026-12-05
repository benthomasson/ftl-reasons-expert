---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Covers using `__all__` or explicit re-exports to prevent accidental namespace leaks

# How the Codebase Handles `__all__` / Explicit Re-exports

## Short answer

It doesn't. The codebase contains **zero** `__all__` definitions (`find_all_definitions.total_count: 0`) and relies entirely on **`from module import *`** star imports for the `reasons_lib` shim layer. This is the opposite of the "prevent namespace leaks" pattern — every shim module re-exports *everything* the upstream module happens to bind, silently, with lint rules disabled.

## What the reader should understand first

Controls like `__all__` and explicit re-exports (`from .api import get_node, add_node as add_belief`) serve one purpose: **declaring a public surface**. Without them, `from pkg.sub import *` in a consumer leaks the module's own imports into the consumer's namespace. Linters flag this precisely so you don't accidentally expose `os`, `re`, `Path`, `logger`, etc. as part of "your" API.

The clean pattern looks like:

```python
# reasons/api.py
__all__ = ["init_db", "add_node", "get_node", "retract_node", ...]
```

or:

```python
# reasons_lib/api.py
from reasons.api import init_db, add_node, get_node  # explicit, greppable
```

## What this codebase actually does

### 1. `reasons_lib` is a wholesale star-import shim

`reasons_lib/__init__.py` (3 lines, line 2):

```python
from reasons import *  # noqa: F401,F403
```

And **~30 sibling modules** repeat the pattern at line 2 (`observations.find_star_imports.total_count: 33`), e.g.:

| Shim file (line 2) | Targets |
| --- | --- |
| `reasons_lib/api.py` | `from reasons.api import *` |
| `reasons_lib/network.py` | `from reasons.network import *` |
| `reasons_lib/cli.py` | `from reasons.cli import *` |
| `reasons_lib/mcp_server.py` | `from reasons.mcp_server import *` |
| `reasons_lib/pg.py` | `from reasons.pg import *` |
| … | (25 more of the same shape) |

The `# noqa: F401,F403` comment is significant: `F403` is pyflakes' *"`from module import *` used; unable to detect undefined names"* warning, and `F401` is *"imported but unused."* The authors deliberately silenced the tool that would have caught the leak.

### 2. Neither side of the shim defines `__all__`

`read_main_package_init` shows all 59 lines of `reasons/__init__.py`. It contains only:

- A module docstring
- `from dataclasses import dataclass, field` (line 3)
- `@dataclass class Justification` (line 8)
- `@dataclass class Node` (line 28)
- `@dataclass class Nogood` (line 56)

No `__all__`. That has a concrete consequence for `reasons_lib/__init__.py`:

```python
# After `from reasons import *`, reasons_lib exports:
#   Justification, Node, Nogood   ← intended
#   dataclass, field              ← LEAKED from dataclasses
```

Because there's no `__all__`, Python's star-import semantics bind every name in `reasons` that doesn't start with `_`. That includes the two imported dataclass helpers.

### 3. The leak compounds at the submodule level

`read_main_api` (lines 1–200 of `reasons/api.py`) imports at module scope:

```python
import copy, json, logging, os, re, sqlite3, sys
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

`reasons_lib/api.py` does `from reasons.api import *` with **no `__all__`** in `reasons/api.py`. The result: `reasons_lib.api.copy`, `reasons_lib.api.os`, `reasons_lib.api.re`, `reasons_lib.api.sqlite3`, `reasons_lib.api.Callable`, `reasons_lib.api.Path`, `reasons_lib.api.Storage`, `reasons_lib.api.build_meta`, `reasons_lib.api.logger`, `reasons_lib.api.DEFAULT_DB` … all become public attributes of the shim module. Only names with a leading underscore (e.g. `_network_cache`) are correctly excluded.

`reasons_lib/mcp_server.py`, `reasons_lib/pg.py`, `reasons_lib/llm.py` — all of these are optional-dependency backends (`pyproject.toml` lines 14–22). A star import of `reasons/llm.py` would re-export `langchain_anthropic`, `langfuse`, etc. into `reasons_lib.llm`, polluting the namespace with names the shim consumer never asked for.

### 4. What the shim is *supposed* to do (per docs)

`CLAUDE.md` line 35 describes the intent:

> `reasons_lib/            # backwards-compat shim — re-exports from reasons/`

`pyproject.toml` line 31 lists the package explicitly:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

So the intent is clearly a compatibility alias — `import reasons_lib.api` should resolve to `reasons.api`. But the implementation leaks by default rather than allowing by declaration, which is exactly what `__all__` / explicit re-export is designed to prevent.

## The pattern in one paragraph

If you wanted to *cover* this topic properly (as the prompt's title implies), the fix is to (a) add `__all__ = [...]` to every `reasons/*.py` module that's re-exported, or (b) replace `from reasons.X import *` with explicit `from reasons.X import (name1, name2, ...)` in each `reasons_lib/*.py`. Either change would make the public surface of `reasons_lib` match the public surface of `reasons` and nothing more. The current code uses star imports as a convenience alias and, by necessity, silences `F401`/`F403` to pass lint — so nothing currently prevents a future import inside `reasons/api.py` (say, `import requests`) from silently becoming `reasons_lib.api.requests`.

## What the observations don't tell us

- The remaining **~6,118 lines** of `reasons/api.py` were not returned, so there may be more module-level imports leaking, plus any file-local `__all__` that *wasn't* matched because it appears after line 200 (the `find_all_definitions` result says 0 total, so this is unlikely, but worth verifying).
- The `total_count: 33` for star imports exceeds the 30 matches listed, so 3 additional star imports exist somewhere not surfaced in the sample.
- No test file appears in the observations, so we can't tell whether the shim is exercised by `pytest` or whether its actual public surface is asserted anywhere.
- No comparison against a baseline (e.g. `pip install -e . && python -c "import reasons_lib; print(dir(reasons_lib))"`) is present — that's the fastest way to measure the leak in practice.

---

## Topics to Explore

- [file] `reasons/api.py` — Verify the full import block and confirm which names (beyond the visible 200-line window) leak through `reasons_lib/api.py` via `from reasons.api import *`
- [file] `reasons_lib/__init__.py` — Direct proof point: confirm at runtime that `dataclass` and `field` are attributes of the `reasons_lib` package
- [function] `reasons/__init__.py:Node` — The exported dataclass; since it's star-imported everywhere, adding an attribute here changes `reasons_lib`'s public surface as a side effect
- [general] `shim-public-surface-audit` — Enumerate `dir(reasons_lib.X)` vs. `dir(reasons.X)` for every shim module and list the delta; this is the actual measure of the "namespace leak"
- [general] `noqa-F401-F403-policy` — Assess whether repos routinely suppress these codes and what a `flake8 --select=F401,F403 --ignore-nothing` run would reveal elsewhere in the tree

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib` contains no functionality; every module is a star-import alias to `reasons.*` as documented in `CLAUDE.md:35`
- `no-__all__-defined-anywhere` — The repository has zero `__all__` declarations, per `find_all_definitions` returning 0 matches
- `reasons-package-has-no-__all__` — `reasons/__init__.py` defines only `Justification`, `Node`, and `Nogood` classes plus a module docstring, with no explicit export list
- `star-import-from-reasons-leaks-dataclass` — Because `reasons/__init__.py` has no `__all__`, `reasons_lib` re-exports `dataclass` and `field` as public attributes
- `reasons-lib-api-leaks-imported-modules` — `reasons_lib/api.py`'s `from reasons.api import *` re-exports `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Path`, `Storage`, `logger`, etc., because `reasons/api.py` lacks `__all__`
- `noqa-suppresses-namespace-lint` — The `# noqa: F401,F403` comment on every shim line disables the exact pyflakes warnings that would surface the leak
- `reasons-lib-is-installed-as-package` — `pyproject.toml` line 31 lists `reasons_lib` alongside `reasons` in `tool.setuptools.packages`, so the shim ships to end users
