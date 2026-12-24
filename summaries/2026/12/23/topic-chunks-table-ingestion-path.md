---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Locate `CREATE TABLE chunks` and every writer to it; verify whether trigger-based or rebuild-based FTS sync was intended.

# `CREATE TABLE chunks`: Verdict

**There is no `CREATE TABLE chunks` in this codebase, and no production code writes to it.** The `chunks` / `chunks_fts` tables live in an *external* SQLite database (`rag_fts.db`) that this repo only **reads**. FTS sync everywhere in this repo is **rebuild-based**; trigger-based sync is ruled out entirely (`CREATE TRIGGER` → 0 matches repo-wide).

## 1. Where `chunks` actually lives

- The schema search (`CREATE .*TABLE.*chunks`) returned **0 matches**.
- The full schema in `reasons/storage.py` (the `SCHEMA`, `EMBEDDINGS_SCHEMA`, and `PROPOSALS_SCHEMA` constants) defines: `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `nodes_fts` (virtual), `node_tags`, `node_sources`, `node_embeddings`, `proposals`. No `chunks` anywhere.
- `reasons/pg.py` also has zero `chunks` matches; its text-search analog is a GIN index on `rms_nodes` (`pg.py:84`), which PostgreSQL maintains automatically — a third sync strategy, but unrelated to chunks.
- The only production references to `chunks` are **reads**, in `reasons/ask.py:255–258`:
  ```sql
  FROM chunks_fts
  JOIN chunks c ON c.id = chunks_fts.rowid
  WHERE chunks_fts MATCH ?
  ORDER BY chunks_fts.rank
  ```
- `reasons/cli.py` (lines 4012, 4024, 4100) makes the externality explicit in its help text: *"FTS5 chunks database (e.g. rag_fts.db)"* — a user-supplied path to a database built by some other tool.

## 2. Writers to `chunks`

- **Production code: zero.** The writer search (`(INSERT|REPLACE|UPDATE|DELETE).*chunks`) returned 0 matches.
- **Tests:** `tests/test_ask.py` writes only to `chunks_fts`, and only the FTS5 special command: `conn.execute("INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')")` at lines **367, 622, 734, 787**.

> ⚠️ **Caveat on the zero-result searches:** The writer search returned 0 even though `tests/test_ask.py:367` contains `INSERT INTO chunks_fts(...)`, which *does* match its pattern. So the schema/writer searches demonstrably did not cover the test files (or under-reported). Treat "0 writers" as "0 writers in **production** code" and verify the test fixtures manually.

## 3. Trigger-based vs rebuild-based sync

**Triggers: ruled out.** Zero `CREATE TRIGGER` matches anywhere in the repo.

**Rebuild-based sync, in two distinct flavors:**

1. **`nodes_fts` (repo-owned, regular FTS5 table) — drop-and-recreate on every save.**
   `Storage.save()` (`reasons/storage.py:259–292`) executes `DROP TABLE IF EXISTS nodes_fts`, recreates it via `FTS_CREATE` (defined at `storage.py:22` with `tokenize='porter unicode61'`), and re-inserts every node's `(id, text)` (line 292). The in-code comment *"Clear and rewrite (simple strategy for small networks)"* documents this as a deliberate choice. There's also a migration-time rebuild in `_init_schema` (`storage.py:176–182`): if the persisted `nodes_fts` DDL lacks the expected tokenizer, it drops the table and repopulates from `nodes`.

2. **`chunks_fts` (external) — FTS5 `rebuild` command.**
   The test fixtures refresh the index via `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`, and `ask.py:256` joins `chunks_fts.rowid` to `chunks.id` — the classic **external-content FTS5** pattern (`content='chunks', content_rowid='id'`). The implied protocol is: the external builder writes rows into `chunks`, then issues the rebuild command to re-index wholesale.

**Disambiguation (don't be fooled by the search noise):** 25 of the 29 "rebuild" hits are *not* FTS. `network._rebuild_dependents()` (`reasons/network.py:27`, called from `import_agent.py:37/84` and `storage.py:467`, tested in `test_dependents_integrity.py`) rebuilds the in-memory **dependents index** — a completely separate mechanism. `test_build_wiki.py:1117` refers to wiki rebuild. Only the four `test_ask.py` hits are FTS rebuilds.

## 4. What the observations cannot verify

- The actual DDL of `chunks`/`chunks_fts` — it lives in the external `rag_fts.db` builder, which is **not in this repo**. The external-content inference (rebuild command + rowid join) is strong but unconfirmed.
- The fixture DDL in `test_ask.py` that creates the tables before the rebuild inserts — missed by the scoped searches.
- `reasons/storage.py` lines ~350–516 weren't read (though repo-wide searches found no `chunks` references there).
- Whether the *external* builder itself uses triggers — unverifiable from this repo. Within this repo's boundary, the contract the tests specify is **write-then-rebuild**.

---

## Topics to Explore

- [file] `tests/test_ask.py` — The fixtures around lines 367, 622, 734, 787 build an in-process chunks DB; the fixture DDL will reveal the real `chunks`/`chunks_fts` schema (external-content? `content_rowid`?) and the write-then-rebuild protocol the external builder is expected to follow.
- [function] `reasons/storage.py:save` — The canonical in-repo example of rebuild-based FTS sync: snapshot external rows, drop `nodes_fts`, recreate, re-insert per node — and the documented rationale for rejecting incremental sync.
- [file] `reasons/ask.py` — The only production reader of `chunks`/`chunks_fts` (lines 247–258); check how the `rag_fts.db` connection is opened and what happens when the index is stale or the tables are missing.
- [general] `rag-fts-db-builder` — The tool that produces `rag_fts.db` lives outside this codebase; locating it is the only way to fully verify the intended sync strategy (write + rebuild vs. triggers) for `chunks`.
- [function] `reasons/api.py:_fts_search` — The `nodes_fts` counterpart consumer (defined at 3625, called at 3294); comparing it with `ask.py`'s chunks query clarifies the two distinct FTS strategies this repo supports.

## Beliefs

- `chunks-schema-is-external-to-repo` — No `CREATE TABLE chunks` statement exists in this codebase; the table is created by an external tool that builds `rag_fts.db`, which this repo accepts only as a CLI-provided path (`reasons/cli.py:4024, 4100`).
- `repo-defines-no-sqlite-triggers` — A repo-wide search for `CREATE TRIGGER` returns zero matches, so no table in this codebase uses trigger-based synchronization, FTS or otherwise.
- `nodes-fts-sync-is-drop-and-rebuild` — `Storage.save()` (`reasons/storage.py:259–292`) drops `nodes_fts`, recreates it via `FTS_CREATE`, and re-inserts every node's `(id, text)` on every save — a full rebuild, never incremental updates.
- `nodes-fts-rebuilds-on-tokenizer-mismatch` — `Storage._init_schema()` (`reasons/storage.py:176–182`) drops and repopulates `nodes_fts` from `nodes` whenever the persisted index's tokenizer differs from `FTS_TOKENIZE` (`porter unicode61`).
- `chunks-fts-refresh-uses-fts5-rebuild-command` — The chunks index is refreshed via `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (`tests/test_ask.py:367, 622, 734, 787`), and `ask.py:256` joins `chunks_fts.rowid` to `chunks.id`, consistent with an external-content FTS5 table synced by rebuild rather than triggers.
