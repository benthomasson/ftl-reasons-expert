---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: parse_contradiction_response in reasons/contradictions.py

## Purpose

`parse_contradiction_response` converts a raw LLM response into structured contradiction proposals. It exists so callers such as `detect_contradictions` and `detect_contradictions_semantic` can consume LLM output as machine-readable `dict` records instead of raw text.

It also optionally filters claimed belief IDs against `valid_ids` and drops any parsed NOGOOD with fewer than two remaining claims.

## Contract

**Preconditions**
- `response` is expected to be a `str` containing zero or more blocks in the format:
  ```text
  ### NOGOOD some-id
  - Claims: id1, id2
  - Analysis: ...
  - Severity: High
  ```
- `valid_ids`, when provided, is expected to support membership tests via `in`, normally a `set` of exact belief-ID strings.

**Postconditions**
- Returns a list of dictionaries.
- Each returned dictionary has exactly these keys:
  - `"id"`: captured NOGOOD ID string
  - `"claims"`: list of claim ID strings
  - `"analysis"`: string, possibly empty
  - `"severity"`: string, possibly empty
- A parsed block is included only if it has at least two claims after optional filtering.
- If no matching blocks exist, or all are filtered/skipped, returns `[]`.

**Invariants**
- Does not mutate `response` or `valid_ids`.
- Only `claims` are filtered by `valid_ids`; the NOGOOD `id` is not validated against `valid_ids`.
- Duplicate claims are not removed.
- Severity is not validated against `High|Medium|Low`.
- The order of returned results follows the order of regex matches in the response.

**Assumptions not enforced by the type system**
- `response` is a string; `None` or non-string input will raise.
- The NOGOOD header is unquoted and whitespace-free: `### NOGOOD <id>`.
- Field labels are spelled exactly as `Claims:`, `Analysis:`, and `Severity:` with no space before the colon.
- Analysis is effectively single-line; continuation lines are not appended.
- Multiple `Claims:` lines would overwrite each other rather than merge.
- Claims are comma-separated; other delimiters are not supported.
- Claim IDs are case-sensitive and must match `valid_ids` exactly after whitespace/backtick trimming.
- At least two distinct claims are logically required, but the code only checks list length, so duplicate IDs could satisfy the minimum.

## Parameters

- `response: str`
  - Raw LLM output text.
  - Empty string or text with no `### NOGOOD` headers yields `[]`.
  - Non-string values will raise when passed to `_NOGOOD_PATTERN.finditer`.

- `valid_ids: Optional[set[str]]`
  - If `None`, no claim filtering occurs.
  - If provided, only claims exactly present in `valid_ids` remain.
  - An empty `valid_ids` set filters out every claim, so no results will be returned.
  - Although a list or tuple also supports `in`, the intended type is a set. Generators would be problematic because repeated membership checks consume them.
  - Does not validate `nogood_id`.

## Return Value

Returns a `list[dict]`. Each dictionary looks like:

```python
{
    "id": "short-kebab-id",
    "claims": ["belief-id-1", "belief-id-2"],
    "analysis": "Why these cannot all be true",
    "severity": "High",
}
```

Missing `Analysis:` or `Severity:` fields default to `""`. Missing or insufficient `Claims:` fields cause the block to be skipped.

The caller must handle an empty list as the normal “no contradictions parsed” result.

## Algorithm

1. Initialize `results = []`.

2. Iterate over all matches of `_NOGOOD_PATTERN` in `response`:
   ```python
   r"###\s+NOGOOD\s+(\S+)\s*\n"
   r"(.+?)(?=\n###\s+NOGOOD|\Z)"
   ```
   with `re.DOTALL`.

   This captures:
   - group 1: the NOGOOD ID
   - group 2: the body until the next `### NOGOOD` header or end of response

   The pattern is not anchored to the start of a line, so `### NOGOOD` can be matched anywhere in the response text.

3. Strip the body and initialize:
   ```python
   claims = []
   analysis = ""
   severity = ""
   ```

4. Split the body into lines. For each line:
   - `line.strip()` removes surrounding whitespace.
   - `.lstrip("- ")` removes leading hyphens and spaces, allowing `- Claims: ...` to parse as `Claims: ...`.
   - If the lowercased line starts with `"claims:"`, split on the first colon, split the remainder by commas, strip whitespace and surrounding backticks from each claim, and discard empty tokens.
   - If it starts with `"analysis:"`, store the text after the first colon.
   - If it starts with `"severity:"`, store the text after the first colon.

   If multiple `Claims:`, `Analysis:`, or `Severity:` lines appear in one body, later lines overwrite earlier values.

5. If `valid_ids is not None`, filter claims:
   ```python
   claims = [c for c in claims if c in valid_ids]
   ```

6. If `len(claims) >= 2`, append the parsed dictionary to `results`.

7. Return `results`.

## Side Effects

None. The function does not perform I/O, mutate inputs, call external services, or update global state. It only reads the precompiled regex `_NOGOOD_PATTERN` and constructs new lists/dictionaries.

## Error Handling

There is no `try/except`.

- Malformed section content does not normally raise; missing fields simply leave defaults, and insufficient claims cause the block to be skipped.
- If `response` is not a string, `re.finditer`/`finditer` behavior will raise `TypeError`.
- If `valid_ids` has unusual membership behavior, exceptions from its `__contains__` will propagate.
- If no NOGOOD blocks are found, the function returns `[]` rather than raising.

## Usage Patterns

This parser is called after `invoke_model` in both contradiction-detection paths:

- `detect_contradictions`
- `detect_contradictions_semantic`

In both callers, `valid_ids` is the set of all belief IDs selected for the overall run, not just the current batch or cluster batch. Therefore, the parser will accept a claim ID that is valid globally even if it was not included in the current LLM prompt batch. If strict batch-local validation were required, the caller would need to pass a batch-specific `valid_ids` set.

Callers typically extend an aggregate result list and optionally flush parsed results to an output file.

## Dependencies

- Standard library `re`
- Module-level `_NOGOOD_PATTERN`
- The response format defined by `CONTRADICTION_PROMPT`

It does not directly depend on `invoke_model` or any other external module.

## Topics to Explore

- [file] `tests/test_contradictions.py` — Contains tests covering parsing, filtering, and minimum-claim behavior for this function.
- [function] `reasons/contradictions.py:detect_contradictions` — Shows how LLM batches are formed and how `valid_ids` is scoped across the full run.
- [function] `reasons/contradictions.py:detect_contradictions_semantic` — Shows the cluster-based caller and its use of the same parser.
- [general] `llm-output-parsing-robustness` — Explores how tolerant the regex and line parser are to malformed, multiline, or extra-markdown LLM output.

## Beliefs

- `parse-contradiction-response-requires-string-response` — It calls `_NOGOOD_PATTERN.finditer(response)`, so non-string inputs raise rather than being converted or handled.
- `parse-contradiction-response-filters-claims-by-valid-ids` — When `valid_ids` is provided, claims not exactly present in that collection are removed before the two-claim check.
- `parse-contradiction-response-enforces-two-claim-minimum` — A NOGOOD block is returned only if at least two claims remain after optional filtering.
- `parse-contradiction-response-produces-four-key-dicts` — Each successful result has exactly the keys `id`, `claims`, `analysis`, and `severity`.
- `parse-contradiction-response-does-not-validate-nogood-id` — The captured NOGOOD ID is stored as-is and is never checked against `valid_ids` or the severity values.
