---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Check whether any tests directly assert `nodes_fts` contents or MATCH behavior after `Storage.save`, since the observed tests only cover round-trip state and separate `chunks_fts` fixtures.

Based on the observations, **no test directly asserts `nodes_fts` contents or `MATCH` behavior after `Storage.save`**.

## What the observations show

- All `nodes_fts` references occur in production code, not tests:
  - `reasons/storage.py:71` creates the SQLite FTS5 table.
  - `reasons/storage.py:225-226` drops and recreates `nodes_fts`.
  - `reasons/storage.py:258` inserts into `nodes_fts` with `INSERT INTO nodes_fts (id, text) VALUES (?, ?)`, which is part of the indexing path associated with `Storage.save`.
  - `reasons/api.py:3244` queries it with `SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?`.
  - `reasons/pg.py:84` creates a PostgreSQL GIN index over `rms_nodes`, which is not the same SQLite FTS table.

- `grep_nodes_fts_all` has 6 matches, and **none are under `tests/`**. This is the strongest evidence: no test file appears to mention `nodes_fts` at all.

- `tests/test_storage.py` is entirely round-trip/state oriented. Its `TestRoundTrip` tests cover:
  - empty network
  - premises
  - derived nodes
  - retracted state
  - nogoods
  - log
  - metadata
  - propagation after load
  - save overwrite behavior

  These tests call `store.save(net)` and `store.load()` but assert network model state such as `loaded.nodes`, `truth_value`, justifications, metadata, etc. They do **not** open the database, query `nodes_fts`, run `MATCH`, check rank, or verify tokenized text.

- `tests/test_roundtrip.py` also exercises save/load and export/import, but again checks network/export state and metadata. It does not reference `nodes_fts` or FTS `MATCH`.

- The `chunks_fts` fixtures are separate and do not cover `nodes_fts`:
  - `tests/test_ask.py:365-367`, `620-622`, `732-734`, `785-787`
  - `tests/test_report_belief.py:172-174`
  - `tests/test_search_sources.py:23,40-48`

  These tests create or seed `chunks_fts` manually. They exercise chunk search/ask/report behavior, not the `Storage.save` path that writes node text into `nodes_fts`.

- `grep_match_tests` returned no matches for `MATCH`, which is consistent with the claim that no test directly asserts FTS `MATCH` behavior. Note that `MATCH` does appear in production code such as `reasons/ask.py:240-243` and `reasons/api.py:3244`.

## Caveat

There is an observed inconsistency: `grep_storage_save_tests` returned no matches for `Storage\\(|\\.save\\(`, yet `tests/test_storage.py` clearly contains `Storage(...)` and `store.save(...)`. That grep result appears unreliable or scoped differently. However, the full `tests/test_storage.py` content still shows no FTS assertions.

## Conclusion

Within the provided observations, the test suite does not directly test whether `Storage.save` correctly populates `nodes_fts`, whether `nodes_fts` contents match saved node text, or whether `nodes_fts MATCH` returns expected results after a save. The observed tests cover round-trip network state and separately seeded `chunks_fts` behavior only.

## Topics to Explore

- [file] `reasons/storage.py` — Inspect `Storage.save` and the `nodes_fts` drop/recreate/insert sequence around lines 225-258 to confirm how indexing is rebuilt.
- [function] `reasons/storage.py:Storage.save` — Verify whether it always reindexes all node text and whether errors or empty text could leave stale or missing FTS rows.
- [file] `tests/test_storage.py` — Add or inspect tests that query `nodes_fts` directly after `store.save(net)` instead of only asserting `loaded.nodes`.
- [file] `reasons/api.py` — Examine the `nodes_fts MATCH` query near line 3244 to understand the expected ranking and tokenizer behavior.
- [general] `fts5-tokenizer-behavior` — The tokenizer uses `porter unicode61 tokenchars '-_'`; test whether punctuation/hyphen/underscore search behavior is actually verified.

## Beliefs

- `nodes-fts-has-no-direct-test-coverage` — All observed `nodes_fts` references are in production files; no `tests/` file references `nodes_fts`.
- `storage-save-populates-nodes-fts` — `reasons/storage.py:258` inserts `(id, text)` into `nodes_fts` as part of the storage indexing path.
- `chunks-fts-tests-are-independent-of-nodes-fts` — The `chunks_fts` fixtures in `tests/test_ask.py`, `tests/test_report_belief.py`, and `tests/test_search_sources.py` create/seed a separate FTS table and do not exercise `Storage.save`.
- `api-node-search-uses-nodes-fts-match` — `reasons/api.py:3244` performs node search with `nodes_fts MATCH ?` and orders by rank.
- `test-storage-asserts-roundtrip-state-only` — `tests/test_storage.py` asserts loaded network state after save/load but never queries `nodes_fts` contents, rank, or `MATCH` results.
