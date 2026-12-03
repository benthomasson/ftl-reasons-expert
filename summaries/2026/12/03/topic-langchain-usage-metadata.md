---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: The `AIMessage.usage_metadata` schema (`input_tokens`, `output_tokens`, `input_token_details.cache_read`) is what a correct implementation must parse to fill `_record_cost`.

## What `_record_cost` needs, and where it isn't being fed

`_record_cost` in `reasons/llm.py:103` is the single accumulator that populates `_cost_tracker` (the backing store for `get_cost_summary()` / `format_cost_summary()`):

```python
def _record_cost(model: str, input_tokens: int, output_tokens: int, cost_usd: float):
```

Its callers in the current code are:

| Path | Function | Source of token counts |
|---|---|---|
| CLI (`claude`, `gemini`) | `_parse_cli_json` (two branches: Gemini stats, Claude usage) | `data["usage"]["input_tokens"] + cache_creation_input_tokens + cache_read_input_tokens` (line 150) |
| `openai:` | `_invoke_openai` | `response.usage.input_tokens` / `output_tokens` |
| `api:` and `vertex:` | **`_invoke_api`** | **Nobody — `_record_cost` is never called** |

So the observation is correct and points at a real gap: the two paths that go through LangChain (`ChatAnthropic`, `ChatAnthropicVertex`) return an `AIMessage` whose `usage_metadata` is never inspected. `_invoke_api` ends with `return response.content`, discarding `response.usage_metadata` entirely.

Evidence from the observations:

- `find_usage_metadata_usage` — **0 matches** across the repo.
- `find_input_token_details_usage` — **0 matches** across the repo.
- `find_cache_read_usage` — only `"cache_read_input_tokens"` (CLI JSON format) at `reasons/llm.py:150` and a fixture at `tests/test_llm.py:361`.
- `TestInvokeApi` tests (`tests/test_llm.py`) assert only `response.content` and constructor args — no test verifies cost recording for the API path.

## What the `AIMessage.usage_metadata` schema looks like

For a correctly-implemented `_invoke_api`, the LangChain response object exposes a standard `usage_metadata` dict (LangChain ≥ 0.2, Anthropic adapter):

```python
AIMessage(
    content=...,
    usage_metadata={
        "input_tokens":  int,   # non-cached input tokens (adapter-specific)
        "output_tokens": int,
        "total_tokens":  int,
        "input_token_details": {
            "cache_read":     int,   # Anthropic prompt-caching reads
            "cache_creation": int,   # Anthropic prompt-caching writes
        },
        "output_token_details": { ... },
    },
)
```

To match the counting convention already used by the CLI path in `_parse_cli_json` (line 150), where cache tokens are folded into `input_tokens`, a correct implementation must do roughly:

```python
um = response.usage_metadata or {}
details = um.get("input_token_details") or {}
input_tokens = (
    um.get("input_tokens", 0)
    + details.get("cache_creation", 0)
    + details.get("cache_read", 0)
)
output_tokens = um.get("output_tokens", 0)
_record_cost(model, input_tokens, output_tokens, 0.0)
```

Two reasons `input_token_details.cache_read` is called out specifically:

1. **Consistency with CLI**: `_parse_cli_json` at `reasons/llm.py:150` already sums `cache_read_input_tokens` and `cache_creation_input_tokens` into `input_tokens`. If the API path omits cache_read/cache_creation, the two paths diverge for the same physical call.
2. **Anthropic billing semantics**: `cache_read` tokens are billed at a different rate and confirm the cache is warm. Ignoring them under-reports actual usage and breaks the semantic contract of `get_cost_summary()` for `api:`/`vertex:` calls.

## Consequences of the current state

- Any call made through `invoke_model(..., model="api:...")` or `"vertex:..."` (dispatch branches in `invoke_model`, covered by `TestInvokeModelApiDispatch.test_api_prefix_dispatches` and `test_vertex_prefix_dispatches`) increments `calls` **zero** times in `_cost_tracker`. The `finally:` block in `invoke_model` only updates `elapsed_seconds`, not `calls`, `input_tokens`, or `output_tokens`, and it only touches `by_model[model]` if that key already exists.
- `format_cost_summary()` therefore omits API/Vertex traffic entirely — the summary is silently incomplete whenever those model prefixes are used.

## What's missing / what I can't verify

- I only see 300 of 470 lines of `tests/test_llm.py`. There could be a `TestInvokeApiUsage` class below line 300 that already asserts `_record_cost` is called — but the visible `TestInvokeApi` methods do not, and the `find_*` symbol searches report zero references to `usage_metadata` or `input_token_details`, which strongly implies no test currently exercises the AIMessage usage path.
- The exact shape of a real `AIMessage` returned by `ChatAnthropic` depends on the `langchain-anthropic` version in the environment; the adapter maps Anthropic's `usage.input_tokens` / `usage.cache_read_input_tokens` into `usage_metadata["input_token_details"]["cache_read"]`, but the precise "does `input_tokens` already include cache reads" behavior is version-dependent. The implementation must decide (as the CLI path did) whether to add `cache_read` explicitly or trust the adapter's `input_tokens` aggregate.

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — The only dispatch path that constructs `ChatAnthropic`/`ChatAnthropicVertex` and the location where `response.usage_metadata` must be read and passed to `_record_cost`.
- [function] `reasons/llm.py:_parse_cli_json` — Shows the existing CLI token-counting convention (line 150) that the API path must mirror, especially the inclusion of `cache_read_input_tokens` and `cache_creation_input_tokens`.
- [function] `reasons/llm.py:_record_cost` — The accumulator contract: it is the sole writer to `_cost_tracker` and determines what `get_cost_summary()` / `format_cost_summary()` report.
- [file] `tests/test_llm.py` — Existing `TestInvokeApi` tests assert only `content` and constructor args; new tests are needed to verify `_record_cost` is invoked with usage_metadata-derived tokens (including cache_read).
- [general] `langchain-anthropic-usage-metadata` — Confirm the `usage_metadata` mapping for the installed adapter version (does `input_tokens` already include `cache_read`?) before choosing between the "trust adapter total" and "explicitly add cache_read" strategies.

## Beliefs

- `_record-cost-is-sole-tracker-writer` — `reasons.llm._record_cost` is the only function that mutates `_cost_tracker["calls"]`, `input_tokens`, `output_tokens`, `total_cost_usd`, and `by_model`, so any path that skips it is invisible to `get_cost_summary()`.
- `_invoke-api-does-not-call-_record-cost` — The `api:`/`vertex:` dispatch path in `_invoke_api` returns `response.content` without invoking `_record_cost`, leaving those model prefixes untracked.
- `usage-metadata-has-zero-references` — No symbol in the repository currently reads `usage_metadata` or `input_token_details`, confirming the AIMessage token schema is unused today.
- `cli-parser-includes-cache-tokens-in-input` — `_parse_cli_json` at `reasons/llm.py:150` counts `cache_creation_input_tokens` and `cache_read_input_tokens` as part of `input_tokens`, establishing the reconciliation convention the API path must match.
- `openai-path-records-cost-from-response-usage` — `_invoke_openai` already calls `_record_cost` using `response.usage.input_tokens` / `output_tokens`, showing the API-side contract that `_invoke_api` is missing.
