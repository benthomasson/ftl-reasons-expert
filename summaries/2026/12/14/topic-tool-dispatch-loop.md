---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Locate the code that consumes `extract_tool_call` results and dispatches `search_beliefs` / `error` / other tools; this is the natural home for an `error` action

# Locating the tool-call dispatch site

## Where `extract_tool_call` results are consumed

The consumer lives in **`reasons/ask.py`**, inside the `ask()` function, at approximately **lines 514–561**. This is the tool-loop body that runs after the LLM responds.

Walking through the observed lines:

| Line | Code | Role |
|------|------|------|
| **111** | `def extract_tool_call(text):` | Definition — scans each line for a `{"tool": ...}` JSON object |
| **514** | `tool_call = extract_tool_call(response)` | **Consumes** the parsed dict into a local variable |
| **516** | `if tool_call is None:` | No-op guard — falls through to final synthesis when the model answered directly |
| **519** | `tool_name = tool_call.get("tool")` | Reads the `tool` dispatch key |
| **521** | `if tool_name == "search_beliefs":` | Branch 1 — native built-in tool |
| **522** | `query = tool_call.get("query", "")` | Extracts the query argument |
| **527** | `"tool_label": f'search_beliefs("{query}")',` | Builds the history entry shown back to the model |
| **536** | `args = {k: v for k, v in tool_call.items() if k != "tool"}` | **Generic dispatch path** — every remaining arg is forwarded to an MCP tool |
| **561** | `if extract_tool_call(response):` | Re-runs the parser after the response to decide whether to keep looping (MAX_ITERATIONS = 3 at line 375) |

So the shape of the dispatch is:

```
tool_call = extract_tool_call(response)      # 514
if tool_call is None:                        # 516  -> exit loop, synthesize
    ...
tool_name = tool_call.get("tool")            # 519
if tool_name == "search_beliefs":            # 521  -> built-in search
    query = tool_call.get("query", "")       # 522
    ...                                      # 523–528 (run search, append history)
else:                                        # 536  -> any other tool = MCP
    args = {k: v for k, v in tool_call.items() if k != "tool"}
    ...                                      # 537–~555 (bridge.call_tool)
```

## This is the natural home for an `error` action

The `if tool_name == "search_beliefs": ... else: ...` block at **lines 521–555** is the canonical dispatch site. Adding an `elif tool_name == "error":` branch immediately after line 521 (or just before the `else` at line 536) would give the LLM a way to explicitly signal that it cannot / should not proceed — parallel to how `search_beliefs` is handled as a first-class dispatch target rather than falling through the generic MCP catch-all.

The existing pattern to mimic:
- a specific branch keyed on `tool_name`
- a `tool_label` string appended to `tool_history` (see line 527) so the model sees what happened
- a `result` payload appended to the same history entry, which `build_ask_prompt` (line 133) later formats into the `## Additional search results` section

## Gap in the observations

The provided excerpt of `reasons/ask.py` only returns **lines 0–400**. Lines **401–566** (including the entire dispatch body at 514–561 and the loop termination / synthesis code) were **not included**. As a result:

- The `error` tool is **not** currently present — no match for `"error"` as a tool name appears in the observations.
- The exact `else:` branch body (lines ~537–555), which routes to `McpBridge.call_tool` (referenced in `reasons/mcp_client.py:4`), could not be inspected.
- The loop-control logic after line 561 (break vs. continue based on iteration count and MAX_ITERATIONS) is not visible.

To implement or verify an `error` action, re-read `reasons/ask.py` lines **500–566** to see the full branch body.

## Topics to Explore

- [function] `reasons/ask.py:ask` — The tool loop that calls `extract_tool_call` at line 514 and branches on `tool_name` at 519–536
- [function] `reasons/ask.py:extract_tool_call` — The parser at line 111 that decides whether a response is a tool call at all
- [file] `reasons/mcp_client.py` — The `McpBridge` used by the generic `else:` branch (line 536) to dispatch non-`search_beliefs` tools
- [function] `reasons/ask.py:_build_tools_section` — At line 353, where `search_beliefs` and MCP tool schemas are advertised to the model; adding an `error` action likely requires updating this too
- [file] `tests/test_ask.py` — Line 218+ show the mocked-LLM patterns used to exercise the tool loop; extend these for an `error` action

## Beliefs

- `extract-tool-call-consumed-in-ask` — The sole production consumer of `extract_tool_call` is `ask()` at `reasons/ask.py:514`; all other call sites are definitions or tests.
- `tool-dispatch-keyed-on-tool-field` — Dispatch branches on `tool_call.get("tool")` at `reasons/ask.py:519`, with `search_beliefs` handled by a dedicated `if` at line 521 and all other tools falling to the generic `else` at line 536.
- `mcp-tools-dispatched-via-args-dict` — Non-builtin tools are dispatched by reconstructing the argument dict from all keys except `"tool"` (`args = {k: v for k, v in tool_call.items() if k != "tool"}`, line 536) and forwarding to an MCP bridge.
- `tool-history-requires-tool-label-and-result` — Every dispatch branch must append a dict with both `tool_label` and `result` keys to `tool_history`; `build_ask_prompt` (line 133) reads these two keys when rendering the history section.
- `no-error-action-exists-yet` — No branch currently matches `tool_name == "error"`; only `search_beliefs` (line 521) and the generic MCP fallthrough (line 536) are present in the observed dispatch.
