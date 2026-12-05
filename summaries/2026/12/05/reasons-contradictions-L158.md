---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Line 158 in reasons/contradictions.py

# `total_batches = (len(belief_ids) + batch_size - 1) // batch_size`

This is line 158 of `reasons/contradictions.py`, inside the `detect_contradictions` function. It is a pure arithmetic assignment — a local variable that is computed once and used for the rest of the function to render progress messages. In the surrounding code it exists purely as a convenience so the `for` loop below can report `batch_num/total_batches` without recomputing the ceiling each iteration.

---

## 1. Purpose

It computes **how many LLM calls** the subsequent `for` loop will perform when it splits `belief_ids` into fixed-size chunks of `batch_size`. The result is used only for a human-readable progress banner:

```python
print(f"  Checking batch {batch_num}/{total_batches} " ...)
```

Conceptually it is `ceil(len(belief_ids) / batch_size)`, implemented with the integer-arithmetic idiom `(n + d - 1) // d`.

## 2. Contract

- **Preconditions** (assumed, not enforced by the type system):
  - `belief_ids` supports `len()` and is non-empty. The empty case was short-circuited earlier (`if not belief_ids: return []` at line 150), so `len(belief_ids) >= 1` when this line runs.
  - `batch_size` is a positive integer. There is no guard for `batch_size <= 0`.
- **Postcondition**: `total_batches` is a non-negative integer (for positive `batch_size`).
- **Invariant** (relative to the loop): for `batch_size >= 1`, the loop

  ```python
  for i in range(0, len(belief_ids), batch_size):
  ```

  executes exactly `total_batches` times. That equivalence is the whole point of the line — it makes the progress display `batch_num/total_batches` accurate and never shows `2/1` or similar.

## 3. Parameters (of the expression)

- **`belief_ids`** — `list[str]` of node IDs to check. It has already been filtered to `IN` beliefs (lines 138–148), converted to a list (line 153), and shuffled (line 154) by the time line 158 runs. `len(belief_ids)` is the total work-item count.
- **`batch_size`** — `int`, default `CONTRADICTION_BATCH_SIZE` (`50`). Number of beliefs sent to the LLM in one prompt.
  - If `batch_size > len(belief_ids)` → `total_batches == 1`.
  - If `batch_size == len(belief_ids)` → `total_batches == 1` (the `+batch_size-1` makes the ceiling exact).
  - If `batch_size == 0` → `ZeroDivisionError` (not caught here; the whole call would raise before the `try` block).
  - If `batch_size < 0` → the formula yields a nonsensical negative result, and `range(..., step=batch_size)` would loop zero times. Behavior is undefined by the code, only by Python semantics.

## 4. Return Value

- `total_batches` is a `int` local. It is never returned; its scope is the function.
- For positive `batch_size`, `total_batches == ceil(len(belief_ids) / batch_size)`.

Worked examples:
- `50` beliefs, `batch_size=50` → `(50+49)//50 = 1`.
- `51` beliefs, `batch_size=50` → `(51+49)//50 = 2`.
- `1` belief, `batch_size=50` → `(1+49)//50 = 1`.

## 5. Algorithm

Ceiling division by a positive integer:

1. Add `batch_size - 1` to `len(belief_ids)` so any remainder pushes the value into the next multiple.
2. Floor-divide (`//`) by `batch_size`.

This is a standard bit of arithmetic and is equivalent to `math.ceil(n / d)` for `n, d` positive integers **without** floating-point precision loss on large `n`. It runs in O(1).

## 6. Side Effects

None. This is a pure arithmetic expression. No I/O, no mutation, no calls into `invoke_model` or the filesystem. The only observable effect is the binding of the local name `total_batches`.

## 7. Error Handling

This line does **not** catch anything. Exceptions it can raise:

- `ZeroDivisionError` if `batch_size == 0` — happens *before* the `try` block of the loop, so it is **not** swallowed by the batch-level `except Exception`. The whole function call fails.
- `TypeError` if `batch_size` isn't an integer or `belief_ids` doesn't support `len()`.
- `OverflowError` is not a concern in Python 3 (arbitrary-precision ints).

The caller therefore must ensure `batch_size >= 1`. Nothing in the code enforces it.

## 8. Usage Patterns

The only consumer is the progress print at lines 164–165 inside the loop, and the loop bound itself implicitly relies on the same value being the correct iteration count. Typical call:

```python
detect_contradictions(nodes, batch_size=CONTRADICTION_BATCH_SIZE, ...)
```

Callers do not need to know `total_batches`; it is entirely internal. If you change `batch_size` mid-call (you can't — it's a local argument), or add/remove beliefs mid-loop (you don't in this code, `belief_ids` is a local list), the value would drift from the true iteration count.

## 9. Dependencies

None beyond Python's built-in integer operators. It does not touch `format_beliefs_for_contradiction_check`, `parse_contradiction_response`, `invoke_model`, `write_contradiction_plan`, or any of the imports at the top of the module.

---

## Assumptions not enforced by the type system

- **`batch_size >= 1`**: the type is `int`, but nothing prevents `0` or negatives. This is the most dangerous assumption — a `0` propagates to `range(0, len, 0)`, which *also* raises `ValueError`, but the `ZeroDivisionError` on this line fires first.
- **`belief_ids` is already deduplicated and shuffled**: shuffling happens at line 154, so the order that `total_batches` counts is randomized. If someone later removed the `random.shuffle`, the count would still be correct, but the *content* of the batches would be predictable — a behavioral assumption the loop silently inherits.
- **`belief_ids` corresponds 1:1 with what will be sent to the LLM**: `_flush_results` and `parse_contradiction_response` filter claims to `valid_ids = set(belief_ids)`, but `format_beliefs_for_contradiction_check` silently skips IDs missing from `nodes`. So `total_batches` can technically over-count if `nodes` is missing entries for some `belief_ids`, though callers normally pass the same `nodes` used to build the list.

---

## Topics to Explore

- [function] `reasons/contradictions.py:detect_contradictions` — Orchestrates filtering → shuffle → batching → LLM → parse → optional flush
- [function] `reasons/contradictions.py:parse_contradiction_response` — How `valid_ids` filtering and `_NOGOOD_PATTERN` shape what counts as a contradiction
- [file] `reasons/contradictions.py` — Full module including the `detect_contradictions_semantic` variant that batches per-cluster rather than globally
- [general] `ceiling-division-batching` — Why `(n+d-1)//d` is preferred over `math.ceil(n/d)` for integer batching in Python
- [function] `reasons/llm.py:invoke_model` — The external call each batch depends on, and its timeout semantics

## Beliefs

- `total-batches-uses-ceiling-division` — `total_batches` is computed with `(len + batch_size - 1) // batch_size`, producing `ceil(n/batch_size)` for positive integers.
- `detect-contradictions-requires-positive-batch-size` — `batch_size <= 0` raises before the batch `try` block, so it is not caught by the per-batch `except Exception`.
- `shuffle-precedes-total-batches` — `belief_ids` is shuffled at line 154 before `total_batches` is computed, so batch membership is random while the batch count is deterministic.
- `total-batches-is-a-progress-label` — The value is consumed only by the stderr progress print; it does not affect LLM prompts, parsing, or returned results.
- `total-batches-matches-loop-iterations` — For positive `batch_size`, `total_batches` equals the number of iterations of `for i in range(0, len(belief_ids), batch_size)`.
