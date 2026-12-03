---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: The external source of `mcp.server.fastmcp.FastMCP` (typically `mcp/server/fastmcp/tools/base.py` and `utilities/func_metadata.py`) — this is where `inspect.signature`, pydantic model construction, and `model_json_schema()` actually run.

## Explanation

### What the observations cover — and what they don't

The observations show the **consumer** side of `FastMCP` in `reasons/mcp_server.py`, but **not the FastMCP source itself**. To fully narrate `inspect.signature` → `pydantic.create_model` → `model_json_schema()`, we would need to read the installed `mcp` package. Below is what the observations confirm, plus the standard MCP Python SDK behavior the reader's prompt references.

### 1. Import chain — `reasons/mcp_server.py:16`

```python
from mcp.server.fastmcp import FastMCP
```

This is a re-export. `FastMCP` is defined in `mcp/server/fastmcp/server.py` and re-exported by the package `__init__`. The import is wrapped in a `try/except ImportError` (`reasons/mcp_server.py:16-21`) because the `mcp` SDK is an **optional dependency** — `pyproject.toml` declares it only under `[project.optional-dependencies]` as `mcp = ["mcp>=1.0"]`. Installing `ftl-reasons` without `[mcp]` leaves `reasons.mcp_server` unimportable.

### 2. Server construction — `reasons/mcp_server.py:25`

```python
mcp = FastMCP("reasons")
```

At this line **no introspection happens**. `FastMCP.__init__` only stores the server name and allocates managers (including a `ToolManager`). The registry is empty until the decorators run.

### 3. Registration is eager, at decoration time — 28 `@mcp.tool()` calls

Every `@mcp.tool()` at lines 57, 74, 87, 100, 127, 145, … 582 invokes `FastMCP.tool()`, which returns a decorator. That decorator, applied to each function literal, calls `ToolManager.add_tool(fn, name=..., description=...)` in `mcp/server/fastmcp/tools/base.py`. Inside `add_tool`:

1. `func_metadata(fn)` is called from `mcp/server/fastmcp/utilities/func_metadata.py`.
2. `func_metadata` calls **`inspect.signature(fn)`**.
3. For each parameter, it reads the annotation + default and builds a pydantic model with **`pydantic.create_model(...)`** — stored as `FuncMetadata.arg_model`.
4. It constructs a `Tool` dataclass with `parameters = arg_model.model_json_schema()`.
5. The `Tool` is stored in `ToolManager._tools[name]`.

So the answer to "where does introspection actually run" is: **at module import time, synchronously inside the decorator**, not on the first `tools/call` request. The JSON Schema is computed once and cached on the `Tool`.

### 4. Why the type hints in `reasons/mcp_server.py` matter

Every tool signature is deliberately pydantic-compatible:

- **Primitives with defaults** — `search(query: str, output_format: str = "markdown", depth: int = 1, include_out: bool = False, limit: int = 0, offset: int = 0)` (`mcp_server.py:57`).
- **`list[str]`** — `nogood(node_ids: list[str])` (`mcp_server.py:203`), which becomes an array schema.
- **`list[str] | None = None`** — `propose_update(belief_ids: list[str] | None = None, ...)` (`mcp_server.py:267`) becomes an optional union with default `null`.

If any parameter lacked a type annotation or used a non-primitive class, `create_model` would fall back to `Any` (empty schema) or raise. The codebase avoids both by keeping every parameter a primitive, list, or `| None` union.

**Docstrings** also feed the schema: the first non-empty line becomes the tool description, and FastMCP typically lifts the `Args:` block into per-parameter `description` strings. That is why every tool has a numbered `Args:` section under the summary line.

### 5. What the resulting schema looks like

`arg_model.model_json_schema()` (Pydantic v2) emits, e.g. for `search`:

```json
{
  "type": "object",
  "properties": {
    "query":         {"title": "Query",         "type": "string"},
    "output_format": {"title": "Output Format", "type": "string", "default": "markdown"},
    "depth":         {"title": "Depth",         "type": "integer", "default": 1},
    ...
  },
  "required": ["query"]
}
```

This becomes the `inputSchema` of the tool in the MCP `tools/list` response; the client (e.g. Claude Code) uses it to build/validate `tools/call` arguments.

### 6. What the tests do — and don't — exercise

`tests/test_mcp_server.py` imports `reasons.mcp_server` and calls the underlying functions **directly** (`mcp_server.search("true")`, `mcp_server.show("premise-a")`, `mcp_server.propose_retract(...)`). That path **bypasses FastMCP entirely** — no schema is generated, no `ToolManager` is consulted. `pytest.importorskip("mcp")` at the top only ensures the SDK is installed; the tests then call the Python bodies. So the `inspect.signature` / `create_model` / `model_json_schema()` path is **uncovered** by the test suite.

### 7. What's missing from these observations

To nail down exact behavior — e.g., whether `arg_model` or `arguments_model` is the attribute name in the resolved version, whether `Context` parameters are special-cased, or whether the `Args:` section is parsed — we need:

- The actual source of `mcp/server/fastmcp/tools/base.py` and `mcp/server/fastmcp/utilities/func_metadata.py` from the **resolved** `mcp` installation.
- The concrete version number of `mcp` in the environment (only the `>=1.0` floor is visible from `pyproject.toml`).

Everything above about the internals is therefore inferred from the MCP SDK's standard architecture; everything about `reasons/mcp_server.py` (import chain, 28 decorators, signature shapes, test bypass) is directly observable.

## Topics to Explore

- [file] `mcp/server/fastmcp/tools/base.py` — The `ToolManager.add_tool` path that calls `func_metadata` and calls `model_json_schema()` on the arg model
- [file] `mcp/server/fastmcp/utilities/func_metadata.py` — Where `inspect.signature`, `pydantic.create_model`, and default/annotation handling actually run
- [function] `mcp/server/fastmcp/utilities/func_metadata.py:func_metadata` — Builds `FuncMetadata` (arg model + output model) from a Python callable
- [function] `reasons/mcp_server.py:propose_update` — Widest signature in the file (`list[str] | None`, many defaults, docstring `Args:` block) — a good probe of what the generated schema looks like
- [general] `mcp-sdk-version-pin` — Determine the resolved `mcp` version to confirm which attribute names and docstring-parsing rules apply

## Beliefs

- `mcp-is-optional-dependency` — `mcp` is imported only when the `[mcp]` extra is installed; otherwise `reasons/mcp_server.py:16-21` raises a friendly `ImportError`.
- `tool-introspection-is-eager` — `inspect.signature` and `pydantic.create_model` run at `@mcp.tool()` decoration time, not at `tools/call` time.
- `func-metadata-produces-tool-input-schema` — `FuncMetadata.arg_model.model_json_schema()` produces each tool's `inputSchema` in the MCP `tools/list` response.
- `tool-signatures-avoid-any-fallbacks` — All 28 tool signatures use primitives, `list[...]`, or `list[...] | None`, so no parameter schema degrades to `Any`/`{}`.
- `tests-bypass-fastmcp` — `tests/test_mcp_server.py` calls the underlying Python functions directly, so the `inspect.signature` / `model_json_schema()` path is not exercised.
