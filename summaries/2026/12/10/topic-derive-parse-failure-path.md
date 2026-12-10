---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Trace callers of the derive parser to find whether parse failures trigger retries, repair, or hard errors.

## Trace result

The observations are **not sufficient to complete the caller trace** for the derive parser. What is visible is enough to describe the parser’s own behavior, but not enough to prove whether production callers retry, repair, or hard-error when parsing fails.

### 1. The “derive parser” is `parse_proposals`, not `parse_derivation`

The reference search appears to have used the wrong symbol:

- `locate_derive_parser_references` searched for patterns like `parse_deriv`, `deriv.*parse`, and `parse.*deriv`, and returned **0 matches**.
- The actual parser in `reasons/derive.py` is `parse_proposals`.
- `find_parse_derivation_symbol` and `find_parse_derivation_usages` confirm there is no `parse_derivation` symbol in the observations.

So the zero reference count is a **search false negative**, not evidence that the parser is unused.

### 2. `parse_proposals` itself does not retry, repair, or raise on no match

In the returned portion of `reasons/derive.py`, `parse_proposals(response)`:

1. Tries the new format regex: `### DERIVE ...` / `### GATE ...`.
2. If that finds proposals, returns immediately.
3. Otherwise tries an older format regex.
4. If neither format matches, returns the accumulated `proposals` list, which will be `[]`.

This is a **format fallback**, not an LLM retry or repair loop. The parser does not re-prompt the model, does not mutate/repair malformed text, and does not raise on an unmatched response.

So at the parser layer:

- **Retry?** No direct retry.
- **Repair?** Only compatibility fallback from new format to old format.
- **Hard error?** No hard error observed; unmatched output becomes an empty list.

### 3. Observed callers are tests, not production orchestration

The visible imports and tests show `tests/test_derive.py` imports and calls:

- `build_prompt`
- `parse_proposals`
- `validate_proposals`
- `apply_proposals`
- `write_proposals_file`
- other helpers

The visible tests for `parse_proposals` cover valid new/old formats and mode parsing, but the failure-handling grep returned **0 matches** for terms like `retry`, `repair`, `raises`, `Exception`, `error`, and `fail`.

Related validation tests do show a non-fatal pattern:

- `validate_proposals` returns `(valid, skipped)`.
- Missing antecedents, too few antecedents, and duplicate IDs are placed in `skipped`, not raised as exceptions.

That suggests validation failures are intended to be **skipped/filtered**, not hard errors, but the caller of `validate_proposals` in production is not shown.

### 4. Production caller behavior is missing

To determine whether parse failures trigger retries, repair, or hard errors, the missing pieces are:

- All production call sites of `parse_proposals`.
- The remainder of `reasons/derive.py` after the returned 500 lines of 697.
- The CLI/agent/round-loop code that invokes the derive prompt and parses the response.
- Any wrapper that calls `parse_proposals` and decides what to do with an empty list.
- Tests for malformed LLM responses or empty parser output.

`reasons_lib/derive.py` is only a backwards-compatibility shim:

```python
from reasons.derive import *  # noqa: F401,F403
```

It does not contain caller or failure-handling logic.

### Bottom line

From the available observations, the parser itself is **lenient**: it tries two formats and returns `[]` if neither matches. There is **no observed retry, repair loop, or hard error at the parser layer**. However, the actual production caller trace is incomplete, so we cannot yet say whether a downstream caller treats `[]` as a recoverable condition, retries the LLM call, repairs the response, or raises an error.

## Topics to Explore

- [function] `reasons/derive.py:parse_proposals` — Confirm parser behavior and whether any unobserved branch raises or returns status codes.
- [file] `reasons/derive.py` — Read lines 500–697 to find the orchestration code that invokes the LLM and consumes parsed proposals.
- [general] `parse_proposals-callers` — Search the full repo for `parse_proposals(` to identify production callers beyond the test suite.
- [file] `tests/test_derive.py` — Inspect the remaining test lines for malformed-response, empty-proposal, retry, or error-handling tests.
- [general] `llm-output-retry-policy` — Determine how the broader system handles invalid LLM output: retry, repair, skip, or hard error.

## Beliefs

- `parse-proposals-returns-empty-list-on-no-match` — In `reasons/derive.py`, `parse_proposals` returns `[]` if neither the new nor old regex format matches, rather than raising.
- `parse-proposals-falls-back-from-new-to-old-format` — `parse_proposals` first attempts the new `### DERIVE`/`### GATE` format, then falls back to the older backtick-based format.
- `parse-proposals-is-separate-from-validation` — Parsing and validation are separate functions; `parse_proposals` does not enforce antecedent existence or minimum antecedent count.
- `validation-proposals-uses-skipped-list` — Tests show `validate_proposals` returns valid and skipped proposals instead of raising on missing antecedents or duplicate IDs.
- `visible-parse-proposals-callers-are-tests` — The only visible callers of `parse_proposals` in the observations are in `tests/test_derive.py`, not production orchestration code.
