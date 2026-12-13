---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: The MCP spec requirement that every `Tool` include an `inputSchema` object (JSON Schema), which this line relies on.

## Why `"input_schema": t.inputSchema` relies on the MCP spec's `inputSchema` requirement

### The requirement itself

The Model Context Protocol specification defines a `Tool` as a named, describable callable that exposes *what it does* (`description`) and *how to call it* (`inputSchema`). The `inputSchema` is **mandatory** and must be a **JSON Schema object** — typically `{"type": "object", "properties": {...}, "required": [...]}` — describing the tool's parameters. Clients (LLMs, orchestration layers) read this schema to know what arguments a tool accepts; without it, a `Tool` returned from `tools/list` is not spec-compliant.

### How the server satisfies it — implicitly

There are **zero `Tool(` constructor calls** in `reasons/mcp_server.py` (see `find_Tool_constructor_in_server.total_count == 0`). All tools are declared via `@mcp.tool()` on plain Python functions, e.g.:

```python
@mcp.tool()
def search(query: str, output_format: str = "markdown", depth: int = 1,
           include_out: bool = False, limit: int = 0, offset: int = 0) -> str:
    ...
```

`FastMCP` (imported at the top of `reasons/mcp_server.py` from `mcp.server.fastmcp`) **generates** the `Tool` object — including `inputSchema` — by reflecting the function signature and type hints. So the server is spec-compliant *by construction*, but that guarantee lives inside the `mcp` package, not in this repo.

### How the client relies on it

`reasons/mcp_client.py:82`:

```python
"input_schema": t.inputSchema,
```

Here `t` is a `Tool` instance deserialized from the server's `tools/list` response. `t.inputSchema` is a direct attribute access on the MCP Pydantic model:

- If the field were **absent** on the wire, the `mcp` client's deserialization of `Tool` would either fail validation or leave `inputSchema` as `None` — either way, line 82 would produce a broken entry.
- Because the spec **mandates** `inputSchema`, the client can treat `t.inputSchema` as always present and re-key it (camelCase → snake_case) into a plain dict for downstream consumers.

The re-keying is not cosmetic: `input_schema` (snake_case) is the shape expected by Anthropic-style tool definitions. The tests at `tests/test_ask_mcp.py:63,66` confirm the expected downstream form:

```python
{"name": "tool_a", "description": "Tool A", "input_schema": {"properties": {}}},
```

So the pipeline is:

1. **Server** (`reasons/mcp_server.py`) — `@mcp.tool()` on typed functions → `FastMCP` builds `Tool(inputSchema=<JSON Schema>)` per MCP spec.
2. **Wire** — `tools/list` returns those `Tool` objects serialized.
3. **Client** (`reasons/mcp_client.py:82`) — reads `t.inputSchema` and emits `{"name", "description", "input_schema"}` dicts.
4. **Consumer** — those dicts are handed to an LLM/tool-runner in `reasons/ask.py` (see the `### Tool call:` formatting at lines 138 & 163) and exercised in `tests/test_ask_mcp.py`.

### The contract this line encodes

The implicit contract is: **any MCP server this client talks to must return `Tool` objects with a JSON-Schema `inputSchema`.** If it didn't — e.g., a hand-rolled server that serialized a `Tool` without `inputSchema`, or a version-skewed server — `t.inputSchema` would be `None` or raise, and the resulting dict would either lack `input_schema` (breaking `build_tools_section` in `reasons/ask.py`, exercised by `tests/test_ask_mcp.py:38`) or fail the JSON-Schema-shaped expectations in the tests.

### What the observations don't show

- The surrounding function in `reasons/mcp_client.py` (the one containing line 82) — we can't see whether it defensively handles a missing/`None` `inputSchema`.
- The actual `mcp.types.Tool` definition in the installed `mcp` package — i.e., whether `inputSchema` is a *required* Pydantic field or merely optional.
- The full MCP spec text — no docs in the repo match `MCP|JSON Schema|inputSchema` (`search_docs_for_mcp_schema.total_count == 0`), so the spec link is external.
- The full body of `reasons/ask.py:build_tools_section`, which consumes `input_schema`.

## Topics to Explore

- [file] `reasons/mcp_client.py` — See the full function around line 82 to confirm whether a missing `inputSchema` is guarded against, and how the assembled dict is returned.
- [file] `tests/test_ask_mcp.py` — Lines 38–70 show `build_tools_section` and the exact `input_schema: {"properties": {}}` shape the client is expected to emit.
- [file] `reasons/mcp_server.py` — Read the `@mcp.tool()`-decorated functions to see which type-hint patterns FastMCP turns into JSON Schema properties.
- [general] `fastmcp-schema-generation` — How `FastMCP` reflects Python signatures/docstrings into `inputSchema` (and what happens for untyped args).
- [general] `mcp-tools-list-spec` — The authoritative MCP spec section defining `Tool`, `inputSchema`, and the `tools/list` response.

## Beliefs

- `mcp-client-reads-input-schema` — `reasons/mcp_client.py:82` reads the `inputSchema` attribute off each MCP `Tool` and re-keys it to `input_schema` in the emitted dict.
- `server-relies-on-fastmcp-for-input-schema` — `reasons/mcp_server.py` never constructs `Tool(...)` directly; `inputSchema` is generated by `FastMCP` from decorated function signatures.
- `input-schema-is-a-json-schema-object` — Downstream consumers and tests expect `input_schema` to be a JSON-Schema-shaped dict with at least a `properties` key (`tests/test_ask_mcp.py:63,66`).
- `input-schema-maps-mcp-to-llm-tool-format` — Line 82 bridges the MCP `Tool.inputSchema` (camelCase) to the LLM tool-definition `input_schema` (snake_case) consumed in `reasons/ask.py`.
- `mcp-schema-requirement-is-implicit` — The repository contains no documentation of the MCP/JSON-Schema requirement (`search_docs_for_mcp_schema.total_count == 0`); the guarantee is inherited from the `mcp` package, not asserted locally.
