---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Function: _regex_search in reasons/api.py

# `_regex_search` — Regex-Based Node Search

## Purpose

`_regex_search` is a private helper used by the public `search()` API when callers pass `regex=True`. It scans every node in a `Network` and returns the IDs of nodes whose **node ID** or **node text** matches a user-supplied regular expression (case-insensitive, partial match). It exists as a fallback for users who need pattern-based search (e.g. `test.*plan`), since FTS5 and substring search cannot express arbitrary patterns.

It is deliberately kept small and pure: no database access, no filtering, no formatting — just pattern → list of IDs.

## Contract

- **Preconditions** (assumed, not type-enforced):
  - `query` is a Python-compatible regex string.
  - `net` exposes a `nodes` attribute supporting `.items()` returning `(str, node)` pairs.
  - Each `node` has a string attribute `.text`.
- **Postconditions**:
  - Returns a `list[str]` of node IDs, in **ascending ID order** (because the loop iterates `sorted(net.nodes.items())`).
  - Each returned ID corresponds to a node where `pattern.search(nid)` **or** `pattern.search(node.text)` is truthy. Search is partial (`search`, not `match`/`fullmatch`).
- **Invariants**:
  - No access-control, truth-value, or tag filtering happens here — those are the caller's responsibility (see `search()`).
  - Compilation happens exactly once per call.

## Parameters

| Name    | Type  | Notes |
|---------|-------|-------|
| `query` | `str` | The regex pattern. Compiled with `re.IGNORECASE` **only** — no `DOTALL`, `MULTILINE`, `VERBOSE`, or `ASCII` flags. `.` therefore does **not** match newlines in node text. Empty string compiles fine and matches every node. |
| `net`   | object | Anything duck-typed as a `Network` with `.nodes: dict[str, Node]` and each `node.text: str`. No other attribute is touched. Assumed but not enforced by types: IDs are `str`, texts are `str` (passing a non-str yields `TypeError` inside `re`). |

Edge cases:
- Empty `query` (`""`) — compiles to `re.compile("", re.IGNORECASE)` which matches everything; every node is returned. Caller `search()` doesn't guard this.
- Regex that matches ID but text has non-str content — short-circuit avoids searching text (see below).
- Nodes with `None` text are not expected and would raise `TypeError`.

## Return Value

`list[str]` of matching node IDs. Never returns `None`; returns `[]` if nothing matches. Because it's a plain list of IDs, the caller must re-attach node data (`net.nodes[nid]`) to render anything. Caller must also handle:
- The list may be large (no internal limit) — `search()` applies `limit`/`offset` afterward.
- List includes OUT nodes; caller filters `truth_value != "OUT"` if `include_out=False`.

## Algorithm

1. Compile `query` with `re.IGNORECASE`. On `re.error`, raise `ValueError(f"Invalid regex pattern: {e}")`.
2. Iterate `sorted(net.nodes.items())` — sorted by node ID for deterministic ordering.
3. For each node, evaluate `pattern.search(nid) or pattern.search(node.text)`.
   - **Short-circuit**: if the ID matches, `node.text` is never searched (micro-optimization; also avoids text-touching when the ID is hit).
4. Append `nid` if the guard is truthy.
5. Return the accumulated list.

Complexity is `O(N × (|id| + |text|))` in the worst case; there is no index. That is exactly why `search()` calls `_warn_regex_experimental()` first.

## Side Effects

**None.** No DB reads/writes, no cache mutation, no logging. The only observable effect is that it can raise.

## Error Handling

| Source | Behavior |
|--------|----------|
| `re.error` from `re.compile` | Wrapped and re-raised as `ValueError(f"Invalid regex pattern: {e}")` — the original `re.error` is *not* chained (bare `raise ValueError(...)` **without** `from e`), so `__cause__` is `None`. |
| `TypeError` from non-str ID or text at `pattern.search(...)` | Propagates uncaught. |
| `AttributeError` if `net` lacks `.nodes` or a node lacks `.text` | Propagates uncaught. |

Nothing is silently swallowed.

## Usage Patterns

Only one call site exists in this file:

```python
if regex:
    _warn_regex_experimental()
    matched_ids = _regex_search(query, net)
```

Caller obligations:
- Print the experimental warning first (delegated to caller, not this function).
- Post-process results: filter by namespace, `visible_to` access tags, tag filters, OUT status, sort mode, pagination, and neighbor expansion — all done in `search()` after this returns.
- Expect `ValueError` and surface it to end-users intact (no try/except in `search()`).

## Dependencies

- Standard library `re` (imported at module top).
- No internal imports. `net` is imported as an opaque container — the function only uses `net.nodes` and `node.text`.

## Assumptions Not Enforced by Types

- `net.nodes` is a dict-like with `.items()`; nothing checks it's a real `dict`.
- `node.text` is a `str`; `pattern.search` would blow up on `None`.
- Node IDs are `str` (they are searched as strings).
- No ordering guarantee beyond `sorted()` on the tuple of `(id, node)` — the sort key is the ID because `sorted` on tuples compares element 0 first.
- The caller performs *all* filtering; a direct call to `_regex_search` will return OUT nodes and inaccessible nodes.

---

## Topics to Explore

- [function] `reasons/api.py:search` — The public dispatcher — see how `_regex_search` output is then filtered by visibility, tags, OUT status, paginated, and expanded to neighbors.
- [function] `reasons/api.py:_substring_search` — The non-regex fallback: lowercases query + text and uses `in`, so it is *not* case-insensitive-equal to `_regex_search` in all pattern cases.
- [function] `reasons/api.py:_warn_regex_experimental` — Explains why regex mode is flagged experimental (linear scan, no FTS index).
- [file] `tests/test_api.py` — Verify intended behavior for invalid patterns, empty patterns, ID-only matches, and text-only matches.
- [general] `regex-search-performance` — Understand the `O(N)` scan cost vs `_fts_search` (SQLite FTS5) and when regex mode is worth it.

## Beliefs

- `regex-search-compiles-with-ignorecase` — The pattern is compiled once with `re.IGNORECASE` and no other flags.
- `regex-search-matches-id-or-text` — A node matches if `pattern.search` succeeds on its ID or its text (short-circuit on ID).
- `invalid-regex-raises-valueerror` — Any `re.error` is converted to `ValueError("Invalid regex pattern: ...")`.
- `regex-search-returns-sorted-ids` — Output is a list of node IDs in ascending ID order, driven by `sorted(net.nodes.items())`.
- `regex-search-skips-access-filtering` — Visibility, truth-value, and tag filters are applied only by `search()`, not by `_regex_search` itself.
- `search-dispatches-to-regex-search` — `search()` invokes `_regex_search` only when `regex=True`; otherwise it uses `_fts_search` / `_or_search` / `_substring_search`.
