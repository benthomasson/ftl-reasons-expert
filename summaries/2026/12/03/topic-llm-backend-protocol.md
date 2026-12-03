---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Identify the exact backend interface/classes in `reasons/llm.py` that should return a normalized `LLMResult`.

## Findings

There is **no existing backend interface or class** in the observed `reasons/llm.py` that returns a normalized `LLMResult`.

Evidence from the observations:

- `find_llmresult_symbol` reports **0 definitions** of `LLMResult`.
- `find_llmresult_usages` reports **0 usages**.
- `grep_llmresult_across_repo` reports **0 matches**.
- `grep_backend_definitions` reports **0 matches** for patterns like `class .*Backend`, `Protocol`, `abstractmethod`, `def complete`, `def generate`, or `def call`.

So the exact answer is: **none currently exists**. `reasons/llm.py` uses module-level functions, not backend classes/interfaces.

## Exact functions that should become LLMResult boundaries

If `LLMResult` is introduced, the backend-facing functions to normalize are:

| Boundary | Location | Current behavior / evidence | Role for `LLMResult` |
|---|---|---|---|
| `invoke_model` | Definition is **not shown** in lines 0–199; referenced throughout `tests/test_llm.py` | Tests expect plain string returns, e.g. `invoke_model("hello", model="claude") == "response"` and patched `_invoke_api` returning `"api response"` | Public dispatcher. This is the most likely public boundary to return a normalized `LLMResult`. |
| `_invoke_api` | Referenced in `reasons/llm.py:177-178`; defined after line 199, not shown | Tests in `tests/test_llm.py` expect `_invoke_api(...) == "test response"` from LangChain `AIMessage.content` | API backend adapter for `api:` / `vertex:` models. Should normalize provider text, usage/cost metadata, model name, and raw response into `LLMResult`. |
| `_parse_cli_json` | `reasons/llm.py:122-153` | Returns `str`; extracts Claude/Gemini text, token counts, and `total_cost_usd`; calls `_record_cost(...)` as a side effect | CLI backend adapter. It already sees the metadata needed for `LLMResult`, so it should either return `LLMResult` directly or expose structured metadata for `invoke_model` to wrap. |
| `_record_cost` | `reasons/llm.py:102-119` | Mutates global `_cost_tracker`; no per-call result object | Should consume normalized token/cost fields from `LLMResult`, rather than being the only metadata sink. |
| `resolve_model_cmd` | `reasons/llm.py:169-198` | Only maps model names to CLI command lists | Should **not** return `LLMResult`; it is command resolution only. |

The missing piece is the actual definition of `invoke_model` and `_invoke_api`, which should be in the unobserved remainder of `reasons/llm.py` lines 200–326. The observations are therefore sufficient to conclude that no `LLMResult` exists and no backend class/interface exists, but **insufficient to cite the exact definition lines for `invoke_model` and `_invoke_api`**.

## Topics to Explore

- [file] `reasons/llm.py` — Read lines 200–326 to inspect the actual definitions of `invoke_model` and `_invoke_api`, which are outside the returned observation window.
- [function] `reasons/llm.py:_invoke_api` — Determine how LangChain `AIMessage.content` and provider usage metadata should map to `LLMResult`.
- [function] `reasons/llm.py:_parse_cli_json` — Refactor candidate for returning structured CLI text/tokens/cost data instead of only `str`.
- [file] `tests/test_llm.py` — Existing tests encode the current plain-string contract for `invoke_model` and `_invoke_api`.
- [general] `LLMResult-normalization-boundary` — Decide whether normalization belongs at the public `invoke_model` boundary or at each backend adapter (`_invoke_api`, CLI JSON parser).

## Beliefs

- `llmresult-does-not-exist` — `LLMResult` has zero definitions and zero usages across the observed repository.
- `llm-py-uses-functions-not-backend-classes` — The observed backend dispatch surface is module-level functions, not `Protocol`, abstract base classes, or backend classes.
- `invoke-model-returns-str-in-tests` — Current tests expect `invoke_model` to return plain strings for both CLI and API-dispatched calls.
- `_invoke_api-returns-str-in-tests` — Current tests expect `_invoke_api` to return provider response text such as `"test response"`.
- `parse-cli-json-produces-str-and-records-cost` — `_parse_cli_json` at `reasons/llm.py:122-153` returns `str` and records token/cost stats through `_record_cost` rather than returning a structured result object.
