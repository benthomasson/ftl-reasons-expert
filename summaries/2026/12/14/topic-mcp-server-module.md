---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: `reasons/mcp_server.py` is referenced by `pyproject.toml` line 28 but missing from the CLAUDE.md structure block, so the doc tree is incomplete

# Why `reasons/mcp_server.py` Is Missing from the CLAUDE.md Tree

## The discrepancy in one sentence

`pyproject.toml` ships `reasons.mcp_server` as a **public console entry point**, but `CLAUDE.md`'s "Project Structure" tree never lists the file, so a reader of the doc would not know the package even has an MCP server.

## Evidence the module is part of the shipped surface

### 1. `pyproject.toml` `[project.scripts]`

The entry point at the line you flagged is what makes `reasons.mcp_server` publicly callable:

```toml
[project.scripts]
reasons      = "reasons.cli:main"
reasons-mcp  = "reasons.mcp_server:main"   # <- line in question
```

This is not an internal helper. When someone runs `reasons-mcp` (or `uv run reasons-mcp`), Python imports `reasons.mcp_server` and calls its `main`. The file must exist and export `main` for the package to install cleanly.

### 2. `pyproject.toml` `[project.optional-dependencies]`

The MCP server has its own optional-dependency group, confirming this is a supported feature rather than incidental code:

```toml
mcp = ["mcp>=1.0"]
```

`reasons/mcp_server.py` validates the install at import time:

```python
try:
    from mcp.server.fastmcp import FastMCP
except ImportError:
    raise ImportError(
        "The 'mcp' package is required for the MCP server. "
        "Install with: pip install 'ftl-reasons[mcp]'"
    )
```

So `pyproject.toml` advertises the extra *and* the module raises a self-documenting error tied to that extra.

### 3. The file is substantial, not a stub

Per the observations, `reasons/mcp_server.py` is **600 lines** and defines a real `FastMCP("reasons")` server with:

- **Tier 1 (core)** tools: `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`
- **Tier 2 (reasoning)** tools: `what_if` (and more from the "--- Tier 2: Reasoning ---" section at line ~168)
- A DB-discovery layer: `_find_db()` (checks `REASONS_DB`, walks up from `os.getcwd()` looking for `reasons.db`, falls back to `api.DEFAULT_DB`) and `_get_db()` (lazy cache in the module-global `_db`).

Every tool delegates to `from reasons import api` — so `mcp_server.py` is a thin protocol adapter over the same functional API used by the CLI.

### 4. Other code already knows about it

- `reasons_lib/mcp_server.py` lines 1–2 is a backwards-compat shim:
  ```python
  """Backwards-compatibility shim — use ``from reasons.mcp_server`` instead."""
  from reasons.mcp_server import *  # noqa: F401,F403
  ```
  So MCP is prominent enough that the legacy `reasons_lib` namespace needs a mirror.
- `reasons/ask.py` has `mcp_servers` plumbing at lines 350–486 (`_build_tools_section`, `_build_mcp_instructions`, `ask(..., mcp_servers=...)`).
- `reasons/cli.py` lines 1553–1577 constructs `mcp_servers` bridges and passes them into `ask`.
- `tests/test_mcp_server.py` is **641 lines** covering `_find_db`, `_get_db`, and each tool; `tests/test_ask_mcp.py` covers the bridge layer.

In other words, MCP appears in packaging, imports, CLI bridging, and two test files — the only place it's missing is `CLAUDE.md`.

## What `CLAUDE.md` actually says

The "Project Structure" block starts at line 24 (`reasons/`) and ends at line 53. Under `reasons/` it enumerates:

| Line in CLAUDE.md | File listed   |
|-------------------|---------------|
| 25 | `__init__.py` |
| 26 | `network.py` |
| 27 | `api.py` |
| 28 | `storage.py` |
| 29 | `cli.py` |
| 30 | `import_beliefs.py` |
| 31 | `export_markdown.py` |
| 32 | `check_stale.py` |
| 33 | `merkle.py` |
| 34 | `compact.py` |

There is no entry for `mcp_server.py` between `merkle.py` (line 33) and `compact.py` (line 34), and none after `compact.py` before the `reasons_lib/` header at line 35. The `reasons_lib/` block itself is a one-liner ("backwards-compat shim — re-exports from reasons/"), so the shim `reasons_lib/mcp_server.py` is also not visible.

Three secondary doc gaps compound the omission:

1. **Commands section** (`CLAUDE.md` lines ~55–82) lists ~20 `uv run reasons …` invocations but **never mentions `uv run reasons-mcp`**, even though `[project.scripts]` exposes it.
2. **Test inventory** in the structure block enumerates `test_network.py` → `test_compact.py` but omits `test_mcp_server.py` and `test_ask_mcp.py`.
3. **"211 tests covering all features"** in the Running Tests section predates (or simply ignores) the 641-line MCP test file, so the count is likely stale.

## Root cause

The `CLAUDE.md` structure block appears to have been written from an earlier snapshot of `pyproject.toml` and never updated when `mcp_server.py` was added alongside the `reasons-mcp` entry point and the `mcp` extra. The package-level configuration (pyproject line 28) and the actual file tree are in sync; the narrative doc is the stale artifact.

## What the observations do *not* establish

- The exact line number: recounting the returned pyproject content puts `reasons-mcp` at **line 27** if the first line is `requires = ["setuptools>=68.0"]`, not 28 — the discrepancy may be a leading comment or blank line not returned by the observation. Either way, it's the `reasons-mcp` entry.
- Whether `pyproject.toml` has any other post-line-34 content that affects packaging (35 total lines, only 34 returned).
- Whether `CLAUDE.md` mentions MCP anywhere outside the structure block — the `mcp_server|reasons/|reasons_lib/` search returned only the two structural lines, so it appears not to.
- The current actual test count (only the claim "211" is visible).

## Topics to Explore

- [file] `reasons/mcp_server.py` — The 600-line FastMCP adapter; read the Tier 1 / Tier 2 tool split and the `_find_db`/`_get_db` discovery layer that mirrors CLI behavior
- [file] `pyproject.toml` — `[project.scripts]` (`reasons-mcp`) and `[project.optional-dependencies].mcp` define the public packaging surface the doc must describe
- [file] `tests/test_mcp_server.py` — 641 lines of coverage for `_find_db` env-var/walk-up/default, `_get_db` lazy cache, and each registered tool
- [file] `reasons_lib/mcp_server.py` — One-line backwards-compat shim showing MCP is part of the legacy namespace contract too
- [function] `reasons/mcp_server.py:_find_db` — Implements the three-tier DB resolution (`REASONS_DB` → walk-up `reasons.db` → `api.DEFAULT_DB`) that the doc tree fails to mention

## Beliefs

- `pyproject-declares-reasons-mcp-entry-point` — `[project.scripts]` in `pyproject.toml` defines `reasons-mcp = "reasons.mcp_server:main"`, making the MCP server a shipped console command.
- `mcp-is-optional-dependency` — `[project.optional-dependencies].mcp = ["mcp>=1.0"]` gates the server, and `reasons/mcp_server.py` raises an `ImportError` with the matching `ftl-reasons[mcp]` install hint when the package is absent.
- `mcp-server-uses-fastmcp` — `reasons/mcp_server.py` creates `FastMCP("reasons")` and registers tools (`search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`) that delegate to `reasons.api`.
- `mcp-db-discovery-matches-cli` — `_find_db()` honors `REASONS_DB`, then walks up from `os.getcwd()` for `reasons.db`, then falls back to `api.DEFAULT_DB`; `_get_db()` memoizes the result in module-global `_db`.
- `reasons-lib-reexports-mcp-server` — `reasons_lib/mcp_server.py` re-exports `from reasons.mcp_server import *` so the legacy `reasons_lib` namespace still resolves MCP symbols.
- `claude-md-structure-omits-mcp-server` — The `CLAUDE.md` "Project Structure" tree lists ten `reasons/` modules but not `mcp_server.py`, and its Commands block omits `uv run reasons-mcp`, even though both appear in `pyproject.toml`.
