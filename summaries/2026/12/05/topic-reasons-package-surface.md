---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Compare the `reasons_lib` compatibility re-exports against the underlying `reasons` modules.

# Comparing the `reasons_lib` compatibility shims against `reasons` itself

## The shims are three‑line forwarding stubs

Every `reasons_lib` module that was inspected fits the same pattern: a one‑line docstring + a single star‑import + a `# noqa` to silence flake8.

| Shim | Line 2 (import) | Underlying module | Underlying size |
|---|---|---|---|
| `reasons_lib/__init__.py` | `from reasons import *` | `reasons/__init__.py` | 59 lines |
| `reasons_lib/api.py` | `from reasons.api import *` | `reasons/api.py` | 6318 lines |
| `reasons_lib/cli.py` | `from reasons.cli import *` | `reasons/cli.py` | 4192 lines |

The docstrings state the migration intent explicitly: *“use `import reasons` instead”* and *“use `from reasons.api` instead.”* No `warnings.warn` / `DeprecationWarning` is emitted — the only signal is the docstring.

## Because nothing defines `__all__`, the re‑exports are unbounded

None of `reasons/__init__.py`, `reasons/api.py`, `reasons/cli.py`, or the shims declare `__all__`. Under CPython’s rules for `from X import *`, that means **every non‑underscore name in the module namespace is re‑exported**, including names the module itself just imported for its own use.

- `reasons_lib/__init__.py` exposes `Justification`, `Node`, `Nogood` — **plus** `dataclass` and `field`, which come from the `from dataclasses import dataclass, field` line at the top of `reasons/__init__.py` (line 3). So `from reasons_lib import dataclass` resolves to `dataclasses.dataclass`.
- `reasons_lib/api.py` exposes every public function in `reasons/api.py` **plus** every module‑level import in that file: `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path` (lines 10–20), and `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage` (lines 22–27), along with `DEFAULT_DB` and `logger`. That makes `from reasons_lib.api import Storage` work today purely as a side effect of the star‑import — not by design.
- `reasons_lib/cli.py` re‑exports `argparse`, `json`, `os`, `sys`, `Path`, `version`, `api`, plus every `cmd_*` helper and `main`.

The `# noqa: F401,F403` comments are what allow this shape to pass linting — F401 flags unused imports and F403 flags wildcard imports.

## Function identity is preserved, so drift is impossible — but so is freezing

Because the shims contain no wrapper functions, `reasons_lib.api.init_db is reasons.api.init_db` and `reasons_lib.cli.main is reasons.cli.main`. There is zero behavioral distance between the two paths.

The flip side: the compat surface moves with every change to `reasons/`. Add a public function to `reasons/api.py` and it appears in `reasons_lib.api` immediately; rename one and any downstream `from reasons_lib.api import old_name` breaks with no compat‑layer interposition. If the goal is a frozen API for legacy callers, this design does not achieve it — which matches the “deprecated shim” framing in the docstrings rather than a “long‑term compatibility guarantee.”

## Submodules are *not* re‑exported — coverage is partial

`import *` only mirrors names bound in the immediate module’s namespace at import time; it does not mirror submodules. Since `reasons/__init__.py` never imports `reasons.storage`, `reasons.network`, `reasons.pubsub`, `reasons.metadata`, or `reasons.mcp_server`, none of those are reachable through `reasons_lib`:

```python
from reasons.storage import Storage   # ✅ works
from reasons_lib.storage import Storage  # ❌ ModuleNotFoundError (no shim file)
import reasons_lib.mcp_server            # ❌ no shim file
from reasons_lib import Storage          # ❌ Storage not in reasons/__init__
from reasons_lib.api import Storage      # ✅ works (accidental star‑import leak)
```

The observed file set contains exactly `reasons_lib/{__init__,api,cli}.py`; no `reasons_lib/storage.py`, `network.py`, `pubsub.py`, `metadata.py`, or `mcp_server.py` was returned. Treat the shim as a **top‑level namespace compat layer only** — anyone importing `reasons.storage`, etc., cannot migrate via `reasons_lib` without editing the import to `reasons.storage` directly.

## Entry points do not route through `reasons_lib`

`pyproject.toml` registers:

- `reasons = "reasons.cli:main"`
- `reasons-mcp = "reasons.mcp_server:main"`

and lists `packages = ["reasons", "reasons_lib"]`. Nothing references `reasons_lib`, so the shims exist purely for downstream **Python import statements**. Both packages ship on install, so the deprecated path is available whether or not anyone uses it.

## ⚠️ Observation conflict: the grep result contradicts the file reads

`grep_reasons_lib_reexports` reports `total_count: 0` for the pattern `from reasons|import reasons|__all__` — but all three `reasons_lib/*.py` files literally contain `from reasons... import *`. These cannot both be true for the same tree. Likely causes: the grep was scoped to a different subtree, ran against a tracked‑only file set that excluded the shims, or the pattern was escaped as a literal string. **Trust the file reads, not the grep.** Re‑run `grep -rn 'from reasons' reasons_lib/` before drawing conclusions from that observation.

## What’s missing from the observations

- Whether additional `reasons_lib/*.py` shim files exist beyond the three shown (e.g., a `reasons_lib/mcp_server.py` that simply wasn’t sampled).
- Whether `reasons/mcp_server.py`, `reasons/storage.py`, `reasons/network.py`, `reasons/pubsub.py`, or `reasons/metadata.py` contain their own migration messages.
- Whether `tests/` asserts parity between the two package trees (e.g., `set(dir(reasons)) == set(dir(reasons_lib))`).
- The full bodies of `reasons/api.py` (only first 200 of 6318 lines returned) and `reasons/cli.py` (only first 200 of 4192), so the complete `reasons_lib.api` and `reasons_lib.cli` surfaces aren’t enumerated here.

## Topics to Explore

- [file] `reasons/storage.py` — Check whether a `reasons_lib/storage.py` shim exists; if not, this is the biggest gap for any downstream caller doing `from reasons.storage import ...`.
- [function] `reasons/api.py:init_db` — Representative function whose signature would have to be hand‑mirrored if the shims used explicit re‑exports instead of `import *`; useful for evaluating drift risk.
- [general] `reasons-lib-parity-tests` — Search `tests/` for a test asserting equivalence of the two namespaces; none was returned in the observations, and parity tests are the only enforcement this design has.
- [file] `reasons/cli.py:main` — The actual console‑script target; confirm the `cmd_*` set exposed through `reasons_lib.cli` matches what `main` dispatches.
- [diff] `grep-reasons-lib-reexports` — Re‑run the grep against `reasons_lib/` directly; the reported zero matches contradicts the file reads of `__init__.py`, `api.py`, and `cli.py`.

## Beliefs

- `reasons-lib-shims-are-star-imports` — Each `reasons_lib/{__init__,api,cli}.py` is exactly 3 lines: a compatibility docstring and one `from reasons… import *` with `# noqa: F401,F403`.
- `reasons-package-defines-no-all` — Neither `reasons/__init__.py`, `reasons/api.py`, `reasons/cli.py`, nor any observed shim defines `__all__`, so `import *` re‑exports every non‑underscore module‑level name.
- `reasons-lib-api-exposes-underlying-imports` — Because `reasons/api.py` imports `Storage`, `Network`, `PROPOSALS_SCHEMA`, `build_meta`, `pubsub`, and `Justification` at module scope, `from reasons_lib.api import Storage` (etc.) succeeds today as an accidental side effect of the star‑import.
- `reasons-lib-does-not-shim-submodules` — No `reasons_lib/storage.py`, `network.py`, `pubsub.py`, `metadata.py`, or `mcp_server.py` exists in the observed file set, so `from reasons_lib.storage import …` and `import reasons_lib.mcp_server` raise `ModuleNotFoundError`.
- `console-scripts-target-reasons-not-reasons-lib` — `pyproject.toml` maps the `reasons` console script to `reasons.cli:main` and `reasons-mcp` to `reasons.mcp_server:main`; no entry point resolves through `reasons_lib`.
