---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Inspect `FastMCP.tool()` in the `mcp` SDK to confirm how annotations and docstrings become JSON Schema entries in `tools/list`, and where `isError` is set on `CallToolResult`.

# FastMCP `tool()` → `tools/list` schema, and `isError` on `CallToolResult`

## First, what the observations actually established

Two of the symbol lookups came back empty, and that's the most important finding:

- `locate_fastmcp_class` → `FastMCP`: **0 definitions**
- `locate_calltoolresult_class` → `CallToolResult`: **0 definitions**

Both classes live in the **installed `mcp` package**, not this repo. `reasons/mcp_server.py` imports `FastMCP` from `mcp.server.fastmcp` inside a guarded import (lines 14–20), and `pyproject.toml` declares the dependency as the optional extra `mcp = ["mcp>=1.0"]` (line 18) — **with no upper bound**, so exact SDK behavior depends on whatever version happens to be installed. The observations give us a complete picture of the *repo's* side of the contract, but **zero SDK source was read**. Everything below about SDK internals is from the `mcp` python-sdk generally and must be verified against your installed copy; I'll flag the version-sensitive pieces. (Line numbers below follow the reader's 0-based indexing.)

## From `@mcp.tool()` to a `tools/list` entry

`reasons/mcp_server.py` instantiates the server at line 24 (`mcp = FastMCP("reasons")`) and registers 13 tools in the observed first 300 lines, each following the same recipe: typed signature with defaults, Google-style docstring with an `Args:` block, and `-> str` return.

The SDK pipeline those functions flow through:

1. **`FastMCP.tool()`** (`mcp/server/fastmcp/server.py`) — a decorator factory usable bare (`@mcp.tool`) or called (`@mcp.tool()`, as this repo does everywhere). Accepts `name`, `description`, `annotations` (a `ToolAnnotations` model), and newer versions add `structured_output`.
2. It wraps the function in a **`FunctionTool`** (`mcp/server/fastmcp/tools/base.py`) and registers it with the `ToolManager`.
3. `FunctionTool.__init__` calls **`func_metadata()`** (`mcp/server/fastmcp/utilities/func_metadata.py`), which inspects the signature, builds a **dynamic Pydantic model via `create_model`** (one field per parameter; `*args`/`**kwargs`, underscore-prefixed, and `Context`-annotated params are excluded), and exposes `parameters = model.model_json_schema()` — that output **is the `inputSchema`**.
4. The `tools/list` handler returns `Tool` models (defined in `mcp/types.py`) with `name`, `description`, `inputSchema`, and optionally `outputSchema`/`annotations`.

### Type annotations → `inputSchema`

For `search` (lines 56–70), the resulting entry is roughly:

```json
{
  "name": "search",
  "description": "Search beliefs by text with neighbor expansion.\n\n    Args:\n        query: Search terms ...\n        ...",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query":        {"title": "Query", "type": "string"},
      "output_format": {"title": "Output Format", "type": "string", "default": "markdown"},
      "depth":        {"type": "integer", "default": 1},
      "include_out":  {"type": "boolean", "default": false},
      "limit":        {"type": "integer", "default": 0},
      "offset":       {"type": "integer", "default": 0}
    },
    "required": ["query"]
  }
}
```

The mapping is mechanical: `str`→string, `int`→integer, `bool`→boolean, `list[str]`→array-of-string (`nogood`'s `node_ids: list[str]`, line 221), `list[str] | None`→`anyOf` array/null (`propose_update`'s `belief_ids`, line 265). Parameters **with defaults** are excluded from `required` — so `search` requires only `query`. This schema is also what validates arguments at call time (see below).

### Docstrings → `description` (with a version caveat)

- The tool `description` defaults to `func.__doc__` — i.e., **the whole docstring including the `Args:` block** — unless `@mcp.tool(description=...)` overrides it.
- **Version-sensitive:** newer python-sdk releases parse Google-style `Args:` blocks and lift each parameter's prose into `properties.<param>.description`. Every docstring here is Google-style, so that's clearly the intent — but with `mcp>=1.0` unbounded, an older install will render `Args:` text only inside the description, not per-property. Verify in your installed `func_metadata.py`. (Version-independent escape hatch: `Annotated[str, Field(description="...")]` annotations flow through Pydantic into the schema reliably.)

### Two different "annotations" — don't conflate them

- **Parameter type annotations** → `inputSchema` (above).
- **The `annotations=` kwarg** → `ToolAnnotations` in `mcp/types.py` (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) — behavioral *hints* on the `Tool` object, not schema entries.

The repo **never passes `annotations=`** — every `@mcp.tool()` call is bare — so no tool advertises that `add`/`retract`/`assert_belief`/`add_justification`/`nogood` are mutating while `search`/`show`/`explain`/`list_beliefs`/`trace`/`compact`/`what_if` are read-only. That's a cheap, high-value improvement for clients that gate on `destructiveHint`.

Also note: every tool returns `-> str`, so results are always a single `TextContent` with JSON **embedded as text** — FastMCP's structured-output feature (which generates `outputSchema`/`structuredContent`) only engages for structured return types (Pydantic models, `TypedDict`, dataclasses). Clients must parse the string themselves, including the error payloads.

## Where `isError` is set on `CallToolResult`

`CallToolResult` is defined in `mcp/types.py`: `content: list[ContentBlock] = []`, `structuredContent` (newer versions), and **`isError: bool = False`**. The SDK sets it to `true` on the `tools/call` path — in `ToolManager.call_tool` (`tools/tool_manager.py`) and/or `FunctionTool.run` (`tools/base.py`), with `FastMCP.call_tool` in `server.py` doing the wrapping in newer versions (exact location varies; check your install) — when:

1. Arguments fail validation against `inputSchema` (Pydantic `ValidationError`),
2. The tool function raises (recent versions catch broadly, including `ToolError` from `mcp.server.fastmcp.exceptions`; some older versions let generic exceptions escape as JSON-RPC errors), or
3. The tool itself returns a `CallToolResult` (pass-through, newer versions).

Protocol semantics: `isError: true` is an **in-band** "execution failed" signal that still rides a successful JSON-RPC response — distinct from protocol-level JSON-RPC errors (unknown tool, malformed request).

### What this means for `reasons/mcp_server.py`

- Greps for `isError|is_error` and `CallToolResult` across the repo: **0 matches each**. The repo never sets it and never touches the result type.
- Every expected failure is swallowed in-function and returned as data — e.g. `show` (lines 73–83):

  ```python
  try:
      return json.dumps(api.show_node(node_id, db_path=_get_db()), indent=2)
  except KeyError:
      return json.dumps({"error": f"Node '{node_id}' not found"})
  ```

  From the SDK's perspective that is a *successful* `str` return: `CallToolResult(content=[TextContent(...)], isError=False)`. A client that branches on `isError` (Claude and most MCP hosts do) will treat "node not found" as **success** and read the error text as ordinary output.
- The tests codify this in-band contract: `test_show_missing_returns_error` (tests/test_mcp_server.py, ≈ line 91) asserts `"error" in result` after `json.loads(...)`. Note the tests call the tool functions as **plain Python functions** (the fixture just sets `mcp_server._db`), bypassing FastMCP entirely — and `pytest.importorskip("mcp")` silently skips everything without the package. So the schema/isError layer has **zero test coverage**.
- Resulting inconsistency: the tools *without* try/except — `search` (56–70), `list_beliefs` (99–123), `compact` (247–258) — are the only ones that can surface `isError: true`, and then with the SDK's generic "Error calling tool: ..." text rather than the repo's `{"error": ...}` shape. Same toolset, two error grammars.

## What's missing to fully confirm

The observations are insufficient on the SDK side. To confirm:

1. The installed `mcp` version (`pip show mcp`) — pyproject only guarantees `>=1.0`.
2. `site-packages/mcp/server/fastmcp/server.py` — `FastMCP.tool`, `FastMCP.call_tool`, `list_tools`.
3. `site-packages/mcp/server/fastmcp/tools/base.py` — `FunctionTool` (where `parameters` is computed; error wrapping in older versions).
4. `site-packages/mcp/server/fastmcp/utilities/func_metadata.py` — annotation→model→schema conversion; whether Google-docstring parsing is active.
5. `site-packages/mcp/server/fastmcp/tools/tool_manager.py` — `ToolManager.call_tool` (exception→`isError` conversion).
6. `site-packages/mcp/types.py` — `Tool`, `ToolAnnotations`, `CallToolResult` wire models.
7. `reasons/mcp_server.py` lines 300–600 and `tests/test_mcp_server.py` lines 250–641 — both reads were truncated; the tests reference `status()` (`TestStatusTool`) and `TestListGatedTool`, proving more tools exist past line 300 whose error conventions are unverified.

## Topics to Explore

- [function] `mcp/server/fastmcp/server.py:FastMCP.tool` — Confirm the decorator's accepted kwargs (`name`, `description`, `annotations`, `structured_output`) in your installed version and how it delegates to `ToolManager.add_tool`; this is where `ToolAnnotations` would enter the `tools/list` entries.
- [file] `mcp/server/fastmcp/utilities/func_metadata.py` — The annotation→Pydantic-model→`model_json_schema()` pipeline; check whether your installed version lifts Google-style `Args:` lines into per-parameter schema `description`s, since `mcp>=1.0` is unbounded.
- [function] `mcp/server/fastmcp/tools/tool_manager.py:ToolManager.call_tool` — Where `ValidationError` and tool exceptions become `CallToolResult(isError=True)`; read alongside `FunctionTool.run` in `tools/base.py` to pin down your version's error semantics.
- [file] `reasons/mcp_server.py` — The read stopped at line 300 of 600; the tail contains `status` and the gated/proposal tools exercised by `TestStatusTool` and `TestListGatedTool`, whose error conventions are unverified.
- [general] `iserror-signaling-strategy` — Whether expected failures (missing node IDs, bad arguments) should raise `ToolError` to produce `isError: true` instead of `{"error": ...}` strings that clients cannot distinguish from success at the protocol layer.

## Beliefs

- `fastmcp-imported-not-defined` — Neither `FastMCP` nor `CallToolResult` is defined anywhere in ftl-reasons; both come from the external `mcp` package, declared as an unbounded `mcp>=1.0` optional extra in `pyproject.toml` (line 18).
- `type-annotations-map-to-inputschema` — Each tool's parameter annotations and defaults determine its `inputSchema` property types, `default` values, and `required` list (e.g., `search` at `reasons/mcp_server.py:56` requires only `query`).
- `docstring-maps-to-tool-description` — A tool's docstring is the default `description` in `tools/list`; whether its Google-style `Args:` lines also become per-parameter schema `description`s depends on the installed SDK version.
- `in-band-errors-prevent-iserror-true` — Every guarded tool in `reasons/mcp_server.py` catches expected exceptions and returns `{"error": ...}` JSON strings, so those failures reach clients with `isError: false`; the repo contains zero references to `isError` or `CallToolResult`.
- `uncaught-exceptions-cause-iserror-true` — Only the unguarded tools (`search`, `list_beliefs`, `compact`) can produce `isError: true`, via the SDK's exception handling, yielding SDK-generated error text instead of the repo's structured `{"error": ...}` shape.
