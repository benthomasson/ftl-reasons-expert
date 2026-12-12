---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Function: _format_compact in reasons/api.py

## `_format_compact`

### Purpose
`_format_compact` is a private formatting helper for `search(..., format="compact")`. It renders search results as a minimal newline-separated list, one belief per line:

```text
[IN] node-id — belief text
```

It exists to give callers a compact human-readable format that includes the truth value and ID, unlike `"minimal"` (text only) or `"names-only"` (IDs only), without the overhead of markdown or JSON.

### Contract
**Preconditions**
- `net` is expected to be a `Network`-like object with a `.nodes` mapping.
- Every ID in `matched_ids` and `neighbor_ids` must exist in `net.nodes`.
- Each referenced node must have `.truth_value` and `.text` attributes.
- `neighbor_ids` is expected to be disjoint from `matched_ids`; the function does not remove duplicates or overlaps.
- Callers are expected to have already applied filtering, pagination, visibility, and OUT-belief exclusion.

**Postconditions**
- If there is at least one line, returns a newline-joined string with no trailing newline.
- If both `matched_ids` and `neighbor_ids` are empty, returns exactly `"No results found."`.
- `matched_ids` are emitted in the supplied order.
- `neighbor_ids` are emitted in sorted order.
- No mutation of `net`, `matched_ids`, or `neighbor_ids`.

**Invariant**
The output line format is:

```text
[{node.truth_value}] {nid} — {node.text}
```

Note that the separator is an em dash (`—`), not a hyphen.

### Parameters
- `net`: A network object, typically `reasons.network.Network`. Must expose `.nodes` as a mapping from node ID to node object.
- `matched_ids: list[str]`: Ordered list of matched node IDs. The function preserves this order. It does not deduplicate or validate.
- `neighbor_ids: set[str]`: Set of related/neighbor node IDs. The function sorts these before formatting. It assumes they are disjoint from `matched_ids`.

### Return Value
Returns a single string:
- Non-empty case: lines joined with `"\n"`.
- Empty case: `"No results found."`.

The caller receives plain text, not JSON. The function does not escape or sanitize node text, so embedded newlines in `node.text` will create additional physical lines.

### Algorithm
1. Initialize an empty `lines` list.
2. Iterate over `matched_ids` in order:
   - Look up `node = net.nodes[nid]`.
   - Append `"[truth_value] nid — text"` to `lines`.
3. Iterate over `sorted(neighbor_ids)`:
   - Look up each node.
   - Append the same formatted line.
4. If `lines` is non-empty, return `"\n".join(lines)`.
5. Otherwise return `"No results found."`.

There is no blank line or separator between matched results and neighbor results, and no marker distinguishing matches from neighbors.

### Side Effects
None. The function only reads from `net.nodes` and builds a string. It does not mutate the network, open files, write to the database, log, or publish events.

### Error Handling
No exceptions are caught or converted into error strings. Errors propagate normally:
- `KeyError` if an ID is missing from `net.nodes`.
- `AttributeError` if `net` lacks `.nodes`, or if a node lacks `.truth_value` or `.text`.
- `TypeError` if `matched_ids` or `neighbor_ids` is not iterable.
- `TypeError`/similar if `neighbor_ids` contains values that cannot be sorted.

The empty-result case is not treated as an error; it returns `"No results found."`.

### Usage Patterns
It is called from `search()` when `format="compact"` is requested:

```python
elif format == "compact":
    return _format_compact(net, matched_ids, neighbor_ids)
```

Typical call flow:
1. `search()` performs matching and optional neighbor expansion.
2. It filters OUT nodes unless `include_out=True`.
3. It applies visibility and namespace/tag filters earlier.
4. It paginates `matched_ids` before expansion.
5. It removes IDs already in `matched_ids` from `neighbor_ids`.
6. It calls `_format_compact`.

Caller obligations:
- Ensure all IDs are valid for `net.nodes`.
- Ensure `neighbor_ids` does not overlap `matched_ids`.
- Ensure visibility and truth-value filtering already happened if desired.
- Do not expect the output to identify which nodes were direct matches vs neighbors.

### Dependencies
- No internal imports used directly.
- Relies on the duck-typed shape of `reasons.network.Network` / node objects: `.nodes`, `.truth_value`, `.text`.
- Uses only Python builtins such as `sorted`, f-strings, and `str.join`.
- Called by `reasons/api.py:search`.

### Assumptions Not Enforced by Types
- `net` is untyped in the signature, so the type system does not guarantee `.nodes`.
- Node objects are assumed to have `.truth_value` and `.text`.
- `node.text` is assumed not to contain newlines if the caller relies on the “one line per belief” contract.
- `matched_ids` is assumed to already be ordered and deduplicated.
- `neighbor_ids` is assumed to already be disjoint from `matched_ids`.
- The function assumes all IDs are present; there is no defensive filtering.

## Topics to Explore
- [file] `reasons/api.py` — Full functional API containing search, formatting helpers, and database lifecycle helpers.
- [function] `reasons/api.py:search` — Orchestrates matching, filtering, neighbor expansion, pagination, and dispatch to `_format_compact`.
- [function] `reasons/api.py:_format_markdown` — Shows the richer markdown format with sources, dependencies, and neighbor sections.
- [function] `reasons/api.py:_format_names_only` — Shows the ID-only compact alternative.
- [file] `tests/test_api.py` — Tests API behavior, including search output formats and result shape.

## Beliefs
- `_format_compact-preserves-matched-order` — It emits `matched_ids` in the supplied order and sorts `neighbor_ids` before emitting them.
- `_format_compact-requires-valid-node-ids` — It raises `KeyError` if any supplied ID is absent from `net.nodes`.
- `_format_compact-does-not-filter-results` — It performs no visibility, truth-value, namespace, tag, or OUT-node filtering.
- `_format_compact-does-not-escape-text` — It inserts `node.text` verbatim, so embedded newlines can break the one-line-per-belief formatting.
- `_format_compact-produces-single-string` — It returns a newline-joined string, or exactly `"No results found."` when there are no IDs to format.
