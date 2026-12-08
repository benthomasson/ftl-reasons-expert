---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_lookup_id_and_hidden_out.py (b51c6768)

## Relevance Check

The diff adds `TestColonSeparatedParts` and `TestHiddenCountMatchesShowOut` to `tests/test_lookup_id_and_hidden_out.py`. These classes are present in the current file content shown. The production changes described in the commit message are also reflected in the current `api.lookup` (the `_find(True)` call and `query_terms` guard) and `api.search` (`regex or re.search(r"\w", query)` guard). The diff is still relevant.

## Explanation

The commit fixes a subtle asymmetry between the OUT-hidden count reported to users and what `--show-out` would actually return:

- **Bug**: The old lookup OUT count was computed from the raw query terms, while lookup itself relaxes terms when nothing matches. So a query like `never zzz yyy` (which relaxes to a single term that only matches an OUT node) reported no hidden OUT nodes, even though `--show-out` would return one. Likewise, a query with no usable term made lookup fall back to matching everything, so every OUT node was counted.
- **Fix (lookup)**: The count is now produced by `_find(True)` — the same matching pipeline used for the visible results, with OUT nodes included and the same progressive relaxation — filtered to `truth_value == "OUT"`. This guarantees the count reflects exactly the OUT nodes the query matches.
- **Fix (empty query)**: `api.lookup` only populates `out_hidden` when `query_terms` is non-empty (i.e., at least one term of length ≥ 2 survives stop-word filtering). `api.search` only populates it when the query contains a word character or `--regex` is set.
- **Id splitting**: The tests lock in that id matching splits on both hyphens and colons (`ns:reg-d4` is named by `reg-d4` and by `ns`), matching the README update.
- **Hint dedup**: `cli._print_out_hidden` uses `len(set(out_hidden))`, so duplicate ids don't distort the message.

## Beliefs

- `lookup-out-hidden-count-uses-relaxed-match` — lookup populates `out_hidden` via `_find(True)` (including OUT nodes and progressive term relaxation) filtered to OUT nodes, so the count reports the same OUT nodes `--show-out` matches, not a count derived from the raw query terms.
- `lookup-requires-usable-term-for-out-count` — lookup skips the OUT-hidden note when no query term of two or more characters survives stop-word filtering, because with no such term lookup matches every node and would otherwise count all OUT nodes.
- `search-requires-word-char-for-out-count` — search only records hidden OUT ids when the query contains a word character or `--regex` is enabled, preventing punctuation-only queries from reporting every OUT node.
- `id-matching-splits-on-hyphen-and-colon` — lookup's id matching treats both `-` and `:` as part separators, so `reg-d4` names `ns:reg-d4` and `ns` also names `ns:reg-d4`; the README documents this behavior.
- `out-hidden-note-suppressed-when-include-out` — the OUT-hidden count is computed only when `include_out` is False; with `--show-out` (or `include_out=True`) no note is emitted.

## Maintenance signals

- Any belief asserting that "the OUT count for lookup is computed over all query terms" — this is exactly the behavior the commit replaces; such a belief should be updated to reflect the relaxed-match-with-OUT-included semantics.
- Any belief describing lookup or search emitting an OUT-hidden note unconditionally — the new guards (quote "no term of two or more characters" for lookup, "no word characters unless `--regex`" for search) mean such a belief is no longer accurate.
- No existing beliefs were found via `reasons_search` for the OUT-count / show-out semantics, so no belief IDs can be cited directly.
