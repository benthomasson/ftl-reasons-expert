---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Identify the external process/repo that populates `chunks`/`chunks_fts` in `rag_fts.db`; this is the owning service for that schema.

# Who owns `chunks`/`chunks_fts` in `rag_fts.db`?

**Short answer: not this repo.** Nothing in the `reasons` codebase creates, inserts into, or otherwise populates `chunks` or `chunks_fts`. This repo is a pure *consumer* of that schema — the producing service is an external process that these observations do not name. What we *can* do is (a) prove the ownership boundary and (b) derive the exact contract the external producer must satisfy.

## Evidence that the producer is external

**1. The only production code touching these tables is a read.**
`reasons/ask.py:search_source_chunks` (line 234) is the single production entry point, and it only executes a SELECT:

```sql
FROM chunks_fts                          -- ask.py:255
JOIN chunks c ON c.id = chunks_fts.rowid -- ask.py:256
WHERE chunks_fts MATCH ?                 -- ask.py:257
ORDER BY chunks_fts.rank                 -- ask.py:258
```

There is no `CREATE TABLE chunks`, no `INSERT INTO chunks`, and no `rebuild` command anywhere under `reasons/`. Every caller — `reasons/cli.py:1531` (the `search-sources` command), `reasons/api.py:4590` (report evidence retrieval) — goes through this read-only function.

**2. All writes live in test fixtures.**
Every `CREATE VIRTUAL TABLE chunks_fts ...` and `INSERT INTO chunks_fts ...` in the results is in `tests/` (`tests/test_search_sources.py:23,40-48`, `tests/test_ask.py:365,620,732,785`, `tests/test_report_belief.py:172-174`). This is the classic test-double pattern: the tests hand-build a miniature version of a database that some *other* system produces, so the reader path can be exercised. The fixtures are our best documentation of the producer's schema.

**3. `rag_fts.db` is example text, not a configured path.**
All four `rag_fts` matches are help strings/docstrings saying "e.g. rag_fts.db" (`reasons/cli.py:4012`, `4024`, `4100`; `reasons/ask.py:404`). The actual path is injected at runtime as the `sources_db` parameter (`ask.py:234`), plumbed from a CLI flag on the `search-sources` subcommand (`cli.py:4021`) and the report command (`cli.py:4100`).

**4. The project docs confirm the scope boundary.**
CLAUDE.md's project structure and README's command table list no ingestion, chunking, or indexing module. Also note the two-database split: `reasons` owns `reasons.db` (nodes/justifications/nogoods, via `reasons/storage.py`), but the sources database is a separate file it merely opens read-only.

## The contract this repo imposes on the external producer

From `ask.py:255-258` and the fixtures, the owning service must produce:

- A `chunks` table with an `id` INTEGER (used as the FTS5 rowid join key, `ask.py:256`) and a `text` column.
- `chunks_fts` as an **FTS5 external-content virtual table**: `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)` (`tests/test_search_sources.py:23`). External-content mode means the index is *not* auto-maintained — the producer must explicitly sync it, either via direct `INSERT INTO chunks_fts (rowid, text)` (as in `tests/test_search_sources.py:40-48`) or the `rebuild` command (`INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`, `tests/test_ask.py:367`). Forgetting this produces a database where MATCH queries silently return nothing — a failure mode the consumer will not detect.

## Reasonable inference (flagged as inference)

The name `rag_fts.db`, the chunk content in fixtures ("PostgreSQL is the primary database for persistent storage", `tests/test_report_belief.py:174`), and how the results are used — `reasons/api.py:4586-4593` pulls top-3 chunks per belief to attach as "source evidence" rendered by `reasons/report_belief.py` — all suggest the producer is a **RAG indexing pipeline** (document chunker + FTS5 builder) that indexes the same source repositories beliefs cite via `--source` (the README shows pins like `"agents-python:src/graph.py"`). But which repo/script that is cannot be determined from these observations.

## What's missing

- **No reference to the producer anywhere in the gathered data** — no import, URL, submodule, Makefile target, or doc link. To *name* the owning service you'd need to search for ingestion keywords (`INSERT INTO chunks`, `fts5`, "build index") across sibling repos, CI configs, or deployment docs.
- The full `SELECT` list of `search_source_chunks` (the lines just above `ask.py:255`) isn't shown, so we can't enumerate every `chunks` column the consumer relies on (e.g., a source-file path or line range used for citations in `report_belief.py`).
- The exact CLI flag spelling that feeds `sources_db` isn't visible — only its help text.

One caution when grepping yourself: most of the 111 `chunks` matches are noise. `source_chunks` in `report_belief.py` and `cli.py`/`api.py` is a Python dict of already-retrieved results, not the SQL table. The SQL-level touchpoint is only `ask.py:255-258`.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — The full function body (lines ~234–260) reveals the complete `SELECT` column list, which pins down the minimal schema the external producer must provide.
- [file] `tests/test_search_sources.py` — The most complete fixture showing the expected schema and the index-sync obligations (direct rowid inserts) that external-content FTS5 imposes on the producer.
- [general] `rag-indexer-pipeline` — Search outside this repo (sibling repos, CI configs, Makefiles, deployment docs) for the script that chunks source documents and builds the FTS5 database; it is the true schema owner.
- [function] `reasons/cli.py` (around the `search-sources` parser, line 4021) — Confirm the exact CLI flag name for `sources_db` and how the path is plumbed through to `search_source_chunks`.
- [file] `reasons/report_belief.py` — How retrieved chunks are rendered as source evidence in reports, which hints at what metadata (source file, line ranges) the producer likely stores per chunk.

## Beliefs

- `chunks-schema-owned-externally` — No code in the `reasons` repo creates or inserts into `chunks`/`chunks_fts` outside of test fixtures; the populating service is a separate external process.
- `search-source-chunks-is-read-only` — `reasons/ask.py:search_source_chunks` (ask.py:234) only issues a SELECT joining `chunks_fts` to `chunks` (ask.py:255–258) and never mutates the sources database.
- `chunks-fts-is-external-content-fts5` — `chunks_fts` is an FTS5 external-content table (`content=chunks, content_rowid=id`), so the external producer must explicitly synchronize the index via `rebuild` or direct rowid inserts, as the test fixtures demonstrate.
- `rag-fts-db-is-conventional-name-only` — The string `rag_fts.db` appears only in help text (cli.py:4012, 4024, 4100) and a docstring (ask.py:404) as an example; the actual database path is always supplied at runtime through the `sources_db` parameter.
- `report-pipeline-consumes-external-index` — Report generation (api.py:4586–4593) retrieves top-3 matching chunks per belief as source evidence, making the external FTS5 index a runtime dependency of the report path.
