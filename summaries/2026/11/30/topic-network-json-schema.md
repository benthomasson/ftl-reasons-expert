---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: What schema/shape the callers actually expect from the returned string.

## What schema/shape the callers actually expect from the returned string

**Short answer: plain natural-language text — not JSON.** The string returned by `invoke_model()` in `reasons/llm.py` is treated as opaque text by all visible callers. JSON parsing happens *inside* `invoke_model`, not at the call sites.

### Evidence from the observations

**1. No caller parses the return value as JSON**
- `find_parsed_returned_strings` (`json.loads`) → **0 matches**
- `find_test_expectations_for_parsed_strings` (`json.loads`) → **0 matches**
- `find_json_serialized_returns` (`return .*json.dumps`) → **0 matches** on the LLM path

The only `json.loads` calls that exist are in different roles:
- `_parse_cli_json` (llm.py) — parses the **CLI envelope** the model binary emits (`--output-format json`), then returns only the `result` / `response` text field.
- `extract_tool_call` (ask.py) — parses line-by-line, not the whole string, looking only for `{"tool": ...}` lines.

**2. JSON unwrapping is done at the source, not by callers**

`_parse_cli_json()` (llm.py) is the boundary where JSON lives:
- Claude: `text = data.get("result", output)`
- Gemini: `text = data.get("response", output)`

After that unwrap, callers never see a JSON document — they see the model's text.

**3. The ollama path returns raw stdout directly**

`invoke_model` returns `output` for `ollama:*` models **without** calling `_parse_cli_json`, after only stripping `"Thinking...\n"` / `"...done thinking.\n"`. This is again plain text.

### What callers actually do with the string

From `reasons/ask.py`:
- `_fts_rag_answer` — `return invoke_model(...).strip()`
- `_merge_answers` — `return invoke_model(...).strip()`
- `_invoke_claude` — pure pass-through
- The tool loop feeds the text to `extract_tool_call(text)`, which does `text.split("\n")` and only inspects lines starting with `{`.

So the contract callers rely on is **text in / text out**, with these properties:
- **Superset shape:** may optionally contain a **single line** of valid JSON with a `"tool"` key (tool-call request).
- **Otherwise:** natural language, possibly with `[belief-id]` or `[filename]` citations (as instructed by the prompt templates).
- **Sentinel:** the prompts tell the model to respond *EXACTLY* with `"I don't have enough beliefs in the network to answer this question."` when insufficient — so callers may match on this literal string.

### Two edge cases worth flagging

1. **Parse failure returns JSON, not text.** If `json.loads(output)` fails or the payload isn't a dict, `_parse_cli_json` returns the raw stdout. That value *is* a JSON document. A caller that only does `.strip()` and echoes it to the user would leak raw CLI JSON — a subtle contract violation.
2. **The MCP server is a different contract.** `reasons/mcp_server.py` tools (`show`, `explain`, `search`, etc.) return `json.dumps(...)` strings — but those are MCP-protocol payloads wrapping the `api.*` dict returns, not `invoke_model` returns. Don't conflate them.

### What's missing to be fully certain

- `reasons/ask.py` is truncated at line 350; the actual code that consumes `extract_tool_call` results and compares against the sentinel string isn't shown. That consumer is where a hidden schema expectation could live.
- No tests are visible that assert on `invoke_model` return shape.
- There is no `.pyi` / typing contract beyond `-> str`, which doesn't distinguish "plain text" from "JSON-as-text".

## Topics to Explore

- [file] `reasons/ask.py` — The full tool-loop that consumes `invoke_model` output; truncated at line 350, so the exact consumer behavior for `extract_tool_call` and the sentinel string is unconfirmed.
- [function] `reasons/ask.py:extract_tool_call` — The line-by-line JSON scanner that defines the only structured shape the response string is allowed to contain.
- [function] `reasons/llm.py:_parse_cli_json` — The single boundary where CLI JSON is unwrapped; its fallback to raw output is the main contract-risk.
- [general] `cli-json-envelope-schema` — The actual shape of claude/gemini `--output-format json` payloads (`result`, `response`, `usage`, `stats.models.*.tokens`) that `_parse_cli_json` consumes.
- [general] `mcp-return-string-contract` — How MCP tool JSON strings differ from `invoke_model` text strings, so the two string-returning APIs aren't mixed up.

## Beliefs

- `invoke-model-returns-plain-text` — `invoke_model()` returns unwrapped natural-language text for CLI and API models, not a JSON document.
- `cli-json-envelope-parsed-internally` — `_parse_cli_json` is the only place CLI JSON is parsed, extracting `result` (claude) or `response` (gemini) before returning.
- `tool-calls-embedded-as-single-json-line` — The tool loop expects the response to optionally contain a single JSON line with a `"tool"` key, which `extract_tool_call` scans for line-by-line.
- `parse-failure-returns-raw-json` — If CLI JSON parsing fails or the payload isn't a dict, `_parse_cli_json` falls back to the raw stdout string, which is JSON text.
- `no-json-loads-on-return-value` — No caller or test parses `invoke_model`'s return value with `json.loads`; it is consumed strictly as text with `.strip()`.
- `ollama-bypasses-json-unwrapping` — The `ollama:` branch of `invoke_model` returns raw stdout (after stripping `Thinking...` markers) without going through `_parse_cli_json`.
