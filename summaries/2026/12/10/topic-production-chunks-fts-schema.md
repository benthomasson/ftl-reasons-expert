---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Determine the real `chunks_fts` `tokenize=` clause used to build `rag_fts.db`; tests use default tokenizer, but production `nodes_fts` uses `porter unicode61 tokenchars '-_'`.

## Short answer

The real `chunks_fts` `tokenize=` clause used to build `rag_fts.db` **cannot be determined from the observed code**. There is no production `CREATE VIRTUAL TABLE chunks_fts ...` statement in the observations.

What the code does show:

- `reasons/ask.py:240-243` only **queries** `chunks_fts`:
  ```sql
  FROM chunks_fts
  JOIN chunks c ON c.id = chunks_fts.rowid
  WHERE chunks_fts MATCH ?
  ORDER BY chunks_fts.rank
  ```
- `reasons/ask.py:389` documents `sources_db` as a path to an FTS5 index for `rag_fts.db`.
- `reasons/cli.py:4012`, `4024`, and `4100` only mention `rag_fts.db` in CLI help text.
- Every observed creation of `chunks_fts` is in tests, and every test definition omits `tokenize=`:
  - `tests/test_ask.py:365`, `620`, `732`, `785`
  - `tests/test_report_belief.py:172`
  - `tests/test_search_sources.py:23`

For example:
```sql
CREATE VIRTUAL TABLE chunks_fts
USING fts5(text, content=chunks, content_rowid=id)
```

Because no `tokenize=` clause is present, those test databases use FTS5’s **default tokenizer**. That is not evidence for how the production `rag_fts.db` was built.

## How to determine the real clause

The authoritative source is the SQLite schema stored in the database itself:

```sql
SELECT sql
FROM sqlite_master
WHERE name = 'chunks_fts';
```

If that returned SQL contains no `tokenize=`, then the real clause is the implicit FTS5 default tokenizer. If it contains something like `tokenize='porter unicode61'` or `tokenize="porter unicode61 tokenchars '-_'"`, that is the real clause.

So the missing piece is the actual `rag_fts.db` file or the external build tool/command that creates it. The observed codebase only consumes the database; it does not define its schema.

## Correction about `nodes_fts`

The prompt says production `nodes_fts` uses `porter unicode61 tokenchars '-_'`, but the observations show something different:

- `reasons/storage.py:21-22` defines:
  ```python
  FTS_TOKENIZE = "porter unicode61"
  FTS_CREATE = f"CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='{FTS_TOKENIZE}')"
  ```
- `reasons/storage.py:78` also creates it as:
  ```sql
  CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts
  USING fts5(id, text, tokenize='porter unicode61');
  ```
- The `tokenchars '-_'` variant appears only in `tests/test_api.py:355-357`, where the test creates a `nodes_fts` table with:
  ```sql
  tokenize="porter unicode61 tokenchars '-_'"
  ```
- `reasons/storage.py:177-182` migrates a `nodes_fts` table whose schema does not contain `tokenize='porter unicode61'` by dropping and recreating it. The test then asserts at `tests/test_api.py:366-369` that `tokenchars` is no longer in the schema.

So based on the observations, production `nodes_fts` is `porter unicode61`, and `tokenchars '-_'` is a test-only migration case, not the final production schema.

## Topics to Explore

- [file] `reasons/ask.py` — Shows how `chunks_fts` is queried and how `sources_db` / `rag_fts.db` is used at runtime.
- [file] `tests/test_search_sources.py` — Creates a test `chunks_fts` without `tokenize=`, useful for comparing test behavior against production.
- [file] `reasons/storage.py` — Contains the actual production FTS schema and migration logic for `nodes_fts`, but no `chunks_fts` creation.
- [general] `rag-fts-db-build-pipeline` — Find the external script, command, or repository that builds `rag_fts.db`; that is where the real `chunks_fts` tokenizer will be defined.
- [general] `sqlite-master-inspection` — Run `SELECT sql FROM sqlite_master WHERE name='chunks_fts';` against the real `rag_fts.db` to get the authoritative schema.

## Beliefs

- `chunks-fts-production-schema-not-in-code` — No observed production code creates `chunks_fts` or `rag_fts.db`; only tests create `chunks_fts`.
- `chunks-fts-test-schema-uses-default-tokenizer` — All observed test definitions of `chunks_fts` omit `tokenize=`, so they use FTS5’s default tokenizer.
- `rag-fts-db-tokenizer-requires-sqlite-master` — The authoritative `tokenize=` clause for a given `rag_fts.db` is stored in `sqlite_master.sql` under the `chunks_fts` entry.
- `nodes-fts-production-uses-porter-unicode61` — Production `nodes_fts` is created with `tokenize='porter unicode61'` in `reasons/storage.py:21-22`.
- `tokenchars-variant-is-migrated-away` — `tests/test_api.py` creates a `tokenchars '-_'` variant, but storage migration rebuilds `nodes_fts` and the test asserts `tokenchars` is absent afterward.
