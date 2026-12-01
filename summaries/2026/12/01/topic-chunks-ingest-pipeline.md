---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Find where the `chunks_fts` DB is populated from source documents (the missing upstream half of the RAG flow).

## Where `chunks_fts` is populated — or rather, isn't

Short answer: **it isn't populated anywhere in this repository.** The `chunks` → `chunks_fts` ingestion pipeline is the missing half of the RAG flow. This codebase only ever *reads* from a pre-built `rag_fts.db`, and the only writers in the tree are test fixtures.

### 1. The read side (production code)

`reasons/ask.py` is the only production module that touches `chunks_fts`:

- **Lines 240–243** — the actual query, an FTS5 external-content search joined back to the content table:
  ```sql
  FROM chunks_fts
  JOIN chunks c ON c.id = chunks_fts.rowid
  WHERE chunks_fts MATCH ?
  ORDER BY chunks_fts.rank
  ```
- **Line 252** — `search_source_chunks(...)` docstring: *"Search FTS5 index of source document chunks."*
- **Line 323** — the RAG synthesis wrapper that calls it.

So the runtime contract is: *the caller supplies a path to a `.db` file that already contains `chunks` and `chunks_fts`.*

### 2. The CLI exposes it as an input, not an output

`reasons/cli.py` wires the DB path through as a user-supplied argument:

- **Line 3750** — `--sources-db` help text: *"Also search source document chunks from FTS5 index (e.g. rag_fts.db)"*
- **Line 3759** — dedicated subcommand `search-sources`: *"Search source document chunks from an FTS5 index (no LLM)"*
- **Line 3762** — `--db` help: *"Path to FTS5 chunks database (e.g. rag_fts.db)"*
- **Line 3838** — same pattern for the `ask` flow.

None of these create the file. They all assume it exists.

### 3. The schema lives only in tests

The `chunks` and `chunks_fts` tables are defined **only** in test fixtures:

- `tests/test_search_sources.py:12–48` — a `make_fts_db` helper that does:
  ```sql
  CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)
  ```
  then inserts into `chunks`, then runs the FTS5 external-content rebuild:
  ```sql
  INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')
  ```
- Same pattern repeated in `tests/test_ask.py:365–367`, `:620–622`, `:732–734`, `:785–787`.
- `tests/test_report_belief.py:172–174` — same, plus a direct row insert.

Critically, the real persistence layers do **not** define these tables:

- `reasons/storage.py:71` — the SQLite `SCHEMA` defines `nodes_fts` (over `nodes`), `node_tags`, `node_sources`, etc. **No `chunks`, no `chunks_fts`.**
- `reasons/pg.py` — the PostgreSQL `SCHEMA` defines `rms_nodes`, `rms_justifications`, … and an `idx_rms_nodes_fts` GIN index, but **no `chunks` table**.

### 4. `add_source` is not the ingestion you're looking for

`reasons/api.py:1079` (`add_source`) and the `add-source` CLI at `reasons/cli.py:638` write to the **`node_sources`** table (provenance metadata for a belief: `source_ref`, `source_url`, `pinned_sha`, …). That's a *different* system from the RAG chunk index. There is no code path in `reasons/` that inserts into `chunks` or `chunks_fts`.

### 5. The grep confirms it

The additional greps in the observations (`grep_chunks_context`, `grep_chunks_in_import_flows`) returned **zero matches**, so `chunks`/`chunks_fts` do not appear outside of `reasons/ask.py`, `reasons/cli.py`, and the tests.

### What the missing upstream must look like

To close the loop, something outside this repo must:

1. Create the `chunks` table with (per the test fixtures, e.g. `tests/test_ask.py:608–616`):
   ```sql
   CREATE TABLE chunks (id INTEGER PRIMARY KEY, text TEXT, cluster TEXT, filename TEXT, section TEXT);
   ```
2. Split source documents (`doc.md`, `arch.md`, …) into rows.
3. Create the FTS5 shadow table:
   ```sql
   CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id);
   ```
4. Trigger a rebuild with `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (or per-row inserts) after loading `chunks` — exactly the pattern used in `tests/test_search_sources.py:40–48`.

The naming in CLI help (`rag_fts.db`) suggests this is produced by a separate "RAG ingestion" tool or a prior pipeline stage, and only its **output** is consumed here.

### What's still missing from the observations

- No search for `rag_fts`, `chunk_`, `embed`, `tokenize`, or `splitter` was returned — if a `scripts/` or `tools/` directory exists, the ingester may live there and simply wasn't grepped.
- `reasons/ask.py` was only partially read (lines 220–250, 252, 269–330 are known); the exact signature of `search_source_chunks` matters for understanding the DB contract, but not for finding the writer.
- Any `README`, `docs/`, or Makefile reference to `rag_fts.db` should be treated as the authoritative description of the external ingester.

## Topics to Explore

- [file] `reasons/ask.py` — The complete read-side implementation: `search_source_chunks`, scoring, and the RAG prompt wrapper
- [file] `tests/test_search_sources.py` — The canonical example of what a valid `rag_fts.db` looks like (schema + rebuild pattern)
- [general] `rag-fts-ingester` — Locate the external tool/repo/script that chunks source documents and produces `rag_fts.db`
- [general] `chunks-table-schema` — Confirm the real-world column shape of `chunks` (`id, text, cluster, filename, section`) versus what the ingester writes
- [general] `node_sources-vs-chunks` — Understand why two provenance systems exist: belief-level `node_sources` vs. document-level RAG `chunks`

## Beliefs

- `chunks-fts-is-read-only-in-production` — No production code inserts into `chunks` or `chunks_fts`; every INSERT statement in the repo lives under `tests/`
- `chunks-fts-schema-omitted-by-storage-layers` — Neither `reasons/storage.py:71` nor the `reasons/pg.py` SCHEMA define `chunks` or `chunks_fts`, so they cannot be created by the normal persistence init path
- `chunks-fts-uses-external-content-mode` — `chunks_fts` is declared as `fts5(text, content=chunks, content_rowid=id)`, so its rows shadow `chunks` and must be rebuilt via the special `'rebuild'` insert after `chunks` changes
- `ask-requires-prebuilt-rag-fts-db` — `reasons/ask.py` search functions require a caller-supplied `rag_fts.db` path (CLI flags at `reasons/cli.py:3750`, `:3762`, `:3838`) and do not create the file
- `add-source-does-not-populate-chunks` — `reasons/api.py:add_source` (line 1079) writes to `node_sources`, an unrelated provenance system, and is not part of the `chunks_fts` ingestion pipeline
