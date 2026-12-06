---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Enumeration strategy across `console_scripts`, `pytest11`, and `mcp.*` groups to find plugins importing `reasons_lib`.

## Enumeration Strategy

The observations show that the project does **not currently implement** entry-point enumeration for this purpose. Searches for `console_scripts`, `pytest11`, `entry_points`, and `reasons_lib` all return zero matches. `importlib.metadata` is used only for package version lookup in `reasons/metadata.py:17` and `reasons/cli.py:13`. So the strategy below is what would need to be added.

### 1. Enumerate the three entry-point group families

Use `importlib.metadata` to inspect installed distributions and select entry points whose group is:

- exactly `console_scripts`
- exactly `pytest11`
- any group starting with `mcp.`

A robust shape is:

```python
from importlib.metadata import distributions

def candidate_entry_points():
    for dist in distributions():
        for ep in dist.entry_points:
            if (
                ep.group == "console_scripts"
                or ep.group == "pytest11"
                or ep.group.startswith("mcp.")
            ):
                yield dist, ep
```

For Python versions where `entry_points()` is preferred, the equivalent is to select the known groups and filter `ep.group.startswith("mcp.")` manually, since wildcard group lookup is not portable.

### 2. Resolve each entry point to its target module

Entry point values look like `module:attr` or `module:attr [extra]`. Extract the module portion before importing anything:

```python
module_name = ep.value.split(":", 1)[0].split("[", 1)[0].strip()
```

Then determine whether that module, or the distribution containing it, imports `reasons_lib`.

### 3. Prefer static import scanning over `EntryPoint.load()`

Loading every entry point with `ep.load()` imports arbitrary plugin code and can cause side effects. A safer strategy is:

1. Resolve `module_name` with `importlib.util.find_spec(module_name)`.
2. Read the module source from `spec.origin`.
3. Parse it with `ast`.
4. Look for:
   - `import reasons_lib`
   - `import reasons_lib.something`
   - `from reasons_lib import ...`
   - `from reasons_lib.something import ...`

Example check:

```python
import ast
import importlib.util
from pathlib import Path

def imports_reasons_lib(module_name: str) -> bool:
    spec = importlib.util.find_spec(module_name)
    if not spec or not spec.origin:
        return False

    tree = ast.parse(Path(spec.origin).read_text())
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                if alias.name == "reasons_lib" or alias.name.startswith("reasons_lib."):
                    return True
        elif isinstance(node, ast.ImportFrom):
            mod = node.module or ""
            if mod == "reasons_lib" or mod.startswith("reasons_lib."):
                return True
    return False
```

If the plugin may import `reasons_lib` from a helper module rather than the entry-point target itself, scan the candidate distribution’s Python files, not only the entry-point module.

### 4. Group-specific observations

- **`console_scripts`**: `pyproject.toml` lines 25–27 declare `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"` under `[project.scripts]`. Setuptools maps this TOML table to the `console_scripts` entry-point group, so the literal string `console_scripts` does not appear in `pyproject.toml`. The zero search result for `console_scripts` is therefore expected and does not mean no console scripts exist.
- **`pytest11`**: No `pytest11` declaration appears in the observed `pyproject.toml` or source searches. If another installed distribution declares a `pytest11` entry point, the same target-module scan applies.
- **`mcp.*`**: The `mcp\.` search found runtime MCP library usage, not entry-point group declarations. For example, `reasons/mcp_client.py:15` imports `stdio_client`, `reasons/mcp_server.py:16` imports `FastMCP`, `reasons/mcp_server.py:57` begins a series of `@mcp.tool()` decorators, and `reasons/mcp_server.py:595` calls `mcp.run()`. These show that `reasons` contains an MCP server implementation, but they do not register `mcp.*` entry points. The MCP launcher here is the `reasons-mcp` console script at `pyproject.toml:27`.

### 5. What is missing from the observations

To fully validate the strategy, we would need the actual installed entry-point metadata, including all installed distributions and their `mcp.*` group names. We would also need to inspect `reasons/cli.py:main` and `reasons/mcp_server.py:main` to confirm whether either loads plugins dynamically.

## Topics to Explore

- [file] `pyproject.toml` — Confirms that `reasons` and `reasons-mcp` are declared via `[project.scripts]` and that no `pytest11` entry points are declared.
- [function] `reasons/cli.py:main` — The console-script target for `reasons`; inspect whether it performs any plugin discovery or imports `reasons_lib`.
- [function] `reasons/mcp_server.py:main` — The console-script target for `reasons-mcp`; inspect MCP startup and whether it imports or exposes `reasons_lib`.
- [general] `entry-point-enumeration-implementation` — Search the repository for any future or hidden use of `importlib.metadata.distributions()` or `entry_points()`.
- [general] `reasons_lib-import-graph` — Determine which modules import `reasons_lib` and whether plugins are expected to import it directly or transitively.

## Beliefs

- `console-scripts-are-declared-via-project-scripts` — `pyproject.toml` lines 25–27 declare `reasons` and `reasons-mcp` under `[project.scripts]`, which setuptools maps to the `console_scripts` entry-point group.
- `no-pytest11-group-is-declared` — The observed `pyproject.toml` and source searches contain no `pytest11` entry-point declaration.
- `mcp-usage-is-runtime-not-entry-point-registration` — `reasons/mcp_server.py:16` imports `FastMCP` and lines 57–582 use `@mcp.tool()`, but no `mcp.*` entry-point group declaration is observed.
- `entry-point-enumeration-is-not-implemented` — Searches for `entry_points`, `console_scripts`, and `pytest11` return zero matches, and `importlib.metadata` is used only for `version` at `reasons/metadata.py:17` and `reasons/cli.py:13`.
- `reasons-lib-import-scanning-is-not-implemented` — The search for `reasons_lib` returns zero matches, so no current code statically scans plugins for imports of `reasons_lib`.
