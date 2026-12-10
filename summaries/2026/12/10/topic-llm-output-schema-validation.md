---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Need to determine whether consumers use manual JSON parsing, Pydantic models, or provider-native structured output.

## Conclusion

The observed code uses **manual JSON parsing** for LLM-adjacent outputs. There is **no evidence of Pydantic models**, and **no production evidence of provider-native structured output** such as `response_format`, `json_schema`, or native tool/function calling. The only structured-output-looking matches are in tests and are MCP fake-tool definitions, not provider schema enforcement.

## Evidence

### Manual JSON parsing is widespread

The `manual_json_loads` observation reports 212 matches. The sample mixes LLM response parsing with ordinary data serialization.

LLM-adjacent examples:

- `reasons/ask.py:122` — `extract_tool_call()` manually scans lines and calls `json.loads(line)` to detect a `"tool"` key. This is a prompt-driven JSON tool protocol, not provider-native tool calling.
- `reasons/llm.py:129` — `_parse_cli_json()` calls `json.loads(output)` to parse the CLI wrapper JSON and extract response text plus cost/token metadata.
- `reasons/propose_update.py:167,170` — uses `json.JSONDecoder().raw_decode` at `[` positions to recover embedded/malformed JSON.
- `reasons/repair.py:149,206,228` — uses `json.JSONDecoder()` for similar manual recovery/parsing.
- `reasons/verify.py:101` — `json.loads(m.group(0))` parses a regex-extracted JSON fragment.

Non-LLM examples also appear in `reasons/api.py` at lines such as `922`, `2495`, `4190`, `4240`, `6370`, `6371`, `6425`, `6426`, `6431`, `6432`, `6476`. These are mostly database row, file, or API payload parsing, not structured LLM output. So the raw count of 212 should not be treated as 212 LLM structured-output attempts.

### No Pydantic models observed

`pydantic_models` has `total_count: 0`. The pattern covered imports, `BaseModel`, `Field(`, `model_validate`, and `TypeAdapter`. `pyproject.toml` also lists no Pydantic dependency in either core or optional dependencies. So the observed code does not define or validate LLM outputs with Pydantic models.

### No production provider-native structured output observed

The structured-output indicator search only matched `tests/test_ask_mcp.py` at lines `24`, `45`, `62`, `65`, `73`, `164`, `200`, and `228`. These are `FakeBridge(tools=[...])` test fixtures for MCP-style tool exposure. They do not show provider-native structured output.

The LLM client core does not configure schema-constrained output:

- `reasons/llm.py:_invoke_api()` calls `llm.invoke(prompt, config=config)` and returns `response.content` directly. It does not call `.with_structured_output()`, pass `response_format`, or pass a JSON schema.
- `reasons/llm.py:_invoke_openai()` calls `client.responses.create(model=..., input=prompt, timeout=timeout)` and concatenates text parts. It does not pass `response_format`, `text.format`, tools, or a schema.
- `reasons/llm.py:MODEL_COMMANDS` uses CLI flags like `claude -p --output-format json` and `gemini -o json`, but this is CLI envelope output, not semantic schema-constrained model output. `_parse_cli_json()` then manually parses that envelope.

### Caveat: consumer enumeration is incomplete

The `llm_consumers` observation says `total_count: 0`, but `reasons/ask.py` clearly contains:

```python
from .llm import invoke_model
```

and `_invoke_claude()` wraps `invoke_model()`. This means the `llm_consumers` search result is unreliable or the pattern missed the actual import/call shape. Full consumer enumeration is missing. We also only see the first 250 lines of `ask.py`, `derive.py`, and other files. To be exhaustive, inspect the full files and find every `invoke_model` call site.

Based on the available code, however, the observed consumers use manual parsing, not Pydantic and not provider-native structured output.

## Topics to Explore

- [file] `reasons/ask.py` — Read the full file beyond the first 250 lines to see where `invoke_model()` is called and how tool-loop responses are parsed.
- [function] `reasons/llm.py:_invoke_api` — Confirm the LangChain adapters are invoked without structured-output/schema configuration and only return `response.content`.
- [function] `reasons/llm.py:_invoke_openai` — Verify the OpenAI Responses API call lacks `response_format`, schemas, or native tool calling.
- [general] `llm-consumer-search-discrepancy` — Investigate why `llm_consumers` returned 0 matches despite `reasons/ask.py` importing `invoke_model` from `.llm`.
- [file] `reasons/repair.py` — Inspect the repeated `JSONDecoder.raw_decode` usage to see whether it is repairing malformed LLM JSON.

## Beliefs

- `manual-json-parsing-is-used-for-llm-tool-calls` — `reasons/ask.py:extract_tool_call` uses `json.loads(line)` to detect prompt-based `"tool"` JSON responses.
- `llm-client-parses-cli-wrapper-json-manually` — `reasons/llm.py:_parse_cli_json` uses `json.loads(output)` to extract response text and cost metadata from CLI JSON output.
- `pydantic-models-are-absent-from-observed-code` — The Pydantic search pattern returns zero matches, and `pyproject.toml` declares no Pydantic dependency.
- `provider-native-structured-output-is-not-configured` — `reasons/llm.py:_invoke_api` and `_invoke_openai` call providers without `response_format`, `json_schema`, or `tool_choice`.
- `structured-output-indicator-matches-are-test-only` — The only `tools=` indicator matches are in `tests/test_ask_mcp.py` and exercise fake MCP bridge tools, not production provider structured output.
