---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Where, if anywhere, source documents are chunked into `(id, text, cluster, filename, section)`; nothing in the snapshot points at this producer, so it needs a fresh `rg` for `cluster`/`section` writes or a call to `INSERT INTO chunks`.

## Where source documents are chunked

**Nowhere in the observed non-test code.** The snapshot shows only readers and test fixtures for the `chunks` table; it does not show the production producer that chunks source documents into `(id, text, cluster, filename, section)`.

### Runtime code only reads chunks

- `reasons/ask.py:222` documents `search_source_chunks` as returning dicts with keys `filename`, `section`, `text`, `cluster`.
- `reasons/ask.py:239-241` reads from the table:
  ```sql
  SELECT c.text, c.cluster, c.filename, c.section
  FROM chunks_fts
  JOIN chunks c ON c.id = chunks_fts.rowid
  ```
- `reasons/ask.py:252` describes this as an FTS5 search over “source document chunks,” and `reasons/ask.py:323` describes RAG over source document chunks.
- `reasons/api.py:4588-4589` calls `search_source_chunks(...)` and stores results in `source_chunks`.
- `reasons/report_belief.py:97-108` and `reasons/report_belief.py:156-165` consume chunk dicts and read `filename`, `section`, and `text`.

So the code definitely assumes a pre-built `chunks` table plus `chunks_fts`, but it does not build them.

### All observed writes are test fixtures

The only `CREATE TABLE chunks` / `INSERT INTO chunks` matches are in tests:

- `tests/test_ask.py:356` creates `chunks`; `tests/test_ask.py:362` inserts `(1, 'Important source doc content', 'docs', 'doc.md', NULL)`.
- `tests/test_ask.py:599` creates `chunks`; `tests/test_ask.py:608`, `612`, and `616` insert explicit `(id, text, cluster, filename, section)` rows.
- `tests/test_ask.py:723` and `729`; `tests/test_ask.py:776` and `782` are more fixtures.
- `tests/test_report_belief.py:171` creates `chunks`; `tests/test_report_belief.py:173` inserts a chunk.
- `tests/test_search_sources.py:15` creates `chunks`; `tests/test_search_sources.py:25`, `30`, and `35` insert rows; `tests/test_search_sources.py:40`, `44`, and `48` populate `chunks_fts`.

These are test-only producers. They demonstrate the expected schema but do not tell us where production source documents are chunked.

### `reasons/cluster.py` is not the chunk producer

`reasons/cluster.py` is a false lead for this question. Its module docstring says it “Embeds belief texts using sentence-transformers and clusters with KMeans” (`reasons/cluster.py:1-4`). Functions such as `cluster_beliefs` and `cluster_beliefs_intra` cluster **beliefs for derive sampling**, not source documents into a `chunks` table. There is no `INSERT INTO chunks` there.

### Storage and PostgreSQL schemas do not define `chunks`

- `reasons/storage.py:SCHEMA` defines `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `node_tags`, and `node_sources`; it does not define `chunks`.
- `reasons/storage.py` writes `nodes_fts`, `node_sources`, `nodes`, and `justifications` via `INSERT INTO`, but not `chunks`.
- `reasons/pg.py:SCHEMA` defines `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, and `rms_network_meta`; it also does not define `chunks`.

### What this likely means

The `chunks` database appears to be an **external artifact**, such as `rag_fts.db`, produced by a separate ingestion/indexing pipeline outside the observed snapshot. The CLI exposes it as a caller-supplied path:

- `reasons/cli.py:4012` mentions “source document chunks from FTS5 index (e.g. rag_fts.db).”
- `reasons/cli.py:4021-4024` defines `search-sources` and a `--sources-db` argument.
- `reasons/cli.py:4100` mentions “FTS5 chunks database for source evidence (e.g. rag_fts.db).”

But no code in this snapshot creates `rag_fts.db` or writes production rows into `chunks`.

### Fresh `rg` needed

To find the producer outside this snapshot, search for writes and build steps:

```bash
rg -n --glob '!tests/**' 'INSERT\s+(OR\s+\w+\s+)?INTO\s+chunks\b|CREATE\s+(VIRTUAL\s+)?TABLE\s+chunks\b|chunks_fts'
rg -n --glob '!tests/**' 'rag_fts\.db|sources_db|search_source_chunks|chunk'
rg -n --glob '!tests/**' 'cluster\s*=|section\s*=|filename\s*='
```

The missing piece is the code or external tool that writes:

```sql
INSERT INTO chunks (id, text, cluster, filename, section) ...
```

## Topics to Explore

- [file] `reasons/ask.py` — Contains `search_source_chunks` and the FTS5 query that reads `chunks.text`, `chunks.cluster`, `chunks.filename`, and `chunks.section`.
- [file] `tests/test_search_sources.py` — Shows the expected `chunks` schema and manual inserts for `(id, text, cluster, filename, section)`.
- [file] `reasons/cli.py` — Exposes `search-sources` and the source FTS database path, which may reveal how `rag_fts.db` is supplied.
- [general] `chunk-producer-rg` — Run a repository-wide `rg` outside tests for `INSERT INTO chunks`, `chunks_fts`, `rag_fts.db`, and `section`/`cluster` assignments.
- [general] `rag-fts-db-build-pipeline` — Identify the external ingestion/indexing pipeline that builds the source chunk database used by `search_source_chunks`.

## Beliefs

- `chunks-table-shape-is-id-text-cluster-filename-section` — The chunk table used by tests and queried by readers has columns `(id, text, cluster, filename, section)`.
- `chunks-producer-not-in-observed-non-test-code` — No observed production file contains `CREATE TABLE chunks` or `INSERT INTO chunks`; those writes appear only in tests.
- `source-chunk-search-requires-external-fts-db` — `search_source_chunks` reads `chunks` and `chunks_fts` from a caller-supplied `sources_db` path such as `rag_fts.db`.
- `cluster-module-does-not-produce-source-chunks` — `reasons/cluster.py` clusters belief texts with KMeans and does not write the `chunks` table.
- `storage-and-pg-schemas-exclude-chunks` — `reasons/storage.py` and `reasons/pg.py` define node/justification/source tables but no `chunks` table.
