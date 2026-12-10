---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: parse_extract_response in reasons/repair.py

# `parse_extract_response` in `reasons/repair.py`

## Purpose

`parse_extract_response` is a small normalization helper for raw LLM output produced by `EXTRACT_PROMPT`. After the LLM is asked to return only a “smuggled claim,” this function:

- trims surrounding whitespace,
- removes an echoed `"Smuggled claim:"` label if it appears at the start, case-insensitively,
- removes matching outer single or double quotes when present.

It is used by `extract_smuggled_claim`, which calls the LLM and then passes the raw response through this parser.

## Contract

Preconditions:

- `response` is expected to be a `str` raw model response.
- No validation is performed to ensure this.

Postconditions:

- Returns a `str`.
- Leading/trailing whitespace is removed via `.strip()`.
- If the trimmed text begins with `"Smuggled claim:"` in any casing, that prefix is removed. Because the loop checks two prefixes case-insensitively, it can remove up to two consecutive prefix occurrences.
- If the remaining text is longer than two characters, starts with `'` or `"`, and ends with the same quote character, the outer quotes are removed and the inner text is stripped.
- It does not guarantee a non-empty, semantically valid, single-sentence, or JSON-safe claim.

Invariants:

- The function is pure: it does not mutate global state, perform I/O, or call external services.
- It does not raise explicit domain errors. Invalid content is generally returned as-is after normalization.
- It assumes the LLM may echo the prompt suffix or wrap the answer in quotes, but it does not handle arbitrary Markdown, labels, JSON, escaping, or embedded quotes.

## Parameters

### `response`

Expected type: `str`.

Meaning: raw text returned by the LLM for `EXTRACT_PROMPT`.

Edge cases:

- `""` or whitespace-only input returns `""`.
- `None` raises `AttributeError` because the function calls `response.strip()` without checking type.
- Non-string inputs are not supported and may raise `AttributeError` or `TypeError` depending on the value.
- A label like `Smuggled claim: foo` is normalized to `foo`.
- A label not at the beginning, such as `**Smuggled claim:** foo`, is not removed.
- Matching outer quotes are removed only when `len(text) > 2`. For example:
  - `"abc"` becomes `abc`.
  - `"a"` becomes `a`.
  - `""` remains `""` because length is exactly 2.
  - `'abc"` remains unchanged because the quote characters do not match.
- The loop can remove up to two consecutive `Smuggled claim:` prefixes, but not more.

## Return Value

Returns a normalized `str`.

Possible return values include:

- `""` when the input is empty or whitespace-only, or when normalization leaves nothing.
- A plain claim string such as `the service retries failed requests`.
- A quoted-looking string if quote normalization did not apply, e.g. `""`, `"a`, or `"""a"""`.

Caller obligation: callers should check truthiness if an empty result is meaningful. In this file, `_do_search_and_link` and `repair_smuggled_beliefs` treat a falsy claim as an extraction failure.

## Algorithm

1. Strip leading/trailing whitespace from `response`:
   ```python
   text = response.strip()
   ```

2. If the result is empty, return `""` immediately.

3. Iterate over two prefix strings:
   ```python
   ("Smuggled claim:", "smuggled claim:")
   ```
   For each prefix:
   - Compare using `text.lower().startswith(prefix.lower())`, so matching is case-insensitive.
   - Because both prefixes lower to the same value, the first iteration removes any casing variant of the prefix.
   - The second iteration can remove another prefix if the remaining text still starts with one.
   - When matched, slice off `len(prefix)` characters and strip the remainder.

4. After prefix handling, check whether the remaining text is quoted:
   ```python
   len(text) > 2 and text[0] in ('"', "'") and text[-1] == text[0]
   ```
   If true, remove the first and last characters and strip the interior.

5. Return the resulting string.

## Side Effects

None. The function does not:

- mutate its argument,
- write to files or databases,
- call the LLM,
- log,
- update metadata,
- raise custom exceptions.

All transformations are local string operations.

## Error Handling

There is no explicit error handling.

- Normal string input never raises for malformed content; the function simply returns a best-effort normalized string.
- `None` or unsupported types can raise standard Python exceptions such as `AttributeError`.
- Any exception would propagate to the caller. In the broader repair flow, callers such as `extract_smuggled_claim` are invoked inside larger `try` blocks in `repair_beliefs` and `repair_smuggled_beliefs`, so those orchestrators can capture unexpected failures.
- The function does not communicate parse failures explicitly. It uses `""` as the only empty/failure sentinel.

## Usage Patterns

Typical call site:

```python
response = invoke_model(prompt, model=model, timeout=timeout)
return parse_extract_response(response)
```

inside `extract_smuggled_claim`.

Callers should not assume that the returned string is a valid, complete, or semantically correct claim. They only get text that has been stripped of common LLM formatting artifacts. The downstream repair logic checks whether the claim is empty before searching for matching premises.

## Dependencies

Internal dependencies:

- Used by `extract_smuggled_claim`.
- Paired conceptually with `EXTRACT_PROMPT`, whose prompt ends with `Smuggled claim:`.

External dependencies:

- None. The function uses only built-in string operations.

## Assumptions Not Enforced by the Type System

- `response` is actually a `str`; `None` and bytes are not handled.
- The LLM labels the claim at the very start, not after Markdown formatting or explanatory text.
- Outer quotes are simple matching single or double quotes; escaping and triple quotes are not handled.
- More than two repeated `Smuggled claim:` prefixes are not expected.
- Empty output is an acceptable failure signal, not an exception.
- The function does not validate that the extracted claim is one sentence or a factual claim.

## Topics to Explore

- [function] `reasons/repair.py:extract_smuggled_claim` — Shows how the raw LLM response is obtained before being passed to `parse_extract_response`.
- [function] `reasons/repair.py:_do_search_and_link` — Demonstrates how an empty parsed claim is treated as `extraction_failed` and how the claim feeds the matching step.
- [file] `tests/test_repair.py` — Likely contains tests for prefix stripping, quote stripping, and empty-response behavior.
- [general] `LLM-output-parsing` — Compare this lightweight string parser with the JSON-based parsers `parse_match_response`, `parse_triage_response`, and `parse_soften_response`.
- [file] `reasons/repair.py` — Provides the broader repair orchestration around extraction, matching, softening, abandonment, and research.

## Beliefs

- `parse-extract-response-is-pure` — It performs no I/O or mutation and only transforms its string argument.
- `parse-extract-response-requires-string-response` — Passing `None` causes `AttributeError` because it calls `response.strip()` without type validation.
- `parse-extract-response-removes-case-insensitive-smuggled-claim-prefix` — It strips up to two leading `Smuggled claim:` labels, ignoring case, because it compares lowercased text to lowercased prefixes.
- `parse-extract-response-only-strips-matching-outer-quotes` — It removes outer quotes only when the text length is greater than two and the first and last quote characters are identical.
- `parse-extract-response-produces-empty-string-sentinel` — Empty input or normalization that leaves no content returns `""`, which callers interpret as extraction failure.
