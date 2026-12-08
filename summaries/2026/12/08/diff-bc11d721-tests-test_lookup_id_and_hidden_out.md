---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_lookup_id_and_hidden_out.py (bc11d721)

The diff is still relevant: the added tests for lookup ID ranking still exist in the current test file, and the current `api.lookup` implementation includes the `_id_match_rank`-based promotion described by the commit.

The change solves a practical ranking problem: `lookup` used to sort all matches by id and then truncate to 20, so a short query matching many text blocks could push the node whose id was actually being searched for out of the visible results. The new behavior promotes nodes whose id matches the query before ordinary text/source matches.

## Beliefs

- `lookup-id-ranking-has-three-tiers` — `api.lookup` promotes IDs in this order: exact query match, case-insensitive exact match, then hyphen- or colon-separated part match, before ordinary text/source matches.
- `lookup-id-part-ranking-treats-hyphen-and-colon-as-separators` — A query like `D4` ranks `Reg-D4-Detail` and `reg-d4` but not `reg-d40`, because ID-part matching splits on hyphens and colons rather than accepting arbitrary substrings.
- `lookup-preserves-id-order-for-remaining-matches` — After promoted ID matches, other lookup matches keep the previous id-sorted order and remain subject to the 20-result output cap.
- `lookup-out-filtering-precedes-id-ranking` — When `include_out=False`, OUT nodes are excluded before ID-based promotion, so an OUT node whose id exactly matches the query stays hidden.
- `lookup-id-ranking-is-sqlite-only` — The naming/ranking logic is implemented in the SQLite `api.lookup` path; `PgApi.lookup` does not apply the same ID-first ordering.

## Maintenance Signals

- `lookup-results-sorted-by-id` — This belief is now outdated: lookup no longer simply returns all matches in id order; ID-named nodes are promoted and only the remaining matches preserve id order.
- `lookup-may-hide-exact-id-match` — Any belief that a short query can push the exact id match past the 20-row cutoff is outdated for SQLite lookup because exact/case-insensitive/part ID matches are ranked first.
- `lookup-pg-parity` — If the codebase assumes SQLite and PostgreSQL lookup behave identically, that belief needs review because `PgApi.lookup` lacks the new ID-ranking behavior.
