---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: parse_premise_review_response in reasons/review_premises.py

# `parse_premise_review_response`

## Purpose

LLMs are instructed (via `REVIEW_PREMISES_PROMPT`) to return "ONLY a JSON array" of premise-review results, but in practice completions arrive wrapped in markdown fences, introductory prose, or other noise. This function extracts the **first usable JSON array** from the raw response text and normalizes each element into a fixed five-key schema. It is the bridge between untrusted model output and the structured results that `review_premises` aggregates.

## Contract

**Preconditions**
- `response` should be a `str` (the raw completion from `invoke_model`). This is *not* type-checked:
  - `None` or any non-iterable raises `TypeError` from `enumerate`.
  - `bytes` silently returns `[]` — iterating bytes yields `int`s, and `91 != "["` is always true in Python 3, so the scan never matches. A subtle failure mode.
- No content assumptions: clean JSON, fenced JSON, prose-embedded JSON, or pure garbage are all acceptable inputs (garbage degrades to `[]`).

**Postconditions**
- Always returns a `list` (never `None`) of `dict`s, each with exactly the keys `id`, `accurate`, `well_scoped`, `error_type`, `comment`.
- Pure function: the input string is never modified, no state is touched, output is deterministic for a given input.

**Invariants**
- Every returned item's `id` is copied verbatim from the model's output — any JSON type, never validated against the reviewed batch.
- Every returned item was a `dict` containing an `"id"` key in the model's output.

## Parameters

| Parameter | Type | Meaning |
|---|---|---|
| `response` | `str` (assumed) | Raw LLM completion text. Ideally a JSON array; realistically anything. |

Edge cases: empty string → `[]`; response with `[` in prose (e.g., `[see source]`) → decode fails at that position, scan continues; response containing a JSON *object* wrapping the array (`{"results": [...]}`) → still works, because the scanner finds the inner `[`; response containing an example array with placeholder ids before the real array → **the example wins** (see Assumptions below).

## Return Value

A `list` of dicts with the fixed schema:

- `"id"`: required, taken from the model verbatim.
- `"accurate"`: defaults to `True` if missing.
- `"well_scoped"`: defaults to `True` if missing.
- `"error_type"`: defaults to `None`.
- `"comment"`: defaults to `""`.

Returns `[]` when no decodable array yields at least one id-bearing dict. **Callers cannot distinguish "model returned no reviews" from "model output was unparseable"** — both produce `[]`. Any extra keys the model emitted are silently discarded.

## Algorithm

1. Create a default-config `json.JSONDecoder` (strict JSON grammar).
2. Scan `response` character by character via `enumerate`.
3. Skip every position that isn't `[` — the only character that can begin a JSON array.
4. At each `[`, call `decoder.raw_decode(response, i)`. Unlike `json.loads`, this parses the longest valid JSON value starting *exactly at* `i` and ignores everything after it — this is what makes fenced/prose-wrapped arrays work without pre-cleaning. The returned end index is discarded (`_`).
5. On `json.JSONDecodeError`, continue scanning — that `[` was prose or malformed JSON.
6. `isinstance(items, list)` is a defensive check that is effectively unreachable: a decode that *starts* at `[` can only produce an array.
7. Project each element: keep it only if it's a `dict` containing `"id"`; copy `id`, apply defaults for the other four fields, drop unknown keys.
8. **If at least one item survived, return immediately** — the first array with usable content wins.
9. If an array decoded but yielded zero usable items (e.g., `[]`, or an array of strings), the scan *continues* — later arrays still get a chance.
10. Exhausted scan → return `[]`.

Complexity is O(n) for the scan plus decode attempts at each `[`; worst case roughly quadratic in pathological inputs, but with `REVIEW_BATCH_SIZE = 5` the responses are small, so this is negligible.

## Side Effects

None. The function is pure: no I/O, no module state, no logging, no mutation of anything outside local variables. It is therefore safe under the `ThreadPoolExecutor` parallelism used by `review_premises`.

## Error Handling

- `json.JSONDecodeError` is caught **per candidate position** and swallowed — this is the core resilience mechanism, not an oversight.
- For `str` input, the function has no other exception path (`item["id"]` is guarded by the `"id" not in item` check; `.get()` calls are safe).
- It never raises parse-related errors; total failure is signaled as `[]`.
- **Observability gap**: in `review_premises`, an `invoke_model` exception prints `WARN: batch N failed`, but a parse that yields `[]` succeeds silently — that batch contributes zero results with no warning. Silent data loss for that batch.

## Usage Patterns

There is exactly one caller: `_process_batch`, which passes the raw `invoke_model` output straight in and returns the parsed list to `review_premises`, where results are `extend`ed into `all_results` and surfaced via the `on_batch` callback.

**Caller obligations** (none enforced by this function):
- Handle `[]` — it means unknown-failure, not "all premises passed."
- Treat `id` values as untrusted: they may not match the batch's premise IDs, may be duplicated, or may not be strings.
- Do not assume `accurate`/`well_scoped` are booleans — `"accurate": "false"` (a truthy string) passes through untouched. Likewise `error_type` isn't validated against the prompt's enum.
- Ordering/count promised by the prompt ("one object per premise, same order") is not verified here.

**Assumptions not enforced by the type system**: response is `str`; the first decodable array with id-bearing dicts is the *intended* one (a model echoing the prompt's placeholder example array before the real one would poison the result); the model's field types match the intended schema.

## Dependencies

- **stdlib `json` only**: `json.JSONDecoder` (specifically its `raw_decode` method) and `json.JSONDecodeError` (a `ValueError` subclass).
- No project imports inside this function. The surrounding module depends on `.llm.invoke_model`, but only via the caller. Related tests live in `tests/test_review_premises.py`.

---

## Topics to Explore

- [function] `reasons/review_premises.py:_process_batch` — The sole caller; shows how the raw `invoke_model` string reaches this parser and how review batches are assembled from source-grouped premises.
- [function] `reasons/review_premises.py:review_premises` — Aggregation and error-reporting semantics; note that a `[]` parse result silently contributes nothing while an exception prints a WARN.
- [file] `reasons/llm.py` — The `invoke_model` contract that defines what this parser actually receives (plain text vs. markdown-wrapped, model/timeout behavior).
- [file] `tests/test_review_premises.py` — Existing coverage for parser edge cases: fenced JSON, prose-wrapped arrays, missing fields, non-dict items.
- [general] `review-result-consumers` — How downstream code matches result `id`s back to premise nodes and interprets `accurate`/`error_type`, given that ids are unvalidated.

## Beliefs

- `parse-premise-review-response-never-raises-for-str-input` — For any `str` input the function returns a list; every `JSONDecodeError` is swallowed per candidate, so unparseable responses degrade to `[]` rather than exceptions.
- `parse-premise-review-response-produces-fixed-schema` — Every returned dict contains exactly `id`, `accurate`, `well_scoped`, `error_type`, and `comment`; extra model-emitted keys are discarded, keeping the downstream schema stable against model drift.
- `parse-premise-review-response-fails-open-on-missing-fields` — Omitted `accurate`/`well_scoped` default to `True` and omitted `error_type` defaults to `None`, meaning malformed model output is interpreted as a passing review rather than a failure.
- `parse-premise-review-response-tolerates-embedded-json` — Because it scans for `[` and uses `raw_decode` instead of `json.loads`, the array may be wrapped in markdown fences, prose, or even nested inside a JSON object without any pre-cleaning.
- `parse-premise-review-response-trusts-model-ids` — Result `id` values are copied verbatim with no validation against the reviewed batch, so callers must tolerate unknown, duplicated, or non-string ids.
