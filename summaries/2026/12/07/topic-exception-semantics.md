---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Decide whether invalid bridges should raise `TypeError`, `ValueError`, or preserve `AttributeError`, and whether callers depend on that behavior.

## Decision

**Preserve `AttributeError` for now.** The observed code has no central bridge validation and no `AttributeError` handling, so invalid bridge objects currently fail naturally when call sites invoke the expected duck-typed methods.

Evidence:

- `reasons/ask.py:355-356` calls `bridge.list_tools()` directly for each object in `mcp_servers`.
- `reasons/ask.py:376-377` calls `bridge.get_instructions()` directly.
- `reasons/ask.py:486-488` calls `bridge.list_tools()` again and then indexes `tool["name"]`.
- `reasons/ask.py:535-539` looks up a bridge in `mcp_tool_map` and calls `bridge.call_tool(tool_name, args)`.

If an object in `mcp_servers` lacks one of those methods, Python will raise `AttributeError` at the first missing-method call. There is no `validate_bridge` definition, no `Bridge` symbol definition in the observations, and no `AttributeError` handling anywhere in the observed matches. So the current de facto contract is duck typing plus natural `AttributeError`.

`TypeError` would be reasonable **only if** a new explicit validation boundary were introduced, e.g. `validate_bridge(obj)` raising `TypeError` because the object does not satisfy the bridge protocol/type. `ValueError` is a weaker fit here: an invalid bridge is primarily a type/protocol mismatch, not a valid bridge with a bad value. But adding such validation now would change behavior at existing call sites, so it should be accompanied by tests and caller review.

### Do callers depend on this behavior?

There is **no evidence of explicit dependency** on a specific exception type:

- No `AttributeError` handling appears in the observations.
- No invalid-bridge tests or mentions appear.
- `tests/test_ask_mcp.py` uses `FakeBridge` objects that provide the expected interface, e.g. `bridge = FakeBridge(tools=[...])` at line 45 and `bridge.call_tool` usage around lines 163-168.
- `reasons/cli.py:1432-1434` constructs a concrete `McpBridge(cmd)`, calls `connect()`, and appends it to `mcp_servers`. That path does not exercise invalid bridge objects.

So callers depend on the **method contract** (`list_tools`, `get_instructions`, `call_tool`) more than on the exception class. They do not catch `AttributeError`, meaning changing it to `TypeError` or `ValueError` would not be handled at these call sites and could alter failure behavior, logs, and tests. Therefore, the least disruptive decision is to preserve `AttributeError` unless intentionally adding validation and updating callers/tests.

The observations are missing the full implementation of `McpBridge` in `reasons/mcp_client.py`, any callers that pass `mcp_servers` into `ask()`, and explicit invalid-bridge tests. Those would be needed to make a stronger compatibility guarantee.

## Topics to Explore

- [file] `reasons/mcp_client.py` — Defines the concrete MCP bridge; inspect the real bridge protocol and what methods/attributes callers expect.
- [function] `reasons/ask.py:_build_tools_section` — First consumer of `bridge.list_tools()`; check whether failures are intentionally allowed to propagate.
- [function] `reasons/ask.py:ask` — Dispatches tool calls through `bridge.call_tool`; verify how bridge errors surface to users.
- [file] `tests/test_ask_mcp.py` — Uses `FakeBridge`; look for missing invalid-bridge tests and expected error semantics.
- [general] `error-handling-strategy` — Decide whether bridge protocol mismatches should be validated centrally or remain natural `AttributeError`s.

## Beliefs

- `mcp-bridge-calls-are-duck-typed` — Call sites invoke `list_tools`, `get_instructions`, and `call_tool` directly on objects in `mcp_servers` without a central validation layer.
- `missing-bridge-method-causes-attributeerror` — If an object in `mcp_servers` lacks `list_tools`, `get_instructions`, or `call_tool`, the first corresponding call in `reasons/ask.py` raises `AttributeError`.
- `no-attributeerror-handling-exists` — The observed code contains no `AttributeError` handling.
- `invalid-bridge-behavior-is-untested` — Observed tests use `FakeBridge` with required methods but do not test invalid bridge objects.
- `mcp-bridge-construction-uses-mcpbridge` — `reasons/cli.py:1432` constructs `McpBridge(cmd)` and appends it after `connect()`.
