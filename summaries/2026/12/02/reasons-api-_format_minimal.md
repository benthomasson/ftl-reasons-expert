---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: _format_minimal in reasons/api.py

## Purpose

`_format_minimal` is an internal formatter used by `search()` when the caller requests `format="minimal"`. It renders search results as plain text containing only node claim text.

It exists to provide a low-noise, low-token output format: no IDs, truth values, sources, justification links, markdown headers, or match/neighbor labels. The output contains matched claims first and, if present, related neighbor claims separated by a blank line.

## Contract

### Preconditions

- `net` is expected to behave like a `Network` object and expose a `.nodes` mapping.
- Every ID in `matched_ids` and `neighbor_ids` should exist as a key in `net.nodes`.
- Each referenced node should expose a `.text` attribute containing a string.
- `neighbor_ids` should normally be disjoint from `matched_ids`. `search()` enforces this with `neighbor_ids -= set(matched_ids)` before calling `_format_minimal`, but the function itself does not deduplicate or check overlap.
- `matched_ids` order is meaningful and is preserved.
- `neighbor_ids` is sorted internally by node ID for deterministic output.

### Postconditions

- Returns a single `str`.
- Matched claims appear in the exact order of `matched_ids`.
- Neighbor claims appear in ascending lexicographic order of their node IDs.
- If `neighbor_ids` is non-empty, one empty string is inserted before the neighbor section, producing one blank line between matched claims and neighbor claims.
- No IDs, statuses, sources, justifications, or relationship labels are included.
- No trailing newline is explicitly added, although empty node text values can affect the final string.
- The function does not mutate `net`, `matched_ids`, or `neighbor_ids`.

### Invariants

- The output is derived only from `net.nodes[nid].text`.
- The function does not perform truth-value filtering, visibility filtering, namespace filtering, access-tag filtering, or OUT-node filtering. Those are the caller’s responsibility.
- If `neighbor_ids` is empty, no separator or neighbor section is emitted.
- If both inputs are empty, the return value is `""`.
- If `matched_ids` is empty but `neighbor_ids` is non-empty, the returned string begins with `"\n"` because the blank separator is appended before neighbor texts. This is an edge case normally avoided by `search()`.

### Assumptions not enforced by the type system

- `net` is not type-annotated; it must still have a `.nodes` mapping.
- `net.nodes[nid]` must exist; type hints do not guarantee this.
- `.text` must actually be a string. If it is `None` or another non-string, `"\n".join(parts)` will raise `TypeError`.
- Node text may contain embedded newlines, so the output is not strictly guaranteed to be “one claim per line”.
- `neighbor_ids` is annotated as `set[str]`, but the code only requires something iterable and sortable. Mixed or non-string elements can break `sorted()`.
- Duplicate IDs in `matched_ids` are not removed; duplicate claim text will be emitted.
- Overlap between `matched_ids` and `neighbor_ids` is not removed by this function.

## Parameters

### `net`

The loaded network object. The function only reads `net.nodes[nid].text`. It assumes the `.nodes` mapping is already populated and that node IDs are valid.

### `matched_ids: list[str]`

The IDs of primary search matches. The order is preserved exactly. In `search()`, this list may be ordered by FTS relevance, timestamp sorting, regex/substring traversal order, etc., depending on the search path.

### `neighbor_ids: set[str]`

The IDs of related nodes discovered by neighbor expansion. These are sorted before formatting, so set iteration order does not affect output. In normal use, `search()` has already removed matched IDs from this set.

## Return Value

Returns a plain-text string of claim texts.

Examples of behavior:

- Matched only:  
  `["a", "b"]` → `"text-a\ntext-b"`
- Matched plus neighbors:  
  `["a"]`, neighbors `{"c", "b"}` → `"text-a\n\ntext-b\ntext-c"`
- No inputs:  
  `[]`, `set()` → `""`
- Neighbors only:  
  `[]`, `{"b"}` → `"\ntext-b"` with a leading newline
- Empty node text can produce empty strings or extra newlines even when IDs are present.

The helper itself does not return `"No results found."`. `search()` handles the no-match case before dispatch and returns that sentinel itself.

## Algorithm

1. Create an empty list `parts`.
2. Iterate over `matched_ids` in the provided order:
   - look up `net.nodes[nid]`
   - append `node.text` to `parts`
3. If `neighbor_ids` is truthy:
   - append `""` to `parts` to create a blank line separator
   - iterate over `sorted(neighbor_ids)`
   - append each neighbor node’s `.text`
4. Join all parts with `"\n"` and return the resulting string.

Because the empty string is inserted between the two groups, the join produces `"\n\n"` between the last matched claim and first neighbor claim.

## Side Effects

None.

- No database I/O.
- No logging.
- No mutation of `net`.
- No mutation of `matched_ids` or `neighbor_ids`.
- `sorted(neighbor_ids)` creates a new list; it does not reorder the set in place.

## Error Handling

The function has no explicit validation or exception handling.

Possible failures:

- `KeyError` if any ID in `matched_ids` or `neighbor_ids` is missing from `net.nodes`.
- `AttributeError` if `net` lacks `.nodes`, or if a node lacks `.text`.
- `TypeError` if a node’s `.text` is not a string and therefore cannot be joined.
- `TypeError` from `sorted(neighbor_ids)` if neighbor IDs are not mutually sortable.
- `TypeError` if an unhashable value is used as a node lookup key.

These exceptions are not caught. `search()` is expected to provide valid, filtered IDs and visible nodes before calling this formatter.

## Usage Patterns

Typical use is through the public search API:

```python
search(query, format="minimal")
```

Inside `search()`, this helper is called only after:

- matching via FTS/regex/substring/OR logic,
- optional OUT filtering,
- namespace filtering,
- access-tag visibility filtering,
- tag filtering,
- sorting and pagination,
- neighbor expansion via BFS,
- removal of matched IDs from the neighbor set.

Direct callers of `_format_minimal` must replicate those assumptions if they expect search-equivalent behavior. If the caller needs IDs, truth values, sources, or match/neighbor distinction, they should use `_format_compact`, `_format_json`, or `_format_markdown` instead.

## Dependencies

- Python built-ins: `sorted`, `str.join`.
- Indirectly depends on the `Network`/`Node` shape from `reasons.network`, specifically `net.nodes` and `node.text`.
- Called by `search()` in `reasons/api.py`.
- Participates in the `format` dispatch alongside `_format_json`, `_format_compact`, `_format_markdown`, and `_format_names_only`.

## Topics to Explore

- [function] `reasons/api.py:search` — Orchestrates matching, filtering, neighbor expansion, and format dispatch to `_format_minimal`
- [function] `reasons/api.py:_format_compact` — Alternative line-oriented format that preserves status and ID per belief
- [file] `reasons/network.py` — Defines the `Network.nodes` mapping and `Node.text` field assumed by this helper
- [file] `tests/test_api.py` — Tests the public API and likely covers search output formats
- [general] `search-neighbor-expansion` — Explains how `depth` BFS produces `neighbor_ids` and why matched IDs are removed from that set

## Beliefs

- `format-minimal-preserves-matched-order` — `_format_minimal` emits matched texts in the exact order supplied by `matched_ids`; it does not sort matched IDs.
- `format-minimal-sorts-neighbor-ids` — Neighbor texts are emitted in ascending lexicographic order because the helper iterates `sorted(neighbor_ids)`.
- `format-minimal-omits-identifiers-status-and-relations` — Output strings contain only `Node.text` values; IDs, truth values, sources, and match/neighbor labels are omitted.
- `format-minimal-inserts-blank-line-before-neighbors` — When `neighbor_ids` is non-empty, the helper inserts one empty string before neighbor texts, producing a blank line between the groups.
- `format-minimal-assumes-ids-exist-in-net` — Missing IDs in `net.nodes` raise `KeyError`; the helper performs no existence checks or error swallowing.
