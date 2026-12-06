---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Explore replacing `from reasons.<module> import *` shims with explicit imports or per-module `__all__` declarations.

# Exploring replacement of `from reasons.<module> import *` shims

## Current shape of the codebase

The repo ships **two packages** side by side (see `pyproject.toml` line 23: `packages = ["reasons", "reasons_lib"]`):

- **`reasons/`** — the real implementation. `reasons/api.py` alone is 6,414 lines, `reasons/__init__.py` is 59 lines, and there are 32 submodules (`api`, `ask`, `build_wiki`, `cli`, `cluster`, `compact`, … `review_premises`).
- **`reasons_lib/`** — a thin compatibility facade. Its 32 modules are each **2–3 line files** that re-export a whole `reasons.<module>` namespace. `reasons_lib/api.py` line 2 is the canonical example:

  ```python
  from reasons.api import *  # noqa: F401,F403
  ```

  And `reasons_lib/__init__.py` line 2 does the same at the package level: `from reasons import *  # noqa: F401,F403`.

There are **zero `__all__` declarations** anywhere in the codebase (the pattern `^__all__` matched 0 times). That fact is the crux of the problem below.

## Why the current shims are risky

Star imports pull in **every module-level name that does not start with `_`**, including imported dependencies, not just the functions/classes the module author intended as public API.

Concretely, look at `reasons/api.py` lines 11–30:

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

logger = logging.getLogger(__name__)
DEFAULT_DB = "reasons.db"
```

Because there is **no `__all__` in `reasons/api.py`**, `from reasons.api import *` in `reasons_lib/api.py:2` re-exports *all* of: `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, `logger`, `DEFAULT_DB` — alongside the actual public functions like `init_db`, `ensure_namespace`, `list_namespaces`, `_with_network`, etc.

The `_`-prefixed internals (`_network_cache` at line 30, `_with_network`, `_get_node_tags`, `_filter_by_tags`, `_resolve_namespace`, `_pg_dispatch`) are safe because their leading underscore excludes them from `import *`. But everything else leaks.

The same problem exists in `reasons/__init__.py` — line 2 is `from dataclasses import dataclass, field` with no `__all__`, so `from reasons import *` (which `reasons_lib/__init__.py:2` performs) makes `reasons_lib.dataclass is dataclasses.dataclass` and `reasons_lib.field is dataclasses.field` true. Those are implementation details leaking through the public facade.

Finally, each of the 32 shims suppresses the linter signal with `# noqa: F401,F403`, so flake8 cannot flag either the wildcard import (F403) or the fact that the names are unused within the shim file (F401). The pollution is deliberately invisible.

## The two replacement strategies

### Strategy A — add `__all__` to the source modules

Put `__all__ = [...]` in each `reasons/<module>.py`, then the shims become clean re-exports:

```python
# reasons/api.py
__all__ = [
    "init_db", "ensure_namespace", "list_namespaces",
    "clear_network_cache", ...
]

# reasons_lib/api.py
from reasons.api import *  # noqa: F403
from reasons.api import __all__  # noqa: F401
```

**Pros**
- Single source of truth: `reasons/api.py` declares its own public surface; the shim is a one-liner.
- Helps every caller of `from reasons.api import *` directly (not just the facade).
- Adding a new public function only requires touching one file (`reasons/api.py`).
- `from reasons.api import __all__` in the shim propagates the source's `__all__`, so nested `from reasons_lib.api import *` respects the boundary too. That kills the transitive contamination chain.

**Cons**
- Big audit cost: `reasons/api.py` is 6,414 lines with many functions. For a first pass you can compute `[n for n in dir(reasons.api) if not n.startswith("_")]`, subtract the known imported names (`Storage`, `Network`, `PROPOSALS_SCHEMA`, `build_meta`, `pubsub`, `Justification`, `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `logger`, `DEFAULT_DB`), and curate from there.
- Compatibility risk: any consumer that accidentally relies on a leaked name (e.g. `from reasons_lib.api import Storage`) will break silently the moment `__all__` goes in.

### Strategy B — explicit imports in each shim

```python
# reasons_lib/api.py
from reasons.api import (
    init_db, ensure_namespace, list_namespaces, clear_network_cache, ...
)  # noqa: F401
```

**Pros**
- Does not touch `reasons/` at all — lowest blast radius for the *implementation* package.
- Explicit list is self-documenting at the façade.

**Cons**
- You maintain **32 explicit import lists**, synchronized by hand with the source modules. Every new public function in `reasons/` requires a matching edit in `reasons_lib/`.
- The `# noqa: F401` is still needed because the imported names are unused *inside the shim*.
- The source `reasons/api.py` still has no declared public surface for direct consumers.

### Recommended split

- **Do `reasons/__init__.py` immediately** (`__all__ = ["Justification", "Node", "Nogood"]`) — it's tiny (`reasons/__init__.py` lines 1–58) and instantly stops `dataclass` / `field` from leaking into `reasons_lib`.
- **Prefer Strategy A for the 32 shims**, walking module-by-module starting with the small ones (`reasons/metadata.py`, `reasons/pubsub.py`, `reasons/llm.py`) before tackling `reasons/api.py` (6,414 lines) and `reasons/cli.py`.
- Keep `# noqa: F403` — star-import syntax is inherently flagged regardless of `__all__`; only `# noqa: F401` can be dropped once the shim also re-exports `__all__`.

## Migration checklist

1. **Inventory before you change anything.** For each of the 32 shims, record `sorted(dir(reasons_lib.<module>))`. That's the de-facto public surface today, contamination included.
2. **Audit consumers.** Grep the repo (and downstream users, if accessible) for `from reasons_lib.<module> import <name>` and `import reasons_lib.<module>` — the intersection with the inventory tells you which "leaked" names might actually be load-bearing.
3. **Add `__all__` to `reasons/__init__.py` first** (easiest win, smallest test surface).
4. **Add `__all__` to the small `reasons/` modules**, update the shim pattern to `from reasons.X import *  # noqa: F403` + `from reasons.X import __all__`, diff the `dir()` snapshot, and remove `# noqa: F401`.
5. **Add a regression test** that asserts `__all__.` is authoritative — e.g. for each source module, `set(m.__all__) & set(dir(m))` covers the intended surface, and none of the sheet-imported dependencies (`Storage`, `Network`, `PROPOSALS_SCHEMA`, `logger`, `DEFAULT_DB`, `dataclass`, `field`) appear in the facade's `dir()`.
6. **Save `reasons/api.py` for last**, since it's the largest and the imports I quoted at lines 11–25 have the largest contamination footprint.

## Topics to Explore

- [file] `reasons/api.py` — 6,414-line module; audit public functions against the module-level imports at lines 11–30 to build a reliable `__all__` (biggest single `__all__`).
- [file] `pyproject.toml` — `packages = ["reasons", "reasons_lib"]` at line 23 confirms `reasons_lib` is a first-class shipped façade, which determines whatever compat guarantees the shims must preserve.
- [general] `dir-diff-inventory` — snapshot `dir(reasons_lib.<module>)` before/after the change so you catch any accidentally-dropped names before cutting a release.
- [general] `consumer-import-audit` — grep for `from reasons_lib.` and `import reasons_lib.` across the repo and downstream users to identify whether any of the currently-leaked names (e.g. `Storage`, `DEFAULT_DB`) are being relied on.
- [file] `reasons/__init__.py` — smallest, safest target; add `__all__ = ["Justification", "Node", "Nogood"]` to stop `dataclass` / `field` leaking into `reasons_lib`.

## Beliefs

- `reasons-lib-is-a-compatibility-facade` — `reasons_lib` is a separate shipped package (per `pyproject.toml` line 23) whose 32 modules are 2-line `from reasons.<module> import *` re-exports, giving it the role of a stable public façade over `reasons` internals.
- `star-import-shims-re-export-module-level-imports` — Because `reasons/api.py` has no `__all__`, `reasons_lib/api.py:2` currently re-exports `Storage`, `Network`, `PROPOSALS_SCHEMA`, `build_meta`, `pubsub`, `Justification`, `logger`, `DEFAULT_DB`, `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, and `Path` in addition to the intended public functions.
- `no-existing-all-declarations` — A `^__all__` scan returns 0 matches, meaning no module anywhere declares an explicit public API; the effective public surface of every `from reasons.<module> import *` is "every non-underscore module-level name."
- `reasons-init-leaks-dataclass-primitives` — `from reasons import *` inside `reasons_lib/__init__.py:2` re-exports `dataclass` and `field` because `reasons/__init__.py:2` does `from dataclasses import dataclass, field` without an `__all__` to filter them.
- `linter-noqa-suppresses-f401-f403` — Every shim file ends with `# noqa: F401,F403`, so flake8's unused-import and wildcard-import rules can never surface the star-import contamination.
