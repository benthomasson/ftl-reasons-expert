---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Understand why both `reasons` and `reasons_lib` exist and whether `reasons_lib` is a compatibility layer.

## Explanation

`reasons` is the canonical implementation package. The distribution metadata names the project `ftl-reasons` in `pyproject.toml:5-7`, and the console entry points target the canonical package directly:

- `reasons = "reasons.cli:main"` — `pyproject.toml:27`
- `reasons-mcp = "reasons.mcp_server:main"` — `pyproject.toml:28`

The top-level `reasons/__init__.py:1-59` defines the core public model (`Justification`, `Node`, `Nogood`).

`reasons_lib` is a compatibility namespace, not a second implementation. Its package docstring explicitly says so:

- `reasons_lib/__init__.py:1` — `"Backwards-compatibility shim — use ``import reasons`` instead."`
- `reasons_lib/__init__.py:2` — `from reasons import *`

The same pattern appears across submodules:

- `reasons_lib/cli.py:1` — docstring says to use `from reasons.cli` instead
- `reasons_lib/cli.py:2` — `from reasons.cli import *`
- The broader search found the same shim pattern in `reasons_lib/api.py`, `reasons_lib/ask.py`, `reasons_lib/build_wiki.py`, `reasons_lib/cluster.py`, etc.

The docs confirm the intent:

- `CLAUDE.md:24` — `reasons/` is importable as `import reasons` and “also aliased as reasons_lib for backwards compat”
- `CLAUDE.md:35` — `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/”
- `CHANGELOG.md:136` still references `reasons_lib.api`, consistent with the older public namespace being preserved for compatibility

Both packages are intentionally shipped. `pyproject.toml:30-31` lists:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

So existing consumers can continue to use imports such as `import reasons_lib` or `from reasons_lib.cli import ...`, while new code and internal entry points use `reasons`.

One caveat: because the shims use `from reasons... import *`, compatibility depends on what each source module publicly exports. Public names are re-exported, but private names, dynamically attached module attributes, or deeper submodule behavior may not be perfectly preserved. The exact rename history is not fully shown by these observations, but the code and docs strongly indicate that `reasons_lib` exists solely as a backward-compatibility layer for the `reasons` namespace.

## Topics to Explore

- [file] `reasons_lib/api.py` — Inspect a representative shim to confirm it only re-exports `reasons.api` symbols and whether it relies on `__all__`.
- [file] `reasons/__init__.py` — Review the canonical top-level public API that `from reasons import *` exposes.
- [general] `package-rename-history` — Search changelog or git history for when `reasons_lib` was renamed to `reasons`.
- [file] `pyproject.toml` — Confirm packaging and entry-point configuration for the canonical namespace versus the shim.
- [general] `reasons-lib-compatibility-tests` — Check whether tests cover old `reasons_lib` import paths.

## Beliefs

- `reasons-is-canonical-package` — The CLI entry points target `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib`.
- `reasons-lib-is-compatibility-shim` — Observed `reasons_lib` modules explicitly document themselves as backward-compatibility shims and import from corresponding `reasons.*` modules.
- `reasons-lib-depends-on-reasons` — `reasons_lib/__init__.py:2` and `reasons_lib/cli.py:2` re-export from `reasons`, so `reasons_lib` cannot function independently.
- `reasons-lib-is-packaged-for-installation` — `pyproject.toml:30-31` includes both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `reasons-lib-has-no-internal-python-references` — A Python search for `reasons_lib` returned zero matches, indicating internal code imports `reasons` directly.
