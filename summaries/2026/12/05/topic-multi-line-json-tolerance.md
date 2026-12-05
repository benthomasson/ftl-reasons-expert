---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Decide whether `extract_tool_call` should tolerate pretty-printed JSON; today it silently returns `None` for it, which is a drift hazard if the prompt is ever relaxed.

## Explanation

`extract_tool_call` is defined at `reasons/ask.py:111` and is the single observed extraction point for tool calls. It is used in two places in the ask flow:

- `reasons/ask.py:514`: `tool_call = extract_tool_call(response)`
- `reasons/ask.py:561`: `if extract_tool_call(response):`

That second call site is the important drift hazard: if `extract_tool_call` returns `None`, the caller treats it as “no tool call” rather than as a parse error. A valid pretty-printed JSON payload could therefore be silently ignored instead of producing an exception or diagnostic.

The observed tests call `extract_tool_call` from `tests/test_ask.py:44`, `:49`, `:54`, `:59`, `:64`, `:69`, `:73`, and from `tests/test_ask_mcp.py:125`, `:131`, but the observations do not include the actual inputs or expected outputs. The gathered grep results also contain no matches for pretty-JSON-related patterns such as `pretty`, `indent=`, `json.dumps`, `json.loads`, or code-fenced JSON. So there is no observed evidence that pretty-printed tool-call JSON is currently part of the tested contract.

My recommendation: if the prompt contract may ever permit whitespace or pretty-printed JSON, `extract_tool_call` should tolerate it deliberately and have tests for it. The function should still require the same JSON structure and tool-call schema; “tolerant” should mean “whitespace/multi-line tolerant,” not “accept arbitrary prose.” If the intended contract is instead strict one-line JSON, that should be made explicit and tested, but leaving the current silent `None` behavior unexamined is the worst option because it creates a hidden coupling between prompt formatting and tool-call detection.

Caveat: the observations do not include the body of `extract_tool_call`, so we cannot verify exactly why pretty JSON returns `None` today. The decision should be confirmed by reading `reasons/ask.py:111` and the test inputs around `tests/test_ask.py:44-73`.

## Topics to Explore

- [function] `reasons/ask.py:extract_tool_call` — Read the implementation to see whether it uses regex, `json.loads`, or exact string matching and where multi-line JSON is rejected.
- [file] `tests/test_ask.py` — Inspect lines 44-73 to understand the current accepted/rejected tool-call formats and add pretty-printed JSON cases.
- [file] `tests/test_ask_mcp.py` — Inspect lines 125-131 for MCP-specific extraction expectations and whether multi-line JSON is covered.
- [file] `reasons/ask.py` — Review lines 514 and 561 to understand how a `None` result affects the ask/MCP flow.
- [general] `prompt-contract-for-tool-calls` — Check the prompt builders and prompt text to determine whether one-line JSON is required or merely accidental.

## Beliefs

- `extract-tool-call-is-the-shared-extraction-boundary` — The observed ask flow calls `extract_tool_call` at `reasons/ask.py:514` and `reasons/ask.py:561`.
- `none-result-means-no-tool-call-at-guard-site` — A falsy result from `extract_tool_call` is treated as “no tool call” at `reasons/ask.py:561`.
- `pretty-json-has-no-observed-test-coverage` — The gathered grep results show no matches for pretty JSON, `indent=`, `json.dumps`, `json.loads`, or code-fenced JSON patterns.
- `extract-tool-call-body-is-not-in-observations` — The definition at `reasons/ask.py:111` is identified but its implementation body is not included, so current parsing behavior cannot be verified from the observations alone.
- `extract-tool-call-has-two-ask-flow-call-sites` — `extract_tool_call` is used twice in `reasons/ask.py` within the ask flow, once assigned and once as a truthiness guard.
