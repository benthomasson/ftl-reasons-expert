---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: The tokenizer uses `porter unicode61 tokenchars '-_'`; test whether punctuation/hyphen/underscore search behavior is actually verified.

## Short answer

No. Based on the observations, hyphen/underscore/punctuation search behavior is **not actually verified**. In fact, the observed production storage code does **not** use the claimed `tokenchars '-_'` configuration.

## Evidence

- `reasons/storage.py:21` defines `FTS_TOKENIZE = "porter unicode61"` — no `tokenchars '-_'`.
- `reasons/storage.py:78` creates `nodes_fts` with a hard-coded tokenizer:
  `tokenize='porter unicode61'` — again no `tokenchars '-_'`.
- The only observed `tokenchars` references are in `tests/test_api.py:357` and `tests/test_api.py:369`.
  - Line 357 contains a SQL string with `tokenize="porter unicode61 tokenchars '-_'"`.
  - Line 369 asserts `"tokenchars" not in sql`.
  These are schema/SQL-string assertions, not search-result assertions. The surrounding test context is not provided, so the exact intent is unclear.
- `tests/test_search_sources.py`’s `_create_fts_db` creates `chunks_fts` with:
  `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)`
  — no `tokenize=` clause at all. Its tests query plain terms/phrases like `retraction`, `justifications`, `network belief retraction`, `the a an`, and `exported JSON`. None test hyphens, underscores, or punctuation.
- `tests/test_storage.py` contains save/load round-trip tests only; it does not assert FTS `MATCH` behavior.
- A behavior-focused search for `hyphen|underscore|punct|dash|tokenchars|unicode61|porter` returned no matches in the observed test set.

So the suite would not catch a regression where `tokenchars '-_'` was removed from an FTS schema, because no observed test inserts text like `foo-bar` or `foo_bar` and asserts how it is searched.

Also note: `reasons/storage.py:78` hard-codes `porter unicode61` rather than interpolating `FTS_TOKENIZE`, so even changing the constant at `reasons/storage.py:21` would not automatically update that DDL.

## What’s missing

To fully verify this area, we would need:

- full `tests/test_api.py` context around lines 340–375;
- production creation/migration of `chunks_fts` if it exists outside `reasons/storage.py`;
- `reasons/ask.py:search_source_chunks` implementation to see how queries are built/sanitized;
- any test using `fts5vocab` or direct token inspection.

## Topics to Explore

- [file] `tests/test_api.py` — Read around lines 340–375 to determine whether `tokenchars` is only a schema assertion or part of a migration test.
- [function] `reasons/ask.py:search_source_chunks` — Check how `MATCH` queries are constructed and whether punctuation is sanitized before search.
- [file] `reasons/storage.py` — Confirm the production FTS tokenizer definitions at lines 21 and 78 and whether `FTS_TOKENIZE` is actually used.
- [file] `tests/test_search_sources.py` — Verify that its FTS fixture uses the default tokenizer and only plain-word queries.
- [general] `fts5-tokenizer-behavior` — Understand how `unicode61` treats `-` and `_` with and without `tokenchars`.

## Beliefs

- `storage-fts-tokenizer-omits-tokenchars` — `reasons/storage.py` defines the observed FTS tokenizer without `tokenchars '-_'`.
- `tokenchars-is-only-observed-in-api-test` — The only observed `tokenchars` references are in `tests/test_api.py`, not in the observed storage DDL.
- `search-source-tests-use-default-tokenizer` — `tests/test_search_sources.py` creates `chunks_fts` without a `tokenize=` clause.
- `no-search-test-verifies-hyphen-underscore-tokenization` — No observed test inserts hyphen/underscore text and asserts `MATCH` results.
- `storage-roundtrip-tests-skip-fts-search` — `tests/test_storage.py` contains round-trip tests but no FTS query assertions.
