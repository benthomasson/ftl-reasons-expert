---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Review the MCP spec section on `CallToolResult.isError` to confirm the "recoverable, feed to model" contract before choosing a policy.

# Reviewing `CallToolResult.isError` against the code

## What the observations actually contain

The snapshot **does not contain the MCP spec text**, and it does not contain any reference to `isError`, `is_error`, or `CallToolResult` anywhere in the codebase:

- `find_isError_and_CallToolResult_usage` → `total_count: 0`. There is no code in `reasons/` that inspects `result.isError` when a tool result comes back from an MCP server.
- `find_mcp_docs_mentions` → `total_count: 0`. No vendored spec, no doc comment, no constant that names the field.
- The only "error contract" language in the tree is `tests/test_ask_mcp.py:195` — *"MCP tool errors are captured in tool history, not raised."* — which is a test docstring, not the spec.

So to "confirm the recoverable, feed to model contract" I have to (a) state the spec contract from prior knowledge, (b) show what the code currently does, and (c) flag that the repo itself never encodes that contract.

## The spec contract (from MCP, not from this repo)

The MCP spec defines `CallToolResult` with an optional `isError: boolean` (default `false`). The intended semantics are:

- `isError: true` means **the tool ran but produced a failure** — API-side errors, missing resources, business-logic failures. The spec says these errors are **recoverable**: they should be surfaced back to the model as tool output so the model can retry or adjust.
- Protocol-level problems (unknown tool, malformed arguments, JSON-RPC failures) surface differently — as a protocol error / exception, not as `isError: true`.
- `isError: false` (with content) is the normal path.

So the "recoverable, feed to model" contract maps to: **when the client sees `isError: true`, it should capture the content as a tool result and feed it into the model loop, not raise.** This is exactly what `tests/test_ask_mcp.py:195` asserts for Python exceptions (`RuntimeError` from `call_tool`), but the analog for `isError` is **not implemented**.

## What the code currently does (and the gap)

### Client side — `reasons/mcp_client.py`

`McpBridge._call_tool_async` (roughly lines 103–111 of the file) does:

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

It **iterates `result.content` and discards everything else**, including `result.isError`. If a server returns `isError: true` with `content=[TextContent(text="relation 'foo' does not exist")]`, the bridge returns that string as a normal tool result. `ask.py` then has no way to distinguish "the tool succeeded and returned this text" from "the tool failed and here's the message."

Consequences:
- The contract at the protocol boundary (`isError: true` ⇒ recoverable content) is not honored.
- Conversely, the failure is not raised either — so the test at `test_ask_mcp.py:195` still passes only because the FakeBridge raises `RuntimeError`, which `ask` catches. A real `isError: true` result would silently enter tool history as ordinary text.
- If `result.isError` is meant to be a signal (e.g., "retry with different args" vs "final answer"), the client currently erases that signal.

### Server side — `reasons/mcp_server.py`

Every tool is a `@mcp.tool()` returning `str` (or `json.dumps(...)`). Validation failures are converted to `{"error": "..."}` payloads **inside the returned string** — see for example:

- `show` (line ~1 of tool body in `reasons/mcp_server.py`): `except KeyError: return json.dumps({"error": f"Node '{node_id}' not found"})`
- same pattern in `explain`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, and the `propose_*` tools.

Under FastMCP, raising from a tool handler is what populates `isError: true`; returning a string (even an error-shaped JSON) yields `isError: false`. So at present, **the server has effectively chosen the "errors as JSON text, never `isError`" policy** for domain errors. That's a second, parallel error channel to the one in the spec.

`tests/test_mcp_server.py` encodes this policy — e.g., `test_show_missing_returns_error` (line ~85), `test_retract_missing_returns_error` (line ~155), `test_assert_missing_returns_error` (line ~188) all assume `result["error"]` from a **successful** tool return. There is no test that asserts a tool result with `isError: true`.

### Test-only "recoverable" contract — `tests/test_ask_mcp.py`

`test_mcp_tool_error_handled` (docstring at line 195) is the only expression of the recoverable contract anywhere:

```python
bridge.call_tool = lambda name, args: (_ for _ in ()).throw(
    RuntimeError("connection lost"))
...
assert "alpha" in result.lower()
```

Note what this asserts and what it doesn't:
- ✅ It asserts that a **Python exception** from the bridge (i.e., transport failure) is captured, and `ask` continues to a final answer.
- ❌ It says nothing about `isError: true` on a successfully-returned `CallToolResult`, because `FakeBridge.call_tool` returns a raw string and never constructs a `CallToolResult`.

`ask.extend` also bumps `max_iterations` to 5 when MCP servers are present (`test_max_iterations_bumped_with_mcp`, line ~215), which is consistent with "errors are recoverable and you get more turns to self-correct" — but that behavior was chosen independent of any `isError` handling.

## Bottom line for the policy question

Before choosing a policy, you need the missing inputs:

1. **The spec section itself.** It isn't in the snapshot. Pull the `CallToolResult` schema and prose from the version of `mcp` you pin (`mcp>=1.0` is the constraint in `reasons/mcp_client.py`, resolved via `pip show mcp`).
2. **What your pinned SDK does with handler exceptions.** FastMCP's behavior around `isError` has changed across versions — confirm whether a `KeyError` raised from a `@mcp.tool()` currently produces `isError: true` content, or a JSON-RPC protocol error, on the version you ship.
3. **What downstream `ask.py` does with the string it receives.** The client flattens to text, so any policy you pick has to live in `McpBridge._call_tool_async` (to preserve the signal) and in `ask.py` (to react to it), not just in the server.

Given what the code actually does, the two policies on the table are:

- **"Errors as content" (current server behavior).** Simple, works today, but conflates success and failure; the model must parse JSON to notice `{"error": ...}`. Honors nothing about `isError`.
- **"Errors as `isError: true`" (spec contract).** Requires the client to stop discarding `result.isError` and to route that result back into tool history rather than treating it as a normal answer. That's a one-line-ish change in `_call_tool_async` plus an `ask.py` branch, and it would make `test_mcp_tool_error_handled` (test_ask_mcp.py:195) actually test the contract it claims to.

## Topics to Explore

- [general] `mcp-spec-calltoolresult-schema` — Fetch the exact `CallToolResult` definition and its `isError` prose from the pinned `mcp>=1.0` version; the repo snapshot has zero mentions of it, so the contract must be re-sourced externally.
- [file] `reasons/mcp_client.py` — The only place a `CallToolResult` crosses from async SDK into synchronous app code; `_call_tool_async` is where `isError` is silently dropped.
- [function] `reasons/mcp_client.py:_call_tool_async` — The exact line that iterates `result.content` and discards `result.isError`; the natural home for a policy switch.
- [file] `tests/test_mcp_server.py` — Confirms the *server-side* policy: domain errors are returned as `{"error": ...}` JSON strings, never via `isError`, so a client-side fix alone won't change server behavior.
- [function] `reasons/ask.py:ask` — Consumes the flattened tool string; needs the recoverable-vs-terminal branch if the client starts surfacing `isError: true` distinctly.

## Beliefs

- `no-code-references-calltoolresult-iserror` — Neither `reasons/` nor `tests/` contains any reference to `isError`, `is_error`, or `CallToolResult` (search returned 0 matches).
- `mcp-client-drops-iserror` — `McpBridge._call_tool_async` iterates only `result.content` and returns a joined string, discarding `result.isError` entirely.
- `mcp-server-returns-errors-as-json-content` — Domain error paths in `reasons/mcp_server.py` (e.g., `show`, `retract`, `assert_belief`, `trace`) return `json.dumps({"error": ...})` from a successful tool call rather than raising, so the server never sets `isError: true` for those cases.
- `test-ask-mcp-covers-transport-errors-not-iserror` — `tests/test_ask_mcp.py:195` asserts that a Python `RuntimeError` from the bridge is captured and not raised; it does not exercise a `CallToolResult` with `isError: true`.
- `ask-catches-bridge-exceptions-enables-recovery` — `reasons.ask.ask` catches exceptions from `bridge.call_tool` and appends them to tool history, which is the current implementation of the "recoverable" contract (independent of `isError`).
