---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (b51c6768)

## Step 1: Relevance Check

The diff only touches `README.md`. Comparing it to the current file content shown above, the lookup row still reads:

> `reasons lookup QUERY` | Keyword lookup; nodes whose ID the query names (the ID, or a run of its hyphen- or colon-separated parts) come first; OUT nodes as for `search`

This exactly matches the post-diff version, so the documentation change this commit made is still present in the current codebase. The code effects it describes (relaxed-query OUT counting, suppression of counts for termless queries, colon splitting of IDs) are behaviors of `lookup`/`search` that remain part of the code today (`reasons/api.py:3112`, `reasons/cli.py:1517`, `reasons/pg.py:940` all still exist). **The diff is relevant** — proceed to extraction.

## Step 2: Extraction

The commit fixes a counting bug: `lookup` (and `search`) print a stderr note counting how many OUT nodes matched and were hidden unless `--show-out`. The previous implementation computed that count from *all* original query terms, but the result-set search itself relaxes terms progressively when nothing matches. Consequently a relaxed query could return IN results while the OUT count (computed on the un-relaxed terms) missed the corresponding OUT matches, and a query with no usable term (all stop-words/short) degenerated into counting *every* OUT node. The fix aligns the count with the same relaxed matching used to produce results (with OUT nodes included), and suppresses the count entirely when the query has no term that could match — `< 2` characters for `lookup`, no word characters for `search` (unless `--regex`). The README change documents the broader ID-splitting rule: lookup ID matching splits IDs on both hyphens and colons, and a query can name a *run* of consecutive parts.

## Beliefs

- `lookup-out-count-uses-relaxed-query` — The number of hidden OUT matches reported by `lookup` is computed from the same progressively-relaxed query that produced the results (with OUT nodes included), not from all original query terms, so relaxed queries still count their OUT matches correctly.
- `lookup-suppresses-count-for-short-queries` — `lookup` prints no hidden-OUT count when no query term has two or more characters, which prevents a query with no usable term from counting every OUT node.
- `search-suppresses-count-without-word-characters` — `search` prints no hidden-OUT count when the query contains no word characters, unless `--regex` is given.
- `node-id-matching-splits-on-hyphens-and-colons` — `lookup`'s ID matching splits node IDs on both hyphens and colons, and a query may name a run of consecutive ID parts rather than only a single part or the whole ID.
- `lookup-relaxes-query-terms-progressively` — `lookup` performs all-terms matching with stop-word filtering and falls back to progressive term relaxation over full belief blocks when no node matches all terms.

## Belief Maintenance Signals

- `lookup-id-matches-split-on-hyphens` — Any prior belief stating that lookup ID parts are only hyphen-separated is now incomplete; IDs are also split on colons, and matches may span a run of parts.
- `lookup-always-reports-hidden-out-count` — Any belief asserting `search`/`lookup` always emit a hidden-OUT count on stderr is now false: the count is omitted for termless queries (short terms in `lookup`, no word chars in `search`, absent `--regex`).
- `lookup-count-mirrors-result-query` — Existing beliefs about `--show-out` counting should be updated to note the count is derived from the relaxed matching query, not the raw query terms.
