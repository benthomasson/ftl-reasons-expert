---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: _build_derived_section in reasons/derive.py

## Purpose
`_build_derived_section` formats a compact Markdown summary of the existing derived conclusions for inclusion in the LLM derive prompt. It exists to show the model what higher-level conclusions already exist, how deep they are, their current truth status, the antecedents that justify them, and any `unless`/outlist gating. It sorts deepest-first and caps the output so prompt size stays bounded.

## Contract
Preconditions assumed by the function, but not enforced:
- `nodes` is a mapping of `node_id -> node_data`.
- Every key in `derived` also exists in `nodes`.
- Each `nodes[k]` has a `"text"` key; it may have `"truth_value"`.
- Each `derived[k]` has a `"justifications"` key.
- If `derived[k]["justifications"]` is non-empty, `justifications[0]` is a dict-like object with optional `"antecedents"` and `"outlist"` keys.
- `antecedents` and `outlist`, when present, are iterables of strings.
- The derived graph is effectively acyclic, or at least the cycle guard in `_get_depth` is acceptable.

Postconditions:
- Returns a Markdown-ish string suitable for insertion into the derive prompt.
- Includes at most `max_derived` derived conclusion blocks unless truncation occurs.
- If there are more entries than allowed, appends an omission message with the remaining count.
- If no lines are produced, returns `"(No derived conclusions yet)"`.
- Does not mutate `nodes` or `derived`.

Important invariant: depth labels and sorting are based on the `derived` mapping passed in. If intermediate derived nodes were filtered out before calling this function, displayed depths can be lower than the global network depth.

## Parameters
- `nodes`: `dict[str, dict]`
  - Node data keyed by belief ID.
  - Used for `nodes[k]["text"]` and `nodes[k].get("truth_value", "?")`.
  - Access to `"text"` is not defensive: missing `"text"` raises `KeyError`.

- `derived`: `dict[str, dict]`
  - Subset of node data for derived conclusions.
  - Used for sorting keys, computing depth, and reading `derived[k]["justifications"]`.
  - The function assumes keys are present in `nodes`.

- `max_derived`: `int`, default `300`
  - Maximum number of derived conclusion blocks to emit.
  - If `0` or negative and `derived` is non-empty, no blocks are emitted and an omission message is returned.
  - If `None`, a string, etc., comparison with `count` can raise `TypeError`.
  - In the current call site, `build_prompt` passes `max_derived=budget`, so the same budget controls both beliefs and derived sections.

Edge cases:
- Empty `derived` returns `"(No derived conclusions yet)"`.
- `max_derived=0` with non-empty `derived` returns only the omission line.
- Ties in depth are ordered by iteration order of `derived` because Python’s sort is stable.
- Text is truncated to 150 characters with `[:150]`; no ellipsis is added.
- The output may begin with a newline because each block starts with `"\n#### ..."`.

## Return Value
Returns a single string.

Cases:
- If at least one line is produced, returns `"\n".join(lines)`.
- If `derived` is empty, returns `"(No derived conclusions yet)"`.
- If truncation happens, includes a line like:
  `... (N more derived conclusions omitted)`
  where `N = len(derived) - count` and `count` is the number already emitted.
- The caller must treat the return as Markdown text; it is not JSON or structured data.
- No leading/trailing whitespace normalization is performed.

## Algorithm
1. Initialize an empty `memo` dict for depth computation, an empty `lines` list, and `count = 0`.
2. Sort keys of `derived` by descending depth:
   - `sorted(derived, key=lambda x: -_get_depth(x, nodes, derived, memo))`
   - `_get_depth` recursively computes `1 + max(depth of antecedents)` for derived nodes.
   - Antecedents not present in `derived` are treated as depth `0`.
   - `_get_depth` honors `supporting_justification` when present and valid.
   - The `memo` is shared across sort-key calls and later display calls.
3. Iterate over sorted keys:
   - Before emitting a block, check `count >= max_derived`.
   - If true, append an omission message and break.
   - Compute/retrieve depth again from `_get_depth`.
   - Read `text = nodes[k]["text"][:150]`.
   - Read `justs = derived[k]["justifications"]`.
   - If `justs` is truthy, read `antecedents` and `outlist` from `justs[0]`.
   - If `justs` is falsy, use empty lists.
   - Read `status = nodes[k].get("truth_value", "?")`.
   - Append:
     - `#### [status] depth-N: \`k\``
     - truncated text
     - `- Antecedents: ...`
     - optional `- Unless: ...` when `outlist` is non-empty
   - Increment `count`.
4. Return the joined lines, or the fallback string if no lines were produced.

Notable mismatch: `_get_depth` may use `supporting_justification`, but `_build_derived_section` displays `justifications[0]` unconditionally. If the supporting justification is not the first one, the displayed antecedents/outlist can differ from the justification used to compute depth.

## Side Effects
None externally.
- No I/O.
- No database access.
- No mutation of `nodes` or `derived`.
- Only local state changes: `memo`, `lines`, `count`.
- `_get_depth` mutates only the local `memo` dict passed in.

## Error Handling
No explicit exception handling or validation is performed. Potential exceptions:
- `KeyError` if a key in `derived` is missing from `nodes`, or if `"text"` is missing, or if `"justifications"` is missing.
- `TypeError` if `max_derived` is not comparable to int, or if `antecedents`/`outlist` are not joinable string iterables.
- `AttributeError` if a non-empty `justifications[0]` is not dict-like and lacks `.get`.
- `RecursionError` from `_get_depth` on extremely deep chains.
- Cycles do not infinite-loop because `_get_depth` has a cycle guard, but depths may be inaccurate.

The function assumes callers pass well-formed network data.

## Usage Patterns
Currently called by `build_prompt`:

```python
derived_section = _build_derived_section(nodes, derived, max_derived=budget)
```

Caller obligations:
- Pass `nodes` and `derived` from the same filtered network view.
- Ensure `derived` keys exist in `nodes`.
- Ensure derived nodes have `"justifications"` and `"text"`.
- Treat the result as prompt Markdown.
- Be aware that `budget` is reused for both the beliefs section and derived section.

Because `derived` is usually filtered before this call, depth labels are relative to the filtered `derived` mapping, not necessarily the full original network.

## Dependencies
- Internal: `_get_depth` from `reasons/derive.py`.
- Built-ins: `sorted`, `len`, `join`.
- Indirect: `build_prompt` inserts the result into `DERIVE_PROMPT` under `{derived_section}`.
- No external packages or services.

## Assumptions Not Enforced by the Type System
- `derived` is a subset of `nodes`.
- `nodes[k]["text"]` exists and is sliceable.
- `derived[k]["justifications"]` exists and is a sequence.
- The first justification is a dict-like object.
- `antecedents` and `outlist` are lists/tuples of strings.
- `max_derived` is a sensible integer.
- The graph is a DAG or near-DAG; cycles produce misleading depths rather than an explicit error.

## Topics to Explore
- [function] `reasons/derive.py:_get_depth` — Computes recursive depth and handles `supporting_justification`, which directly affects this function’s sorting and labels.
- [file] `tests/test_derive_budget.py` — Likely verifies truncation behavior and how `budget` flows into derived-section limits.
- [file] `tests/test_derive.py` — Covers prompt building and may reveal expected Markdown formatting for derived conclusions.
- [general] `justification-selection-and-supporting-justification` — Important because display uses `justifications[0]` while depth may use `supporting_justification`.
- [general] `prompt-budgeting-and-truncation` — Explains how `max_derived` interacts with LLM prompt size and omission messages.

## Beliefs
- `derived-section-sorts-deepest-first` — `_build_derived_section` sorts derived keys by descending `_get_depth`.
- `derived-section-displays-first-justification-only` — Antecedents and outlist are read from `justifications[0]`, not necessarily the supporting justification.
- `derived-section-truncates-text-to-150-characters` — Each belief text is sliced with `[:150]` without adding an ellipsis.
- `derived-section-emits-omission-message-when-max-exceeded` — If more than `max_derived` entries exist, the function appends the remaining omitted count.
- `build-prompt-reuses-budget-for-derived-section-limit` — `build_prompt` calls `_build_derived_section(..., max_derived=budget)`, so the same budget limits both beliefs and derived conclusions.
