---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: _format_names_only in reasons/api.py

`_format_names_only` is a small, module-private formatting helper in `reasons/api.py`. It is not business logic and does not touch the network/database; it just turns search-result IDs into a newline-delimited plain-text response.

## Purpose

It exists to provide the `names-only` output format for search results: one bare belief ID per line, with no status, text, source, or markdown. It also centralizes the fallback message used when there are no IDs to print.

In the current code, the only caller is `search()`:

```python
if format == "names-only":
    return _format_names_only(matched_ids, set())
```

So today it is used specifically to format already-matched IDs, with neighbor expansion deliberately skipped.

## Contract

Preconditions:

- `matched_ids` is expected to be an ordered list of string IDs.
- `neighbor_ids` is expected to be a set of string IDs.
- The function assumes IDs are valid strings and, for correct non-duplicated output, that `neighbor_ids` is disjoint from `matched_ids`.
- It assumes `matched_ids` is already filtered, sorted/ranked, paginated, and access/tag/namespace-filtered by the caller.

Postconditions:

- If the combined ID list is non-empty, returns those IDs joined by `\n`.
- If the combined ID list is empty, returns exactly `"No results found."`.
- No trailing newline is added.
- `matched_ids` order is preserved.
- `neighbor_ids` are appended in sorted order.
- The inputs are not mutated.

Invariant:

- The formatter does not deduplicate, validate, escape, limit, or check that IDs exist in the network. It formats whatever strings it is given.

## Parameters

| Parameter | Expected type | Meaning | Edge cases |
|---|---|---|---|
| `matched_ids` | `list[str]` | Primary search hits, already filtered/ranked/paginated | Empty list is omitted; duplicates are preserved; `None` is not handled and will raise when passed to `list(...)`/iteration |
| `neighbor_ids` | `set[str]` | Related IDs to append if neighbor expansion is desired | Sorted lexicographically; empty set is common; overlap with `matched_ids` causes duplicate output; mixed non-string types may raise during sorting |

Important edge case: the fallback is chosen by the truthiness of the combined list, not by checking for empty-string IDs. For example, `matched_ids=[""]` produces `""`, not `"No results found."`, because `[""]` is truthy but joining one empty string yields an empty string.

## Return Value

Returns a plain `str`.

- Non-empty combined list: `"\n".join(all_ids)`
- Empty combined list: `"No results found."`

The caller must handle the fact that the return value is display text, not JSON. If the caller wants to parse IDs, it must distinguish the fallback string from an actual belief ID named `"No results found."` — which is unlikely but not enforced by this helper.

## Algorithm

1. Build `all_ids` as:
   - `list(matched_ids)` first, preserving caller order.
   - followed by `sorted(neighbor_ids)`, giving deterministic order for the unordered set.
2. If `all_ids` is non-empty, join it with newline characters.
3. Otherwise return `"No results found."`.

Complexity is `O(m + n log n)` time due to sorting neighbors, and `O(m + n)` temporary memory.

## Side Effects

None. It:

- Does not read files.
- Does not open SQLite.
- Does not mutate `matched_ids` or `neighbor_ids`.
- Does not publish events.
- Does not log.

It is a pure formatter except for potential exceptions from bad inputs.

## Error Handling

There is no explicit error handling.

Possible exceptions:

- `TypeError` if `matched_ids` is not iterable or `neighbor_ids` is `None`.
- `TypeError` from `"\n".join(...)` if any element is not a string.
- `TypeError` from `sorted(neighbor_ids)` if the set contains non-comparable/mixed types.

Because the helper is private and type-annotated, the code assumes the caller supplies valid string collections. Errors are not swallowed.

## Usage Patterns

Current usage is inside `search()` when `format == "names-only"`:

```python
if format == "names-only":
    return _format_names_only(matched_ids, set())
```

At that point, `search()` has already:

- performed FTS/substring/regex/or search,
- filtered OUT beliefs unless `include_out=True`,
- filtered by namespace,
- filtered by access tags,
- filtered by tags,
- sorted if requested,
- applied offset/limit pagination.

By passing `set()` for `neighbor_ids`, `search()` intentionally suppresses neighbor expansion for names-only output. The function signature still supports appending neighbors, probably for future or symmetric use with other formatters.

Caller obligations:

- Deduplicate between `matched_ids` and `neighbor_ids` if that matters.
- Ensure IDs are strings.
- Decide whether the fallback string is acceptable for the calling interface.
- Add any trailing newline outside the helper if the CLI/display layer needs one.

## Dependencies

No external dependencies. It uses only Python built-ins:

- `list()`
- `sorted()`
- `str.join()`

It is called from `search()` in the same module.

## Assumptions Not Enforced by the Type System

- `neighbor_ids` is assumed not to overlap with `matched_ids`.
- IDs are assumed to be non-empty strings.
- `matched_ids` order is assumed meaningful and should be preserved.
- Neighbor order is not caller-specified; the function always sorts neighbors.
- The caller is assumed to want no trailing newline.
- The function assumes the caller does not need to distinguish matches from neighbors in the output.
- The fallback message is assumed to be safe to return as-is.

## Topics to Explore

- [function] `reasons/api.py:search` — Shows how IDs are filtered, paginated, and handed to this formatter in names-only mode.
- [function] `reasons/api.py:_format_compact` — Contrasts names-only output with status-and-text output and explicit neighbor inclusion.
- [function] `reasons/api.py:compact` — Contains a separate, budget-aware names-only code path with different ID selection behavior.
- [file] `tests/test_api.py` — Useful for finding tests around search output formats and fallback text.
- [general] `search-neighbor-expansion` — Explains why this helper accepts `neighbor_ids` even though current names-only search passes an empty set.

## Beliefs

- `names-only-preserves-matched-order` — `_format_names_only` preserves the order of `matched_ids` and appends `neighbor_ids` in sorted order.
- `names-only-does-not-deduplicate` — Overlap between `matched_ids` and `neighbor_ids` causes duplicate IDs in the output.
- `search-names-only-passes-empty-neighbors` — `search()` calls `_format_names_only(matched_ids, set())`, so current names-only search output contains no neighbors.
- `names-only-fallback-requires-empty-combined-list` — The function returns `"No results found."` only when the combined `all_ids` list is empty, not when IDs are empty strings.
- `names-only-is-pure` — The function performs no I/O, mutation, validation, or database access.
