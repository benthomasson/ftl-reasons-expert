---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: The upstream pipeline that builds `rag_fts.db`; this is where FTS sync/triggers should live, and it isn't in the observed files.

# `rag_fts.db`: a consumer-side contract with no observed producer

## The only references are consumer-side documentation

Every one of the four `rag_fts` hits is help text or a docstring describing an input the *user supplies*:

- `reasons/cli.py:4012` — help for a flag: *"Also search source document chunks from FTS5 index (e.g. rag_fts.db)"*
- `reasons/cli.py:4024` — help for a path option: *"Path to FTS5 chunks database (e.g. rag_fts.db)"*
- `reasons/cli.py:4100` — help for another command's option: *"FTS5 chunks database for source evidence (e.g. rag_fts.db)"*
- `reasons/ask.py:404` — docstring: *"sources_db: path to FTS5 index of source document chunks (rag_fts.db)."*

Note the phrasing: `rag_fts.db` never appears as a filename the code opens by default — it's always an **"e.g."** attached to a path-typed option. The contract is "point us at a chunks database." Nothing in the observed files creates, populates, or syncs such a database. No chunking code, no ingestion loop, no `CREATE VIRTUAL TABLE` for a chunks index outside `storage.py`, and no `ATTACH` joining it to the main DB.

## The FTS machinery that *does* exist belongs to a different database

`reasons/storage.py` has real FTS5 infrastructure — but for `nodes_fts`, the index over belief nodes inside the main DB (`reasons.db`):

- Module constants `FTS_TOKENIZE = "porter unicode61"` and `FTS_CREATE` (`CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, ...)`)
- `nodes_fts` declared in `SCHEMA`
- `Storage._init_schema()` migration: if the stored tokenizer clause doesn't match, it runs `DROP TABLE nodes_fts`, recreates it via `FTS_CREATE`, and backfills with `INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes`
- `Storage.save()`: a full clear-and-rewrite — `DROP TABLE IF EXISTS nodes_fts`, recreate, `DELETE FROM nodes`, then for each node both `INSERT INTO nodes ...` and a separate `INSERT INTO nodes_fts (id, text) VALUES (?, ?)`

Two takeaways for your question:

1. **The house pattern for FTS sync is application-level drop-and-rebuild, not triggers.** Even the main DB has no `CREATE TRIGGER`; `nodes_fts` stays consistent by construction because the content row and the FTS row are written in the same rewrite loop (the comment calls it "simple strategy for small networks").
2. **None of this touches `rag_fts.db`.** `storage.py`'s sync logic is scoped to the beliefs DB and cannot piggyback on a separate chunks database the repo never opens.

## A reliability caveat about the negative greps

The searches for `fts5|fts_|_fts|FTS` and for `TRIGGER|VIRTUAL TABLE|ATTACH` both returned **0 matches** — yet the full read of `storage.py` visibly contains `fts5`, `nodes_fts`, and `CREATE VIRTUAL TABLE`. Those two greps are demonstrably broken (tooling artifact or wrong scope), so their "0 matches" must be discounted. The load-bearing result is the `rag_fts` search, which *did* work and found only the four documentation references — that's what establishes the missing builder. Also note `storage.py` was only read to line 300 of 516, so even that file is partially unobserved (though the working `rag_fts` grep confirms nothing relevant hides in the rest).

## Evidence the builder lives outside the observed files

- `.gitignore` line 5 is `*.db` — no database is committed; `rag_fts.db` is a generated artifact.
- The CLI options are path parameters — the user is expected to bring their own index.
- `CLAUDE.md`'s "Project Structure" omits modules that verifiably exist (`ask.py` at line 404, and `embeddings.py`, cited in a `storage.py` comment: *"see embeddings.py"*). So CLAUDE.md is stale and can't prove absence either — but it also lists no ingestion/chunking pipeline.

Plausible unobserved homes: deeper in `reasons/ask.py` (only one line was read), `reasons/embeddings.py`, a scripts directory or Makefile at the repo root (never listed), `.claude/skills/reasons/SKILL.md` (unread), or an entirely separate companion tool/repo.

By naming inference, the intended pipeline is: source documents (the things cited via `node_sources`, hashed by `check_stale.py`) → chunked → indexed into `rag_fts.db` for lexical retrieval, complementing the `node_embeddings` vector table for nodes — all consumed by `reasons ask` for "source evidence." That's inference from names, not observation.

## Where sync/triggers should live once the builder is found

When the pipeline is located, FTS sync belongs **in the writer that inserts chunks** — not in `ask.py` (pure consumer) and not in `storage.py` (different database, different lifecycle). Two idiomatic options:

1. **Triggers on the chunks table** feeding an FTS5 index (or an external-content table), so the index can never drift — attractive here because the chunks DB is written by a different process than `reasons.db`, and drift would be invisible to the consumer, which just takes a path.
2. **The house pattern**: app-level rebuild on write, as `Storage.save()` does — simple, but only defensible while the corpus stays small.

Since no `ATTACH` usage is visible and the two DBs are never joined in one connection, sync cannot ride on `reasons.db`'s transaction path.

---

## Topics to Explore

- [file] `reasons/ask.py` — The consumer of `sources_db`; its SQL reveals the exact table/column contract any `rag_fts.db` builder must satisfy, and may contain builder helpers below line 404.
- [file] `reasons/embeddings.py` — Cited from `storage.py`'s `EMBEDDINGS_SCHEMA` comment; the most likely in-repo home for a source-chunk ingestion/indexing pipeline.
- [file] `.claude/skills/reasons/SKILL.md` — Operational docs that may describe how `rag_fts.db` is built and refreshed.
- [file] `.github/workflows/tests.yml` — Test fixtures may synthesize a sources DB, exposing its expected schema and any builder test coverage.
- [general] `fts-sync-strategy` — Trigger-based vs rebuild-based FTS maintenance; `Storage.save()`'s drop-and-recreate is the existing precedent to either follow or deliberately depart from for a larger chunk corpus.

## Beliefs

- `rag-fts-db-references-are-documentation-only` — All four `rag_fts` references are help-text/docstring examples for user-supplied paths; no observed code creates, writes, or syncs that database.
- `storage-save-rewrites-nodes-fts-without-triggers` — `Storage.save()` keeps `nodes_fts` consistent by dropping and recreating the table and re-inserting one row per node, with no SQLite triggers anywhere in the observed code.
- `init-schema-rebuilds-nodes-fts-on-tokenizer-change` — `Storage._init_schema()` drops and backfills `nodes_fts` from `nodes` whenever the stored `tokenize` clause lacks `porter unicode61`.
- `gitignore-excludes-db-artifacts` — `*.db` in `.gitignore` means `rag_fts.db` is a generated artifact that is never committed to the repo.
- `claude-md-file-inventory-is-stale` — CLAUDE.md's project structure omits `ask.py` and `embeddings.py` despite both existing, so it cannot be used to prove a module's absence.
