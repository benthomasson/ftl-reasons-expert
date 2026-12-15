---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Two near-identical package trees; contributors need to know which one is canonical, whether they're mirrored, and whether both must be edited together.

# Two Near-Identical Package Trees: `reasons/` vs. `reasons_lib/`

## Short answer

**`reasons/` is canonical. `reasons_lib/` is not a mirror — it is a 3-line re-export shim.** Contributors should edit `reasons/` only; do **not** duplicate edits across the two trees.

## Evidence from the observations

### 1. `reasons_lib/` is explicitly a shim, not a copy

`reasons_lib/__init__.py` is only 3 lines total:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

There is **no duplicated class or function definition** in `reasons_lib/` (at least in `__init__.py`). It exists solely to make `import reasons_lib` keep working for old callers by proxying to `reasons/`.

### 2. `reasons/` owns the real definitions

`reasons/__init__.py` (59 lines) defines the actual public surface — `Justification`, `Node`, and `Nogood` — as `@dataclass` classes at lines ~6–59. This is the tree with real code.

`CLAUDE.md` corroborates the same intent in its "Project Structure" section:

- `reasons/` — "importable as `import reasons` (also aliased as reasons_lib for backwards compat)"
- `reasons_lib/` — "backwards-compat shim — re-exports from reasons/"

### 3. Both are packaged, but only `reasons` is functional

`pyproject.toml` line 30:

```toml
packages = ["reasons", "reasons_lib"]
```

Both are included in the built distribution so the shim ships. The distribution name is still single: `ftl-reasons` (line 5), and `[project.scripts]` (lines 25–27) only defines `reasons` and `reasons-mcp` — there is no separate "reasons-lib" identity.

### 4. Nothing inside the repo depends on `reasons_lib`

- `code_references_to_reasons_lib`: **0 matches**
- `code_imports_of_reasons_lib`: **0 matches**

So `reasons_lib` is purely an *external* backwards-compatibility layer — there is no intra-repo consumer preventing its removal or making it a "co-authoritative" tree.

### 5. No explicit "canonical/mirror" documentation exists

The `canonical_or_mirror_docs` search only matched the word "deduplicate" in `CHANGELOG.md` (lines 64 and 70) — completely unrelated to package layout. The canonical status is inferred from *structure* (only `reasons/` actually defines code) and from `CLAUDE.md`, not from an explicit canonicality statement.

## Practical contributor rules

1. **Edit `reasons/`.** That's the source of truth for `Justification`, `Node`, `Nogood`, and every module listed under it in `CLAUDE.md` (`network.py`, `api.py`, `storage.py`, `cli.py`, …).
2. **Do not "keep in sync."** Because `reasons_lib` uses `from reasons import *`, any new top-level name added to `reasons/__init__.py` flows through automatically. Copying code into `reasons_lib/` would create a true mirror with two sources of truth — the failure mode this layout is trying to prevent.
3. **Only touch `reasons_lib/` when adding a new submodule shim.** If external users do `import reasons_lib.network` and you add `reasons.network` (or a new submodule), you'd need a parallel shim file in `reasons_lib/`. The observations do not show any such submodule shims today, only `__init__.py`.
4. **`reasons_lib` is a deprecation path.** Anything newly added should land in `reasons/`; `reasons_lib` exists so downstream code can migrate at its own pace.

## What the observations don't tell us

- **Full file listing of `reasons_lib/`.** Only `reasons_lib/__init__.py` (3 lines) was returned. There might be sibling shims like `reasons_lib/network.py` that aren't in the evidence. If they exist, they too are one-line re-exports — but confirm.
- **No `__all__` in `reasons/__init__.py`.** `from reasons import *` will therefore re-export incidental imports (`dataclass`, `field` from `dataclasses`) in addition to `Node`, `Justification`, and `Nogood`. Minor API leak worth guarding with an explicit `__all__`.
- **Deprecation warning.** The shim has no `DeprecationWarning` — so external users get no nudge to migrate. Nothing in the repo enforces the "backwards-compat" contract.
- **A CI/guardrail check.** Since 0 tests reference `reasons_lib`, nothing currently catches drift if a submodule shim is ever added but not updated alongside `reasons/`.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirm it is genuinely a 3-line `from reasons import *` shim and check for any `DeprecationWarning` or `__all__` re-export.
- [file] `reasons/__init__.py` — Look at whether an explicit `__all__` is added so the wildcard re-export doesn't leak `dataclass`/`field`.
- [general] `reasons-lib-shim-coverage` — List `ls reasons_lib/` to see whether any submodule shims (e.g., `network.py`, `storage.py`) exist and mirror only the public submodules.
- [general] `downstream-reasons-lib-consumers` — Search GitHub for external `from reasons_lib` imports to gauge whether the shim still has real users or is removable.
- [general] `backwards-compat-policy` — Add a note to `CONTRIBUTING.md` (currently silent on this) stating that only `reasons/` is edited and `reasons_lib/` is a shim.

## Beliefs

- `reasons-is-canonical-package-tree` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` and is the source of truth; `reasons_lib/` contains no definitions.
- `reasons-lib-is-a-re-export-shim` — `reasons_lib/__init__.py` consists of a docstring plus `from reasons import *` and re-exports rather than duplicates.
- `pyproject-packages-both-trees` — `pyproject.toml` line 30 declares `packages = ["reasons", "reasons_lib"]`, shipping both in the `ftl-reasons` distribution.
- `reasons-lib-has-no-internal-consumers` — Codebase search finds zero references to or imports of `reasons_lib`, so it is an external-only compatibility layer.
- `reasons-lib-re-exports-only-reasons-init-names` — Because the shim does `from reasons import *` against `reasons/__init__.py`, it picks up only top-level names from that file, not submodules like `reasons.network` or `reasons.api`.
