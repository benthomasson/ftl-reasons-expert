---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Search for `importlib`, `__import__`, or lazy import patterns that could make a static module registration list incomplete.

## Searching for dynamic imports and lazy loading

### Executive summary

**No production code in this repository uses `importlib.import_module`, `pkgutil.walk_packages`, `iter_modules`, module-level `__getattr__` lazy loading, or `importlib.metadata.entry_points` to build a registration list.** Every match of the requested pattern in the codebase is either a false positive (version lookup, test helper) or a vocabulary collision with the domain term "registry" (belief/repo registries, not Python module registries). The consequence: a static registration list (MCP tools, CLI subcommands) can be considered reliable *for the code we can see* — the only residual risk is that `reasons/cli.py` is 4468 lines and we only have the first 250, so the actual subcommand map is not in the excerpt.

### What the `importlib` / `__import__` matches actually are

| File:Line | Text | Verdict |
|---|---|---|
| `reasons/metadata.py:17` | `from importlib.metadata import version` | Reads the installed version string. Does not load user modules. |
| `reasons/cli.py:13` | `from importlib.metadata import version as _pkg_version` | Same `--version` lookup. Does not load user modules. |
| `tests/test_pg_dispatch.py:43, 59, 85` | `__import__("os").environ.items()` | Test-only; used to copy `os.environ` into a subprocess env dict. Not a registration path. |

Notably absent from the matches: `import_module`, `pkgutil`, `walk_packages`, `iter_modules`. Those would be the actual red flags for "a module registered somewhere by filesystem discovery," and none are present.

### What looks like registration but isn't dynamic

The `lazy_import_and_registry_patterns` list is dominated by domain vocabulary, not import machinery:

- `reasons/import_agent.py:32,35` — "re-register dependents"; this is TMS graph bookkeeping.
- `reasons/import_beliefs.py:209-211` — "registry" means a `beliefs.md` file imported into the network.
- `reasons/pg.py:1062` — "registered repos" is a Postgres-backed table of repositories.
- `reasons/pubsub.py:51` — callbacks registered on an in-process pub/sub bus, not modules.

The one test whose name could be mistaken for lazy-loading machinery is `tests/test_mcp_server.py:56` (`test_lazy_discovery`), but it is a test of the MCP server, not a lazy loader used by the server.

### Where static registration actually lives

**1. MCP tools — decorator registration at import time.**
`reasons/mcp_server.py` (600 lines total) defines a module-level `mcp = FastMCP("reasons")` and every tool is decorated with `@mcp.tool()` (e.g. `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, ...). `FastMCP` collects these at class-body evaluation time, so the set of tools is exactly the set of decorated functions in the module. There is no `importlib`-driven discovery of a `tools/` package — if there were, `@mcp.tool()` side-effects would only fire when each tool module was imported, and a lazy import would silently drop it from the registry. That pattern is *not* present.

**2. CLI subcommands — explicit `add_parser` calls.**
The first 250 lines of `reasons/cli.py` show `cmd_init`, `cmd_add`, `cmd_add_justification`, `cmd_remove_justification`, `cmd_retract`, `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope`, etc. — all hand-written functions. The actual argparse wiring is further down (`sub.add_parser("repos", ...)` at line 3631, `sub.add_parser("import-beliefs", ...)` at line 3786). Because these are literal calls, a `SUBCOMMANDS`/`COMMAND_MAP` dict, if present, would be hand-maintained. There is no `iter_modules` or entry-point scan that would make it incomplete — but a hand-maintained map *can drift* if a `cmd_*` is added but never added to the parser. That's a correctness risk, not a dynamic-import risk.

**3. Backwards-compat shims use `import *`, not dynamic import.**
`reasons_lib/__init__.py`, `reasons_lib/cli.py`, and `reasons_lib/mcp_server.py` are each 3 lines: `from reasons[.X] import *`. This means "completeness" of what `reasons_lib` re-exports is governed by `reasons/__init__.py`'s `__all__` (if any) and Python's default rule of skipping underscore-prefixed names. That's a `__all__` concern, not a lazy-import concern. In particular, `reasons_lib.mcp_server` re-imports everything from `reasons.mcp_server`, which re-executes `@mcp.tool()` decorators on the imported functions — again static.

**4. The only literal static registry found is `MODEL_COMMANDS`.**
`reasons/llm.py:49` defines `MODEL_COMMANDS = { ... }` and it is consulted at `reasons/llm.py:181-195`. It is a plain dict literal; nothing adds to it at runtime.

**5. The only "lazy" pattern in production is `_get_db()`.**
`reasons/mcp_server.py:_get_db` memoizes the resolved database path in the module-global `_db`. This is per-process caching, not lazy module loading, and has no effect on which tools register.

### Residual risk and caveats

- We are missing `reasons/cli.py` lines 251–4468. If a `COMMAND_MAP` or `SUBCOMMANDS` dict exists there, its completeness depends on developer discipline (see the explicit `add_parser` calls at 3631 and 3786), not dynamic imports.
- We are missing `reasons/mcp_server.py` lines 251–600. Based on the visible portion, the pattern is uniform `@mcp.tool()` decorators, so verifying the tail only involves confirming no tool is registered via a loop over `dir()`/`inspect.getmembers`.
- `pyproject.toml` / `setup.cfg` is not in the observation set. `[project.entry-points]` would be the one install-time dynamic registration channel not yet checked; it would not show up in a Python source grep for `importlib|__import__`.

**Bottom line:** for the code visible, static extraction of MCP tools from `@mcp.tool()` decorators and CLI subcommands from `add_parser(...)` calls will be complete. Nothing in the codebase suggests a hidden dynamic import path that would silently register additional tools or commands.

## Topics to Explore

- [file] `reasons/cli.py` — Read lines ~3400–4468 to confirm whether the `cmd_*` → subparser wiring uses a static `COMMAND_MAP`/`SUBCOMMANDS` dict or literal `add_parser` calls, since this is the one place an "incomplete registration list" could realistically occur.
- [file] `reasons/mcp_server.py` — Inspect the remaining ~350 lines to verify every tool is decorated with `@mcp.tool()` and none are added via `inspect.getmembers` or `dir()` iteration.
- [file] `reasons/__init__.py` — Check for an explicit `__all__`; `reasons_lib/__init__.py` re-exports via `from reasons import *`, so an incomplete `__all__` would silently shrink the shim's surface.
- [file] `reasons/llm.py` — Inspect `MODEL_COMMANDS` at line 49 to confirm it is the sole registry for `--model` names and has no runtime extension path.
- [general] `entry-points-config` — Search `pyproject.toml` / `setup.cfg` for `[project.entry-points]` (e.g. `reasons.commands`, `mcp.tools`), which is a Python-source-invisible dynamic registration mechanism not covered by the grep.

## Beliefs

- `production-code-has-no-dynamic-module-loading` — The only `importlib` usage in `reasons/` is `importlib.metadata.version` (`reasons/metadata.py:17`, `reasons/cli.py:13`); no `import_module`, `pkgutil.walk_packages`, or `iter_modules` appears anywhere in production code.
- `dunder-import-calls-are-test-only` — The three `__import__("os")` calls in `tests/test_pg_dispatch.py` (lines 43, 59, 85) exist solely to read `os.environ` inside subprocess-test setup, not to load registrable modules.
- `mcp-tools-register-via-import-time-decorators` — Every MCP tool in `reasons/mcp_server.py` is registered by an `@mcp.tool()` decorator that fires at module import; there is no runtime discovery, so the tool list equals the set of decorated functions in that one file.
- `cli-subcommands-are-registered-by-explicit-add-parser` — CLI subcommands are wired with literal `sub.add_parser(...)` calls (e.g. line 3631 for `repos`, line 3786 for `import-beliefs`), not by importing a `commands/` package.
- `reasons-lib-shims-use-star-import` — `reasons_lib/__init__.py`, `reasons_lib/cli.py`, and `reasons_lib/mcp_server.py` are 3-line `from reasons.X import *` shims, so their completeness is governed by `reasons.*.__all__`, not by dynamic import.
