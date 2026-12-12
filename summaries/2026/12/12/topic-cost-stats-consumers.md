---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Grep for `get_cost_summary` and `format_cost_summary` callers to see whether aggregated cross-worker totals are actually displayed anywhere

## Short answer

The grep evidence does **not** show aggregated cross-worker totals being displayed anywhere.  

`get_cost_summary()` is only defined in `reasons/llm.py:80` and referenced from docstrings/comments and tests; there are **no production callers** in `reasons/cli.py` or elsewhere in the observed results.  

`format_cost_summary()` is called extensively from `reasons/cli.py`, but those observations only show it being assigned to a local `cost` variable. The observations do not include the surrounding print/log/display statements, so they do not prove what is ultimately shown. More importantly, the cross-worker grep found only `total_cost_usd` tracking in `reasons/llm.py` and tests — no worker-level aggregation path.

## What the callers show

### `get_cost_summary()`

- Definition: `reasons/llm.py:80` — `def get_cost_summary() -> dict:`
- References:
  - `reasons/llm.py:11` — docstring mention
  - `reasons/llm.py:80` — definition
  - `reasons/llm.py:279` — comment mention
  - `tests/test_llm.py` — many test assertions, e.g. lines 348, 368, 385, 398, 406, 418, 429, 439, 448

There is **no observed production caller** of `get_cost_summary()` outside `reasons/llm.py` and tests. Therefore, any structured aggregate returned by `get_cost_summary()` is not directly displayed in the observed application code.

### `format_cost_summary()`

- Definition: `reasons/llm.py:87` — `def format_cost_summary() -> str:`
- Production callers are concentrated in `reasons/cli.py`, for example:
  - `reasons/cli.py:1861` — import
  - `reasons/cli.py:1960` — `cost = format_cost_summary()`
  - `reasons/cli.py:2497` — `cost = format_cost_summary()`
  - `reasons/cli.py:2532` — `cost = format_cost_summary()`
  - `reasons/cli.py:2604` — `cost = format_cost_summary()`
  - and many more through `reasons/cli.py:3374`

So `format_cost_summary()` is clearly used by the CLI. However, the observed lines only show assignment to `cost`. They do not show whether `cost` is printed, appended to output, logged, or otherwise displayed. That is a missing piece if the goal is to prove display behavior.

The formatting logic in `reasons/llm.py` references `total_cost_usd` at lines 94-95:

```text
94: if s["total_cost_usd"] > 0:
95:     parts.append(f"${s['total_cost_usd']:.4f}")
```

This indicates the formatter can display a total cost, but the observations do not establish that this total is aggregated across workers.

## Cross-worker evidence

The grep for cross-worker/aggregate-cost terms found only `total_cost_usd` references in `reasons/llm.py` and tests, such as:

- `reasons/llm.py:63` — initializes `"total_cost_usd": 0.0`
- `reasons/llm.py:75` — resets `_cost_tracker["total_cost_usd"] = 0.0`
- `reasons/llm.py:94-95` — formats `total_cost_usd`
- `reasons/llm.py:109` — accumulates `_cost_tracker["total_cost_usd"] += cost_usd`
- `reasons/llm.py:114` — initializes another total-cost field
- `reasons/llm.py:120` — accumulates `m["total_cost_usd"] += cost_usd`
- `reasons/llm.py:152` — reads `data.get("total_cost_usd", 0.0)`

There are **no observed references** to `cross-worker`, `worker cost`, or `aggregate cost` outside these total-cost tracker lines. So the code may track totals locally, but the grep evidence does not show a cross-worker aggregation and display path.

## Conclusion

- `get_cost_summary()` is not called in production code in the observed results.
- `format_cost_summary()` is used by the CLI, but the observed call sites only assign its return value to `cost`.
- The cross-worker/aggregate-cost search found no worker aggregation logic.
- Therefore, based on these observations, **aggregated cross-worker totals are not shown to be displayed anywhere**.

To fully verify display, we would need the surrounding `reasons/cli.py` code after the `cost = format_cost_summary()` assignments, plus any worker orchestration or merge code that might populate a shared aggregate tracker.

## Topics to Explore

- [function] `reasons/llm.py:get_cost_summary` — Confirms exactly what fields are returned and whether it reads only process-local `_cost_tracker` state.
- [function] `reasons/llm.py:format_cost_summary` — Shows how the tracker summary is formatted and whether it calls `get_cost_summary()` internally.
- [file] `reasons/cli.py` — Inspect surrounding code around lines like 1960, 2497, 2604, and 3374 to see whether `cost` is printed, logged, or otherwise surfaced.
- [general] `cross-worker-cost-aggregation` — Search worker orchestration and result-merging code for where `total_cost_usd` might be combined across workers.

## Beliefs

- `get-cost-summary-has-no-observed-production-callers` — `get_cost_summary` is referenced only in `reasons/llm.py` docstrings/definition and `tests/test_llm.py`, not in `reasons/cli.py`.
- `format-cost-summary-is-used-by-cli` — `format_cost_summary` is imported and called at multiple `reasons/cli.py` call sites, including lines 1960, 2497, 2532, 2604, and 3374.
- `cli-cost-display-is-unproven` — The observed CLI call sites assign `format_cost_summary()` to `cost` but do not include the subsequent print/log/display statements.
- `cross-worker-cost-aggregation-not-evidenced` — Grep for cross-worker/aggregate cost terms found no worker-level aggregation code, only `total_cost_usd` tracking in `reasons/llm.py` and tests.
- `cost-total-is-tracked-in-llm-py` — `reasons/llm.py` maintains and formats a `total_cost_usd` field at lines 63, 75, 94-95, 109, 114, 120, and 152.
