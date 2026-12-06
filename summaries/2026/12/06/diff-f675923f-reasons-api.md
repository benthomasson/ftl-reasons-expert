---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/api.py (f675923f)

## Step 1: Relevance Check

The diff IS still relevant. The observations confirm:

- `reasons/storage.py` line 21 still defines `FTS_TOKENIZE = "porter unicode61"` (the tokenizer decision from this commit), with a comment at lines 17–20 explicitly explaining the split-into-parts / phrase-query relationship.
- `reasons/api.py` line 3350 still contains `def _fts_search(...)`, and the tests at `tests/test_api.py:324–346` (`test_hyphenated_word_found_as_a_whole`, `test_part_of_hyphenated_word_found_by_stem`, `test_hyphenated_id_found`, `test_underscored_word_whole_and_part`) all exercise the behavior introduced by this diff, plus `test_store_with_old_fts_table_is_migrated` at line 348 verifies the migration.
- The regex change to `\w+(?:-\w+)*` is still exercised by these tests, so the changed line has not been reverted.

The line numbers have shifted (diff at ~3268, current at ~3350) but the change is intact.

## Step 2: Extract Beliefs

The commit fixes a search regression: adding `-_` as FTS tokenchars made hyphenated/underscored words a single index token, which starved the portering step and also made hyphenated queries effectively unsearchable (open query side split on `\w+`, so `feed-forward` never became a whole term). The resolution is twofold:

1. **Index side** — revert to plain `porter unicode61` so words are split into stems. This restores part-of-word search (`deactivation` → `auto-deactivated`).
2. **Query side** — keep hyphenated queries as one term (`\w+(?:-\w+)*`) and quote them, so FTS treats them as a phrase of parts that matches the whole word while each part is still stemmed.

The invariant this establishes is: **the tokenizer and the query parser must agree** — a hyphenated word is indexed as its parts, and a hyphenated query is issued as a phrase of those same parts. If the tokenizer changes to keep hyphens whole, query matching breaks (as it did in the regression).

A migration path is also added: a store whose FTS table was built with a different tokenizer is rebuilt from the `nodes` table when the store is opened, so existing databases self-heal.

## Beliefs

- `fts-index-uses-porter-unicode61-tokenizer` — The full-text index over node IDs/texts is created with `tokenize='porter unicode61'` (no custom tokenchars), so hyphenated and underscored words are split into their parts and Porter-stemmed individually.

- `fts-search-keeps-hyphenated-terms-whole` — `_fts_search` tokenizes the query with `\w+(?:-\w+)*`, preserving hyphenated words as a single term rather than splitting on the hyphen.

- `hyphenated-query-issued-as-phrase-enables-whole-and-part-match` — A hyphenated query term quoted in the FTS query becomes a phrase of its (stemmed) parts, matching the word as a whole while a stem of any one part still finds it.

- `fts-tokenizer-must-not-include-hyphen-tokenchar` — Correct hyphenated-word search depends on the tokenizer *not* treating `-` (and `_`) as a tokenchar; adding them makes a hyphenated word a single index token and breaks part/stem matching.

- `stale-fts-index-rebuilt-from-nodes-on-open` — A store whose FTS table was built with an incompatible tokenizer is rebuilt from the `nodes` table when the store is opened, so existing databases recover without manual reindexing.

## Maintenance Signals

No existing beliefs found via search (no `reasons.db` available). The kinds of beliefs this change would invalidate:

- Any belief asserting the FTS tokenizer includes custom `tokenchars '-_'` — replaced by `porter unicode61`.
- Any belief asserting `_fts_search` splits query terms only on `\w+` (dropping hyphens) — no longer true; hyphenated terms are retained.
- Any belief claiming a hyphenated query cannot match a hyphenated word through FTS — this was the bug being fixed and no longer holds.
