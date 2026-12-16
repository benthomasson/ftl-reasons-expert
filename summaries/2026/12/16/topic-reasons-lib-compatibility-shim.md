---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Investigate why `reasons_lib/api.py` and `reasons_lib/__init__.py` both wildcard-import from `reasons`.

## Why `reasons_lib` wildcard-imports from `reasons`

The short answer: **`reasons_lib` is a backwards-compatibility alias package.** Both files are 3-line shims whose entire purpose is to re-export the real `reasons` package under its old name, and wildcard imports are used so the alias tracks the real package automatically.

### The two shims mirror two different namespaces

Look at what each shim actually targets:

| Shim file | Re-exports from | What it makes available |
|---|---|---|
| `reasons_lib/__init__.py:2` | `from reasons import *` | The **data model**: `Justification`, `Node`, `Nogood` (defined in `reasons/__init__.py:8,23,48`) |
| `reasons_lib/api.py:2` | `from reasons.api import *` | The **functional API**: `init_db`, `clear_network_cache`, etc. (in the 6,702-line `reasons/api.py`) |

This split is necessary because `reasons/__init__.py` does **not** import from `reasons.api`. The `reasons/api.py` module begins with `from . import Justification` / `from . import pubsub` / `from .metadata import build_meta` (lines 20–24) — i.e., `reasons.api` depends on `reasons.__init__`, not the other way around. So a single `from reasons import *` in `reasons_lib/__init__.py` would **not** transitively expose API functions. The separate `reasons_lib/api.py` shim is required to keep `from reasons_lib.api import init_db` working for old callers.

### Why `import *` rather than an explicit list

These are shims, not real modules. The entire contract is "behave exactly like the thing I'm aliasing." Using `from reasons import *` and `from reasons.api import *` means:

- **Zero maintenance** — new `Justification`-style dataclasses or new `init_db`-style functions added to `reasons` become available via `reasons_lib` without touching the shim files.
- **The `# noqa: F401,F403` on line 2 of each file is the signal** — F401 is "imported but unused," F403 is "star import used." Suppressing both is the idiomatic way in Python to say "yes, I really do mean to re-export the whole namespace, this isn't a bug."

### Evidence that this is pure external-compat glue

Two observations confirm `reasons_lib` is dead weight internally, kept alive only for outside consumers:

1. **`pyproject.toml` explicitly packages both** — `[tool.setuptools] packages = ["reasons", "reasons_lib"]`. If `reasons_lib` were experimental or internal, it wouldn't be listed as a published package alongside `reasons`.
2. **`reasons_lib_references` search found 0 matches** in the entire codebase. Nothing in this repo imports `reasons_lib` — every internal caller uses `reasons` or `reasons.api`. The `reasons_lib` package exists solely for external code written against the pre-rename import path.

### What the evidence does *not* tell us

The observations don't include git history or a CHANGELOG, so we can't confirm *when* the rename happened or whether `reasons_lib` predates `reasons` (the filename convention suggests yes — `reasons_lib` looks like the original, `reasons` the newer, shorter name; but that's inference, not evidence).

## Topics to Explore

- [file] `reasons/api.py` — The 6,702-line namespace that `reasons_lib/api.py` mirrors via wildcard; confirm there are no `__all__` declarations or underscore-prefixed names that would silently fail to re-export
- [file] `pyproject.toml` — The `packages = ["reasons", "reasons_lib"]` line proves both are shipped artifacts; check `project.scripts` to see whether any entry point targets `reasons_lib`
- [general] `package-rename-history` — Git log or CHANGELOG entries mentioning `reasons_lib` — not present in the observations; needed to date the rename and confirm direction of the alias
- [general] `star-import-shadowing-risk` — Whether names in `reasons/__init__.py` (e.g. `Node`, `Nogood`) or in `reasons/api.py` (e.g. `json`, `logging`, `re`, `sqlite3` from lines 11–18) leak through the wildcard and would shadow caller names
- [function] `reasons/api.py:init_db` — Representative API function that must remain reachable as `reasons_lib.api.init_db`; useful for writing a regression test that exercises the shim path

## Beliefs

- `reasons-lib-is-a-backwards-compat-alias` — `reasons_lib` exists solely to preserve the pre-rename import path into the `reasons` package.
- `reasons-lib-init-reexports-data-model-only` — `reasons_lib/__init__.py` re-exports only what `reasons/__init__.py` defines (`Justification`, `Node`, `Nogood`), not the API functions.
- `reasons-lib-init-requires-reasons-api-shim` — Because `reasons/__init__.py` does not import `reasons.api`, `reasons_lib/api.py` is required to expose `reasons_lib.api.*` to legacy callers.
- `reasons-init-does-not-reexport-api` — `reasons/__init__.py` contains only dataclass definitions and never imports from `reasons/api.py`.
- `reasons-lib-has-no-internal-consumers` — A repository-wide search for `reasons_lib` returns 0 matches, so the alias is used only by external packages.
- `pyproject-ships-both-packages` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]` declares both as distributable packages in the `ftl-reasons` wheel.
- `star-imports-are-intentional-and-lint-suppressed` — Both shims carry `# noqa: F401,F403`, marking the wildcard imports as deliberate re-exports rather than accidental imports.
