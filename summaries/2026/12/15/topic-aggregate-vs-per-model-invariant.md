---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: A candidate invariant check (`assert sum of by_model == top-level`) that is currently absent and would catch future regressions.

The invariant belongs in the cost-tracking code in `reasons/llm.py`, not in the report modules. The tracker maintains a per-model breakdown under `_cost_tracker["by_model"]` plus top-level aggregate fields, but the observations show no cross-check that the per-model entries sum back to the aggregate values.

Key evidence:

- `reasons/llm.py:65` initializes `"by_model": {}` inside the cost tracker.
- `reasons/llm.py:77` resets `_cost_tracker["by_model"] = {}`.
- `reasons/llm.py:111-116` creates per-model stat entries.
- `reasons/llm.py:325-326` updates per-model elapsed time with `_cost_tracker["by_model"][model]["elapsed_seconds"] += elapsed`.
- `tests/test_llm.py:434` checks the empty case only with `assert s["by_model"] == {}`.
- `tests/test_llm.py:445-452` checks that models appear and that individual per-model values are correct, but does not sum those values across models.
- Search results for `sum(...model...)` and `top_level|top-level|top level` returned no matches, so the invariant is not currently expressed or tested.

The proposed check would enforce something like:

```python
for field in ("calls", "input_tokens", "output_tokens", "elapsed_seconds"):
    per_model_total = sum(
        entry.get(field, 0) for entry in _cost_tracker["by_model"].values()
    )
    assert per_model_total == _cost_tracker[field], (
        f"{field}: by_model sum {per_model_total} != "
        f"top-level {_cost_tracker[field]}"
    )
```

The exact top-level field names are not visible in the observations, so the real implementation should compare only fields that are intentionally aggregated both globally and per model. For integer fields such as `calls`, `input_tokens`, and `output_tokens`, exact equality is appropriate. For float fields such as `cost` or `elapsed_seconds`, use approximate comparison or `math.isclose`/`pytest.approx` to avoid floating-point ordering differences.

This check would catch regressions such as:

- Updating `by_model[model]["elapsed_seconds"]` at `reasons/llm.py:326` without updating the matching top-level elapsed total.
- Adding a new metric to the per-model record but forgetting to update the aggregate, or vice versa.
- Resetting one side of the tracker at `reasons/llm.py:77` without resetting the other.
- Refactoring an update path so a model-specific call updates only one accounting structure.

A useful place for this is a small helper called by the cost-stats getter/snapshot or by tests after exercising multiple models. Note that Python `assert` statements are disabled under `python -O`, so if this must be a production guard, use an explicit validation and raise/error path instead of a bare `assert`.

The report modules `reasons/report_gated.py` and `reasons/report_belief.py` do not appear related to `by_model`; they generate markdown reports and do not aggregate model-cost data.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the full cost-tracker structure and identify the exact top-level aggregate fields that should equal the `by_model` sums.
- [function] `reasons/llm.py:invoke_model` — Verify all cost-accounting update paths and whether every metric updates both aggregate and per-model state.
- [file] `tests/test_llm.py` — Review `test_by_model_tracking` and the empty-stats test to see where a multi-model sum invariant test should be added.
- [general] `cost-accounting-invariants` — Decide which fields require exact integer equality and which require float tolerance.
- [file] `reasons/report_gated.py` — Confirm that report generation is separate from cost tracking and does not need the same invariant.

## Beliefs

- `by-model-tracker-is-initialized-empty` — `_cost_tracker["by_model"]` is set to `{}` at `reasons/llm.py` lines 65 and 77.
- `per-model-stats-include-calls-tokens-and-elapsed` — Lines 112-116 and 326 show per-model entries with call/token fields and `elapsed_seconds`.
- `existing-tests-check-by-model-values-not-totals` — `tests/test_llm.py` lines 449-452 assert model presence and individual values, but do not sum them against top-level totals.
- `no-sum-model-aggregation-found` — Repository search for `sum(...model...)` returned zero matches, so no current cross-check exists.
- `report-modules-do-not-use-by-model` — `reasons/report_gated.py` and `reasons/report_belief.py` contain no `by_model` references in the observations.
