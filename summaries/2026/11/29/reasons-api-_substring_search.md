---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: _substring_search in reasons/api.py

# `_substring_search` — Fallback substring search

## Purpose

`_substring_search` is the degraded-mode search path used by `reasons.api.search()` and `_or_search()` when the primary full-text-search engine (SQLite FTS5 via `_fts_search`) returns no matches or is unavailable. It exists so that users still get *some* result when the FTS5 table hasn't been built, is out of sync, or when the query tokens don't appear in the porter-stemmed index. It is deliberately naive: a case-insensitive, literal substring test against each node's ID and text.

## Contract

- **Preconditions**
  - `query` is a `str` (any case, any content).
  - `net` is a `Network` instance whose `.nodes` is a `dict[str, Node]`, and each node exposes a `.text: str` attribute. The type system does not enforce this — it is duck-typed.
- **Postconditions**
  - Returns `list[str]` of node IDs in which either `nid.lower()` or `node.text.lower()` contains `query.lower()`.
  - No mutation of `net`.
  - Order is lexicographic by node ID (a consequence of iterating `sorted(net.nodes.items())`).
- **Invariants**
  - Never raises on ordinary input; never filters by access, truth value, namespace, or tags — that is the caller's job.
  - No result cap: a match on a common substring (e.g. `"a"`) can return every node in the network.

## Parameters

| name | type | semantics |
|---|---|---|
| `query` | `str` | The raw query string. Immediately lowercased into `q`. It is **not** tokenized, stop-worded, or stemmed — the whole string is treated as one literal needle. |
| `net` | `Network` (untyped) | Provides `.nodes`, a `dict[str, Node]`. Each node must have `.text: str`. |

Edge cases:
- `query=""` → `"" in anything` is `True`, so **every node ID is returned**. The function does not guard against empty queries.
- `query="test plan"` → requires the exact contiguous substring `"test plan"` in an ID or text. This differs from `_fts_search` and `lookup`, which break multi-word queries into AND-ed terms.
- Punctuation in the query is significant (`"test?"` will only match if that literal appears).
- Case folding is done with `str.lower()`. This is not full Unicode case-folding (e.g. German `ß`, Turkish dotted/dotless `I`), so exotic inputs may behave unexpectedly.

## Return Value

- `list[str]` of matched node IDs, sorted lexicographically.
- Empty list when nothing matches — the caller is expected to check for this and produce a "No results found." message or fall through.
- Because there is no limit, callers must not assume the result is small.

## Algorithm

1. Lowercase `query` once into `q`.
2. Iterate `sorted(net.nodes.items())` — sorting by `(nid, node)` tuples, which effectively orders by `nid` since IDs are unique.
3. For each node: `if q in nid.lower() or q in node.text.lower(): results.append(nid)`.
4. Return `results`.

Note the short-circuit: an ID match avoids inspecting `node.text`, but there is no other optimization — runtime is `O(N · (|nid| + |text|))` in the worst case.

## Side Effects

**None.** Read-only, no I/O, no cache mutation, no logging. This is why it's safe to call from within `search()` while holding the shared cached `Network` under `_with_network(db_path)` (read mode).

## Error Handling

- No explicit try/except.
- Will raise `AttributeError` if `net` lacks `.nodes` or if a node lacks `.text`; will raise `TypeError` if `query` isn't string-like. These aren't guarded because callers always pass a valid `Network`.
- Silent about "nothing matched" — it simply returns `[]`.

## Usage Patterns

Two callers in `reasons/api.py`:

1. **Primary fallback in `search()`** — after `_fts_search` returns `[]`:
   ```python
   matched_ids = _fts_search(query, db_path)
   if not matched_ids:
       matched_ids = _substring_search(query, net)
   ```
   Here the **whole un-split query** is passed. Multi-word queries must match contiguously.

2. **Per-term fallback in `_or_search()`** for `term1|term2` queries:
   ```python
   matched = _fts_search(term, db_path)
   if not matched:
       matched = _substring_search(term, net)
   ```
   Here each `|`-split term is passed individually.

Caller obligations:
- Apply `include_out`, `namespace`, `visible_to`, and `tag` filtering — the function is access-blind.
- Deduplicate only if the caller unions multiple calls (`_or_search` does this via a `set`).
- Handle an empty result (no "No results" message is emitted inside).

Because `search()` runs this *before* the filters, an out-of-scope node can appear here but will be dropped later; this is a deliberate layering choice.

## Dependencies

- No imports.
- Expects the `Network` object from `reasons/network.py` (`.nodes` dict) with `Node.text` from `reasons/__init__.py`.
- Conceptually paired with `_fts_search`, `_or_search`, and the broader `search()` orchestration in the same file.

## Topics to Explore

- [file] `reasons/api.py` — Where the surrounding search pipeline (`search`, `_fts_search`, `_or_search`, `_regex_search`) is defined.
- [function] `reasons/api.py:_fts_search` — The primary path that this fallback substitutes for; note the progressive-relaxation logic and its stop-word filtering.
- [function] `reasons/api.py:search` — Shows the exact ordering of matching, truth-value filtering, namespace filtering, access filtering, tag filtering, and neighbor expansion.
- [function] `reasons/storage.py:Storage.load` — Determines what a `Network` and its `.nodes` look like in practice (relevant to the duck-typed `net`).
- [file] `tests/test_api.py` — Covers the search surface, including when FTS returns nothing and the fallback triggers.

## Beliefs

- `_substring-search-is-a-fallback` — Invoked only after `_fts_search` returns an empty result set, either directly in `search()` or per-term in `_or_search()`.
- `_substring-search-requires-network-shape` — Requires the `net` argument to expose `.nodes` as a `dict[str, Node]` where each node has `.text: str`; this contract is not enforced by type annotations.
- `_substring-search-treats-query-as-literal-substring` — Unlike FTS and `lookup`, it does not tokenize, stop-word, or stem the query; the entire lowercased string must appear contiguously.
- `_substring-search-empty-query-matches-all` — An empty query string matches every node because `"" in s` is always `True`, with no guard.
- `_substring-search-does-not-filter-scope` — It ignores truth value, namespace, `access_tags`, and tag filters; those are applied by the caller (`search()`), so it can return OUT or inaccessible nodes that are later dropped.
- `_substring-search-produces-id-sorted-results` — Return order is lexicographic by node ID due to `sorted(net.nodes.items())`, unlike FTS which is rank-ordered.
