---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Explores how many LLM calls normal non-simple mode makes when the model emits `search_beliefs` tool requests.

## Normal non-simple mode call count with `search_beliefs`

Normal non-simple mode is the `ask(..., simple=False, dual=False)` path in `reasons/ask.py`. It skips the single-pass branch at `reasons/ask.py:433` and enters the TMS tool loop.

Relevant mechanics:

- The module-level `MAX_ITERATIONS = 3` in `reasons/ask.py` caps the normal tool loop at 3 iterations when no MCP servers are configured.
- Each loop iteration calls `invoke_model(...)` exactly once.
- On iterations before the last, `ask` uses `build_ask_prompt(...)`, which includes the `search_beliefs` tool definition.
- On the last loop iteration, `ask` uses `build_final_prompt(...)`, which has no tool definition.
- After each LLM response, `extract_tool_call(response)` is called at `reasons/ask.py:514`.
- If the response is not a tool call, `ask` returns immediately at `reasons/ask.py:516`.
- If the response is `search_beliefs`, the code reads `query` at `reasons/ask.py:522`, builds a label at `reasons/ask.py:527`, runs the belief search, appends the result to `tool_history`, and loops again.
- If the loop exhausts because every round requested a tool, `ask` makes one additional post-loop final synthesis call. If that post-loop response also contains a tool call, `reasons/ask.py:561` detects it and returns the accumulated belief context rather than executing another tool request.

So, without MCP servers, the TMS path in normal non-simple mode can make:

| Scenario | LLM calls |
|---|---:|
| Direct answer, no tool request | 1 |
| `search_beliefs` once, then answer | 2 |
| `search_beliefs` twice, then answer | 3 |
| `search_beliefs` on all 3 loop rounds, then final synthesis | 4 |
| Final synthesis also emits a tool call | 4; tool is not executed |

The tests confirm this behavior:

- `tests/test_ask.py` `test_tool_call_then_answer` uses a `search_beliefs` mock around line 218 and asserts `call_count[0] == 2`.
- `tests/test_ask.py` `test_final_tool_call_triggers_extra_synthesis` uses a `search_beliefs` mock around line 284 and asserts `calls[0] == 4`.
- `tests/test_ask.py` `test_extra_synthesis_tool_call_returns_beliefs` around lines 343–345 shows that an always-tool-call model does not cause unbounded calls; the extra synthesis tool call is not executed.

With MCP servers configured, `ask` changes `max_iters` to `max(MAX_ITERATIONS, 5)`, so the loop can run up to 5 LLM calls. If the fifth/final loop call still emits a `search_beliefs` request, the post-loop synthesis can add one more call, making the maximum 6 in that configuration.

A caveat: the `ask` docstring at `reasons/ask.py:394-398` says dual non-simple mode makes “up to 5” calls: “up to 3 TMS tool-loop rounds + 1 FTS + 1 merge.” That appears to count 3 TMS loop rounds, while `test_final_tool_call_triggers_extra_synthesis` shows the TMS path can actually use 4 calls when the final loop round still requests a tool. That discrepancy matters only if you are budgeting dual-mode calls.

## Topics to Explore

- [function] `reasons/ask.py:ask` — Inspect the exact post-loop synthesis block around lines 548–561 and confirm how tool calls on the final synthesis response are handled.
- [function] `reasons/ask.py:extract_tool_call` — Understand how JSON tool requests are detected and why only the first valid tool-call line wins.
- [file] `tests/test_ask.py` — Read the mocked-LLM tests around lines 218, 284, and 343 to see call-count assertions for `search_beliefs`.
- [general] `mcp-tool-loop-scaling` — Explore how `max_iters = max(MAX_ITERATIONS, 5)` changes the call budget when MCP servers are attached.
- [general] `dual-mode-call-budget` — Reconcile the `ask` docstring’s “up to 5” dual non-simple claim with the extra-synthesis behavior demonstrated by `test_final_tool_call_triggers_extra_synthesis`.

## Beliefs

- `normal-non-simple-uses-max-iterations-3` — Without MCP servers, the normal non-simple TMS loop is capped by `MAX_ITERATIONS = 3`.
- `search-beliefs-request-consumes-one-loop-llm-call` — Each `search_beliefs` response is parsed by `extract_tool_call`, processed into `tool_history`, and triggers another loop iteration/LLM invocation.
- `normal-non-simple-max-4-llm-calls-no-mcp` — In non-MCP normal non-simple mode, the TMS path makes at most 4 LLM calls: up to 3 loop calls plus one post-loop final synthesis after a last-round tool request.
- `post-loop-tool-call-returns-belief-context` — If the post-loop synthesis response is also a tool call, `reasons/ask.py:561` returns belief context instead of executing that tool.
- `mcp-servers-increase-loop-cap-to-5` — When `mcp_servers` is provided, `max_iters = max(MAX_ITERATIONS, 5)`, raising the TMS loop cap to 5 and the maximum including post-loop synthesis to 6.
