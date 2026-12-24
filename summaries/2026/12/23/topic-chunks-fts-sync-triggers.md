---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Search for `CREATE VIRTUAL TABLE chunks_fts` and `AFTER INSERT ON chunks` across the whole repo to confirm whether sync exists at all.

# Verdict: No sync exists — and it goes deeper than that

The search confirms your suspicion, but the finding is stronger than "missing sync": **neither `chunks` nor `chunks_fts` is created by any production code in this repo at all.** The entire schema exists only in test fixtures. The only production code that touches it is a read-only query in `reasons/ask.py`.

## The evidence

### 1. All 18 `chunks_fts` references split cleanly into two camps

| Location | Lines | Role |
|---|---|---|
| `reasons/ask.py` | 255–258 | **Query only**: `FROM chunks_fts`, `JOIN chunks c ON c.id = chunks_fts.rowid`, `WHERE chunks_fts MATCH ?`, `ORDER BY chunks_fts.rank` |
| `tests/test_ask.py` | 365, 367, 620, 622, 732, 734, 785, 787 | Creates the virtual table + runs the FTS5 `rebuild` command |
| `tests/test_search_sources.py` | 23, 40, 44, 48 | Creates the virtual table + direct index inserts |
| `tests/test_report_belief.py` | 172, 174 | Same pattern |

There is no `CREATE VIRTUAL TABLE chunks_fts` outside `tests/`. Notably, the repo-wide search (`find_chunks_fts_across_all_files`) returns *exactly* the same 18 hits as the Python-only search — so there's no hidden SQL migration file, shell script, or doc snippet that provisions it either.

### 2. Zero triggers in the entire repo

- `AFTER INSERT` → **0 matches**
- `CREATE TRIGGER` → **0 matches**

This matters because of the schema the tests use: `fts5(text, content=chunks, content_rowid=id)` is an FTS5 **external-content** table. SQLite does *not* keep it updated when rows are inserted into `chunks` — the canonical fix is precisely the trigger you went looking for (`AFTER INSERT/UPDATE/DELETE ON chunks`). It doesn't exist, for chunks or for anything else.

### 3. Even the `chunks` table itself is test-only

Production DDL lives in exactly two places:

- `reasons/storage.py` (lines 25–119): `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `node_tags`, `node_sources`, `node_embeddings`, `proposals`
- `reasons/pg.py` (lines 23–70): the PostgreSQL `rms_*` tables

Neither contains a `chunks` table. Every `CREATE TABLE chunks` is in a test fixture (`tests/test_ask.py:356/599/723/776`, `tests/test_search_sources.py:15`, `tests/test_report_belief.py:171`). And `reasons_lib/storage.py` is a one-line re-export (`from reasons.storage import *`), so nothing is hiding there.

### 4. The tests hand-roll the sync that production lacks

Because external-content FTS5 indexes must be populated explicitly, the fixtures do it manually — using exactly the two mechanisms a real sync would employ:

- `tests/test_ask.py:367, 622, 734, 787` — `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`, FTS5's special command that re-reads the content table and rebuilds the whole index.
- `tests/test_search_sources.py:40–48` and `tests/test_report_belief.py:174` — direct `INSERT INTO chunks_fts (rowid, text)` writes into the index.

So the sync *pattern* is known and demonstrated — it just lives only in fixtures.

## The contrast: `nodes_fts` *is* production-managed

The repo clearly knows how to own an FTS index — just not for chunks:

- `reasons/storage.py:22` (`FTS_CREATE`) and `:78` (inside `SCHEMA`) create `nodes_fts` with `tokenize='porter unicode61'`.
- Inside `_init_schema`, there's a migration that detects an index built with the old tokenizer, drops `nodes_fts`, recreates it, and backfills with `INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes`.

That's a full production lifecycle. `chunks_fts` has none — which suggests it's an integration point for an ingestion pipeline that lives *outside* this repo, or a feature that was never wired up.

## Implication

`reasons/ask.py:255–258` runs against whatever SQLite database it's handed and assumes `chunks_fts` and `chunks` exist. Against a database created solely by `reasons/storage.py:Storage`, that query will fail — presumably `sqlite3.OperationalError: no such table: chunks_fts` — unless the surrounding code catches it.

## What the observations don't tell us

- We haven't read `reasons/ask.py` around lines 230–270, so we don't know how the connection is opened or whether a missing-table error is caught and swallowed.
- The `storage.py` excerpt cuts off mid-`save()`, so we can't confirm whether saves rewrite `nodes_fts` alongside `nodes` (the comment above `EMBEDDINGS_SCHEMA` says `save()` "rewrites the nodes table").
- We can't rule out an out-of-repo ingestion tool that provisions `chunks`/`chunks_fts`, though nothing in this repo references one.

---

## Topics to Explore

- [file] `reasons/ask.py` — Read the function containing lines 255–258 to see how the SQLite connection is obtained, whether a missing `chunks_fts` raises or is silently swallowed, and whether any schema bootstrap exists elsewhere in the module.
- [function] `reasons/storage.py:_init_schema` — The `nodes_fts` tokenizer-migration block (drop, recreate via `FTS_CREATE`, backfill from `nodes`) is the repo's only production FTS-rebuild pattern; it's the template any chunks_fts sync would follow.
- [function] `reasons/storage.py:save` — The observations cut off mid-`save()`; confirm whether saves rewrite `nodes_fts` too, which tells you whether even the `nodes` FTS sync is automatic or manual.
- [general] `chunks-ingestion-ownership` — Determine who is supposed to provision `chunks`/`chunks_fts` in production: an external ingestion script, documented setup for the `ask` command, or a latent gap that crashes `ask` on a fresh database.
- [file] `tests/test_ask.py` — The four fixtures (356/365, 599/620, 723/732, 776/785) define the exact schema contract `ask.py` depends on, including the `rebuild` idiom that stands in for the missing sync.

## Beliefs

- `chunks-fts-has-no-sync-mechanism` — The repo contains zero `CREATE TRIGGER` or `AFTER INSERT` statements; no code path synchronizes `chunks` rows into `chunks_fts`.
- `chunks-fts-created-only-in-test-fixtures` — All 14 non-query references to `chunks_fts` live in `tests/test_ask.py`, `tests/test_search_sources.py`, and `tests/test_report_belief.py`; no production module creates the virtual table.
- `ask-requires-external-chunks-schema` — `reasons/ask.py:255–258` queries `chunks_fts` joined to `chunks`, but neither table appears in production DDL (`reasons/storage.py` or `reasons/pg.py`), so `ask` requires a database provisioned outside this repo's schema code.
- `chunks-fts-maps-to-chunks-via-content-rowid` — The test fixtures define `chunks_fts` as an FTS5 external-content table (`content=chunks, content_rowid=id`), matching ask.py's `JOIN chunks c ON c.id = chunks_fts.rowid`, and such an index requires explicit population (`rebuild` or direct rowid/text inserts).
- `nodes-fts-is-production-managed` — Unlike `chunks_fts`, `nodes_fts` is created in production (`reasons/storage.py:22,78`) and rebuilt from `nodes` during `_init_schema` when the tokenizer changes, giving it a lifecycle `chunks_fts` entirely lacks.
