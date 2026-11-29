---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Understand why these shims exist (renaming `reasons_lib` → `reasons`) and when they can be removed

# Why the `reasons_lib` shims exist, and when to remove them

## What the shims are

There are two shim modules that make the old package name `reasons_lib` continue to work after the package was renamed to `reasons`:

- `reasons_lib/__init__.py` (3 lines) — docstring says *"Backwards-compatibility shim — use `import reasons` instead"*, then does `from reasons import *` (lines 2–3).
- `reasons_lib/api.py` (3 lines) — same pattern, re-exporting `from reasons.api import *`.

Both packages are also declared in `pyproject.toml` line 31:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

So `pip install ftl-reasons` (version `0.58.0`, pyproject lines 5–6) physically installs **both** top-level packages. The CLI entry points point only at the new package name (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`, pyproject lines 28–29), so the rename is complete on the console-script side — only the import path keeps the legacy alias.

## Why they exist

The rename `reasons_lib` → `reasons` was a public API change. Any external caller that had previously written:

```python
from reasons_lib import Node
from reasons_lib.api import something
```

would have broken. The shim preserves those imports at essentially zero maintenance cost (two files, each doing a wildcard re-export). The historical evidence is in `CHANGELOG.md` line 136, which still documents the old `reasons_lib.api` layer as the "Python API layer returning dicts for CLI and tool-call consumers" — that name predates the rename. `CLAUDE.md` line 24 and line 35 explicitly describe the arrangement: `reasons/` is the real package, and `reasons_lib/` is a "backwards-compat shim — re-exports from `reasons/`".

This is a standard pattern: keep the old dotted path as a thin alias until all callers have migrated.

## Why they are safe today *internally*

`find_reasons_lib_references_in_python` returns **0 matches** across the codebase. Nothing in the repo itself imports `reasons_lib` anymore — the tests, the CLI, the MCP server, and all internal modules import `reasons.*` directly. The only places the string `reasons_lib` still appears are:

- `CHANGELOG.md:136` — a historical changelog entry (documentation, not code).
- `CLAUDE.md:24` and `CLAUDE.md:35` — architecture doc notes describing the shim.
- `pyproject.toml:31` — the packaging declaration that keeps the shim installed.

There is **no deprecation machinery**: `find_deprecation_or_rename_notes` finds nothing but the one changelog line, and neither shim emits a `DeprecationWarning`. So external users are not being nudged to migrate.

## When they can be removed

The blocker is **external** consumers, not internal ones. The internal state (0 Python imports) is already sufficient for removal from a "does our own code work" perspective. A clean removal has three prerequisites:

1. **Confirm no downstream users depend on `reasons_lib`.** Since `reasons_lib` is not on `find_reasons_lib_references_in_python`, the only way to check is outside the repo — PyPI download metadata, GitHub code search for `import reasons_lib`, or asking known integrators. The repo's observations cannot answer this.
2. **Add a deprecation warning first, for one release cycle.** Right now the shims are silent, so nothing tells a straggler that the name is going away. A short-lived `DeprecationWarning` in `reasons_lib/__init__.py` (and `reasons_lib/api.py`) is the conventional intermediate step before deletion.
3. **Update packaging before deleting files.** Removing the `reasons_lib` directory without also removing `"reasons_lib"` from `pyproject.toml:31` will make `pip install` fail with `SetuptoolsDeprecationWarning` / "package directory does not exist". The deletion must be atomic across:
   - `reasons_lib/__init__.py`
   - `reasons_lib/api.py`
   - `pyproject.toml` line 31
   - `CLAUDE.md` lines 24 & 35 (rename or delete the mentions)

Once those are done in a release, the shim can go.

## One subtle gotcha in the wildcard re-export

`reasons/__init__.py` has no `__all__` (see the 59 lines returned — no `__all__` declaration). That means `from reasons import *` in `reasons_lib/__init__.py` re-exports not only the intended public names (`Justification`, `Node`, `Nogood`) but also whatever names happened to be imported into `reasons/__init__.py`, notably `dataclass` and `field` from line 2 (`from dataclasses import dataclass, field`). So `from reasons_lib import dataclass` currently "works" — an artifact of the wildcard shim, not an intentional API. When migrating, adding `__all__` to `reasons/__init__.py` would make the shim's intent explicit and prevent accidental leaks. This is also worth checking before removal because some downstream code may inadvertently rely on it.

## Topics to Explore

- [file] `reasons/__init__.py` — The real public API surface that the shim re-exports; confirm there is no `__all__` and that `Justification`, `Node`, `Nogood` are the intended public names.
- [file] `reasons/api.py` — The module referenced by `reasons_lib/api.py` at line 2; verify its exports match what downstream `reasons_lib.api` callers expected per `CHANGELOG.md:136`.
- [file] `pyproject.toml` — Line 31 (`packages = ["reasons", "reasons_lib"]`) is the packaging side of the shim; removal must be coordinated with the file deletion.
- [general] `external-reasons_lib-usage-audit` — Search PyPI download stats and public GitHub for `import reasons_lib` to decide whether the deprecation step can be skipped or is required.
- [general] `deprecation-policy` — Whether this project generally emits `DeprecationWarning` before removing public names; neither shim does today, so this establishes the norm to follow.

## Beliefs

- `reasons-lib-is-a-shim` — The `reasons_lib` package contains only wildcard re-exports of `reasons`, not independent implementations.
- `reasons_lib-package-is-packaged` — `pyproject.toml` line 31 installs both `reasons` and `reasons_lib` as top-level packages, so `pip install ftl-reasons` ships the legacy alias.
- `reasons_lib-has-no-internal-python-consumers` — No Python source in the repository imports `reasons_lib`; the only remaining references are in `CHANGELOG.md` and `CLAUDE.md`.
- `reasons_lib-shims-emit-no-deprecation-warning` — Neither `reasons_lib/__init__.py` nor `reasons_lib/api.py` contains a `DeprecationWarning`, so external users receive no migration signal.
- `reasons-lib-wildcard-leaks-dataclass-and-field` — Because `reasons/__init__.py` has no `__all__`, `from reasons_lib import dataclass` currently resolves to `dataclasses.dataclass` via the shim.
