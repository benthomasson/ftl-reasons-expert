---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Search for top-level `calls`, `input_tokens`, `output_tokens`, `cost_dollars` being compared against per-model sums or accumulated values.

## Summary

The search returns a nuanced answer: **top-level and per-model accumulators are never compared or cross-validated anywhere in the codebase**, and the field named `cost_dollars` **does not exist** — the actual cost field is `total_cost_usd`. For the four fields that do exist (`calls`, `input_tokens`, `output_tokens`, `total_cost_usd`), the top-level value and the per-model sum are kept in sync only because they are incremented together in the same function, not because any assertion enforces it.

### Field-name mismatch: `cost_dollars` doesn't exist

`find_cost_dollars_references` returns `total_count: 0`. The tracker in `reasons/llm.py` (lines 57–66) uses:

```python
_cost_tracker = {
    "calls": 0,
    "input_tokens": 0,
    "output_tokens": 0,
    "total_cost_usd": 0.0,
    "elapsed_seconds": 0.0,
    "by_model": {},
}
```

Any caller searching for `cost_dollars` will find nothing; the correct key is `total_cost_usd`. The per-model sub-dict at lines 112–114 uses the same names (`calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`).

### Where the two views are updated (and stay consistent)

`_record_cost()` at `reasons/llm.py:103` is the single site that mutates both views for `calls`, `input_tokens`, `output_tokens`, and `total_cost_usd`:

- Top-level: lines 106–109 (`_cost_tracker["calls"] += 1`, etc.)
- Per-model: lines 110–119 create or fetch `_cost_tracker["by_model"][model]`, then increment the same fields

Because the increments happen inside one `with _cost_lock:` block for every `_record_cost` call, after any sequence of calls:

```
top["calls"]         == sum(m["calls"] for m in by_model.values())
top["input_tokens"]  == sum(m["input_tokens"] ...)
top["output_tokens"] == sum(m["output_tokens"] ...)
top["total_cost_usd"]== sum(m["total_cost_usd"] ...)
```

### The one field where they diverge: `elapsed_seconds`

`_record_cost()` never touches `elapsed_seconds`. Instead, `invoke_model()` updates elapsed in its `finally` block (`reasons/llm.py:323–326`):

```python
_cost_tracker["elapsed_seconds"] += elapsed
if model in _cost_tracker["by_model"]:
    _cost_tracker["by_model"][model]["elapsed_seconds"] += elapsed
```

This causes the top-level `elapsed_seconds` to **exceed** the sum over `by_model` in three cases:

1. **`api:` / `vertex:` models** — `_invoke_api()` (line 172) never calls `_record_cost`. Elapsed accrues top-level, but `calls`/tokens/cost do not, and the `if model in by_model` guard means per-model elapsed doesn't get it either.
2. **`ollama:` models** — `invoke_model` returns early (`if model.startswith("ollama:"): return output`), bypassing `_parse_cli_json` and therefore `_record_cost`. Same asymmetry as above.
3. **Any raising call** — CLI failure, timeout, or `_parse_cli_json` exception skips `_record_cost` but still runs the `finally`. If the model has never succeeded, `by_model` has no entry, so per-model elapsed is lost entirely; if it has succeeded before, only the successful call's time is stored.

`openai:` is different — `_invoke_openai` calls `_record_cost` at line 271, so it stays consistent with `calls`/tokens (cost is `0.0`).

### What is *not* in the code

- **No aggregate assertion or invariant check** — nothing compares `_cost_tracker["calls"]` to `sum(m["calls"] for m in _cost_tracker["by_model"].values())`. `format_cost_summary()` (lines 88–101) reads only top-level fields; it never consults `by_model`.
- **No test for cross-view consistency** — `tests/test_llm.py:445` (`test_by_model_tracking`) asserts that `claude` and `gemini` appear in `by_model` with individual counters (lines 449–452), and `test_llm.py:434` asserts `by_model == {}` after reset. There is no test that asserts top-level `calls == 1` at the same time, or that top-level tokens equal the per-model sum. So a regression that updated one view without the other would not be caught by the current suite.
- **No `format` path that exposes per-model** — `by_model` is only reachable via `get_cost_summary()` (line 82), which returns a deep copy.

### Bottom line for the reader

If you are looking for a place where a top-level total is *checked against* per-model sums, there isn't one. The two views stay coherent only structurally: `_record_cost` is the sole writer for four of the five fields. The fifth field, `elapsed_seconds`, is structurally split from the others and already violates the aggregate-equals-sum invariant for `api:`, `vertex:`, `ollama:`, and any raising call — you cannot assume `top["elapsed_seconds"] == sum(by_model[m]["elapsed_seconds"])`.

## Topics to Explore

- [function] `reasons/llm.py:_record_cost` — The single point where top-level and per-model views for `calls`/tokens/cost diverge; verify it's the only writer.
- [function] `reasons/llm.py:invoke_model` — Contains the `finally` block that updates `elapsed_seconds` outside `_record_cost`; source of the one true invariant violation.
- [function] `reasons/llm.py:_invoke_api` — Confirms that LangChain API models bypass `_record_cost` entirely, so `calls`/tokens/cost never reflect them.
- [file] `tests/test_llm.py` — Read `test_by_model_tracking` and the reset test to see which fields are actually asserted vs. assumed.
- [general] `aggregate-vs-per-model-invariant` — A candidate invariant check (`assert sum of by_model == top-level`) that is currently absent and would catch future regressions.

## Beliefs

- `cost-dollars-field-does-not-exist` — The tracker uses the key `total_cost_usd`; no field named `cost_dollars` exists anywhere in the codebase.
- `record-cost-maintains-calls-tokens-cost-invariant` — After any `_record_cost` call, top-level `calls`, `input_tokens`, `output_tokens`, and `total_cost_usd` equal the sum of the corresponding per-model values.
- `elapsed-seconds-tracked-outside-record-cost` — `elapsed_seconds` is incremented only in `invoke_model`'s `finally` block, never in `_record_cost`, so it can diverge from per-model sums.
- `api-and-ollama-models-skip-record-cost` — Calls routed through `_invoke_api` or the `ollama:` early-return path accumulate top-level `elapsed_seconds` but do not increment `calls`/tokens/cost.
- `no-aggregate-consistency-assertions` — Neither `reasons/llm.py` nor `tests/test_llm.py` contains any assertion that top-level totals equal per-model sums, so the invariant is enforced only by code structure, not by tests.
