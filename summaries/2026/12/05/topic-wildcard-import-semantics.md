---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Understand how `__all__` and non-underscore filtering determine `from module import *`.

# How `from module import *` is resolved in this codebase

## The two Python rules

When you execute `from module import *`, CPython follows exactly one of two rules:

| Condition | What gets imported |
|---|---|
| `module.__all__` **exists** | Only the names listed in `__all__`. Import fails with `AttributeError` if any name is missing. |
| `module.__all__` **does not exist** | Every name in `module.__dict__` that does **not** start with `_`. |

"Start with `_`" excludes dunders too (`__doc__`, `__name__`, `__file__`, `__spec__`, `__loader__`, `__package__`, `__builtins__`, `__cached__`, etc.), plus anything explicitly private like `_helper`.

## What this codebase actually does

### Rule 1 is never triggered

`find_all_export_lists` returned **0 matches** for `__all__` anywhere in the repository — no `reasons/**` module, no `reasons_lib/**` shim, no top-level `__init__.py` declares an export list. So at every `import *` site, the **non-underscore filtering rule** decides the export set.

### `reasons/__init__.py` — exported names

The package's `__init__.py` (59 lines) contains:

- Line 3: `from dataclasses import dataclass, field`
- Line 7 (`class Justification:`): the `Justification` dataclass
- Line 27 (`class Node:`): the `Node` dataclass
- Line 47-ish (`class Nogood:`): the `Nogood` dataclass

No `__all__` is declared. Applying the non-underscore rule, `from reasons import *` imports:

| Name | Why included |
|---|---|
| `Justification` | public class |
| `Node` | public class |
| `Nogood` | public class |
| `dataclass` | imported at line 3, no underscore prefix |
| `field` | imported at line 3, no underscore prefix |

Excluded (all start with `_`): `__doc__`, `__name__`, `__file__`, `__spec__`, `__loader__`, `__package__`, `__builtins__`, `__cached__`, plus the implicit `__annotations__` if present.

So the effective, implicit export list for the top-level package today is:
```python
# what `from reasons import *` actually does, given no __all__
exports = ["Justification", "Node", "Nogood", "dataclass", "field"]
```

### `reasons_lib/__init__.py` — the shim re-exports the leaked `dataclass`/`field`

Line 2 of `reasons_lib/__init__.py`:
```python
from reasons import *  # noqa: F401,F403
```
Because `reasons` had no `__all__`, this binds `Justification`, `Node`, `Nogood`, `dataclass`, **and** `field` into `reasons_lib`'s namespace. `reasons_lib` also has no `__all__`, so `from reasons_lib import *` propagates the same five names — including the two stdlib helpers. That's a genuine leak: a downstream consumer doing `from reasons_lib import *` gets `dataclass` and `field` in its namespace as a side effect.

### The per-module shims

Every `reasons_lib/<name>.py` follows the identical pattern (e.g., `reasons_lib/api.py:2`, `reasons_lib/cli.py:2`):
```python
from reasons.<name> import *
```
Because no `__all__` exists in `reasons.<name>` either, **everything public in that submodule's namespace** — including any helper it imported at module top-level — gets re-exported. Any function defined in `reasons/cli.py` that imports, say, `from os import path`, will leak `path` through the `reasons_lib.cli` shim. The `# noqa: F401,F403` on those lines suppresses flake8's clean-up warnings, hiding this from CI.

## Consequences worth knowing

1. **No explicit export contract.** Adding a helper to `reasons/__init__.py` automatically becomes part of the public API of both `reasons` and `reasons_lib`. There is no `__all__` to update, so nothing warns you.
2. **`dataclass` and `field` are part of the current public surface** of `reasons`, `reasons_lib`, and any submodule that does the same thing. Removing them would be a (theoretical) breaking change for a caller who relied on `from reasons_lib import *`.
3. **No dynamic fallback.** `find_custom_module_attr_handling` returned **0** matches for `__getattr__` / `__dir__`. There is no PEP 562 module-level `__getattr__`, so `dir(reasons)` and `from reasons import *` are fully static — they reflect exactly what ended up in the namespace after import execution.
4. **Adding `__all__` is the correct fix.** Declaring `__all__ = ["Justification", "Node", "Nogood"]` on `reasons/__init__.py` would (a) block the `dataclass`/`field` leak, (b) turn the export list into a reviewable artifact, and (c) make future accidental public-name additions fail loudly in tests rather than silently expand the API.

## What the observations do *not* tell us

- We only see the **contents** of `reasons/__init__.py` and `reasons_lib/__init__.py`. The contents of `reasons/api.py`, `reasons/cli.py`, `reasons/derive.py`, etc. are not provided, so we cannot enumerate the exact names each shim re-exports. We can only assert the rule they follow.
- `inspect_api_module_imports_and_exports` returned `0` matches for `^__all__|^from |^import`, which is suspicious — if it applied the regex without `MULTILINE`, only the very first line of the file could match. It is likely a tooling artifact rather than evidence that `reasons/api.py` has no imports. This should be re-checked with a line-by-line scan (or `python -c "import reasons.api; print(reasons.api.__all__ if hasattr(...))"`) before drawing conclusions about that submodule's exports.
- `pyproject.toml` packages both `reasons` and `reasons_lib` (line 33: `packages = ["reasons", "reasons_lib"]`), confirming the shim is intentionally shipped — so the leak above is distribution-facing, not just local-dev noise.

## Topics to Explore

- [file] `reasons/api.py` — Enumerate the actual public names (functions, imported constants, helper classes) that `from reasons.api import *` re-exports; the same rule applies here, so any top-level non-underscore import will leak through `reasons_lib/api.py`.
- [file] `reasons/cli.py` — Check which stdlib/third-party names (`os`, `sys`, `argparse`, etc.) leak via the `from reasons.cli import *` shim on `reasons_lib/cli.py:2`.
- [function] `reasons/__init__.py:Justification` — The most likely intended public symbol; confirm whether any caller in the repo or in tests depends on it via the `reasons_lib` shim path versus the top-level package.
- [general] `export-contract-audit` — Run a one-off script that walks every `reasons/*.py`, records `__dict__.keys()` after import, and diffs against non-underscore names; this produces the actual, current export surface across all shims.
- [diff] `add-__all__-to-reasons-init` — A minimal change that declares `__all__ = ["Justification", "Node", "Nogood"]` and drops the `dataclass`/`field` leak; worth verifying nothing downstream currently relies on the leaked names.

## Beliefs

- `no-module-defines-__all__` — No Python module in `reasons/` or `reasons_lib/` declares `__all__`, so every `import *` site uses the non-underscore-filtering rule.
- `reasons-init-exports-dataclass-and-field` — Because `reasons/__init__.py` lacks `__all__`, `from reasons import *` exposes `dataclass` and `field` in addition to `Justification`, `Node`, and `Nogood`.
- `reasons-lib-shim-propagates-leaked-names` — `reasons_lib/__init__.py:2` (`from reasons import *`) re-binds `dataclass` and `field` into `reasons_lib`'s namespace, so those leak through the compat shim as well.
- `reasons-lib-module-shims-re-export-everything-public` — Each `reasons_lib/<name>.py` shim re-exports every non-underscore name from `reasons.<name>` because no `__all__` exists in the target submodule.
- `no-module-level-getattr` — Neither package defines module-level `__getattr__` or `__dir__`, so `import *` behavior is fully determined by the post-import module namespace (no dynamic resolution).
