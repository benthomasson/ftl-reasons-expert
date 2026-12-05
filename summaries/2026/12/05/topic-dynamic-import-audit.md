---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Broaden the search beyond literal `reasons_lib` strings to catch computed import names or plugin loaders.

## Explanation

### The original query was too narrow

A literal grep for `reasons_lib` finds only **4 matches**, all in non-executable files:

- `CHANGELOG.md:136` — prose
- `CLAUDE.md:24` — prose ("also aliased as `reasons_lib` for backwards compat")
- `CLAUDE.md:35` — prose ("backwards-compat shim")
- `pyproject.toml:31` — `packages = ["reasons", "reasons_lib"]`

Notably, **no Python source file contains the string `reasons_lib`**. That suggests the alias is only reachable via (a) the package declaration and (b) the shim file itself. To confirm the alias isn't being constructed at runtime, the search must be broadened in three directions.

### 1. Dynamic-import mechanisms

The pattern `import_module|__import__|importlib|pkgutil|entry_points|load_plugin|loader|sys.modules` returns **5 matches**, none of which touch `reasons_lib`:

- `reasons/metadata.py:17` — `from importlib.metadata import version` (package version lookup only)
- `reasons/cli.py:13` — `from importlib.metadata import version as _pkg_version` (used at `reasons/cli.py:3204` for `--version`)
- `tests/test_pg_dispatch.py:43,59,85` — `__import__("os").environ` — a test convenience, not a module discovery mechanism

Critically, there is **no** `importlib.import_module(...)`, `pkgutil.iter_modules(...)`, `sys.modules` scan, or `__import__` call whose argument contains `"reasons"`. So no code path computes a module name that could resolve to `reasons_lib`.

### 2. Plugin-loader patterns

The pattern `plugin|Plugin|entry_point|load_entry_point` returns **zero matches**. There is no plugin registry, no `[project.entry-points]` group, no loader hooks. The project only uses `[project.scripts]` in `pyproject.toml`:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

`[project.scripts]` creates console-script shims from literal `module:function` strings; it does **not** register entry-point groups that a plugin loader could query. So even the "plugin" surface that could theoretically load `reasons_lib` doesn't exist.

### 3. Computed module names

The 712 hits on `reasons\.|reasons_|f["'].*reasons|format\(.*reasons` are almost entirely false positives:

- Filenames and defaults: `reasons.db` (e.g., `reasons/ask.py:383`, `reasons/cli.py:3205`)
- CLI command strings: `reasons add-justification …` (`reasons/cli.py:136`, `reasons/cli.py:2690`)
- Package metadata: `f"ftl-reasons/{v}"` (`reasons/metadata.py:21`), `_pkg_version('ftl-reasons')` (`reasons/cli.py:3204`)
- Docstrings and comments (`reasons/cli.py:3`, `reasons/export_markdown.py:33`)

The only *actual* module imports referencing `reasons.*` are literal, not computed:

- `reasons/pg.py:943` — `from reasons.api import _STOP_WORDS`
- `reasons/pg.py:1324` — `from reasons.api import _TOPIC_STOP_WORDS`

None of them are `f"reasons.{name}"` or `import_module(...)`. So there's no injection point where an attacker (or a misconfigured env var) could redirect `reasons_lib` to a different module.

### What the shim actually is

`reasons_lib/__init__.py` is a three-line static shim:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

`reasons/__init__.py` (59 lines) defines only the dataclasses `Justification`, `Node`, and `Nogood` — it does **not** import submodules like `reasons.api` or `reasons.cli`. Consequence: the shim exposes only those three names. `import reasons_lib; reasons_lib.api` raises `AttributeError`, not `ModuleNotFoundError`, because `from reasons import *` never imports `reasons.api`. The backwards-compat promise therefore only covers the dataclass surface, not the CLI/API subpackages — a behavior worth flagging to any consumer relying on `reasons_lib.api`.

### Conclusion

Broadening the search adds **no additional coverage** — it confirms the absence of the mechanisms the narrow search couldn't see. `reasons_lib` is:

1. Declared as a package in `pyproject.toml:31` (literal), and
2. Backed by a static star-import shim in `reasons_lib/__init__.py:2` (literal).

There are no computed imports and no plugin loaders, so the literal search did not miss a dynamic path. The absence of `[project.entry-points]` groups and the absence of `importlib.import_module`/`pkgutil` usage are the two negative findings that justify the "no hidden loader" conclusion.

If you wanted to extend this check later, the highest-value follow-ups would be (a) any future `[project.entry-points]` block in `pyproject.toml`, (b) any `importlib.import_module` added to `reasons/cli.py` or `reasons/mcp_server.py`, and (c) any future `sys.modules` mutation.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The 3-line shim; verify exactly which names `from reasons import *` actually re-exports given `reasons/__init__.py`'s contents
- [file] `reasons/__init__.py` — Only dataclasses are defined; note the absence of `reasons.api` / `reasons.cli` imports, which bounds the shim's surface
- [general] `project-scripts-vs-project-entry-points` — Why `[project.scripts]` in `pyproject.toml` cannot act as a plugin registry, unlike `[project.entry-points]`
- [general] `reasons-lib-backwards-compat-consumers` — Search downstream repos for `import reasons_lib` to see whether any caller depends on `reasons_lib.api` (which the shim does not provide)
- [file] `tests/test_pg_dispatch.py` — The `__import__("os")` usages that the dynamic-import search flagged; confirm they are test-only env manipulation, not a loader

## Beliefs

- `reasons-lib-is-declared-only-in-pyproject` — The string `reasons_lib` appears in no Python source file; its only executable declaration is `packages = ["reasons", "reasons_lib"]` in `pyproject.toml:31`
- `reasons-lib-shim-is-static` — `reasons_lib/__init__.py` performs a literal `from reasons import *` with no computed module name or `importlib` call
- `no-plugin-loader-exists` — The codebase contains zero matches for `plugin|Plugin|entry_point|load_entry_point`, and `pyproject.toml` defines no `[project.entry-points]` groups
- `no-computed-reasons-imports` — No `importlib.import_module`, `pkgutil.iter_modules`, or `__import__` call in the codebase produces a `reasons*` module name; all `reasons.*` imports (e.g., `reasons/pg.py:943`, `reasons/pg.py:1324`) are literal
- `reasons-lib-shim-exposes-limited-surface` — Because `reasons/__init__.py` only defines `Justification`, `Node`, and `Nogood`, the shim re-exports those three names but not submodules such as `reasons.api`
