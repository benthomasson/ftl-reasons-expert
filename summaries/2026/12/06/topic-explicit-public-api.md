---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: General rule: every `__init__.py` that is meant as a public surface should define `__all__`

# The `__all__` Rule and this Codebase

## What the rule means

When a package's `__init__.py` is intended as a **public API surface**, it should declare `__all__ = [...]`. This does two things:

1. **Documents intent** — `__all__` is the authoritative list of names a package promises to export.
2. **Constrains `import *`** — without it, `from pkg import *` exposes every non-underscore name in the module namespace, *including names imported from dependencies*.

The second point is where this codebase currently fails, and `reasons_lib` is the smoking gun.

## Applying the rule per file

### `reasons/__init__.py` — public surface, missing `__all__`

This is the primary package (listed in `pyproject.toml` line 32 under `[tool.setuptools] packages = ["reasons", "reasons_lib"]`). It defines three dataclasses:

- `Justification` (starts near line 5, with fields `type`, `antecedents`, `outlist`, `label`, `content_hash`)
- `Node` (starts near line 25, with `id`, `text`, `truth_value`, `justifications`, `supporting_justification`, `dependents`, source/timestamp fields, `metadata`)
- `Nogood` (starts near line 51, with `id`, `nodes`, `discovered`, `resolution`)

There is **no `__all__`** in this file (confirmed: `find_all_definitions_in_init_files` returned 0 matches, and `grep_all_underscore_all` returns 0 across the whole repo).

Because of line 2 — `from dataclasses import dataclass, field` — those two imported names have no leading underscore. Without `__all__`, they are treated as public exports. So the module's de-facto public surface is actually:

```
dataclass, field, Justification, Node, Nogood
```

That's five names when there should be three. The correct declaration is:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

### `reasons_lib/__init__.py` — public surface, inherits the bug

`reasons_lib` is described in `CLAUDE.md` line 35 as a *"backwards-compat shim — re-exports from `reasons/`"*. Its entire body (line 1) is:

```python
from reasons import *  # noqa: F401,F403
```

Two consequences:

1. Because `reasons` has no `__all__`, this star import *also* re-exports `dataclass` and `field` into `reasons_lib`. So `import reasons_lib; reasons_lib.dataclass` works — arguably not something a consumer should rely on or even see.
2. `reasons_lib` is itself listed as a published package in `pyproject.toml`, so it is a public surface in its own right. It should have `__all__` too, mirroring `reasons.__all__` — *or* just be `__all__ = [...]` with an explicit `from reasons import Justification, Node, Nogood` rather than a star import.

Fixing `reasons/__init__.py` fixes the pollution but leaves `reasons_lib`'s public surface implicit. The cleanest fix is to declare `__all__` in both files, keeping them in sync.

### `tests/__init__.py` — NOT a public surface, no `__all__` needed

This file is a single empty line (the observation reports `lines_returned: 0` and `content: ""`). It exists purely to make `tests/` a package (or to prevent accidental imports from a parent `tests` package). It is not published — `pyproject.toml` only lists `reasons` and `reasons_lib` under `[tool.setuptools] packages`. So the rule does *not* apply here. This is a legitimate omission.

## Why this matters here specifically

The combination of `reasons_lib`'s star import and `reasons`'s missing `__all__` is a classic double-failure:

- A future refactor in `reasons/__init__.py` that adds another import (e.g., `import sys` or an internal helper `_X` imported without underscore) silently changes `reasons_lib`'s exports.
- A downstream consumer doing `from reasons_lib import *` today would shadow their own `dataclass`/`field` names.
- IDE autocomplete, `help(reasons_lib)`, and linters will report `dataclass` and `field` as part of the package's API.

The fix is a two-line change (one `__all__` per file) that locks both packages to exactly `["Justification", "Node", "Nogood"]`.

## What we can't see from the observations

- Whether there are **other `__init__.py` files under subpackages** (e.g., `reasons/cli/__init__.py`, `reasons/mcp_server/__init__.py`). The `grep_all_underscore_all` returning 0 suggests none currently define `__all__`, but we don't know which `__init__.py` files exist beyond the three sampled.
- Whether the **public API contract** is documented anywhere other than `__init__.py` (e.g., in `README.md` or a docs folder). If the README imports `from reasons_lib import Justification`, that's the actual consumer-facing contract.
- Whether `reasons_lib` uses a **deprecation warning** (it doesn't appear to, but we only see line 1).
- Whether `reasons/__init__.py` was **intended** only as a namespace holder (some libraries deliberately expose a flat namespace via `import reasons.Node` rather than `from reasons import Node`). The three-dataclass-only content strongly implies a flat public surface, but it's an inference.

## Topics to Explore

- [file] `reasons/__init__.py` — Add `__all__ = ["Justification", "Node", "Nogood"]` after line 2 (or line 1) and verify no consumer depends on `dataclass`/`field` leaking through
- [file] `reasons_lib/__init__.py` — Decide whether to mirror `reasons.__all__` or convert the star import to explicit `from reasons import Justification, Node, Nogood`
- [general] `find_all_init_files` — Enumerate every `__init__.py` in the repo to confirm whether subpackages (e.g. `reasons/cli`, `reasons/mcp_server`) also need `__all__`
- [file] `pyproject.toml` — Confirm which packages are published (`["reasons", "reasons_lib"]` on line 32) so the "public surface" set is unambiguous
- [general] `star-import-audit` — Grep for all `from X import *` occurrences to see whether `reasons_lib/__init__.py` is the only star-import site, and whether other modules rely on the pollution

## Beliefs

- `reasons-is-a-published-package` — `pyproject.toml` lists `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]`, so both are shipped artifacts and therefore public surfaces.
- `reasons-init-defines-three-public-dataclasses` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood`, with no other non-underscore top-level definitions.
- `reasons-init-imports-dataclass-and-field` — `reasons/__init__.py` line 2 is `from dataclasses import dataclass, field`, making those two names visible to a star import.
- `reasons-lib-star-imports-reasons` — `reasons_lib/__init__.py` line 1 is `from reasons import *`, so its exports propagate from `reasons`'s effective public surface (currently polluted).
- `no-init-defines-all` — `find_all_definitions_in_init_files` and `grep_all_underscore_all` both return 0 matches, so no `__init__.py` in the repo currently declares `__all__`.
- `tests-init-is-package-marker-only` — `tests/__init__.py` is empty and `tests` is not in `pyproject.toml`'s package list, so it is not a public surface and legitimately has no `__all__`.
