---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Why `[project.scripts]` in `pyproject.toml` cannot act as a plugin registry, unlike `[project.entry-points]`

## Why `[project.scripts]` is not a plugin registry

`pyproject.toml:26-28` declares:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

That table is a one-level mapping from **executable command name** to **callable target**. Under PEP 621 / setuptools, `[project.scripts]` is packaging sugar for the fixed entry-point group `console_scripts`. It is intended to produce installed CLI commands, not an application-defined plugin namespace.

By contrast, `[project.entry-points]` is a table of arbitrary entry-point **groups**:

```toml
[project.entry-points."reasons.plugins"]
some_plugin = "some_package.module:Plugin"
```

That form lets a package declare entries under an application-specific group such as `reasons.plugins`, and lets the application discover them with `importlib.metadata.entry_points(group="reasons.plugins")`.

So `[project.scripts]` cannot act as a plugin registry because:

1. It only accepts command-name → callable entries, not group-name → plugin-name → callable entries.
2. It maps to the global `console_scripts` group, not a custom plugin group.
3. Its values here are CLI entry points, `reasons.cli:main` and `reasons.mcp_server:main`, not plugin implementations. Those `main()` functions are defined at `reasons/cli.py:3390` and `reasons/mcp_server.py:592`.
4. The codebase does not discover entry points at all: `find_entry_point_usage` found zero matches for `entry_points`, `entry-points`, or `console_scripts`.
5. The only `importlib.metadata` usage is `version`, imported in `reasons/metadata.py:17` and `reasons/cli.py:13`, not `entry_points(...)`.

Technically, installed metadata for `[project.scripts]` can be queried via `importlib.metadata.entry_points(group="console_scripts")`, but that is a registry of every installed executable in the environment, including unrelated tools. It is not namespaced to this application and does not establish a plugin contract.

The plugin/registry-looking hits in the codebase are unrelated runtime or domain registries, e.g. `reasons/pubsub.py:51` registers callbacks, `reasons/api.py:1966` mentions a beliefs-file registry, and `tests/conftest.py:36` accesses pytest’s plugin manager. None of these use package entry points.

The source observations are sufficient to establish the issue. The only thing not shown is the built wheel’s `entry_points.txt`, but standard setuptools/PEP 621 behavior is that `[project.scripts]` becomes `console_scripts`, while custom plugin groups must come from `[project.entry-points."<group>"]`.

## Topics to Explore

- [file] `pyproject.toml` — Shows the current `[project.scripts]` table and confirms there is no `[project.entry-points]` section.
- [function] `reasons/cli.py:main` — The callable behind the `reasons` console script; inspect why it is a CLI entry point rather than a plugin interface.
- [function] `reasons/mcp_server.py:main` — The callable behind `reasons-mcp`; compare MCP command startup with entry-point plugin discovery.
- [general] `importlib.metadata.entry_points` — The API needed to discover custom plugin groups such as `reasons.plugins`.
- [file] `reasons/pubsub.py` — Contains a runtime callback registry that is distinct from packaging-level entry-point registries.

## Beliefs

- `project-scripts-defines-console-commands` — `pyproject.toml:26-28` maps `reasons` and `reasons-mcp` to `reasons.cli:main` and `reasons.mcp_server:main`.
- `project-entry-points-absent` — The 35-line `pyproject.toml` contains `[project.scripts]` but no `[project.entry-points]` table.
- `codebase-lacks-entry-point-discovery` — The codebase has zero matches for `entry_points`, `entry-points`, or `console_scripts`.
- `importlib-metadata-used-only-for-version` — `importlib.metadata` is imported only as `version` in `reasons/metadata.py:17` and `reasons/cli.py:13`.
- `script-targets-are-main-functions` — The `reasons` and `reasons-mcp` targets resolve to `def main()` at `reasons/cli.py:3390` and `reasons/mcp_server.py:592`.
