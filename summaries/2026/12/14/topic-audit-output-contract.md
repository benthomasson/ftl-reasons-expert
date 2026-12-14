---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Determine the return type of the review tool (raise vs. list-of-findings) so callers and tests can be reasoned about.

## Short answer

For the core review implementation in `reasons/review.py`, the contract is **list-of-findings, not raise**.

`review_beliefs` is defined at `reasons/review.py:216`. Its docstring says:

> Returns: list of review result dicts.

The implementation matches that:

- If there are no reviewable belief IDs, it returns `[]`.
- It accumulates `all_results` across batches and returns `all_results`.
- Per-batch LLM/parse exceptions are caught inside the loop and printed as `WARN` to stderr, so those failures do not propagate as exceptions.
- Each finding is a dict with keys such as `id`, `valid`, `sufficient`, `necessary`, `unnecessary_antecedents`, `comment`, `scope_findings`, `missing_property`, and `defeat_reason_type`.

So callers should expect a list and treat `valid: false` as a finding, rather than expecting the review function to raise on an invalid belief or a failed batch.

## Caller and test implications

The tests encode the list contract:

- `tests/test_review.py:TestReviewBeliefs.test_reviews_batch` asserts `len(results) == 1` and inspects `results[0]["id"]`.
- `tests/test_review.py:TestReviewBeliefs.test_empty_derived_returns_empty` asserts `results == []`.
- `tests/test_review.py:TestReviewBeliefs.test_filters_to_existing_ids` asserts `results == []`.
- `tests/test_review.py:TestParseReviewResponse.test_malformed_json_returns_empty` asserts `parse_review_response(...) == []`.
- `tests/test_review.py:TestParseReviewResponse.test_missing_fields_get_defaults` confirms parsed findings are defaulted dicts rather than exceptions.

Downstream code also treats review output as a list of dicts:

- `reasons/repair.py:360` defines `repair_beliefs(review_results, nodes, ...)`.
- `reasons/repair.py:375` filters with:
  ```python
  invalid = [r for r in review_results if not r.get("valid", True)]
  ```
- `reasons/repair.py:496` and `reasons/repair.py:502` describe `review_results` as a “list of review dicts with valid=False”.

That confirms the lower-level review result is intended to be consumed as a list of findings.

## Important caveats

- The empty list is overloaded. `[]` can mean “no reviewable beliefs”, “all requested IDs were filtered out”, “the LLM response was unparseable”, or “every batch failed”. The only additional signal is the `WARN` output to stderr.
- The no-raise guarantee is for the per-batch try/except path. Errors before the try block, such as malformed `nodes` data or bad argument types, could still raise.
- The public API/MCP wrappers are not fully resolved from the observations. `reasons/api.py:4875`, `4993`, and `5046` define review-related API functions, and they call `_review(...)` at `reasons/api.py:4964`, `5028`, and `5128`. However, their return statements are not shown. Meanwhile `reasons/mcp_server.py:297` uses `result["reviewed"]`, which suggests an MCP-level wrapper may return a dict-like result rather than the raw list from `reasons.review.review_beliefs`.

So: for `reasons.review.review_beliefs`, reason about it as returning `list[dict]` and suppressing batch failures. For API/MCP wrappers, inspect the wrapper body before assuming the same return type.

## Topics to Explore

- [function] `reasons/api.py:review_beliefs` — Verify whether the public API returns the raw findings list or a wrapper dict with proposals/metadata.
- [file] `reasons/mcp_server.py` — Inspect how `result["reviewed"]` is constructed and whether MCP-level errors are raised or encoded.
- [function] `reasons/review.py:parse_review_response` — Confirms malformed/partial LLM responses become `[]` or defaulted dicts rather than exceptions.
- [function] `reasons/repair.py:repair_beliefs` — Shows a downstream caller treating review output as a filterable list of dicts.
- [file] `tests/test_review.py` — Encodes expectations for empty lists, parsed findings, and batch behavior.

## Beliefs

- `review-beliefs-returns-list-of-findings` — `reasons.review.review_beliefs` returns a list of review result dicts and returns `[]` when no reviewable beliefs are selected.
- `review-batch-exceptions-are-suppressed` — Exceptions inside the per-batch review loop are caught and logged to stderr, not raised to the caller.
- `parse-review-response-returns-empty-list-on-unparseable-output` — `parse_review_response` returns `[]` when it cannot find a valid JSON list containing an item with `id`.
- `repair-beliefs-expects-list-of-review-dicts` — `repair_beliefs` consumes `review_results` as an iterable of dicts and filters on `r.get("valid", True)`.
- `api-review-wrapper-return-shape-unverified` — The observed snippets do not include return statements for the API or MCP review wrappers, and `mcp_server.py:297` suggests a wrapper dict with a `reviewed` key.
