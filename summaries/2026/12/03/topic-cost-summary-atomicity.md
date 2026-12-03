---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Consider whether one LLM call should update cost and elapsed in a single locked section or use generation counters/reset epochs.

## Current shape of the cost tracker

The relevant state is a module-level global in `reasons/llm.py`:

- `_cost_lock = threading.Lock()` at line 57.
- `_cost_tracker` holds global counters, including `elapsed_seconds` at line 64.
- `reset_cost_tracker()` resets global counters and clears `by_model` under `_cost_lock` at lines 69–77.
- `get_cost_summary()` deep-copies the tracker under `_cost_lock` at lines 80–84.
- `_record_cost()` increments calls, tokens, and cost under `_cost_lock` at lines 103–109.
- Elapsed time is accumulated separately at lines 322–326: first globally, then per model at line 326.

So the current design already has a lock, but the question is whether one LLM call’s cost and elapsed updates are atomic with respect to each other and with respect to `reset_cost_tracker()`.

## Single locked section vs. generation/reset epochs

These solve two different problems.

### Option A: one locked section for cost + elapsed

The minimum fix is to make one completed LLM call update all of its stats in a single `_cost_lock` critical section:

```python
with _cost_lock:
    _cost_tracker["calls"] += 1
    _cost_tracker["input_tokens"] += input_tokens
    _cost_tracker["output_tokens"] += output_tokens
    _cost_tracker["total_cost_usd"] += cost_usd
    _cost_tracker["elapsed_seconds"] += elapsed
    model_stats = _cost_tracker["by_model"].setdefault(model, {...})
    model_stats["elapsed_seconds"] += elapsed
```

This prevents `reset_cost_tracker()` from interleaving between the cost update and the elapsed update. Without that, a reset can happen after `_record_cost()` but before lines 322–326, leaving the new tracker with elapsed time for a call whose cost/call count was zeroed. If `reset_cost_tracker()` clears `by_model` at line 77 before line 326 runs, the per-model lookup at line 326 may also become invalid depending on how the surrounding code initializes the model entry.

This is the simplest and usually sufficient correctness fix if reset is only called between phases or when no LLM calls are in flight.

One implementation detail: `_cost_lock` is a plain `threading.Lock`, not an `RLock`, at line 57. Do not simply wrap a call to `_record_cost()` in another `with _cost_lock:` block, because `_record_cost()` already acquires the same non-reentrant lock at line 105. Refactor to a `_record_cost_locked()` helper or inline the updates.

### Option B: generation counters / reset epochs

A generation counter is needed if `reset_cost_tracker()` can run concurrently with in-flight LLM calls and the desired semantics are “a call that started before the reset must not contribute to the new reset epoch.”

Sketch:

```python
_cost_generation = 0

def reset_cost_tracker():
    global _cost_generation
    with _cost_lock:
        _cost_generation += 1
        ...

def invoke_model(...):
    with _cost_lock:
        start_generation = _cost_generation
    ...
    with _cost_lock:
        if start_generation != _cost_generation:
            return
        # update calls, tokens, cost, elapsed, by_model
```

This does not replace the lock. The generation check and the tracker updates must still happen inside the same locked section. A generation counter only adds reset-boundary semantics; it does not by itself make the data structure safe.

This is more complex but gives precise behavior for long-running calls that span a reset. If the product semantics are instead “count work when it finishes,” then a single locked section is enough and a generation counter may be overkill.

## Recommendation

At minimum, combine cost and elapsed updates for one completed LLM call into a single `_cost_lock` critical section. That fixes partial-update races and avoids reset interleaving between `_record_cost()` and lines 322–326.

Add generation/reset-epoch tracking only if `reset_cost_tracker()` can be called concurrently with in-flight calls and you need strict “old calls are discarded” semantics. If reset is only used at CLI/test boundaries or between independent phases, the single locked section is simpler and sufficient.

Also check `format_cost_summary()` at lines 87–99. It binds `s = _cost_tracker` under the lock at lines 89–90, but if the formatting at lines 94–99 happens outside the lock, it is reading a live reference rather than a snapshot. `get_cost_summary()` at lines 80–84 is safer because it returns `copy.deepcopy(_cost_tracker)` under the lock.

## What the observations do not show

The observations do not include the full body around `reasons/llm.py:300–330`, the rest of `_record_cost()` after line 109, or the exact indentation/lock scope around lines 322–326. So I cannot tell from the provided excerpt whether elapsed is already updated under `_cost_lock`, whether line 326 has a `setdefault()`/model initialization immediately before it, or whether `reset_cost_tracker()` is ever called from another thread while `invoke_model()` is running.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the full `invoke_model()` and `_record_cost()` bodies around lines 100–130 and 300–330 to verify whether elapsed already shares `_cost_lock`.
- [function] `reasons/llm.py:reset_cost_tracker` — Determine intended reset semantics: should in-flight calls started before reset be discarded or counted on completion?
- [function] `reasons/llm.py:format_cost_summary` — Check whether it holds `_cost_lock` while formatting or reads a live tracker reference after the lock.
- [general] `cost-tracker-reset-concurrency` — Search callers of `reset_cost_tracker()` and the threading model to decide whether generation epochs are necessary.
- [file] `tests/test_llm.py` — Add or inspect tests for reset during or after an LLM call, including per-model elapsed and `by_model` consistency.

## Beliefs

- `cost-lock-guards-cost-tracker-mutations` — `_cost_tracker` access in reset, summary, and record functions is coordinated by `_cost_lock` in `reasons/llm.py` lines 57, 71, 83, and 105.
- `elapsed-accumulation-is-separate-from-record-cost` — Elapsed seconds are updated at `reasons/llm.py:322–326`, not inside `_record_cost()` at lines 103–109.
- `reset-clears-by-model-map` — `reset_cost_tracker()` sets `_cost_tracker["by_model"] = {}` under `_cost_lock` at `reasons/llm.py:77`.
- `get-cost-summary-returns-deep-copy` — `get_cost_summary()` returns `copy.deepcopy(_cost_tracker)` while holding `_cost_lock` at `reasons/llm.py:80–84`.
- `llm-cost-tracker-has-no-generation-counter` — The observed `reasons/llm.py` cost tracker has no generation/reset-epoch field; generation/epoch search matches are in unrelated page-generation code.
