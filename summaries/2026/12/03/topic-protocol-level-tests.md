---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: No current test drives the JSON-RPC wire; a malformed-JSON / unknown-method / bad-params test set is what would empirically confirm FastMCP's emission range.

## What the claim means

The statement has two halves:

1. **"No current test drives the JSON-RPC wire."** All existing MCP tests exercise Python functions directly; none of them boot a server process, wrap the transport, or send/receive actual JSON-RPC frames.
2. **Therefore, to know FastMCP's *emission range* — the specific error codes and envelope shapes it produces for bad input — you need a test set that feeds malformed JSON, unknown methods, and bad params into the wire and inspects the frames that come back.**

"Emission range" here means: which JSON-RPC error codes (`-32700` parse error, `-32601` method not found, `-32602` invalid params, etc.) does the installed FastMCP version actually emit, and what does the envelope look like (`id` echo, `error.data`, protocol version, etc.)? None of that is observable from the current test suite.

---

## What the code actually tests (and what it doesn't)

### The tests stop at the Python call boundary

`tests/test_mcp_server.py` imports `from reasons import mcp_server` and then calls the decorated tool functions **as plain Python functions**:

- `mcp_server.search("true")` — `tests/test_mcp_server.py`, `TestSearchTool`
- `mcp_server.show("premise-a")` — `TestShowTool`
- `mcp_server.show("nonexistent")` — `TestShowTool.test_show_missing_returns_error`

But `reasons/mcp_server.py:16` imports the MCP SDK:

```python
from mcp.server.fastmcp import FastMCP
```

and `reasons/mcp_server.py:25` instantiates it:

```python
mcp = FastMCP("reasons")
```

Calling a decorated function like `mcp_server.show(...)` bypasses FastMCP entirely. FastMCP's `@mcp.tool()` decorator returns the original function (or a thin wrapper) so that direct calls still work — which is exactly why the tests pass, and exactly why they prove nothing about the wire.

### The "error" assertions test the wrong layer

Look at `reasons/mcp_server.py` around `show` / `explain` / `retract`:

```python
try:
    return json.dumps(api.show_node(node_id, db_path=_get_db()), indent=2)
except KeyError:
    return json.dumps({"error": f"Node '{node_id}' not found"})
```

The `{"error": ...}` string is produced by the **tool body**, not by FastMCP's protocol layer. `TestRetractTool.test_retract_missing_returns_error` and friends assert this stringified dict, which has nothing to do with what the server emits over the wire for a bad request.

Two full protocol behaviors **sit in front of** those tool bodies and are never touched:

1. **Arg validation.** FastMCP validates the incoming `arguments` object against the tool's JSON schema before calling the function. A request like `{"name": "show", "arguments": {"node_id": 42}}` will be rejected at the protocol layer (`-32602 invalid params`) and **never reach** `show()`. No test sends an `arguments` payload through FastMCP, so this layer is invisible.
2. **Method routing / JSON parsing.** Unknown tool names and malformed JSON payloads are handled by FastMCP's dispatcher, not by any code in this repo.

### The client bridge is mocked out

`reasons/mcp_client.py` is the only place the real transport is used:

- `reasons/mcp_client.py:15` — `from mcp.client.stdio import stdio_client`
- `reasons/mcp_client.py:69` — `async with stdio_client(server_params) as (read, write):`

In `tests/test_ask_mcp.py`, `FakeBridge` (top of file) replaces `McpBridge` entirely — it returns `json.dumps({"tool": name, "args": arguments, "result": "ok"})` and never opens a subprocess. `TestAskWithMcpDispatch.test_mcp_tool_dispatched` merely asserts the mock was called. So the actual client↔server handshake — `session.initialize()`, `session.list_tools()`, `session.call_tool(...)` — is never exercised by a test. There is a real gap between `mcp_client.py` and its tests.

### The entry point

`pyproject.toml` declares `reasons-mcp = "reasons.mcp_server:main"`. `main()` is not in the 400 lines returned from `reasons/mcp_server.py` (the file is 600 lines total), but it presumably calls `mcp.run()` (FastMCP's default stdio transport). That `run()` is the process that actually parses bytes off stdin — and it has zero test coverage.

### Note on the search result

`find_mcp_references_in_tests` returned `matches: []`, but the visible contents of `tests/test_mcp_server.py` and `tests/test_ask_mcp.py` obviously contain `mcp_server` / `MCP`. That search result is unreliable — probably a path-scoping or regex issue in the tool. Trust the direct file observations, not the empty match list.

---

## What a wire-level test set would actually need

To empirically confirm FastMCP's behavior, tests would need to do at minimum one of:

- **Use `stdio_client` from `reasons/mcp_client.py`** to spawn `reasons-mcp` as a subprocess (with `REASONS_DB` pointed at a tmp db), then send raw JSON-RPC frames — i.e., bypass `ClientSession.call_tool` and write JSON to the stdin pipe.
- **Or call `mcp.run()` under a controlled transport** and capture stdout.

The three concrete cases the claim calls out map to three protocol-level assertions:

| Case | What to send | What to assert |
|---|---|---|
| Malformed JSON | `not json\n` | Response with `error.code == -32700` (`ParseError`); envelope well-formed |
| Unknown method | `{"jsonrpc":"2.0","id":1,"method":"no/such","params":{}}` | Response with `error.code == -32601` (`MethodNotFound`); `id == 1` echoed |
| Bad params | `{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"show","arguments":{"node_id":42}}}` | Either `-32602` (`InvalidParams`) **or** a tool-level `{"error":...}` — the test documents which, per FastMCP version |

The "emission range" wording matters because FastMCP's actual behavior for each of these is version-dependent (`mcp>=1.0` in `pyproject.toml` — a wide range). A test set pins down which of the two error channels (protocol-level vs tool-body string) answers each malformed input.

---

## What's insufficient in the current observations

- `reasons/mcp_server.py` is truncated at 400/600 lines; `main()` and any `mcp.run()`-related code are not shown, so I can't confirm the exact transport (`mcp.run()` vs `mcp.run(transport="streamable-http")`).
- The installed `mcp`/FastMCP version is not recorded (only the loose `>=1.0` constraint), so "emission range" cannot be pinned to a concrete SDK release from these observations alone.
- Whether FastMCP is invoked with `stateless_http` / `json_response` kwargs is not visible.

Everything else the claim needs is directly supported by the test files.

---

## Topics to Explore

- [file] `reasons/mcp_client.py` — The only place `stdio_client` is used; a wire-level test would need to bypass `ClientSession`'s typed wrapper here to send raw frames.
- [function] `reasons/mcp_server.py:main` — Entry point for `reasons-mcp`; determines which transport `FastMCP.run()` uses and therefore which bytes hit the wire.
- [general] `fastmcp-error-code-map` — Which exceptions FastMCP raises for parse / method-not-found / invalid-params, and how it maps them to `-32700` / `-32601` / `-32602`. Version-dependent; needs pinning.
- [general] `mcp-sdk-version-pinning` — `pyproject.toml` only requires `mcp>=1.0`; emission range is a function of the actual installed version, so tests should record or constrain it.
- [file] `tests/test_ask_mcp.py` — `FakeBridge` bypasses `McpBridge`; a wire test would need to swap in the real bridge to close the client-side gap.

---

## Beliefs

- `mcp-server-tests-bypass-fastmcp` — All tests in `tests/test_mcp_server.py` call decorated tool functions directly as Python functions, never through `FastMCP`'s dispatcher or transport.
- `mcp-bridge-is-uncovered-by-tests` — `McpBridge` in `reasons/mcp_client.py` (which uses `stdio_client` at line 69) is replaced by `FakeBridge` in `tests/test_ask_mcp.py`, so no test exercises the real stdio transport.
- `tool-body-error-strings-precede-wire-errors` — The `{"error": ...}` assertions in the tests reflect `try/except` in the tool bodies (`reasons/mcp_server.py` `show`, `explain`, `retract`, etc.), not protocol-level JSON-RPC error envelopes.
- `fastmcp-validates-params-before-tool-body` — FastMCP validates `arguments` against the tool's JSON schema before invoking the function, so bad-param requests never reach the tool's own `try/except` and produce a different error shape.
- `mcp-version-constraint-is-loose` — `pyproject.toml` declares `mcp = ["mcp>=1.0"]`, so the observable emission range (parse-error / method-not-found / invalid-params codes) depends on whichever SDK version is installed.
