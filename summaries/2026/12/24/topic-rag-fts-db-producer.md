---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The code that actually writes `rag_fts.db` (outside tests) is not in the observations; finding it will show whether production `chunks_fts` also uses `'rebuild'` or introduces triggers.

## What the Observations Show

Your premise holds up: **nothing in the observed production code writes `rag_fts.db`.** The five searches were well-targeted to find a writer — filename, table name, the `'rebuild'` command, FTS5 DDL, and triggers — and all five came back empty on the production side. Walking the evidence:

**All four `rag_fts` hits are prose, not code.** `reasons/cli.py:4012`, `4024`, and `4100` are argparse `help=` strings for options that *accept a path* to an FTS5 chunks database; `reasons/ask.py:404` is a docstring documenting the `sources_db` parameter. None of them open, create, or populate anything. Note the phrasing: "**e.g.** rag_fts.db". The filename is a user-facing convention, not a hardcoded constant — so a builder might create whatever path it's handed, and grepping for the literal filename could never find it.

**The only production statement touching `chunks_fts` is a read.** `reasons/ask.py:255–258` runs:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

Every `CREATE VIRTUAL TABLE chunks_fts` and every insert lives in tests: `tests/test_ask.py` (365/367, 620/622, 732/734, 785/787), `tests/test_search_sources.py` (23, 40–48), and `tests/test_report_belief.py` (172, 174).

**The production `'rebuild'` hits are a red herring.** They're all `_rebuild_dependents()` (`reasons/network.py:27`, called from `reasons/import_agent.py:37,84` and `reasons/storage.py:467`) — a dependency-graph index on the in-memory `Network`, unrelated to FTS5. The FTS5 `'rebuild'` command appears *only* at `tests/test_ask.py:367, 622, 734, 787`.

**The repo's own FTS precedent uses neither `'rebuild'` nor triggers.** Production `reasons/storage.py` creates only `nodes_fts` (`FTS_CREATE` at line 22; DDL in `SCHEMA` at line 78) — a *regular* FTS5 table in the **network** database, not `rag_fts.db`. Its maintenance idiom in `Storage._init_schema`'s tokenizer-migration block is drop, recreate, and repopulate directly:

```python
self.conn.execute("DROP TABLE nodes_fts")
self.conn.execute(FTS_CREATE)
self.conn.execute("INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes")
```

And the `TRIGGER` search returned **zero matches** — with caveats: we don't know it was case-insensitive, and it can only cover this repo.

**The tests pin down the *consumer contract*, not the producer's method.** All three fixture files use identical DDL — `fts5(text, content=chunks, content_rowid=id)`, an *external-content* table — but populate it two different ways: direct `INSERT INTO chunks_fts(rowid, text)` (`tests/test_search_sources.py:40–48`, `tests/test_report_belief.py:174`) versus populating `chunks` and issuing `'rebuild'` (`tests/test_ask.py`). Both produce indexes that satisfy `ask.py`'s query identically — which is precisely why the read side cannot tell us how production builds it. The hard constraints any producer must meet: `chunks.id` must be the integer rowid (aliased by `content_rowid=id` and joined at `ask.py:256`), and `chunks_fts` must support `MATCH` and `.rank`.

**What finding the writer would show, and what's missing.** The builder is outside the observed corpus — likely a separate ingestion tool (the CLI language "source document chunks" suggests a docs pipeline), an unobserved script, or another repo. Two discriminating observations exist:

1. **Trigger-based sync leaves evidence in the artifact.** Triggers persist in `sqlite_master` of the produced file; a batch `'rebuild'` leaves no schema trace. So `SELECT sql FROM sqlite_master WHERE type='trigger'` on a real `rag_fts.db` answers the trigger half of your question *without* the builder's source.
2. **The builder's source answers the rest.** Search for `CREATE TABLE chunks`, `sources_db` used as a writer, `executescript`, or scripts/tools entry points — not the literal filename.

Also unobserved: the full search function in `ask.py` (the SELECT list above line 255; whether it creates schema or errors when the DB is missing) and the actual flag definitions around `cli.py:4012–4100` (names, defaults, owning subcommands). Note the distinction is operationally relevant only — incremental trigger sync vs. batch rebuild vs. direct inserts all behave identically to the consumer; they differ in cost and sync guarantees.

## Topics to Explore

- [file] `reasons/ask.py` — Contains the only production `chunks_fts` query (lines 255–258) and the `sources_db` docstring (line 404); the full function reveals which `chunks` columns are selected, error handling for a missing/malformed DB, and whether `ask` ever creates the schema itself.
- [file] `reasons/cli.py` — The three help strings (lines 4012, 4024, 4100) belong to options whose names, defaults, and owning subcommands are unobserved; defaults would reveal where the repo expects the artifact and might point at a builder subcommand.
- [general] `rag-fts-builder-hunt` — Search production code for `CREATE TABLE chunks`, `sources_db` as a writer, `executescript`, or scripts/tools directories; the builder likely never mentions "rag_fts" literally since the help text calls the filename an example.
- [general] `rag-fts-artifact-inspection` — Open a real `rag_fts.db` and read `sqlite_master`: trigger definitions present means trigger-synced writes; absent with external-content DDL means a batch `'rebuild'` or direct-insert build. The artifact answers the trigger question independent of the builder's source.
- [file] `reasons/storage.py` — The `nodes_fts` lifecycle (line 22, line 78, the `_init_schema` repopulation, and the unobserved remainder of `save()` past line 250) shows this repo's FTS maintenance idiom — explicit Python-side repopulation, no triggers — a useful baseline when comparing the external builder's approach.

## Beliefs

- `rag-fts-db-references-are-prose-only` — All four production mentions of `rag_fts.db` (`reasons/cli.py:4012`, `4024`, `4100`; `reasons/ask.py:404`) are argparse help text and a docstring; none opens, creates, or writes the database.
- `chunks-fts-production-access-is-read-only` — The only production SQL against `chunks_fts` is the read-only `MATCH` query at `reasons/ask.py:255–258`; every `CREATE`/`INSERT` on that table lives in `tests/`.
- `fts5-rebuild-command-confined-to-tests` — Every `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` occurs in `tests/test_ask.py` (lines 367, 622, 734, 787); production `rebuild` hits are the unrelated `_rebuild_dependents()` graph-index method.
- `chunks-fts-contract-requires-rowid-alignment` — Test fixtures declare `chunks_fts` as external-content FTS5 (`content=chunks, content_rowid=id`), and `reasons/ask.py:256` joins `c.id = chunks_fts.rowid`, so any producer must make `chunks.id` the integer rowid backing the FTS index.
- `nodes-fts-repopulates-via-direct-insert` — Production `reasons/storage.py` maintains its own `nodes_fts` index (lines 22, 78) by dropping, recreating, and directly inserting via `INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes`; the observed codebase defines no SQLite triggers and never uses the FTS5 `'rebuild'` command outside tests.
