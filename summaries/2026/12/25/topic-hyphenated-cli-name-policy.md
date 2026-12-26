---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Clarify whether underscore modules should be checked as bare hyphenated names or as prefixed CLI entry points such as `reasons-mcp`.

# Short Answer

Underscore modules in this repo are reachable from the command line **only through prefixed, hyphenated entry points declared in `pyproject.toml`** — never as bare hyphenated names, and never via the underscore spelling itself. For the underscore module `reasons.mcp_server`, the CLI surface is exactly one name: **`reasons-mcp`**. There is no `mcp-server`, no `reasons_mcp`, and no code that references either string.

## Two Namespaces, One Declared Mapping

The ambiguity arises because the module and its command live in different namespaces with different spelling rules:

| Namespace | Name | Declared where |
|---|---|---|
| Python module | `reasons.mcp_server` (dot + underscore) | `reasons/mcp_server.py`, via `[tool.setuptools] packages` |
| Console script | `reasons-mcp` (hyphenated, prefixed) | `[project.scripts]` in `pyproject.toml` (lines ~26–28) |
| Legacy module | `reasons_lib.mcp_server` (shim) | `reasons_lib/mcp_server.py:1-2` |

The authoritative mapping (`pyproject.toml`, `[project.scripts]` block):

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

Note the asymmetry: the entry-point *name* uses a **hyphen**; its *target* uses a **dotted path with an underscored module**. Critically, this mapping is **declared, not derivable by string substitution**. `reasons/ask.py` exists as a module but has no `reasons-ask` entry point — it's surfaced as the `ask` subcommand inside `reasons` (see `reasons/cli.py:1553-1577`). So any check for a module's CLI name must read packaging metadata, not transform the module name.

## Why Prefixed, Not Bare

Console scripts install into a flat global bin directory. A bare `mcp-server` would collide with the broader MCP ecosystem, where many packages already ship `mcp-server-*` commands. This project namespaces under its CLI brand instead: `reasons`, `reasons-mcp`. The grep evidence confirms no bare name was ever established:

- **`reasons-mcp|reasons_mcp` in code: 0 matches.** Neither the hyphenated entry-point name nor an underscore-joined `reasons_mcp` appears in any Python source. (Note: `pyproject.toml` line ~27 *does* contain `reasons-mcp`, so this grep evidently covered only `.py` files — packaging metadata isn't "code" to the search tool. That's consistent, not contradictory.)
- **`reasons-mcp|mcp-server` in docs: 0 matches.** The docs never document the invocation — a documentation gap, but also confirmation that no alternate bare name exists.

## The Module Side: Canonical Path + Deprecated Shim

`reasons_lib/mcp_server.py:1-2` is explicit about which path is canonical:

```python
"""Backwards-compatibility shim — use ``from reasons.mcp_server`` instead."""
from reasons.mcp_server import *  # noqa: F401,F403
```

Tests treat the **module**, not the script, as the interface: `tests/test_mcp_server.py:12` does `from reasons import mcp_server` and pokes `_find_db`/`_get_db` (lines 23–63); `tests/test_cli.py`'s `run_cli` (line ~18) builds `argv = ["reasons"]` and calls `reasons.cli.main()` in-process. **The installed script names are never exercised by the test suite** — a renamed or broken entry point would not fail any test.

## Naming Trap: `mcp_servers` ≠ `reasons-mcp`

About half the `mcp_server` grep hits (`reasons/cli.py:1553-1577`, `reasons/ask.py:365-501`, `tests/test_ask_mcp.py:188/218/241`) refer to a **different concept**: `mcp_servers` is the list of *external* MCP server bridges (`McpBridge` instances) that the `ask` command connects to for extra tools. It has nothing to do with this project's own MCP server. If your check greps loosely for "mcp", you'll hit both — keep them separate.

## What a Correct Check Looks Like

- **Importability:** `importlib.util.find_spec("reasons.mcp_server")` — canonical. `reasons_lib.mcp_server` also resolves but is deprecated.
- **CLI availability:** `shutil.which("reasons-mcp")`, or better, derive it from metadata via `importlib.metadata.entry_points(group="console_scripts")` and match `name == "reasons-mcp"`, `value == "reasons.mcp_server:main"`.
- **Do not check** `mcp-server` (doesn't exist in any namespace) or `reasons_mcp` (doesn't exist).
- **Dependency caveat:** the entry point installs unconditionally, but the module needs the optional `mcp` extra (`[project.optional-dependencies] mcp = ["mcp>=1.0"]`, `pyproject.toml` line ~19). A script present on PATH can still die with `ImportError` at launch — a robust check verifies the `mcp` import too.

## Gaps in the Observations

1. **`reasons/mcp_server.py` was never read.** We haven't seen its `main()` — unknown transport, args, or whether it self-references its command name.
2. **The entry-point-resolution grep is contradicted by the file read.** `find_entry_point_resolution_code` (`entry_points|console_scripts|importlib.metadata`) returned 0 matches, yet `reasons/cli.py` line ~13 visibly contains `from importlib.metadata import version as _pkg_version`. That negative result is unreliable. The visible use is only version reporting, so entry-point *enumeration* code probably doesn't exist — but it's unproven.
3. **The `mcp_server` grep is truncated** — 139 total matches, only ~31 shown, and `cli.py` is 4468 lines with only the first 200 read. A `serve`-style subcommand importing `reasons.mcp_server` directly could exist further down; that would be a third invocation path (though `reasons-mcp` remains the metadata-declared one).
4. **Doc search scope is opaque** — we don't know which files "docs" covered, so "the README never mentions `reasons-mcp`" is plausible but unconfirmed.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read `main()`, `_find_db()`, and `_get_db()` to see how the `reasons-mcp` entry point actually launches (transport, args, DB discovery) and whether it ever references its own command name.
- [function] `reasons/cli.py:main` — Only lines 0–200 of 4468 were read; confirm the full subparser registry and whether any subcommand imports `reasons.mcp_server` directly, which the truncated grep (139 matches, ~31 shown) can't rule out.
- [file] `pyproject.toml` — The single source of truth for entry-point names; note the `mcp` extra (`mcp>=1.0`) that the entry point silently depends on.
- [general] `mcp-bridge-vs-mcp-server` — Disentangle the external `McpBridge` list in `reasons/ask.py:ask` (line 400, `mcp_servers` param) from this project's own `reasons-mcp` server; this naming collision is the most likely origin of the original confusion.
- [diff] `reasons_lib/mcp_server.py` — Trace when the `reasons`/`reasons_lib` split introduced the shim, to learn which import paths external clients may still pin.

## Beliefs

- `reasons-mcp-maps-to-mcp-server-main` — `pyproject.toml`'s `[project.scripts]` declares exactly two console scripts — `reasons` → `reasons.cli:main` and `reasons-mcp` → `reasons.mcp_server:main` — and no entry point targets any other MCP callable.
- `no-bare-hyphenated-mcp-command-exists` — Neither `mcp-server` nor `reasons_mcp` appears in any code file or searched doc; `reasons-mcp` is the only CLI name for the MCP server, and it exists solely in packaging metadata.
- `reasons-lib-mcp-server-shims-reasons-mcp-server` — `reasons_lib/mcp_server.py:1-2` re-exports `reasons.mcp_server` purely for backwards compatibility, making `reasons.mcp_server` the canonical import path.
- `ask-mcp-servers-are-external-bridges` — The `mcp_servers` values in `reasons/cli.py` (~line 1553) and `reasons/ask.py:ask` (line 400) are external `McpBridge` instances for the `ask` command, unrelated to this project's own `reasons-mcp` server.
- `reasons-mcp-requires-mcp-extra` — The `reasons-mcp` script is installed with the base package but `reasons.mcp_server` depends on the optional `mcp` extra (`mcp>=1.0`), so the script's presence on PATH does not guarantee it can run.
