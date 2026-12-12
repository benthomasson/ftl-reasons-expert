---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Explore how different provider paths normalize input/output/cache token fields into the same tracker.

# How Provider Paths Normalize Token Fields Into One Tracker

## The Big Picture

All provider-specific token extraction in `reasons/llm.py` funnels into a single entry point: `_record_cost(model, input_tokens, output_tokens, cost_usd)` at **`reasons/llm.py:103`**. Each provider path is responsible for translating its own field names into the two canonical names `input_tokens` and `output_tokens` *before* calling `_record_cost`. That means the tracker itself has no provider awareness — all normalization lives at the call sites.

## The Tracker Itself

There is no `TokenTracker` or `Usage` class. The "tracker" is actually module-level dict state:

- **`reasons/llm.py:61-62`** and **`reasons/llm.py:73-74`** — initialize `_cost_tracker["input_tokens"]` and `_cost_tracker["output_tokens"]` to `0`.
- **`reasons/llm.py:107-108`** — `_record_cost` performs `+=` on those two fields.
- **`reasons/llm.py:113`** — a second, *per-model* breakdown dict is created with `calls`, `input_tokens`, `output_tokens` starting at zero; **`reasons/llm.py:118-119`** accumulates into it.

So there are two aggregation layers (global and per-model), both keyed on exactly those same two canonical fields. **There are no `cache_read_tokens` or `cache_creation_tokens` keys in either layer** — that's a key observation for the cache story below.

## The Three Provider Normalizations

### 1. Gemini-style (Vertex / candidates) — `reasons/llm.py:139-145`

```python
input_tokens = 0
output_tokens = 0
...
input_tokens += tokens.get("input", 0)
output_tokens += tokens.get("candidates", 0)
_record_cost(model, input_tokens, output_tokens, 0.0)
```

The Gemini-shaped usage dict uses `input` and `candidates`. These are mapped to the canonical `input_tokens` / `output_tokens` names, and cost is hard-coded to `0.0` — cost computation is not performed on this path.

### 2. Anthropic / cache-aware — `reasons/llm.py:150-153`

```python
input_tokens = usage.get("input_tokens", 0) \
             + usage.get("cache_creation_input_tokens", 0) \
             + usage.get("cache_read_input_tokens", 0)
output_tokens = usage.get("output_tokens", 0)
_record_cost(model, input_tokens, output_tokens, cost_usd)
```

Anthropic reports **three** input categories: base input, cache *creation*, and cache *read*. All three are summed into a single `input_tokens` value. Output is passed directly. Notably, **cache fields are collapsed and then discarded** — after `_record_cost` runs, the tracker has no way to distinguish `50` raw input from `50 base + 0 + 0 cache`.

### 3. OpenAI-style — `reasons/llm.py:269-271`

```python
input_tokens = response.usage.input_tokens if response.usage else 0
output_tokens = response.usage.output_tokens if response.usage else 0
_record_cost(model, input_tokens, output_tokens, 0.0)
```

Already in canonical field names; only a `None` guard is applied. Cost is again `0.0`.

## Test Confirmation

`tests/test_llm.py:356-369` pins down the Anthropic normalization contract explicitly:

```python
"input_tokens": 50,
"output_tokens": 30,
"cache_creation_input_tokens": 200,
"cache_read_input_tokens": 100,
...
assert s["input_tokens"] == 350  # 50 + 200 + 100
```

This confirms the intent: cache reads and cache creations roll into `input_tokens`, and the sum is what the tracker records.

`tests/test_llm.py:342-350` covers the "direct" case (already-canonical fields), asserting `s["input_tokens"] == 100` and `s["output_tokens"] == 50`.

## Limitations of the Observations

Two searches in the provided JSON contradict the token references and appear unreliable:

- `find_tracker_references` returned **0 matches** despite `_cost_tracker` being defined at `reasons/llm.py:61` — the grep was likely scoped to the wrong file (`reasons_lib/llm.py`, which is only a 3-line re-export shim).
- `find_provider_branches` also returned **0 matches**, though three provider paths are clearly present in the file.

The `find_token_field_references` result is the authoritative signal here. To fully characterize the normalization, we'd also want to see:

- The *call sites* (which class/method invokes the Gemini branch at line 139 vs. the Anthropic branch at line 150 vs. the OpenAI branch at line 269) — the current observations don't show the `if provider == ...` dispatch.
- The full body of `_record_cost` (lines 103-124) to confirm the per-model key names and whether cost is stored alongside tokens.
- Whether any downstream reader of `_cost_tracker` expects cache fields separately.

## Topics to Explore

- [file] `reasons/llm.py` — Read lines 55-125 and 130-175 end-to-end to see the tracker init, `_record_cost`, the per-model dict, and both the Gemini and Anthropic branches in full.
- [function] `reasons/llm.py:_record_cost` — Confirm the exact per-model key schema and whether cost_usd is aggregated globally, per-model, or both.
- [general] `provider-dispatch-logic` — Find the `if provider == ...` block that routes requests to the Gemini/Anthropic/OpenAI response-parsing branches at lines 143, 150, and 269.
- [file] `tests/test_llm.py` — Read tests around lines 340-370 to see the full normalization contract pinned by tests, then scan for any tests asserting cache totals are *not* broken out.
- [general] `cache-token-loss` — Investigate whether any consumer of `get_cost_summary()` (e.g., `reasons/llm.py:96`) needs cache-read vs. cache-creation breakdown that the current design drops.

## Beliefs

- `all-provider-token-paths-flow-through-record-cost` — Every provider parser in `reasons/llm.py` (Gemini at 143-145, Anthropic at 150-153, OpenAI at 269-271) calls `_record_cost` with only `input_tokens` and `output_tokens`.
- `cache-fields-collapse-into-input-tokens` — `cache_creation_input_tokens` and `cache_read_input_tokens` are summed into `input_tokens` at `reasons/llm.py:150-152` and are never stored as separate tracker keys.
- `tracker-is-module-level-dicts-not-a-class` — There is no `TokenTracker` or `Usage` class; tracking state lives in module-level `_cost_tracker` dicts initialized at `reasons/llm.py:61-62` and 73-74.
- `record-cost-produces-two-aggregations` — `_record_cost` updates both a global `_cost_tracker` (lines 107-108) and a per-model dict (lines 118-119) using the same two canonical field names.
- `gemini-and-openai-paths-hardcode-zero-cost` — The Gemini path (`reasons/llm.py:145`) and OpenAI path (`reasons/llm.py:271`) pass `0.0` as `cost_usd`, so cost is only computed on the Anthropic path.
