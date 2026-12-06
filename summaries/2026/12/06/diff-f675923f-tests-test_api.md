---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: tests/test_api.py (f675923f)

The diff is still relevant: the added test methods appear in the current `tests/test_api.py`, and the observations show the corresponding production changes are in place — `_fts_search` now tokenizes with `r'\w+(?:-\w+)*'`, `storage.py` defines `FTS_TOKENIZE = "porter unicode61"` and rebuilds `nodes_fts` from the `nodes` table when the stored SQL doesn't match (lines 160–165). The migration test's assertions (`"tokenchars" not in sql`, rows re-populated from `nodes`) correspond to live code.

## Beliefs

- `fts-tokenizer-is-porter-unicode61` — The `nodes_fts` virtual table is created with `tokenize='porter unicode61'` (no `tokenchars`), so hyphenated and underscored words are split into separate parts at index time and each part is Porter-stemmed, letting a stem of one part (e.g. "cases" → "case") match the compound word.
- `fts-search-keeps-hyphenated-terms-whole` — `_fts_search` extracts query terms with the regex `r'\w+(?:-\w+)*'` (preserving hyphens and underscores), so a hyphenated query word reaches FTS as a single quoted term that is interpreted as a phrase of its parts, matching the compound word as a whole.
- `fts-whole-word-match-requires-query-phrase` — Matching "feed-forward" against the hyphenated word (rather than the two words in other order) depends on the query side not splitting on `\w+`; the FTS query must quote the compound term so it becomes a phrase over its parts.
- `fts-index-covers-node-id-and-text` — The FTS index stores both `id` and `text` columns, so hyphenated node IDs are searchable both as whole words (`cache-flush-rule`) and via stems of their parts (`flushing`).
- `storage-rebuilds-stale-fts-index-on-open` — `Storage` inspects `sqlite_master` for `nodes_fts`; if the definition uses a non-default tokenizer (detected by `tokenchars` in the SQL), it drops and repopulates the index from the `nodes` table, making the tokenizer migration self-healing on store open and preserving search behavior across upgrades.

## Maintenance Signals

- `fts-tokenizer-includes-tokenchars` — Any belief stating the FTS tokenizer uses `tokenchars '-_'` (releases up to 0.59.0) is now outdated; the tokenizer is plain `porter unicode61`, so `-` and `_` act as separators at index time.
- `fts-query-splits-on-word-boundaries` — A belief that query terms are split with `\w+` (dropping hyphens) is invalidated; `_fts_search` now preserves hyphenated/underscored sequences as single terms.
- `nodes-fts-schema-is-static` — A belief that `nodes_fts` is created once and never altered is outdated; the store now rebuilds it when the stored tokenizer differs from the current `FTS_TOKENIZE`.
