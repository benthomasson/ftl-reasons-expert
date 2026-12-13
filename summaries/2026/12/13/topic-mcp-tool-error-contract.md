---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Inspect MCP spec/SDK behavior for protocol errors versus tool execution errors.

# MCP Protocol Errors vs Tool Execution Errors

## The spec-level distinction

The MCP specification draws a hard line between two failure modes:

- **Protocol errors** (JSON-RPC layer): malformed requests, unknown method/tool names, invalid JSON arguments, transport drops, server crashes. The SDK raises `McpError` / `ErrorData` with a JSON-RPC error code. These abort the RPC and the caller must handle them as exceptions.
- **Tool execution errors** (tool layer): the request was well-formed and reached the tool, but the tool failed (bad input values, downstream DB error, missing node). Per spec the tool should still return a `CallToolResult`, but with `isError=True` and the message in `content`. These **do not raise** at the protocol layer — they are successful RPC responses that carry a failure flag.

Everything below is about which layer this codebase actually relies on.

## Server side — `reasons/mcp_server.py`

The server is built on `FastMCP` (`from mcp.server.fastmcp import FastMCP`, then `mcp = FastMCP("reasons")`). The `@mcp.tool()` decorator means FastMCP is responsible for wrapping each handler's return value into a `CallToolResult`. From the code we can see **two different error strategies**, and neither one uses `isError`.

### 1. Domain errors caught and returned as ordinary content

Most Tier‑1/2/3 tools wrap the `api.*` call in a `try/except` and return an error *as a normal string payload*:

```python
@mcp.tool()
def show(node_id: str) -> str:
    try:
        return json.dumps(api.show_node(node_id, db_path=_get_db()), indent=2)
    except KeyError:
        return json.dumps({"error": f"Node '{node_id}' not found"})
```

Same pattern in `explain`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, `show_proposal`, `accept_proposal` (tail of the truncated 500-line view). `propose_update` is the widest catch: `except (KeyError, ValueError, RuntimeError, OSError)`.

Consequence: because the function *returns* a string, FastMCP reports a **successful** `CallToolResult` with `isError=False`. There is no structural signal to the client or model that the call failed — the only signal is the `"error"` key inside the JSON body. A consumer has to parse the payload to detect failure.

### 2. Tools with no `try/except` — behavior handed entirely to the SDK

`search`, `list_beliefs`, `list_proposals`, and `compact` have no exception handling. Any exception raised inside `api.search`, `api.list_nodes`, `api.list_proposals`, or `api.compact` (e.g. a `sqlite3.Error` on a corrupt/locked DB) propagates into FastMCP. Whether that becomes `CallToolResult(isError=True, ...)` or an `McpError` JSON‑RPC error is **SDK-version dependent** and cannot be confirmed from these observations — the MCP SDK source is not in the repo.

### 3. Startup / initialization errors

`_find_db` / `_get_db` do no error handling either, so a failed DB discovery surfaces from inside whichever tool is called first. There is no server-side distinction between "the tool ran and returned an error" and "the server blew up".

## Client side — `reasons/mcp_client.py`

`McpBridge` wraps the async SDK in a background event loop.

### `_call_tool_async` ignores `isError`

```python
async def _call_tool_async(self, name, arguments):
    result = await self._session.call_tool(name, arguments)
    parts = []
    for content in result.content:
        if hasattr(content, "text"):
            parts.append(content.text)
        else:
            parts.append(str(content))
    return "\n".join(parts)
```

This is the clearest finding in the whole repo: **`result.isError` is never read.** The bridge flattens `result.content` into a string and returns it unconditionally. So:

- A spec-compliant tool execution error (`isError=True`) is delivered to the caller as if it were a successful answer. Combined with the server's "return `{"error": ...}` as content" strategy above, a missing node and a successful lookup are indistinguishable at the bridge layer — both are just text.
- Only **protocol** errors escape: `session.call_tool` raises `McpError`, which propagates out of `_call_tool_async`, then out of `future.result(timeout=60)` in `call_tool`.

### `_session_lifecycle` handles startup protocol errors

Inside `_session_lifecycle`, exceptions during `session.initialize()` or `session.list_tools()` are caught and stashed:

```python
except Exception as e:
    self._error = e
    self._ready.set()
```

`connect()` then re-raises `self._error` after `_ready.wait(timeout=30)`. This is the one place a protocol-level failure is deliberately converted to a synchronous exception for the caller.

### Callers must catch exceptions themselves

`grep` for `isError|ToolError|McpError|CallToolResult|JSONRPC|...` across the repo returns **exactly one match** — the docstring of `tests/test_ask_mcp.py:195`:

> `"""MCP tool errors are captured in tool history, not raised."""`

That test forces `bridge.call_tool` to raise `RuntimeError("connection lost")` and asserts `ask()` still returns an answer with the failure folded into tool history. So the actual policy of this codebase is:

- **Protocol errors** (raises from `session.call_tool`) → caught in `ask.py`, recorded as a tool failure, model continues.
- **Tool execution errors** (`isError=True`) → **not detected at all**, treated as content.
- **Domain errors** (server returns `{"error": ...}`) → **not detected at all**, treated as content; only the LLM might notice the JSON shape.

## What the observations do *not* let me confirm

1. The actual `mcp` SDK source (`FastMCP.call_tool`, `ClientSession.call_tool`) is not in the repo, so I cannot say definitively whether FastMCP maps uncaught exceptions to `isError=True` or `McpError` in the installed version.
2. `reasons/mcp_server.py` returns 500 of 600 lines — the `main()` entry point and any tail tools (the tests reference `status`, `list_gated`, `export_markdown`, `topics`, `reject_proposal`, `withdraw_proposal`, `stale_proposal`) are not visible.
3. `reasons/ask.py` itself is not in the observations; I only know its behavior from `tests/test_ask_mcp.py` (dispatch loop, `max_iterations` bump to 5, error capture into history).
4. There is no test anywhere that asserts `isError` is propagated or inspected — the grep result is a single docstring, not an assertion.

## Topics to Explore

- [function] `reasons/mcp_client.py:_call_tool_async` — The single place where `isError` is dropped; any fix to distinguish execution errors starts here
- [function] `reasons/mcp_server.py:main` — Not in the returned 500 lines; confirms how the server is launched and whether `mask_error_details` / custom error wrapping is configured
- [repo] `mcp.server.fastmcp` (installed SDK) — The source of truth for whether uncaught tool exceptions become `isError=True` or `McpError`
- [general] `ask-tool-error-propagation` — `ask.py` is only visible via tests; tracing how `bridge.call_tool` exceptions are stored in tool history would clarify the actual policy
- [file] `tests/test_ask_mcp.py` — Only file that exercises MCP error handling; extend it with an `isError=True` fake to expose the current gap

## Beliefs

- `mcp-bridge-ignores-iserror` — `McpBridge._call_tool_async` returns `result.content` text without reading `result.isError`, so tool execution errors are indistinguishable from successful results at the client.
- `mcp-server-returns-domain-errors-as-content` — Handlers such as `show`, `retract`, and `propose_retract` catch `KeyError`/`ValueError` and return `json.dumps({"error": ...})`, producing `isError=False` results from FastMCP.
- `mcp-protocol-errors-surface-as-exceptions` — `_call_tool_async` does not catch `McpError`, so JSON-RPC-level failures propagate out of `call_tool` as raised exceptions to the caller.
- `ask-prevents-protocol-error-crash` — Per `tests/test_ask_mcp.py:195`, `ask()` captures exceptions from `bridge.call_tool` into tool history rather than re-raising.
- `mcp-server-tools-without-try-except` — `search`, `list_beliefs`, `list_proposals`, and `compact` have no exception handling, so their failure semantics are entirely delegated to the FastMCP SDK.
- `mcp-init-errors-converted-to-sync-exception` — `_session_lifecycle` stores startup exceptions in `self._error` and `connect()` re-raises them after the readiness event fires.
