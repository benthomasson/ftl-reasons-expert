---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Determine whether the MCP SDK raises `McpError`, returns an error result object, or both for failed tool calls.

## Short answer

The supplied observations **do not prove the MCP SDK’s exact contract** for failed tool calls. The repository contains **no references** to `McpError`, `isError`, `CallToolResult`, or `ToolError` — the search returned zero matches. So there is no direct evidence here that the SDK raises `McpError`, returns an error result object, or does both.

What the code *does* show is the project’s own convention:

- Expected domain failures in `reasons/mcp_server.py` are usually caught and returned as **normal JSON strings** with an `"error"` key.
- The MCP client bridge in `reasons/mcp_client.py` does **not** inspect `CallToolResult.isError`.
- The bridge also does **not** catch SDK exceptions, so if `session.call_tool(...)` raises, that exception propagates to the caller.

So at the application level, most “tool failures” are encoded as successful tool output, not MCP errors. The SDK-level failure path is unhandled and untested.

## Server side: expected errors are JSON strings

`reasons/mcp_server.py` registers tools with `@mcp.tool()` and returns `str`. Many tools catch expected exceptions and return a JSON string such as:

```python
return json.dumps({"error": f"Node '{node_id}' not found"})
```

Examples:

- `show` at `reasons/mcp_server.py:74-84` catches `KeyError` and returns `{"error": ...}`.
- `add` at `reasons/mcp_server.py:127-142` catches `(ValueError, KeyError)`.
- `retract` at `reasons/mcp_server.py:145-156` catches `KeyError`.
- `what_if` at `reasons/mcp_server.py:175-201` returns an error JSON string for missing `text`.
- `propose_update` at `reasons/mcp_server.py:267-315` catches `(KeyError, ValueError, RuntimeError, OSError)`.

The tests confirm this convention directly, e.g.:

- `tests/test_mcp_server.py:TestShowTool.test_show_missing_returns_error`
- `tests/test_mcp_server.py:TestRetractTool.test_retract_missing_returns_error`
- `tests/test_mcp_server.py:TestProposeRetractTool.test_propose_retract_not_found`

Those tests call the Python function directly, parse the returned JSON, and assert `"error" in result`.

Some tools do **not** catch exceptions, for example:

- `search` at `reasons/mcp_server.py:57`
- `list_beliefs` at `reasons/mcp_server.py:100`
- `compact` at `reasons/mcp_server.py:250`
- `list_proposals` at `reasons/mcp_server.py:448`

If the underlying `api.*` call raises there, the exception reaches FastMCP. What FastMCP then does at the MCP protocol layer is not visible in these observations.

## Client side: exceptions propagate, `isError` is ignored

`reasons/mcp_client.py` wraps the SDK:

- `McpBridge.call_tool` at `reasons/mcp_client.py:100-104` submits `_call_tool_async` and calls `future.result(timeout=60)`.
- `_call_tool_async` at `reasons/mcp_client.py:106-113` calls:

```python
result = await self._session.call_tool(name, arguments)
```

Then it iterates `result.content` and joins text parts. It does **not** check:

- `result.isError`
- `result.structuredContent`
- `CallToolResult`
- `McpError`

Therefore:

- If the SDK returns a `CallToolResult` with `isError=True`, this bridge will flatten it to text and treat it like normal output.
- If `session.call_tool(...)` raises `McpError` or another exception, `_call_tool_async` does not catch it. The exception propagates through `future.result`.
- `tests/test_ask_mcp.py:test_mcp_tool_error_handled` shows the `ask` layer catches a bridge exception, but that test simulates `RuntimeError`, not `McpError`.

## What is missing

To determine the actual MCP SDK behavior, you would need to inspect the installed `mcp` package source or add integration tests against a real MCP server. Specifically, inspect:

- `mcp.ClientSession.call_tool`
- FastMCP’s tool wrapper and exception translation
- Whether tool execution errors become `CallToolResult(isError=True)` and protocol errors raise `McpError`

From the repository alone, the safe conclusion is:

> The project’s own tool-failure convention is “return JSON with an `error` key.” The MCP client bridge neither handles `isError` results nor catches `McpError`, so SDK-level error behavior is effectively undefined in this codebase.

## Topics to Explore

- [file] `reasons/mcp_client.py` — See where `CallToolResult` is flattened to text and exceptions propagate through `call_tool`.
- [function] `reasons/mcp_client.py:McpBridge._call_tool_async` — This is where explicit `isError` and `McpError` handling would belong.
- [file] `reasons/mcp_server.py` — Compare tools that catch and return JSON errors against tools that do not catch exceptions.
- [general] `mcp-tool-error-contract` — Inspect MCP spec/SDK behavior for protocol errors versus tool execution errors.
- [repo] `modelcontextprotocol/python-sdk` — Check `ClientSession.call_tool` and FastMCP exception translation.

## Beliefs

- `mcp-server-domain-errors-return-json-error-objects` — Expected domain failures in most `@mcp.tool()` functions are caught and returned as JSON strings containing an `"error"` key.
- `mcp-client-ignores-call-tool-result-is-error` — `McpBridge._call_tool_async` concatenates `result.content` text but never reads `result.isError`.
- `mcp-client-propagates-session-call-tool-exceptions` — `McpBridge.call_tool` does not catch exceptions from `session.call_tool`; `future.result` re-raises them.
- `mcp-server-has-uncaught-tool-functions` — `search`, `list_beliefs`, `compact`, and `list_proposals` do not catch API exceptions.
- `mcp-error-types-are-not-referenced` — The repository search finds no references to `McpError`, `isError`, `CallToolResult`, or `ToolError`.
