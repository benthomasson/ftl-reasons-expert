---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Whether protocol-level `isError=True` should short-circuit the `ask` tool loop instead of being re-prompted.

# Should `isError=True` short-circuit the `ask` tool loop?

## What the observations actually show

The most important signal is the **negative** result of the two grep-style searches:

- `find_isError_references` → **0 matches**
- `find_is_error_references` → **0 matches**

Nothing in `reasons/ask.py`, `reasons/mcp_client.py`, `tests/test_ask_mcp.py`, or elsewhere inspects `CallToolResult.isError`. The MCP protocol's tool-level error flag is currently *completely invisible* to this codebase.

The reader should also be aware of a caveat: `find_ask_loop_tool_references` (pattern `"tool"`) also returned 0 matches, which is clearly wrong for a file that contains `tool_history`, `_build_tools_section`, etc. So treat the search tool's results with some skepticism and lean on the actual file reads.

### What the code does today

**In `reasons/mcp_client.py`** (`_call_tool_async`, roughly lines 92–100):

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

This is the only place MCP tool results are consumed. `result.isError` — a standard field on `CallToolResult` in the MCP spec, distinct from `result.content` — is **dropped on the floor**. Whatever text the server returned (which on `isError=True` is conventionally an error message) is handed back as if it were a normal successful result.

**In `reasons/ask.py`** (the loop beginning around line 490, though the dispatch/append portion is past the 500-line cutoff):

- `MAX_ITERATIONS = 3` (near line 310) bounds the loop; with MCP servers, `max_iters` is raised to at least 5 (`max(MAX_ITERATIONS, 5)`).
- Per the test `tests/test_ask_mcp.py:203–232` (`test_mcp_tool_error_handled`), a **Python exception** raised by `bridge.call_tool` is captured into `tool_history` rather than raised — the loop continues and the model is re-prompted.
- Per `test_max_iterations_bumped_with_mcp` (`:234–245`), the loop simply keeps re-invoking until the iteration budget is exhausted or the model answers without a tool call.

So the codebase already has a *two-tier* implicit policy:
- Transport/protocol **exceptions** → captured, re-prompted.
- Protocol-level `isError=True` → **not noticed at all** (silently treated like success content).

### What the MCP spec intends for `isError=True`

The MCP specification explicitly says that when `isError` is `true`, the `content` field still carries valid content (typically an error description) and **clients should pass it to the LLM**, because tool-level errors are usually recoverable — bad SQL, missing argument, unknown table — and the model can often correct itself on the next turn.

That is the opposite of short-circuiting. A hard short-circuit on `isError=True` would break legitimate retry/recovery flows (e.g., the model issues `{"tool": "execute_query", "sql": "SELECT * FOM t"}` → server errors → model wants to fix the typo). The bounded loop (`MAX_ITERATIONS`, and the `max_iters = 5` bump for MCP) already prevents runaway retries.

### Recommendation: don't short-circuit — but *do* surface the flag

The correct answer to "should `isError=True` short-circuit the loop?" is **no, it should not short-circuit for the first (or a small number of) failures**, but the current code is *also* wrong in a subtler way: it fabricates a successful-looking result out of an error payload. That has real consequences:

1. The `tool_history` entries are rendered by `build_ask_prompt` / `build_final_prompt` as:
   ```
   ### Tool call: {tool_label}

   {result}
   ```
   There is no `[error]` marker. The model sees the error text with the same shape as a successful result and may misinterpret it as data.

2. `_call_tool_async` returns a bare string, so `ask.py` — which is the layer that decides whether to continue the loop — has no way to distinguish "tool succeeded, content happens to mention a problem" from "tool failed and this is an error message." Even a hybrid policy (e.g., "short-circuit after 2 consecutive tool errors") is impossible with the current plumbing.

**Suggested minimal change (not a short-circuit):**

- Change `_call_tool_async` to return something structured — e.g., `{"is_error": bool(result.isError), "text": joined_text}` — or, less invasively, prefix the joined text with `"[tool error] "` when `result.isError` is true so the prompt naturally informs the model.
- In `ask.py`'s loop (the ~50 lines not shown, around 500–566), attach that flag to each `tool_history` entry and render it in `build_ask_prompt`/`build_final_prompt` (e.g., `### Tool call: {label} [ERROR]`).
- Optionally, add a bounded backstop: after *N* consecutive `isError=True` results, stop calling the tool again and force the final-answer path (`build_final_prompt`). This preserves the spec's recovery semantics while still preventing the loop from burning its whole iteration budget on a persistently broken tool.
- Preserve the existing behavior for Python exceptions (already captured in history) — that is closer to "transport failure" semantics and is arguably a *better* candidate for early termination than `isError=True` is, but the current implementation already just re-prompts it.

**Bottom line:** `isError=True` is an *informational, recoverable* signal by spec — re-prompting is correct. Short-circuiting would be wrong. But silently swallowing the flag (what the code does now) is also wrong, because the model is re-prompted with error text disguised as success text. Surface the flag in `tool_history`, keep the loop bounded, and reserve hard termination for transport-level failures (or N consecutive errors), not the protocol flag itself.

## What's missing from these observations

- **`reasons/ask.py` lines 500–566** — the actual loop body: how `call_tool` exceptions are caught, how `tool_history` entries are appended, how `search_beliefs` results are formatted. The recommendation above depends on seeing that code.
- **`reasons/llm.py:invoke_model`** — the actual LLM call; relevant if you want to add a system-level "tool errors are transient, retry with corrected inputs" instruction.
- **The MCP SDK `CallToolResult` definition** — to confirm `isError` is exposed as `result.isError` (vs `result.is_error`) in the pinned `mcp>=1.0` version. The naming choice in `_call_tool_async` matters for the fix.
- **Prompt template behavior** — `ASK_PROMPT` / `FINAL_ASK_PROMPT` already tell the model "the system will run the tool and give you the results," but there's no instruction about how to react to a failed tool call. That matters for whether re-prompting actually leads to self-correction.

## Topics to Explore

- [function] `reasons/mcp_client.py:_call_tool_async` — Where `result.isError` is silently discarded; the single best place to start surfacing tool-level errors.
- [file] `reasons/ask.py` — Specifically lines ~490–566 (tool dispatch/loop body) and the `tool_history` rendering in `build_ask_prompt`/`build_final_prompt`; decide where to annotate errors and/or enforce a consecutive-error backstop.
- [function] `reasons/ask.py:build_ask_prompt` — How `tool_history` entries are rendered into the prompt; add an `[ERROR]` marker here to make failures visible to the model.
- [general] `mcp-isError-semantics` — Review the MCP spec section on `CallToolResult.isError` to confirm the "recoverable, feed to model" contract before choosing a policy.
- [repo] `modelcontextprotocol/python-sdk` — Check the exact attribute name (`isError` vs `is_error`) and default on `CallToolResult` for the pinned `mcp>=1.0`.

## Beliefs

- `mcp-client-ignores-iserror` — `_call_tool_async` in `reasons/mcp_client.py` never reads `result.isError`, so protocol-level tool errors are propagated to `ask.py` as ordinary success content.
- `ask-tool-loop-reprompts-on-exceptions` — Per `tests/test_ask_mcp.py:test_mcp_tool_error_handled`, Python exceptions raised by `bridge.call_tool` are captured into `tool_history` and the loop continues rather than propagating.
- `ask-tool-loop-is-bounded` — The loop is capped by `MAX_ITERATIONS = 3`, raised to at least 5 when MCP servers are present (`max(MAX_ITERATIONS, 5)`), preventing unbounded retries.
- `tool-history-rendering-lacks-error-marker` — `build_ask_prompt` and `build_final_prompt` render each `tool_history` entry as `### Tool call: {tool_label}\n\n{result}` with no indication of failure state.
- `iserror-handling-requires-mcp-client-change` — `ask.py` cannot implement any `isError`-aware policy (annotate, short-circuit, or count consecutive errors) until `mcp_client._call_tool_async` returns the flag alongside the text.
