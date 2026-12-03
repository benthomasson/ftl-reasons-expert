---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Inspect the installed `mcp` package’s `ClientSession.call_tool` / request-response routing to confirm whether concurrent requests are multiplexed safely.

## Assessment

The provided observations are **not sufficient** to confirm whether the installed `mcp` package’s `ClientSession.call_tool` request/response routing multiplexes concurrent requests safely.

The only inspectable code is the project wrapper in `reasons/mcp_client.py` and dependency metadata in `pyproject.toml`. The searches for the actual installed MCP SDK internals all returned zero matches:

- `find_client_session_definition` → 0
- `find_call_tool_definition` → 0
- `find_send_request_definition` → 0
- `search_request_routing_internals` → 0
- `locate_installed_mcp_client_session` → 0

So the actual `ClientSession.call_tool`, `send_request`, receive loop, request-id allocation, and response-stream routing implementation were not observed.

## What the wrapper confirms

`McpBridge` in `reasons/mcp_client.py` keeps one persistent `ClientSession` alive on a background asyncio loop:

- `McpBridge.connect` creates a new event loop and starts a daemon thread: `reasons/mcp_client.py:47-56`
- `_session_lifecycle` owns the `stdio_client` and `ClientSession` context managers: `reasons/mcp_client.py:62-91`
- The session is stored as `self._session` and the bridge waits on `self._shutdown`: `reasons/mcp_client.py:69-88`

Concurrent calls are possible at the bridge layer:

- `McpBridge.call_tool` schedules `_call_tool_async(...)` with `asyncio.run_coroutine_threadsafe(...)`: `reasons/mcp_client.py:99-103`
- `_call_tool_async` directly awaits `self._session.call_tool(name, arguments)`: `reasons/mcp_client.py:105-106`
- There is no lock, queue, semaphore, or per-request wrapper in this file before calling `ClientSession.call_tool`.

This means the wrapper **does allow multiple caller threads to enqueue concurrent coroutines onto the same background event loop**. The `future.result(timeout=60)` blocks each caller thread, but it does not serialize the actual MCP requests.

## What is missing

To confirm safe multiplexing, we need the installed MCP package source, specifically:

1. The actual installed `mcp` version and location, e.g. via `python -c "import mcp; print(mcp.__file__, getattr(mcp, '__version__', None))"`.
2. The `ClientSession` implementation, especially:
   - `ClientSession.call_tool`
   - `ClientSession.send_request`
   - `_receive_loop` or equivalent response dispatcher
   - request-id generation and response-stream mapping
3. Whether `send_request` creates a distinct request id and awaits only the matching response.
4. Whether the underlying stdio/read/write transport serializes writes safely.
5. Existing MCP SDK tests covering concurrent `call_tool` / `send_request`.

The dependency declaration also does not pin an exact version:

- `pyproject.toml:18` declares `mcp = ["mcp>=1.0"]` under optional dependencies.

Because `mcp>=1.0` allows many versions, the installed version must be checked explicitly. The absence of `ClientSession` / `call_tool` / `send_request` definitions in the observations suggests the search did not inspect site-packages, the package is not installed in the searched environment, or the search scope excluded the installed package.

## Conclusion

From `reasons/mcp_client.py`, we can say the wrapper **does not serialize concurrent tool calls itself**. It relies entirely on the MCP SDK’s `ClientSession` to safely multiplex concurrent requests.

Therefore:

- If installed `mcp` implements request-id-based response routing safely, the wrapper’s concurrent submissions are likely safe.
- If installed `mcp` does not safely multiplex concurrent `call_tool` calls on one `ClientSession`, then `McpBridge` is unsafe under concurrent callers.

The provided observations do not contain enough information to decide which case is true.

## Topics to Explore

- [general] `installed-mcp-client-session` — Locate the actual installed `mcp` package via `mcp.__file__` and inspect the `ClientSession` source.
- [function] `mcp/client/session.py:ClientSession.call_tool` — Verify whether `call_tool` delegates to a request/response mechanism that supports concurrent callers.
- [function] `mcp/client/session.py:ClientSession.send_request` — Inspect request-id allocation, pending-request tracking, and response dispatch.
- [general] `mcp-concurrency-tests` — Search the installed package and upstream repository for tests involving concurrent `call_tool` or `send_request`.
- [file] `reasons/mcp_client.py` — Review `McpBridge.call_tool` and `_call_tool_async` for the absence of local serialization around `self._session.call_tool`.

## Beliefs

- `mcp-bridge-uses-single-event-loop` — `McpBridge` runs one persistent asyncio event loop in a background thread.
- `call-tool-submits-coroutines-without-local-lock` — `McpBridge.call_tool` schedules each `_call_tool_async` via `asyncio.run_coroutine_threadsafe` without serializing concurrent calls.
- `session-call-tool-is-direct` — `_call_tool_async` directly awaits `self._session.call_tool` and adds no request-id or response-routing logic in the repository.
- `mcp-dependency-is-optional-and-unpinned` — `pyproject.toml` declares `mcp>=1.0` as an optional extra, so the installed SDK version must be verified separately.
- `installed-mcp-routing-not-observed` — The provided searches found no installed `ClientSession`, `call_tool`, `send_request`, or request-routing definitions, so SDK-level concurrency safety cannot be confirmed from these observations.
