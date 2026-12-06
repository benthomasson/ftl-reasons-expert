---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/storage.py (f675923f)

RELEVANT — The storage changes are still present in the current file: `FTS_TOKENIZE`/`FTS_CREATE` define the plain `porter unicode61` index, `_init_schema` migrates old tokenizers, and `save()` recreates `nodes_fts` through `FTS_CREATE`.

## Beliefs

- `nodes-fts-tokenizer-splits-hyphenated-and-underscored-words` — `nodes_fts` is created with `porter unicode61` and no `tokenchars '-_'`, so hyphenated and underscored words are indexed as separate parts rather than as one token.
- `fts-hyphenated-query-term-is-kept-whole-for-phrase-match` — Search term extraction preserves hyphenated query words with `\w+(?:-\w+)*`; when quoted in the FTS query, such a term matches the indexed word as a phrase of its parts.
- `nodes-fts-index-is-rebuilt-on-tokenizer-mismatch` — During `Storage` schema initialization, if the SQL in `sqlite_master` for `nodes_fts` does not contain the expected tokenizer string, the table is dropped, recreated with `FTS_CREATE`, and repopulated from `nodes`.
- `storage-save-recreates-nodes-fts-with-canonical-tokenizer` — `Storage.save()` drops and recreates `nodes_fts` using `FTS_CREATE`, keeping the write-path reindex operation aligned with the schema and migration tokenizer.
- `fts-tokenizer-change-enables-part-stem-and-whole-word-hyphen-matches` — Removing `tokenchars '-_'` lets a stem of one hyphenated part find the compound word, while phrase matching still allows the whole hyphenated word to be found.

## Belief Maintenance Signals

- `fts-tokenizer-keeps-hyphenated-words-whole` — The old assumption that `tokenchars '-_'` is required and that hyphenated/underscored words remain single FTS tokens is invalidated. The code now intentionally splits those words in the index and relies on phrase queries to match them as wholes.
