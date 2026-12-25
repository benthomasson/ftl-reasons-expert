---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Understand exactly how FastMCP turns an uncaught exception into a protocol error vs a tool result, which is the real reason for the `{"error": ...}` convention.

# How FastMCP Turns an Uncaught Exception into a Protocol Error vs a Tool Result

## The one-paragraph version

MCP has **two wire-level error channels**, and neither of them can carry your structured data. If a tool function raises, the SDK either (a) flattens it into a **JSON-RPC protocol error** — often with the message literally replaced by `"Internal Server Error"` — or (b) converts it into a **`CallToolResult` with `isError: true`** containing a plain-text blob. In both cases the exception's structured content is destroyed, the exact behavior depends on which `mcp` SDK version happens to be installed, and the client library either *raises* (protocol error) or hands back a stringly result the host may treat as a hard failure. The `{"error": ...}` convention in `reasons/mcp_server.py` sidesteps all of this: expected failures are returned as **normal, successful tool results** (`isError=false`) whose payload is a JSON string the LLM can parse and recover from. That's the real reason the convention exists.

## The three possible outcomes of a tool call

| Channel | What's on the wire | Who uses it in this repo | What the model/client gets |
|---|---|---|---|
| **Protocol error** | JSON-RPC response has an `error` object: `{"code": 0, "message": "Internal Server Error"}` | Nobody, deliberately — only if a bug escapes | SDK client's `call_tool` **raises** `McpError`; your message is gone (server log only) |
| **`isError: true` result** | `result.content[0].text` = a plain string, `result.isError = true` | Never (grep for `ToolError\|isError\|is_error`: **0 matches**); only the SDK itself, for argument-validation failures | Model sees text, but unstructured; hosts/frameworks may treat it as a terminal failure |
| **`isError: false` result with error payload** | `result.content[0].text` = `'{"error": "node not found: nonexistent"}'` | **Every tool, for every expected failure** | Model reads structured JSON inside a *successful* call and can self-correct |

## The mechanics, step by step

**1. Registration.** `reasons/mcp_server.py:16` imports `from mcp.server.fastmcp import FastMCP` — note this is the SDK's *built-in* FastMCP (`mcp.server.fastmcp`), not the third-party `fastmcp` package. Line 25 creates `mcp = FastMCP("reasons")`. When you write `@mcp.tool()`, FastMCP registers your function in its internal `ToolManager` and **returns the function unchanged**. That last detail matters: it's why `tests/test_mcp_server.py` can call `mcp_server.show("premise-a")` directly (line ~87) and `json.loads` the result — the tests exercise the *tool-function contract*, not the protocol layer.

**2. The dispatch path.** On an incoming `tools/call` request, the low-level `mcp.server.lowlevel.server.Server` dispatches to FastMCP's registered handler → `ToolManager.call_tool(name, arguments)` → `Tool.run(arguments)`, which pydantic-validates arguments against the JSON schema derived from your signature. If validation fails, FastMCP raises `ToolError` ("Error validating arguments for tool ...") — that's the SDK's sanctioned channel for *structural* argument errors, and it surfaces as an `isError: true` result. **But the SDK cannot schema-validate semantic failures** — "node doesn't exist", "nogood needs ≥2 nodes", "supersede requires `text`". Those must be caught in the tool body.

**3. What happens if your exception escapes.** An exception that propagates out of the handler hits the low-level server's request dispatcher (`_handle_request` in `mcp/server/lowlevel/server.py` of the SDK): `McpError` becomes a JSON-RPC error with its own code; **every other exception is logged and replaced with a generic protocol error** (`code: 0`, `"Internal Server Error"` — the traceback is only exposed if `mask_error_details=False`). The SDK client then *raises* rather than returning a result. Across the 1.x line the exact mapping of uncaught tool exceptions (protocol error vs `isError` result) has shifted between releases — and since `pyproject.toml` declares `mcp = ["mcp>=1.0"]` with **no upper bound**, this repo cannot depend on any particular behavior. (The exact code in your installed version should be verified — see Topics to Explore.)

**4. What happens to a return value.** Whatever your tool returns is wrapped into a `CallToolResult`; a `str` becomes `TextContent(type="text", text=...)` with `isError=false` — on every 1.x version. So `json.dumps({"error": ...})` is guaranteed to arrive at the model as readable, parseable JSON inside a *successful* tool call.

## The evidence in this codebase

The test file defines the contract precisely. `test_show_missing_returns_error` (`tests/test_mcp_server.py:91–93`):

```python
result = json.loads(mcp_server.show("nonexistent"))
assert "error" in result
```

The same pattern — `json.loads(...)`, `"error" in result`, **never** `pytest.raises` — repeats for `retract` (:157–159), `assert_belief` (:171–173), `what_if` (:190–192), `nogood` (:214–216), `trace` (:226–228), `propose_nogood` missing-node (:280–283) and too-few (:285–287), `what_if` supersede missing-text (:375–378), and `propose_retract` (:397–399). Note the boundary the convention draws: `test_add_with_missing_sl_creates_out` (:142–146) shows that a derived node with a nonexistent antecedent is a **valid state** (node created, `truth_value: "OUT"`), not an error — the `"error"` key is reserved for genuine failures.

And the negative evidence: the grep for `ToolError|isError|is_error` returns **zero matches**. The SDK's error channels are deliberately unused. Every expected failure rides the success channel.

## Why this is the "real reason"

1. **The model must see the error, structured.** A protocol error may never reach the model, or reaches it as "Internal Server Error". The MCP spec itself says tool-execution errors should use `isError: true` *so the LLM can see and address them* — this repo takes that one step further: not just visible, but machine-parseable (`{"error": "..."}` in the same JSON shape as every other tool response).
2. **Version independence.** With a floating `mcp>=1.0` floor, the return-value channel is the only error channel whose semantics are guaranteed stable.
3. **Uniform client code.** Every consumer — `reasons/mcp_client.py`, the CLI, or an agent framework — parses one thing: a JSON string, then checks for the `"error"` key. Protocol errors would raise; `isError` results would need a separate branch.
4. **Testability without a transport.** Because `@mcp.tool()` returns the original function, the error contract lives in the return type and is unit-testable exactly as the tests do it.

## What the observations don't show (insufficiencies)

- **`reasons/mcp_server.py` itself** — only lines 16 and 25 were observed. We can't see *how* the `"error"` key is produced (per-tool `try/except`, a shared helper/decorator, or pass-through from `reasons/api.py`, which CLAUDE.md says "returns dicts").
- **The grep for `"error"` returned 0 matches**, which contradicts the test file content (`assert "error" in result` appears a dozen times in the returned excerpt). That search was evidently mis-scoped or mis-quoted — don't trust it as evidence about the implementation.
- **The installed `mcp` SDK source/version** — the exact exception→error plumbing is the crux of the question and lives in site-packages, not this repo.
- **`reasons/mcp_client.py`** — the shim (`reasons_lib/mcp_client.py:1`) re-exports it, but we don't have the consumer-side handling.
- **`tests/test_mcp_server.py` lines 401–641** — only 400 of 641 lines were returned; end-to-end session tests (if any) may live there.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Only lines 16 and 25 were observed; read the tool bodies to see whether the `"error"` key comes from per-tool try/except, a shared helper, or pass-through from `reasons/api.py`
- [repo] `modelcontextprotocol/python-sdk` — Read `_handle_request` and `call_tool` in `src/mcp/server/lowlevel/server.py` plus `Tool.run` in `src/mcp/server/fastmcp/tools/base.py` of the *installed* version to pin exactly where `ToolError` and generic exceptions diverge into `isError` results vs protocol errors
- [file] `reasons/mcp_client.py` — The consumer-side counterpart; shows how a client must distinguish JSON-RPC errors (raised `McpError`), `isError` results, and `{"error": ...}` payloads
- [general] `mcp-spec-error-channels` — The MCP specification's Tools → Error handling section, which mandates `isError: true` over protocol errors for tool failures and explains the "LLM can see and address the error" rationale this repo extends
- [file] `tests/test_mcp_server.py` — Lines 401–641 were not returned; check whether any end-to-end session tests exercise `isError`/protocol-error behavior, versus the direct-function-call tests in lines 1–400

## Beliefs

- `expected-tool-failure-returns-error-key` — Every MCP tool reports an expected failure (missing node, invalid action, too-few nogood nodes) as a JSON string containing an `"error"` key, never by raising; e.g. `json.loads(mcp_server.show("nonexistent"))` contains `"error"`
- `error-key-convention-bypasses-iserror` — The codebase contains zero references to `ToolError`, `isError`, or `is_error`, so all expected failures travel as `isError=false` tool results and the SDK's `isError` channel is reachable only via SDK-internal argument validation
- `fastmcp-tool-decorator-preserves-function` — `@mcp.tool()` registers the function with FastMCP's ToolManager and returns it unchanged, which is why `tests/test_mcp_server.py` can call `mcp_server.show(...)` directly and `json.loads` the return value with no transport
- `uncaught-exception-flattens-to-generic-error` — An exception escaping a tool function never produces the tool's structured JSON; the mcp SDK converts it into a generic protocol error ("Internal Server Error") or, version-dependently, a plain-text `isError=true` result
- `mcp-dependency-floor-leaves-exception-semantics-unpinned` — `pyproject.toml` declares `mcp>=1.0` with no upper bound, so exception-to-error mapping can change between installs; the return-value convention is the only version-stable error channel
