---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Find every `INSERT`, `UPDATE`, and `DELETE` on `chunks`, since those are the operations that would require FTS maintenance.

## Findings

Based on the supplied observations, there are **no production `INSERT`, `UPDATE`, or `DELETE` statements targeting the `chunks` table**.

### Production code

The only production query involving `chunks` is read-only RAG search in `reasons/ask.py`:

- `reasons/ask.py:219` defines `search_source_chunks(query, sources_db, top_k=10)`
- `reasons/ask.py:240` selects from `chunks_fts`
- `reasons/ask.py:241` joins `chunks` on `chunks_fts.rowid`
- `reasons/ask.py:242` filters with `chunks_fts MATCH ?`
- `reasons/ask.py:243` orders by `chunks_fts.rank`

There is no write to either `chunks` or `chunks_fts` in this function. It is consumed by `reasons/api.py:4588` via `search_source_chunks(...)`, which also only assigns results into an in-memory `source_chunks` dict.

Additionally, the targeted search `(?i)(insert|update|delete).{0,160}chunks` returned **zero matches**. The duplicate-storage check for `INSERT INTO chunks`, `UPDATE chunks`, `DELETE FROM chunks`, and `chunks_fts` also returned **zero matches**.

### Test code

`chunks` and `chunks_fts` appear in tests as test fixtures only:

- `tests/test_ask.py:356`, `599`, `723`, `776` create a `chunks` table.
- `tests/test_ask.py:365`, `620`, `732`, `785` create `chunks_fts`.
- `tests/test_ask.py:367`, `622`, `734`, `787` run `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`.
- `tests/test_search_sources.py:15` creates `chunks`; `:23` creates `chunks_fts`; `:40`, `:44`, `:48` insert directly into `chunks_fts`.
- `tests/test_report_belief.py:171` creates `chunks`; `:172` creates `chunks_fts`; `:174` inserts directly into `chunks_fts`.

No `CREATE TRIGGER` statements are observed for maintaining `chunks_fts` from writes to `chunks`. The tests maintain the FTS index manually via rebuild or direct FTS inserts.

### Important caveat

The regex-based search is not a complete SQL audit. It can miss:

- multiline SQL where `INSERT`/`UPDATE`/`DELETE` is not within 160 characters of `chunks`;
- SQL built dynamically from variables;
- `REPLACE INTO chunks`;
- `INSERT OR REPLACE INTO chunks`;
- PostgreSQL `ON CONFLICT` upserts;
- `TRUNCATE chunks`;
- schema-qualified or quoted identifiers;
- writes performed by external tooling outside this repository.

Within the provided observations, however, the production code has no `chunks` write path. The likely interpretation is that `chunks` is an external/read-only RAG database consumed by `reasons/ask.py`, and its FTS maintenance happens outside this codebase or is limited to test fixtures.

## Topics to Explore

- [file] `reasons/ask.py` — Contains the only production query touching `chunks` and `chunks_fts`, making it the key place to confirm read-only behavior.
- [file] `tests/test_search_sources.py` — Shows how `chunks_fts` is created and manually populated in tests, illustrating the expected FTS maintenance pattern.
- [file] `tests/test_ask.py` — Rebuilds `chunks_fts` in multiple fixtures and is useful for understanding how the FTS index is expected to be refreshed.
- [general] `broader-chunks-write-search` — Search for `REPLACE`, `TRUNCATE`, multiline SQL, dynamic SQL, and external scripts to prove there are no hidden `chunks` writes.
- [function] `reasons/ask.py:search_source_chunks` — The production read path that joins `chunks_fts` to `chunks` and should remain free of write operations.

## Beliefs

- `production-code-omits-chunks-writes` — The observed production code contains no `INSERT`, `UPDATE`, or `DELETE` targeting `chunks`; the targeted write search returned zero matches.
- `chunks-fts-is-read-only-in-production` — `reasons/ask.py:search_source_chunks` reads from `chunks_fts` and joins `chunks`, but does not modify either table.
- `chunks-fts-maintenance-in-tests-is-manual` — Test files create `chunks_fts` and populate it via `INSERT INTO chunks_fts` or `VALUES('rebuild')`, with no observed triggers.
- `chunks-table-appears-only-in-tests` — `CREATE TABLE chunks` occurs only in `tests/test_ask.py`, `tests/test_report_belief.py`, and `tests/test_search_sources.py` within the observations.
- `nodes-fts-is-maintained-explicitly` — `reasons/storage.py:Storage.save` drops/recreates and repopulates `nodes_fts` alongside `nodes`, showing that explicit FTS maintenance exists for nodes rather than chunks.
