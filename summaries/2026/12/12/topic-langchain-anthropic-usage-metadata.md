---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Confirm the `usage_metadata` mapping for the installed adapter version (does `input_tokens` already include `cache_read`?) before choosing between the "trust adapter total" and "explicitly add cache_read" strategies.

# Confirming the `usage_metadata` mapping before choosing a strategy

## Short answer

**The observations are insufficient to confirm the mapping.** No file in this repo references `usage_metadata` at all — the `find_usage_metadata_references` search returned `total_count: 0`. The only place a cache-strategy decision is actually encoded is the **CLI JSON parsing path** (`reasons/llm.py:150`), which is a different data source from the LangChain adapter the question is about. You cannot answer "does `input_tokens` already include `cache_read`?" from this snapshot alone.

---

## What the repo actually does today

There are **three distinct token-recording paths**, and none of them read `usage_metadata`:

### 1. Claude CLI path — explicit add (the one your test asserts)

`reasons/llm.py:148-153`:

```python
text = data.get("result", output)
usage = data.get("usage", {})
input_tokens = usage.get("input_tokens", 0) + usage.get("cache_creation_input_tokens", 0) + usage.get("cache_read_input_tokens", 0)
output_tokens = usage.get("output_tokens", 0)
cost_usd = data.get("total_cost_usd", 0.0)
_record_cost(model, input_tokens, output_tokens, cost_usd)
```

Test `tests/test_llm.py:355-369` (`test_claude_json_with_cache_tokens`) pins this: `50 + 200 + 100 == 350`. That test is completely independent of LangChain — it parses the `claude -p --output-format json` stdout. The name `"cache_creation_input_tokens"` / `"cache_read_input_tokens"` is the **Anthropic Messages API schema**, which for Anthropic's own `usage` object is *additive*: `usage.input_tokens` is the uncached portion, cache creation/read are separate fields, and the "effective total input" is the sum. So the CLI path correctly uses the **"explicitly add cache_read"** strategy — because the source data uses additions, not an inclusive total.

### 2. LangChain API path — records *nothing*

`reasons/llm.py:223-283` (`_invoke_api`) does:

```python
response = llm.invoke(prompt, config=config)
...
return response.content
```

There is **no `_record_cost(...)` call** in `_invoke_api`. So `api:` and `vertex:` models currently contribute **zero tokens** to `get_cost_summary()`. Whatever strategy you pick for `usage_metadata` cannot take effect until you wire a `_record_cost` call into this function — that's the missing prerequisite, not the strategy.

### 3. OpenAI path — reads the raw field

`reasons/llm.py:269-270`:

```python
input_tokens = response.usage.input_tokens if response.usage else 0
output_tokens = response.usage.output_tokens if response.usage else 0
```

For the OpenAI Responses API, `input_tokens` is the total prompt tokens; cached tokens live in `response.usage.input_tokens_details.cached_tokens` and are *already included* in `input_tokens`. So this path implicitly uses the **"trust adapter total"** strategy — and it silently under-reports cache usage in cost bookkeeping (no cached-token accounting).

---

## What the two strategies actually mean here

If you plan to rewrite `_invoke_api` to read `response.usage_metadata`:

- **"Trust adapter total"** ⇒ `input_tokens = response.usage_metadata["input_tokens"]`. Correct only if the installed `langchain-anthropic` build already folds `input_token_details.cache_read` into `input_tokens`.
- **"Explicitly add cache_read"** ⇒ `input_tokens = usage_metadata["input_tokens"] + input_token_details.get("cache_read", 0) + input_token_details.get("cache_creation", 0)`. Correct only if `input_tokens` mirrors Anthropic's raw non-cached field (which is what LangChain's Anthropic integration has historically exposed via `_create_usage_metadata`).

Choosing the wrong strategy gives you either a **silent undercount** (trust-total when the field is exclusive) or a **double count** (add when the field is inclusive). Neither is safe by inspection — both require knowing the adapter's mapping.

---

## Why the observations can't settle it

- **No `usage_metadata` symbol exists in the repo.** The only usage-related code is the CLI JSON path (source: subprocess stdout) and the OpenAI SDK path (source: `openai` package). Both are outside `langchain-anthropic`.
- **The pin is open-ended.** `pyproject.toml` under `[project.optional-dependencies]` has `api = ["langchain-anthropic>=0.3"]`. "Installed adapter version" is an environment fact, not a repo fact — 0.3.0 vs 0.3.30 vs 0.3.x latest can differ.
- **No test exercises adapter usage.** The only `cache_read` test (`tests/test_llm.py:355-369`) drives `_parse_cli_json` with synthetic CLI JSON. Nothing asserts `response.usage_metadata` shape from a real `ChatAnthropic` response.

---

## How to actually confirm the mapping

In the target environment, run this once against the installed adapter:

```python
import langchain_anthropic, inspect
from langchain_anthropic.chat_models import ChatAnthropic
# Locate the helper that builds UsageMetadata
src = inspect.getsource(langchain_anthropic.chat_models)
# or:
from langchain_anthropic import chat_models
for name in dir(chat_models):
    if "usage" in name.lower() or "usage_metadata" in name.lower():
        print(name)
```

Then check the actual function body (historically `_create_usage_metadata`) and confirm whether it does:

```python
input_tokens = token_usage["input_tokens"]           # raw field, cache excluded
# vs
input_tokens = token_usage["input_tokens"] + token_usage.get("cache_read_input_tokens", 0)
```

Also add a one-off probe by invoking with `with_raw_response` or by printing `response.usage_metadata` and `response.response_metadata` for a cache-hit call. If `usage_metadata["input_tokens"]` equals Anthropic's raw `usage.input_tokens` (and `input_token_details` carries `cache_read`/`cache_creation` separately), you must use **explicit add** to match what `_parse_cli_json` already reports. If it equals the raw + cache sum, you must use **trust total** — otherwise `api:` and `claude` CLI calls will report different token totals for the same workload.

---

## Recommended order of work

1. Add a `_record_cost(...)` call to `_invoke_api` (currently missing at `reasons/llm.py:223-283`) so adapter usage lands in the tracker at all.
2. Once you add it, write a test that constructs a fake `AIMessage` with `usage_metadata={"input_tokens": N, "input_token_details": {"cache_read": M}}` and asserts the resulting `_cost_tracker["input_tokens"]` value. That test is the *decision point* between the two strategies.
3. Only after step 2 is green should you pick "trust adapter total" vs "explicitly add cache_read" — and whichever you pick, keep `_parse_cli_json` (line 150) on "explicit add", because its input schema is the raw Anthropic JSON where cache is additive.

## Topics to Explore

- [file] `reasons/llm.py` — The single module that owns all token/cost accounting; the three paths (CLI, LangChain, OpenAI) diverge here and are the source of the strategy question.
- [function] `reasons/llm.py:_invoke_api` — Currently returns `response.content` only and never calls `_record_cost`; this must be changed before any strategy matters for `api:`/`vertex:` models.
- [function] `reasons/llm.py:_parse_cli_json` — The only place in the repo that already implements "explicitly add cache_read" (line 150); use it as the reference for consistency.
- [file] `tests/test_llm.py` — `test_claude_json_with_cache_tokens` at line 355 is the sole cache-token test and covers the CLI path only, not the adapter path.
- [general] `langchain-anthropic-usage-metadata-mapping` — The actual answer to "does `input_tokens` include `cache_read`?" lives in the installed `langchain_anthropic` wheel (inspect `_create_usage_metadata`), not in this repo.

## Beliefs

- `invoke-api-does-not-record-cost` — `_invoke_api` at `reasons/llm.py:223-283` returns `response.content` and never calls `_record_cost`, so `api:` and `vertex:` calls contribute zero tokens to `get_cost_summary()`.
- `cli-path-adds-cache-read-explicitly` — `_parse_cli_json` at `reasons/llm.py:150` sums `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`, and this is pinned by `tests/test_llm.py:369` asserting `50 + 200 + 100 == 350`.
- `usage-metadata-is-unreferenced` — No source file in the repo references the symbol `usage_metadata` (search returned `total_count: 0`).
- `langchain-anthropic-pin-is-open` — `pyproject.toml` declares `api = ["langchain-anthropic>=0.3"]`, so the installed adapter version is not pinned and the mapping must be verified against the actual environment.
- `openai-path-trusts-raw-input-tokens` — `_invoke_openai` at `reasons/llm.py:269-270` reads `response.usage.input_tokens` directly without inspecting `input_tokens_details.cached_tokens`, so OpenAI cache reads are not separately tracked.
- `cache-token-test-covers-cli-only` — The only cache-token test (`tests/test_llm.py:355-369`) exercises `_parse_cli_json` with synthetic CLI JSON; no test asserts adapter `usage_metadata` shape.
