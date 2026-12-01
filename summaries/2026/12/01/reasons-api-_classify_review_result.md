---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: _classify_review_result in reasons/api.py

## Purpose

`_classify_review_result` is a small private helper that converts a structured LLM review result into a single canonical review label.

It exists so callers — specifically `review_beliefs` — can store one concise string in node metadata (`metadata["review_result"]`) while preserving a clear priority when multiple review criteria fail.

The returned label is one of:

- `"invalid"`
- `"insufficient"`
- `"unnecessary"`
- `"pass"`

## Contract

### Preconditions

- `result` should be a dict-like object supporting `.get(key, default)`.
- Expected keys are `"valid"`, `"sufficient"`, and `"necessary"`.
- Values are intended to be booleans, but this is **not enforced**.

### Postconditions

- Returns exactly one of `"invalid"`, `"insufficient"`, `"unnecessary"`, or `"pass"`.
- The check order is fixed: validity first, then sufficiency, then necessity.
- Missing keys default to `True`, so a missing flag does not cause failure.
- The function is pure: it does not mutate `result`.

### Invariants

- The first falsy flag encountered in the fixed check order determines the returned label.
- A result that is valid but both insufficient and unnecessary returns `"insufficient"`.
- A result that is valid and sufficient but unnecessary returns `"unnecessary"`.
- A result with all three flags true, or all three keys absent, returns `"pass"`.

## Parameters

### `result: dict`

The structured review result for one belief.

Expected shape:

```python
{
    "valid": bool,
    "sufficient": bool,
    "necessary": bool,
}
```

Actual behavior:

- If `"valid"` is missing, it is treated as `True`.
- If `"valid"` is falsey, returns `"invalid"` immediately.
- If `"valid"` is truthy, continues to `"sufficient"`.
- If `"sufficient"` is missing, it is treated as `True`.
- If `"sufficient"` is falsey, returns `"insufficient"`.
- If `"necessary"` is missing, it is treated as `True`.
- If `"necessary"` is falsey, returns `"unnecessary"`.
- Otherwise returns `"pass"`.

Important edge cases:

- `{"valid": False}` → `"invalid"`
- `{}` → `"pass"`
- `{"valid": None}` → `"invalid"` because `None` is falsey
- `{"valid": "False"}` → treated as truthy, so it does **not** immediately return `"invalid"`
- `{"valid": 0}` → `"invalid"`
- `{"valid": [], "sufficient": False}` → `"invalid"` because validity is checked first

## Return Value

Returns a `str` label according to this priority:

| Condition | Return |
|---|---|
| `not result.get("valid", True)` | `"invalid"` |
| `not result.get("sufficient", True)` | `"insufficient"` |
| `not result.get("necessary", True)` | `"unnecessary"` |
| otherwise | `"pass"` |

The caller must be prepared to handle all four values.

## Algorithm

1. Read `"valid"` with default `True`.
2. If it is falsey, return `"invalid"`.
3. Read `"sufficient"` with default `True`.
4. If it is falsey, return `"insufficient"`.
5. Read `"necessary"` with default `True`.
6. If it is falsey, return `"unnecessary"`.
7. Return `"pass"`.

This is a short-circuit cascade: later fields are not checked once an earlier field fails.

## Assumptions Not Enforced by Types

The type annotation says `dict`, but the function assumes more specific semantics that Python does not enforce:

- It assumes keys `"valid"`, `"sufficient"`, and `"necessary"` carry boolean meaning.
- It assumes truthiness is an acceptable substitute for strict boolean checking.
- It assumes missing keys mean “no problem detected”.
- It assumes the fixed priority `valid > sufficient > necessary` is correct for metadata labeling.
- It assumes `result` is not `None` and has a `.get` method.
- It does not validate that the incoming dict came from the LLM reviewer, nor that values are actual `bool` instances.

## Side Effects

None.

This function:

- does not mutate `result`
- does not write to the database
- does not log
- does not perform I/O
- does not call external services

It only reads dictionary values and returns a string.

## Error Handling

There is no explicit error handling.

Potential exceptions:

- `AttributeError` if `result` is `None` or otherwise lacks `.get`
- Any exception raised by a custom dict-like `.get` implementation
- Any exception raised while evaluating truthiness of a returned value

It does not raise for missing keys because `.get(..., True)` supplies defaults.

## Usage Patterns

The function is used inside `review_beliefs` when persisting LLM review output:

```python
net.nodes[nid].metadata["review_result"] = _classify_review_result(result_map[nid])
```

Typical flow:

1. `review_beliefs` gathers candidate derived beliefs.
2. It calls the LLM reviewer via `reasons.review.review_beliefs`.
3. It maps review results by belief ID.
4. Unless `dry_run=True`, it writes one `review_result` metadata label per reviewed node using `_classify_review_result`.

Important caller nuance:

`review_beliefs` also computes summary counters independently:

```python
invalid = sum(1 for r in results if not r.get("valid", True))
insufficient = sum(1 for r in results if not r.get("sufficient", True))
unnecessary = sum(1 for r in results if not r.get("necessary", True))
```

So one review result can increment multiple counters, while `_classify_review_result` stores only one metadata label using priority.

## Dependencies

- No imports are used by this function directly.
- It depends only on dict-like `.get`.
- Its result shape is coupled to the output of the LLM review machinery, especially `reasons/review.py` and the call site in `reasons/api.py:review_beliefs`.

## Topics to Explore

- [function] `reasons/api.py:review_beliefs` — Shows how this single label is written to node metadata and how summary counts are computed independently.
- [file] `reasons/review.py` — Defines the LLM review output shape containing `valid`, `sufficient`, and `necessary`.
- [file] `tests/test_api.py` — May contain API-level tests around review metadata and review result persistence.
- [general] `review-result-precedence` — Explores how multi-failure reviews are reduced to one metadata label while counters can overlap.
- [general] `boolean-coercion-in-review-metadata` — Explains how missing values, `None`, strings, and numeric values behave under truthiness checks.

## Beliefs

- `missing-review-flags-default-to-pass` — If `valid`, `sufficient`, and `necessary` are omitted from the result dict, `_classify_review_result` returns `"pass"`.
- `invalid-has-highest-precedence` — When multiple review flags are false, `_classify_review_result` reports `"invalid"` first, then `"insufficient"`, then `"unnecessary"`.
- `classification-uses-truthiness-not-strict-bool` — Any truthy value for `valid`/`sufficient`/`necessary` is treated as passing, and any falsey value as failing.
- `review_beliefs-writes-one-review-result-label` — `review_beliefs` stores only the single string produced by this helper in `metadata["review_result"]` for each reviewed node.
- `review-summary-counts-can-overlap` — `review_beliefs` computes invalid/insufficient/unnecessary counts independently, so one review result can increment multiple counters even though the metadata label records only one.
