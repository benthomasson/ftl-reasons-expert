---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Confirm the real-world column shape of `chunks` (`id, text, cluster, filename, section`) versus what the ingester writes

## What the observations confirm

### The test-defined schema is 5 columns: `id, text, cluster, filename, section`

Every `CREATE TABLE chunks` match in the observed codebase is inside a test file, and each one declares the same five-column shape:

- `tests/test_report_belief.py:171` — `CREATE TABLE chunks (id INTEGER PRIMARY KEY, text TEXT, cluster TEXT, filename TEXT, section TEXT)`
- `tests/test_ask.py:356`, `:599`, `:723`, `:776` — `CREATE TABLE chunks (`
- `tests/test_search_sources.py:15` — `CREATE TABLE chunks (`

Positional inserts corroborate the column order:

- `tests/test_ask.py:362` — `INSERT INTO chunks VALUES (1, 'Important source doc content', 'docs', 'doc.md', NULL)` (5 values → 5 columns)
- `tests/test_ask.py:729` — `(1, 'Summit is in June 2025', 'ev', 'events.md', 'Dates')`
- `tests/test_ask.py:782` — `(1, 'Doc about alpha topic', 'docs', 'alpha.md', NULL)`
- `tests/test_report_belief.py:173` — `INSERT INTO chunks VALUES (1, ..., '', 'arch.md', ...)`

Named-column inserts in the tests agree on the same five names:

- `tests/test_ask.py:608/612/616` — `INSERT INTO chunks (id, text, cluster, filename, section)`
- `tests/test_search_sources.py:25/30/35` — `INSERT INTO chunks (id, text, cluster, filename, section)`

So the test contract is unambiguous: **`chunks(id, text, cluster, filename, section)`**.

### No `ALTER TABLE chunks` was found

`locate_chunks_alter_migrations` returned **0 matches**. That means nothing in the observed code adds or drops columns to `chunks`. (Caveat: 0 matches only proves no ALTER appears in *this* result set — it does not prove no migrations exist elsewhere in the repo if the pattern search missed them.)

## What the production code actually depends on

The only production reads of `chunks` in the observations are in `reasons/ask.py`:

- `reasons/ask.py:219` — `def search_source_chunks(query, sources_db, top_k=10):`
- `reasons/ask.py:240–243` — the actual query:
  ```sql
  FROM chunks_fts
  JOIN chunks c ON c.id = chunks_fts.rowid
  WHERE chunks_fts MATCH ?
  ORDER BY chunks_fts.rank
  ```

This tells us:

1. **`id` is required** — it is the join key to `chunks_fts.rowid`. If the ingester ever omits `id` or uses a different rowid linkage, this join breaks silently.
2. **`text` is effectively required** — the FTS projection needs text, and `reasons/report_belief.py` (via `source_chunks`) consumes chunk text for citations.
3. **`cluster`, `filename`, `section` are not referenced by the observed production reads.** They are only touched by test inserts. If the ingester writes them differently (e.g., drops them, uses different names, leaves `cluster` as `NULL`), the read path in `reasons/ask.py` would not notice — only the reporting path or downstream tests would.

Also note `reasons/ask.py:389` describes `sources_db` as "path to FTS5 index of source document chunks (rag_fts.db)" — so the observed table `chunks` is the base table behind the `rag_fts.db` FTS index, not a Postgres table. (The `reasons_lib/pg.py` shim and `tests/test_pg.py` describe a *separate* belief-network store; they are not the source-chunks DB.)

## The gap: the ingester is not in the observations

This is the critical limitation:

- `locate_ingester_code` (pattern `ingest`) returned **`total_count: 0`**. Either the ingester has a different name (`build_rag`, `build_index`, `index_sources`, `indexer`, etc.) or it lives outside the indexed surface.
- **No production `CREATE TABLE chunks`** appears — all six matches are in `tests/`.
- **No production `INSERT INTO chunks`** appears — all inserts are in `tests/`.

So the observations **cannot confirm what the ingester writes**. We can only confirm:

1. The *test fixtures* agree on `(id, text, cluster, filename, section)`.
2. The *production reader* (`reasons/ask.py:search_source_chunks`) requires at least `id` and `text`.
3. No ALTER statements would have widened the shape beyond those five columns — assuming the pattern search is complete.

If the goal is a hard confirmation that the ingester matches the test schema, the missing artifact is the actual DB builder (the code that opens `rag_fts.db` and populates `chunks`). Without it, "real-world" shape is unverified — we have only the *test-enforced* shape and the *reader-imposed* subset (`id`, `text`).

## Verdict

| Source | `id` | `text` | `cluster` | `filename` | `section` |
|---|---|---|---|---|---|
| Tests (create + insert) | ✅ | ✅ | ✅ | ✅ | ✅ (nullable) |
| Production reader (`reasons/ask.py:241`) | ✅ required | ✅ required (via FTS) | — | — | — |
| Ingester | ❓ **not observed** | ❓ | ❓ | ❓ | ❓ |

The 5-column shape is a safe assumption for the *test* database, and `id`/`text` are load-bearing for production search. But confirming the ingester’s output requires locating the builder code that populates `rag_fts.db`.

## Topics to Explore

- [file] `reasons/ask.py:search_source_chunks` — Inspect the exact SELECT list to see which columns (beyond `c.id`) the reader touches, confirming what the ingester must supply.
- [general] `rag-fts-db-builder` — Search the repo for `rag_fts.db`, `chunks_fts`, `CREATE VIRTUAL TABLE`, or `build_rag` to find the actual ingester that populates `chunks`; this is the missing piece for a true real-world comparison.
- [file] `tests/conftest.py` — Check whether there is a fixture that runs the real ingester (versus hand-rolling the schema) — if so, it would reveal the actual writer’s column shape.
- [general] `chunks-migrations` — Search for a migrations directory (`migrations/`, `schema/`, `alembic/`) to confirm no `ALTER TABLE chunks` ever added/renamed columns outside the sampled patterns.
- [file] `reasons/report_belief.py` — Trace how `source_chunks` are consumed in reporting (`reasons/report_belief.py:97–113`, `:156–159`) to see whether `cluster`, `filename`, or `section` are ever surfaced to users; a mismatch there could silently degrade citations.

## Beliefs

- `chunks-schema-is-five-columns-in-tests` — Every observed `CREATE TABLE chunks` and `INSERT INTO chunks` in the test suite uses exactly `(id, text, cluster, filename, section)`.
- `chunks-schema-has-no-alter-statements` — The pattern search for `ALTER TABLE chunks` returned zero matches across the observed codebase.
- `search-source-chunks-requires-id-join` — `reasons/ask.py:241` joins `chunks_fts` to `chunks` on `c.id = chunks_fts.rowid`, making `id` a hard requirement for the search path.
- `ingester-not-observed` — The `ingest` pattern returned zero matches, so the code that writes to `chunks` (the `rag_fts.db` builder) is not present in the observations.
- `only-tests-create-chunks` — All six `CREATE TABLE chunks` matches are in `tests/`; no production `CREATE TABLE chunks` was observed, so production shape is inferred from the reader and tests rather than the writer.
