---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (bc11d721)

**Relevance: relevant.** The README line added by this diff (`reasons lookup QUERY`) still exists in the current file, albeit with an expanded description that also mentions OUT-node handling. The ranking behavior described in the commit message is still implemented (`reasons/api.py:3112`) and covered by `tests/test_lookup_id_and_hidden_out.py`. The diff's effects are visible; nothing was reverted or renamed.

## Explanation

The commit fixes a usability bug in `reasons lookup`: because lookup matches a short query term against every node's id, text, source, and source hash, a term like a code (e.g. `D4`) could match many nodes textually. Results were then sorted by id and truncated to twenty, so the node the user actually named by id could be pushed out of the visible window. The change introduces a tiered ordering: exact id match first, then case-insensitive id match, then id containing the query as a run of hyphen- or colon-separated parts; the remaining matches retain the old id ordering. The README diff documents the new command with that prioritization, and the current README expands it further to note that OUT nodes are handled as in `search`.

## Beliefs

- `lookup-ranks-id-matches-first` — lookup orders hits by ID-match tier before other matches: exact ID equals the query, then case-insensitive equals, then ID contains the query as a run of hyphen- or colon-separated parts, with all remaining matches following in ID order.
- `lookup-id-ranking-prevents-omitting-named-node` — The tiered ID ranking exists so that a node whose ID the query names is not dropped from lookup's truncated (twenty-result) output when a short query term matches many other nodes by text, source, or source hash.
- `lookup-matches-id-text-source-and-source-hash` — lookup matches every query term (case-insensitive substring, stop-word filtered) against a node's ID, text, source, and source hash, so ID matches compete with textual matches rather than being searched separately.
- `lookup-hides-out-nodes-by-default` — Like `search`, lookup excludes OUT nodes unless `--show-out`/`include_out` is set and reports how many OUT matches were hidden (covered by `tests/test_lookup_id_and_hidden_out.py` and `tests/test_hide_out.py`).
- `lookup-delegates-to-pg-api-with-same-contract` — `api.lookup` dispatches to `PgApi.lookup(query, visible_to, include_out)` when `pg_conninfo`/`domain_id` are supplied, so the Postgres path must reproduce SQLite's ranking and OUT-filtering semantics.

## Belief Maintenance Signals

- `lookup-is-simple-keyword-search` — Any belief asserting lookup is a plain id-ordered keyword search is now outdated; lookup has a defined ID-match ranking tier. Note also the CLI parser help (`reasons/cli.py:3988`) still says "Simple keyword search over beliefs (no neighbor expansion)" and does not mention the ranking.
- `pg-lookup-is-plain-substring-search` — `PgApi.lookup`'s docstring ("All-terms substring search with stop-word filtering and progressive relaxation over full belief blocks") does not mention ID-tier ranking; a belief that both backends share identical ordering should be verified or updated.
- `lookup-result-limit-is-twenty` — The commit message cites a twenty-result display cap as the reason the bug was user-visible; if a belief records this limit, confirm it still holds after the ranking change.
