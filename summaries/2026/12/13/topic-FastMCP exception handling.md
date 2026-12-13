---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Determines how uncaught errors from `show` are surfaced to MCP clients.

# How Uncaught Errors from `show` Surface to MCP Clients

## The boundary at the tool function

`show` is defined in `reasons/mcp_server.py:75` and registered as an MCP tool via the `@mcp.tool()` decorator (line 74). Its body is the only application-level place where `show`-specific error handling exists:

```python
@mcp.tool()
def show(node_id: str) -> str:
    """Get full details for a belief: text, truth value, justifications, and dependents.
    ...
    """
    try:
        return json.dumps(api.show_node(node_id, db_path=_get_db()), indent=2)
    except KeyError:
        return json.dumps({"error": f"Node '{node_id}' not found"})
```

This means the function has exactly **two handled outcomes**:

1. **Success** — returns a JSON string of the node details from `api.show_node`.
2. **`KeyError`** — returns a JSON string `{"error": "Node '<id>' not found"}`. This is the path covered by `tests/test_mcp_server.py:TestShowTool::test_show_missing_returns_error`, which asserts `"error"` is in the parsed response.

## What escapes uncaught

Any exception other than `KeyError` propagates out of `show` with no handler in the tool function. Candidates from the code visible here include:

- Exceptions from `_get_db()` / `_find_db()` (e.g. `os`-level errors while walking the directory tree, `os.path` failure modes).
- Exceptions from `api.show_node` outside `KeyError` — e.g. `sqlite3.DatabaseError`, `OSError`, `ValueError`, type errors from malformed node data.
- Any `RuntimeError` a lower layer may raise.

Note that this is *not* uniformly true across the file. Sibling tools widen their handlers (e.g. `add` catches `(ValueError, KeyError)`, `propose_update` catches `(KeyError, ValueError, RuntimeError, OSError)`). `show` intentionally only catches `KeyError`.

## Where the error is actually surfaced

Once an exception escapes `show`, it crosses the `@mcp.tool()` decorator. That decorator is provided by `mcp.server.fastmcp.FastMCP` (imported at `reasons/mcp_server.py:~15`), so the conversion from a raised Python exception to an MCP response is entirely FastMCP's responsibility — **the repo contains no custom exception handler, error middleware, or transport wrapper that touches this path**.

From the code in this repo alone, we can say:

- The repo does **not** define how non-`KeyError` exceptions look on the wire.
- The repo does **not** install a FastMCP exception handler.
- The tests do **not** exercise the non-`KeyError` path for `show` (only `test_show_missing_returns_error` exists).

Therefore, the *observable* behavior for uncaught errors is: **exception is raised out of `show`, handed to FastMCP, and whatever FastMCP's default framework error propagation produces is what the client sees** — likely an MCP protocol error rather than a JSON `{"error": ...}` payload, but this is not verifiable from the observations provided.

## What is missing to fully answer the question

The observations are insufficient to state the exact wire format a client receives for an uncaught exception from `show`. Specifically missing:

1. The FastMCP implementation (e.g. how `Tool.run` / `call_tool` in `mcp/server/fastmcp/*` wraps the coroutine and converts exceptions to `TextContent` / `MCPError`).
2. Any server-level configuration of `FastMCP(...)` in `reasons/mcp_server.py` beyond `FastMCP("reasons")` — no handlers visible.
3. A test or fixture that raises a non-`KeyError` from `api.show_node` to observe the surfaced message.

## Topics to Explore

- [file] `reasons/mcp_server.py` — The `show` tool (line 75) is the only application-level error filter; all other exception handling lives in FastMCP
- [function] `reasons/mcp_server.py:_get_db` — The other callable in `show`'s try-block; its failure modes are also uncaught by `show`
- [general] `fastmcp-exception-handling` — FastMCP's `Tool.run`/`call_tool` docs/source determine the actual wire representation of uncaught exceptions
- [general] `mcp-protocol-error-format` — MCP spec vs. FastMCP JS/Python SDK behavior for error responses distinguishes protocol errors from in-band JSON errors
- [general] `test-show-non-keyerror` — A missing test that raises `RuntimeError` from `api.show_node` would pin the surfacing contract

## Beliefs

- `show-catches-only-keyerror` — `show` in `reasons/mcp_server.py:75` wraps `api.show_node` in a `try/except KeyError` and re-raises every other exception.
- `show-returns-in-band-error-dict-for-missing-node` — A missing `node_id` produces the JSON string `{"error": "Node '<id>' not found"}` instead of raising, so it is never surfaced as an MCP protocol error.
- `show-delegates-to-api-show-node` — `show` performs no DB access itself; it delegates to `api.show_node(node_id, db_path=_get_db())`.
- `show-error-handling-is-narrower-than-siblings` — `show`'s handler scope (`KeyError` only) is narrower than `add`, `propose_update`, and `propose_*`, which catch additional exception classes.
- `mcp-tool-decorator-is-error-boundary` — The `@mcp.tool()` decorator (from `mcp.server.fastmcp.FastMCP`) is the sole layer where uncaught exceptions from `show` are translated into the MCP client response, and no custom handler is registered in this repo.
