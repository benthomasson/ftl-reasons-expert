---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Search downstream code for `reasons_lib.*` imports to determine whether the shim needs `merkle` compatibility.

# Does the `reasons_lib` shim need `merkle` compatibility?

**Short answer: no — nothing in this repository needs it.** A search for `reasons_lib` across the codebase returned **zero matches**, meaning no module, test, or entry point imports the shim at all — let alone a hypothetical `reasons_lib.merkle`. Every consumer of the Merkle functionality reaches it via `reasons` or `reasons.merkle` directly. The only residual risk is *external* consumers of the installed distribution, which a repo-internal search can never see.

## What the shim actually provides (and doesn't)

`reasons_lib/__init__.py` is the entire shim — 3 lines:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

Two properties matter for the Merkle question:

1. **It re-exports names, not module structure.** `from reasons import *` copies the public names of `reasons/__init__.py` into the `reasons_lib` namespace. It does *not* make `reasons_lib` behave like `reasons` for submodule imports.
2. **`reasons_lib.merkle` cannot resolve.** `import reasons_lib.merkle` is resolved via `reasons_lib.__path__` — the `reasons_lib/` directory, which contains only `__init__.py`. There is no `reasons_lib/merkle.py`, so it raises `ModuleNotFoundError` regardless of what the star-import copies. (A true alias — `sys.modules["reasons_lib"] = reasons` — would fix this, but the shim isn't that. CLAUDE.md's phrasing "aliased as reasons_lib" is loose; this is a re-export, not an alias.)

So "Merkle compatibility" would mean one of two things, both currently absent:

- **Top-level names**: `from reasons_lib import compute_text_hash` — works only if `reasons/__init__.py` exports it. Unverified: that file wasn't read, and CLAUDE.md describes it as holding the `Node`/`Justification`/`Nogood` dataclasses, with no mention of Merkle re-exports.
- **Submodule path**: `from reasons_lib.merkle import compute_merkle_hash` — always fails under the current shim.

Note this limitation isn't Merkle-specific: `reasons_lib.api` also can't resolve. The shim's compat guarantee is only "the old package's top-level names," not its submodule tree.

## What the search found

"Downstream code" means anything that depends on the shim: in-repo modules, tests, and console scripts. Results:

| Consumer | Import | Style |
|---|---|---|
| `reasons/network.py:130` | `from .merkle import compute_text_hash, compute_content_hash` | relative, intra-package |
| `reasons/network.py:514, 516` | `from .merkle import compute_content_hash` / `compute_text_hash` | relative, function-local |
| `reasons/api.py:2903` | `from .merkle import verify_all` | relative |
| `reasons/api.py:2917` | `from .merkle import backfill_hashes as _backfill` | relative |
| `tests/test_merkle.py:7–9` | `from reasons.merkle import (compute_text_hash, compute_merkle_hash, compute_content_hash, verify_all, backfill_hashes)` | absolute, real module |

Additionally:

- The entry points in `pyproject.toml` (`[project.scripts]`) are `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"` — both target `reasons`, bypassing the shim.
- `tests/test_merkle.py` also does `from reasons import api` (line 7 region), which works via Python's submodule-import fallback — a fallback that would *not* exist for `from reasons_lib import api`, since there's no `reasons_lib/api.py`.

**Verdict:** every in-repo consumer uses `reasons` or `reasons.merkle` directly. You could delete the shim and no test, module, or entry point in this repo would break.

## What the observations can't tell us

1. **The grep scope is narrower than "the codebase."** The search for `reasons_lib` returned 0 matches, yet `pyproject.toml` literally contains the string in `packages = ["reasons", "reasons_lib"]`. So the search evidently covered only code files (likely `.py`). "Zero references" is proven for Python source, not for docs, CI, or packaging.
2. **`reasons/__init__.py` was not read.** Without it we can't confirm which names the shim actually re-exports — i.e., whether `from reasons_lib import compute_text_hash` would work at top level.
3. **No git history / prior-release view.** Whether the pre-rename package ever shipped a `merkle.py` under `reasons_lib` defines the external contract the shim exists to preserve. That's where the real answer lives.
4. **External consumers are unobservable from inside the repo.** Since `pyproject.toml` ships `reasons_lib` (package `ftl-reasons` 0.59.0), installed users *can* `import reasons_lib` — and any of them doing `from reasons_lib.merkle import ...` would break today.

If external compat does matter, the fix is trivial and mirrors the existing pattern: a 2-line `reasons_lib/merkle.py` containing `from reasons.merkle import *`, or converting the shim to a `sys.modules` alias.

---

## Topics to Explore

- [file] `reasons/__init__.py` — Its `__all__` (or lack of one) defines exactly which names the shim re-exports; read it to confirm whether Merkle helpers like `compute_text_hash` are reachable as `reasons_lib` top-level attributes.
- [diff] `reasons_lib/merkle.py` — Search git history for whether a pre-rename `reasons_lib/merkle.py` ever existed; that history defines the external compatibility contract the shim implicitly promises.
- [function] `reasons/merkle.py:verify_all` — The integrity entry point behind `reasons check-integrity` (wired at `reasons/api.py:2903`); understand its `{"findings": [...], "missing_hashes": n}` return contract before touching hash logic.
- [general] `star-import-vs-module-alias` — The Python mechanics that make `from reasons import *` unable to serve `import reasons_lib.merkle`, and how a `sys.modules` alias would differ; the crux of this compatibility question.
- [file] `pyproject.toml` — The only file referencing `reasons_lib` (the `[tool.setuptools] packages` line); it's what keeps the shim in front of external consumers.

## Beliefs

- `no-code-imports-reasons-lib` — No Python module, test, or console-script entry point in the repo references `reasons_lib`; the only occurrence of the string is `pyproject.toml`'s `packages = ["reasons", "reasons_lib"]` declaration.
- `shim-prevents-merkle-submodule-resolution` — Because `reasons_lib/` contains only `__init__.py` and uses a star-import rather than a `sys.modules` alias, `from reasons_lib.merkle import compute_merkle_hash` raises `ModuleNotFoundError`.
- `distribution-contains-reasons-lib-shim` — `pyproject.toml` ships `reasons_lib` alongside `reasons`, so external installs of `ftl-reasons` 0.59.0 can import the shim even though nothing in-repo does.
- `entry-points-bypass-shim` — Both `[project.scripts]` targets (`reasons.cli:main`, `reasons.mcp_server:main`) resolve directly into the `reasons` package, so no entry point executes shim code.
- `merkle-consumers-import-package-directly` — All in-repo consumers of `reasons/merkle.py` use intra-package relative imports (`reasons/network.py:130,514,516`; `reasons/api.py:2903,2917`) or the absolute `reasons.merkle` path (`tests/test_merkle.py:7`), never the shim.
