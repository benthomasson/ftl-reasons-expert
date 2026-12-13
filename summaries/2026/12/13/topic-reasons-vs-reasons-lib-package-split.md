---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Why two parallel packages ship together; determine whether `reasons_lib` is a vendored copy, an in-progress refactor target, or a compatibility shim.

## Why both packages ship

`reasons_lib` is a **compatibility shim**, not a vendored copy and not an in-progress refactor target.

Evidence:

- `reasons_lib/__init__.py` lines 1-2 explicitly say:
  - `"Backwards-compatibility shim — use ``import reasons`` instead."`
  - `from reasons import *`
- `reasons_lib/cli.py` contains no implementation; its only import is `from reasons.cli import *`.
- The real model implementation lives in `reasons/__init__.py`, which defines `Justification`, `Node`, and `Nogood`. `reasons_lib` does not duplicate those definitions in the observed files.
- `pyproject.toml` line 31 explicitly packages both:
  - `packages = ["reasons", "reasons_lib"]`
  
  This is why the shim ships: setuptools includes `reasons_lib` so old imports continue to resolve.
- Console entry points target the canonical package only:
  - `reasons = "reasons.cli:main"`
  - `reasons-mcp = "reasons.mcp_server:main"`
  
  Nothing targets `reasons_lib`.
- A search for `reasons_lib` across Python files returned `0` matches. Current Python code does not import the shim.
- Documentation confirms the intent:
  - `CLAUDE.md` line 24: `reasons/` is importable as `import reasons` and “also aliased as reasons_lib for backwards compat”
  - `CLAUDE.md` line 35: `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/”
- The older `CHANGELOG.md` line 136 mentions `reasons_lib.api`, but current evidence points to `reasons_lib` being a legacy import path/shim. That changelog line may be historical or stale relative to the current layout.

In short: **`reasons` is canonical; `reasons_lib` ships only to preserve backwards compatibility for existing import paths.**

## Topics to Explore

- [file] `pyproject.toml` — Confirm the explicit packaging of both `reasons` and `reasons_lib`, and verify that only canonical `reasons` entry points are exposed.
- [file] `reasons_lib/cli.py` — Check whether it remains a pure `from reasons.cli import *` re-export or gains logic later.
- [file] `CHANGELOG.md` — Investigate the `reasons_lib.api` mention on line 136 to determine whether it is historical documentation or a still-supported legacy API path.
- [general] `reasons-lib-deprecation-policy` — Determine whether the shim is expected to be removed, and whether users have been warned.
- [diff] `reasons_lib vs reasons` — Compare the packages to ensure the shim has not drifted into containing duplicate implementation code.

## Beliefs

- `reasons-lib-is-a-compatibility-shim` — `reasons_lib/__init__.py` is documented as a backwards-compatibility shim and re-exports from `reasons`.
- `reasons-lib-package-is-shipped-by-setuptools` — `pyproject.toml` explicitly lists both `reasons` and `reasons_lib` in the setuptools package list.
- `reasons-lib-depends-on-reasons` — Both observed `reasons_lib` files re-export from `reasons` or `reasons.cli` rather than implementing local behavior.
- `reasons-is-canonical-package` — Core dataclasses are defined in `reasons/__init__.py`, and console scripts target `reasons.cli:main` and `reasons.mcp_server:main`.
- `current-python-code-does-not-import-reasons-lib` — A search for `reasons_lib` across Python files returned zero matches.
