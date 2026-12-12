---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Decide and document whether `by_model` is a token/cost ledger or a successful-call ledger; the current code mixes both models.

## Decision

`by_model` should be documented and treated as a **per-model token/cost ledger**, not as a complete **successful-call ledger**.

The `calls` field can remain as a supporting count only if it means “successful responses that contributed usage/cost to this model bucket.” If the product needs “all successful calls by model,” that should be a separate ledger such as `calls_by_model` or `successful_calls_by_model`.

## Why the Current Code Is Mixed

- `_cost_tracker` is declared as the cost/usage accumulator in `reasons/llm.py:59-66`, with aggregate fields like `input_tokens`, `output_tokens`, and `total_cost_usd`.
- `reset_cost_tracker()` resets `calls`, token counters, cost, elapsed time, and `by_model` together in `reasons/llm.py:69-77`. This strongly implies `by_model` belongs to the cost tracker.
- `get_cost_summary()` returns a deep copy of the whole `_cost_tracker` under `_cost_lock` in `reasons/llm.py:80-84`, so `by_model` is exposed as part of the cost summary API.
- Per-model buckets are lazily created in `reasons/llm.py:111-116`:
  - `if model not in _cost_tracker["by_model"]:`
  - `_cost_tracker["by_model"][model] = { ... }`
  - `m = _cost_tracker["by_model"][model]`
- Tests assert both call-count and token behavior in `tests/test_llm.py:445-452`:
  - `"claude" in s["by_model"]`
  - `s["by_model"]["claude"]["calls"] == 1`
  - `s["by_model"]["gemini"]["input_tokens"] == 80`
- The elapsed-time update in `reasons/llm.py:325-326` only runs when the model already exists:
  - `if model in _cost_tracker["by_model"]:`
  - `_cost_tracker["by_model"][model]["elapsed_seconds"] += elapsed`

That last point is the clearest symptom of the mix: if a successful call records elapsed time but no token/cost bucket has been created yet, the elapsed time is silently dropped. A true successful-call ledger would not depend on prior token/cost entry creation.

So the current code has:

- cost-ledger structure and lifecycle (`_cost_tracker`, reset, summary/deepcopy)
- cost-ledger fields (`input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`)
- call-ledger semantics (`calls` in the same per-model bucket)
- initialization gated by the usage-recording path rather than by successful-call completion

That is the ambiguity to eliminate.

## Recommended Documentation

Add a docstring/comment near `_cost_tracker` and/or `get_cost_summary()` with wording like:

```python
# _cost_tracker["by_model"] is a per-model token/cost ledger.
# A model entry is created when a successful response contributes usage/cost
# data for that model. "calls" means the number of successful responses that
# contributed to this bucket, not the total number of successful calls.
# It is not an attempt ledger and is not a complete successful-call ledger.
```

If the team needs complete successful-call counts, add a separate structure rather than overloading `by_model`.

## What Remains Unconfirmed

The observations do not show the complete body of the usage-recording function around `reasons/llm.py:111-116` or the success/error paths around `reasons/llm.py:325-326`. Specifically, we still need to confirm:

- whether top-level `_cost_tracker["calls"]` increments on every attempt, only successful calls, or only usage-bearing calls
- whether failed or timed-out calls can update `calls`, tokens, cost, or elapsed time
- whether responses without provider usage data create a `by_model` entry or are discarded

Those details determine the exact migration path, but they do not change the recommended decision.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the update paths around lines 100-130 and 300-330 to see exactly when `by_model` entries are created and when `calls` and `elapsed_seconds` are updated.
- [file] `tests/test_llm.py` — Review the `by_model` tests at lines 434 and 445-452 to understand the expected public behavior and add missing failure/no-usage cases.
- [function] `reasons/llm.py:get_cost_summary` — Confirm that `by_model` is exposed as part of the public cost summary and should therefore follow cost-ledger semantics.
- [general] `call-ledger-vs-usage-ledger` — Decide whether a separate `calls_by_model` structure is needed for successful-call counts independent of token/cost reporting.
- [general] `llm-error-paths` — Check whether failed, timed-out, or usage-less calls currently mutate `_cost_tracker` and whether `reasons/llm.py:325-326` drops elapsed time in those cases.

## Beliefs

- `by-model-is-nested-under-cost-tracker` — `_cost_tracker["by_model"]` is initialized and reset alongside token and cost fields in `reasons/llm.py:59-77`.
- `by-model-contains-call-and-token-fields` — Tests assert both `by_model[model]["calls"]` and `by_model[model]["input_tokens"]` in `tests/test_llm.py:449-452`.
- `by-model-entry-creation-gates-elapsed-updates` — `reasons/llm.py:325-326` updates `elapsed_seconds` only if the model already exists in `by_model`.
- `by-model-has-no-documentation` — The observation found zero `by_model` matches in docs.
- `get-cost-summary-returns-deep-copy` — `get_cost_summary()` returns `copy.deepcopy(_cost_tracker)` under `_cost_lock` in `reasons/llm.py:80-84`.
