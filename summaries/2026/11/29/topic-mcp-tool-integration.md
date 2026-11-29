---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: How MCP `list_tools`/`call_tool` are serialized into prompt text rather than exposed as native tool schemas

## Short answer

MCP tools are treated as **data to be rendered into the prompt**, not as native model tool schemas. `McpBridge` discovers MCP tools with `session.list_tools()` and stores them as plain dicts. `reasons/ask.py` then loops over `bridge.list_tools()` and serializes tool metadata — name, description, parameter hints, and JSON call examples — into the prompt text. The model replies with a plain-text JSON object like `{"tool": "...", ...}`; `extract_tool_call` parses that text; `ask()` dispatches it to `bridge.call_tool()`; and the MCP result is flattened back into text for the next prompt.

## Detailed flow

### 1. MCP tools are discovered and normalized by the bridge

In `reasons/mcp_client.py`, `McpBridge._session_lifecycle()` calls:

- `session.list_tools()` at `reasons/mcp_client.py:77`

It then converts each MCP tool object into a plain dictionary with:

- `name`
- `description`
- `input_schema`

That happens around `reasons/mcp_client.py:78-86`. The bridge stores these dicts in `self._tools` and exposes them through:

- `McpBridge.list_tools()` at `reasons/mcp_client.py:94`

So at this point, MCP’s `inputSchema` is still just data held by the bridge. It has not been passed to the model as a native tool schema.

The bridge also captures MCP server instructions from `session.initialize()` and exposes them through `get_instructions()`.

### 2. `ask.py` serializes MCP tool metadata into prompt text

The grep results show two loops over `bridge.list_tools()` in `reasons/ask.py`:

- `reasons/ask.py:356`
- `reasons/ask.py:487`

The first is consistent with prompt construction, likely inside `_build_tools_section` or a related prompt-building path. The second is likely used during `ask()` to know which tool names belong to an MCP bridge for dispatch.

The tests in `tests/test_ask_mcp.py` confirm the prompt-text approach:

- `TestBuildToolsSection.test_no_mcp_servers` checks that the built-in `search_beliefs` tool is always included.
- `TestBuildToolsSection.test_includes_mcp_tools` checks that an MCP tool named `execute_query` appears in the generated section, along with its description and a parameter description containing `"SELECT"`.
- `TestBuildToolsSection.test_no_params_no_trailing_comma` checks that the prompt contains a JSON example like `{"tool": "list_tables"}` and avoids malformed examples like `{"tool": "list_tables", }`.

That is not native tool-schema exposure. It is prompt text that tells the model what tools exist and what JSON shape to emit.

Separately, `_build_mcp_instructions` collects `bridge.get_instructions()` from each bridge, and `build_ask_prompt(..., mcp_instructions=...)` injects those instructions into a `"Data Source Instructions"` section. The tests verify this in `TestBuildMcpInstructions` and `TestAskPromptWithMcp.test_mcp_instructions_injected`.

### 3. The model is expected to emit JSON tool calls as plain text

The model is not given a native `tools=[...]` parameter in the observed `ask` integration. Instead, tests mock `invoke_model` with this signature:

```python
def mock_invoke(prompt, model="claude", timeout=300):
    ...
```

See `tests/test_ask_mcp.py` in `TestAskWithMcpDispatch`. There is no `tools` argument in that mocked interface.

The model response is expected to be plain text such as:

```json
{"tool": "execute_query", "sql": "SELECT 1"}
```

`extract_tool_call` parses that JSON from the model’s text. This is tested in `TestExtractToolCallMcp`:

- `test_mcp_tool_call` parses `{"tool": "execute_query", "sql": "SELECT 1"}`
- `test_search_beliefs_unchanged` parses `{"tool": "search_beliefs", "query": "retraction"}`

So the tool-call protocol is textual JSON parsing, not native structured tool-use blocks.

### 4. `ask()` dispatches parsed MCP tool calls through the bridge

Once `extract_tool_call` has produced a tool name and arguments, `ask()` dispatches MCP calls at:

- `reasons/ask.py:539`: `result = bridge.call_tool(tool_name, args)`

The bridge implementation runs the async MCP call on its background event loop:

- `McpBridge.call_tool()` at `reasons/mcp_client.py:100`
- `asyncio.run_coroutine_threadsafe(...)` at `reasons/mcp_client.py:102`
- `_call_tool_async()` at `reasons/mcp_client.py:106`
- `session.call_tool(name, arguments)` at `reasons/mcp_client.py:107`

The MCP result is then flattened into a single text string:

```python
result = await self._session.call_tool(name, arguments)
parts = []
for content in result.content:
    if hasattr(content, "text"):
        parts.append(content.text)
    else:
        parts.append(str(content))
return "\n".join(parts)
```

That is `reasons/mcp_client.py:107-114`.

So MCP content blocks are converted into a newline-delimited string before returning to `ask()`. That string becomes the tool result that can be fed back into the next prompt.

### 5. Why this is not native tool-schema exposure

A native-tool-schema design would pass something like `tools=[...]` to the model API and receive structured tool calls back. In this codebase’s observed `ask` path:

- MCP `input_schema` is stored by `McpBridge` but rendered into prompt text by `ask.py`.
- The model receives a prompt containing a textual tools section and JSON call examples.
- The model responds with plain-text JSON.
- `extract_tool_call` parses that JSON.
- `ask()` dispatches the parsed name/arguments to `bridge.call_tool()`.
- `bridge.call_tool()` returns a flattened text string.

There is an asymmetry with `reasons/mcp_server.py`: that file uses `FastMCP` and `@mcp.tool()` decorators to expose native MCP tools to MCP clients. But the `ask.py` MCP-client integration does not re-expose those MCP schemas as native model tool schemas. It consumes MCP tool metadata and serializes it into prompt text.

### What is missing from the observations

The exact prompt template in `_build_tools_section` and the exact dispatch logic inside `ask()` are not included in the observations. The tests establish the behavior, but to see the precise formatting you would need to inspect `reasons/ask.py` around lines 330–370 and 470–545.

## Topics to Explore

- [file] `reasons/ask.py` — Contains `_build_tools_section`, `_build_mcp_instructions`, `build_ask_prompt`, `extract_tool_call`, and `ask`; inspect the exact prompt-template wording and tool-dispatch loop.
- [function] `reasons/ask.py:_build_tools_section` — Renders built-in and MCP tool metadata into textual instructions and JSON examples.
- [function] `reasons/ask.py:ask` — Shows how parsed JSON tool calls are routed to `bridge.call_tool()` and how tool results are appended back into the conversation/prompt.
- [function] `reasons/mcp_client.py:McpBridge._call_tool_async` — Converts MCP content blocks into a single text result, which explains why tool outputs are prompt text rather than native tool-result blocks.
- [general] `native-tool-schema-integration` — Compare this text-protocol design with passing `tools=[...]` JSON schemas directly to a model API.

## Beliefs

- `mcp-tools-are-discovered-via-session-list-tools` — `McpBridge._session_lifecycle()` calls `session.list_tools()` and stores each MCP tool as a dict containing `name`, `description`, and `input_schema` in `reasons/mcp_client.py:77-86`.
- `mcp-tool-metadata-is-serialized-into-prompt-text` — `reasons/ask.py` iterates `bridge.list_tools()` at lines 356 and 487 to render MCP tool metadata into prompt text rather than passing native tool schemas to `invoke_model`.
- `model-output-is-parsed-as-json-tool-calls` — `extract_tool_call` parses plain-text JSON objects such as `{"tool": "execute_query", "sql": "SELECT 1"}` into tool name and arguments.
- `mcp-call-results-are-flattened-to-string` — `McpBridge._call_tool_async()` joins all MCP `result.content` text into one newline-delimited string before returning it to `ask`.
- `invoke-model-interface-has-no-tools-parameter` — The mocked `invoke_model(prompt, model="claude", timeout=300)` in `tests/test_ask_mcp.py` confirms the observed model call receives only prompt text and no native tool-schema parameter.
