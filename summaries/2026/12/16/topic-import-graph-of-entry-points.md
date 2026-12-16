---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Map `reasons.cli:main` and `reasons.mcp_server:main` transitive imports to confirm heavy deps are deferred to entry-point invocation.

## Import map

The entry points are declared in `pyproject.toml:27-28`:

| Console script | Entry point target | Module imported on invocation |
|---|---|---|
| `reasons` | `reasons.cli:main` | `reasons.cli` |
| `reasons-mcp` | `reasons.mcp_server:main` | `reasons.mcp_server` |

### `reasons.cli`

From `reasons/cli.py:1-120` and the direct import list:

```text
reasons.cli
├── argparse
├── json
├── os
├── sys
├── pathlib.Path
├── importlib.metadata.version as _pkg_version
└── .api
```

There is **no observed import of `mcp`, `mcp.server.fastmcp`, or `reasons.mcp_server`** from `reasons/cli.py`. So invoking the normal `reasons` CLI does not pull in the MCP server module through direct imports.

### `reasons.mcp_server`

From `reasons/mcp_server.py:1-120` and the direct import list:

```text
reasons.mcp_server
├── json
├── os
├── mcp.server.fastmcp.FastMCP   [guarded top-level import]
├── reasons.api
└── mcp = FastMCP("reasons")     [module-level instantiation]
```

The `mcp.server.fastmcp` import is at module top level, inside a `try/except ImportError` that raises a user-facing install hint. `FastMCP("reasons")` is also created at module scope. That means the MCP dependency is loaded when `reasons.mcp_server` is imported, which happens when the `reasons-mcp` console script is invoked. It is **not** deferred into the body of `main()`; it happens before `main()` can run.

### Shared dependency: `reasons.api`

Both entry-point modules import the internal `api` module:

- `reasons/cli.py`: relative import `.api`
- `reasons/mcp_server.py`: `from reasons import api`

So `reasons.api` is a shared module-import dependency for both entry points. Any heavy imports inside `reasons/api.py` would be loaded during entry-point module import unless `api.py` itself performs lazy imports internally.

## Deferral conclusion

What can be confirmed from the observations:

1. The heavy/optional MCP dependency is isolated to `reasons.mcp_server`, which is only referenced by the `reasons-mcp` entry point in `pyproject.toml:28`.
2. The normal `reasons` CLI entry point (`pyproject.toml:27`) imports `reasons.cli`, whose observed top-level imports are standard library plus `.api`; it does not import the MCP server.
3. Therefore, the `mcp` dependency is deferred to invocation of the `reasons-mcp` console script rather than being required for the standard `reasons` CLI.

However, the observations are **not sufficient to confirm the full transitive import graph**:

- `reasons/api.py` imports are not provided, so heavy backend/database dependencies inside `api` cannot be ruled out.
- `reasons/__init__.py` is not provided, so it is unknown whether importing `reasons` eagerly imports `api`, `cli`, or `mcp_server`.
- The search for `def main` returned **0 matches** in both `reasons/cli.py` and `reasons/mcp_server.py`, despite `pyproject.toml:27-28` pointing to `main`. This means the actual `main` definitions were not observed, so any imports or lazy work inside `main()` cannot be mapped.

The key nuance: in Python console-script packaging, module-level imports in the entry-point module are executed when the console script is invoked, before `main()` is called. So the MCP import is deferred to `reasons-mcp` invocation, but it is not deferred to the `main()` function body.

## Topics to Explore

- [file] `reasons/api.py` — Needed to complete the transitive import map and determine whether database/backend dependencies are lazy or eager.
- [function] `reasons/cli.py:main` — Entry point referenced by `pyproject.toml:27`; inspect why the `def main` search returned zero matches and what imports it performs.
- [function] `reasons/mcp_server.py:main` — Entry point referenced by `pyproject.toml:28`; confirm whether it adds additional lazy imports beyond the module-level `FastMCP` setup.
- [file] `reasons/__init__.py` — Confirms whether importing the `reasons` package eagerly imports `api`, `cli`, or `mcp_server`.
- [general] `optional-dependency-boundaries` — Verify packaging extras and import-error behavior for the `mcp` optional dependency.

## Beliefs

- `reasons-cli-entry-point-maps-to-reasons-cli-main` — `pyproject.toml:27` maps the `reasons` console script to `reasons.cli:main`.
- `reasons-mcp-entry-point-maps-to-reasons-mcp-server-main` — `pyproject.toml:28` maps the `reasons-mcp` console script to `reasons.mcp_server:main`.
- `cli-does-not-import-mcp-server` — `reasons/cli.py` directly imports standard-library modules plus `.api`, with no observed `mcp` or `reasons.mcp_server` import.
- `mcp-server-imports-fastmcp-at-module-top-level` — `reasons/mcp_server.py` imports `mcp.server.fastmcp.FastMCP` at module top level and instantiates `FastMCP("reasons")` there.
- `both-entry-point-modules-import-api` — `reasons.cli` imports `.api` and `reasons.mcp_server` imports `reasons.api`, making `reasons.api` a shared module-import dependency.
- `main-definitions-not-found-by-search` — The provided search for `def main` returned zero matches in both entry-point files, leaving the `main` bodies unverified.
