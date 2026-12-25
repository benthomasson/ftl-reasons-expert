---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Search for `REPLACE`, `TRUNCATE`, multiline SQL, dynamic SQL, and external scripts to prove there are no hidden `chunks` writes.

# Auditing for Hidden `chunks` Writes

## Why this particular search set

Grepping for the literal string `chunks` only catches writes that name the table explicitly. A hidden write could evade that grep in five ways, which is why the audit sweeps for:

1. **`REPLACE` / upsert verbs** — writes that silently overwrite rows in an existing chunk store
2. **`TRUNCATE`** — wholesale table wipes (or their SQLite equivalent, `DELETE FROM` without a WHERE)
3. **Multiline SQL** — writes buried inside long embedded statements
4. **Dynamic SQL** — statements where the table name is assembled at runtime and never appears as greppable text
5. **External scripts** — `psql`/shell invocations that write outside the Python code entirely

## Finding zero: the automated sweeps are returning false negatives

Before trusting any of this evidence, there's a problem you need to know about: **the sweeps are broken, and their "0 matches" results are provably wrong.**

- `sql_execution_call_sites` searched for `execute\(|executemany\(|executescript\(` and found **zero** matches — yet `reasons/storage.py` calls `self.conn.executescript(SCHEMA)` in `Storage._init_schema()` (≈ line 162) and `self.conn.execute(...)` roughly forty times, and `reasons/pg.py` is built entirely on `cur.execute(...)`.
- `chunk_and_mutation_keyword_sweep` includes `REPLACE` and found **zero** matches — yet `Storage.save()` executes `INSERT OR REPLACE INTO network_meta (key, value) VALUES (?, ?)` in its metadata upsert loop (≈ line 370).
- `external_process_and_driver_usage` includes the literal `sqlite3` and found **zero** matches — yet line 7 of `storage.py` is `import sqlite3`.

The directory inventories (`.github/workflows`, `.claude/skills`) returned correct entries, so listing works; the **content search does not**. Whatever the cause — wrong working directory, broken regex runner, mis-scoped file set — the consequence is the same: false negatives could hide a `chunks` write exactly as easily as they hide the `REPLACE` we can plainly see. **Do not cite these zeros as proof.** Everything below rests on the manual file reads, which did come back.

## The ground truth: the table inventory

Both persistence layers declare their entire write surface up front as module-level constants:

- **`reasons/storage.py`** (SQLite, all 516 lines examined): `SCHEMA` (≈ lines 23–99), `EMBEDDINGS_SCHEMA` (≈ 105–115), and `PROPOSALS_SCHEMA` (≈ 117–142) create exactly eleven tables: `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `nodes_fts` (FTS5 virtual), `node_tags`, `node_sources`, `node_embeddings`, and `proposals`. **No `chunks` table.**
- **`reasons/pg.py`** (PostgreSQL, lines 1–800 of 3,738 examined): `SCHEMA` (≈ 21–75) and `INDEXES` (≈ 77–86) create five tables: `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, `rms_network_meta`. **No `chunks` table.**

Note the `EMBEDDINGS_SCHEMA` grain: one row per `(node_id, model)` with a single `vector BLOB` — the comment at ≈ lines 101–104 explicitly documents "Embedding vectors of nodes, one per (node, model)." There is no chunk dimension anywhere in the schema.

## Vector 1: `REPLACE` / upsert verbs

The complete upsert inventory in the examined code:

| Statement | Target | Call site |
|---|---|---|
| `INSERT OR REPLACE` | **`network_meta` only** | `Storage.save()` ≈ 370 |
| `INSERT OR IGNORE` | `node_tags`, `node_sources`, `network_meta` | `Storage._init_schema()` ≈ 196–232, `save()` |
| `INSERT … ON CONFLICT DO NOTHING` | `rms_network_meta` | `PgApi.init_db()` ≈ 155–160 |

The only `REPLACE`-family statement in either file targets the network metadata key-value table (schema version, project name, timestamps). No `replace into` (MySQL style) exists anywhere. **Nothing touches anything chunk-shaped.**

## Vector 2: `TRUNCATE` / wholesale wipes

Zero `TRUNCATE` occurrences (SQLite doesn't support it anyway). The nearest equivalent is `Storage.save()`'s documented "clear and rewrite" strategy (≈ lines 251–260): `DELETE FROM` against `node_tags`, `node_sources`, `justifications`, `nodes`, `nogoods`, `repos`, `propagation_log`, `network_meta`, plus `DROP TABLE IF EXISTS nodes_fts` and recreation. Every target is a named literal from the known inventory. The Postgres layer never does this at all — its module docstring (line 2) states "Each operation is a SQL transaction — no full-network load/save," and even retraction is a soft `UPDATE … truth_value = 'OUT'` in `PgApi.retract_node()` (≈ line 390), not a delete.

One notable subtlety: `PgApi.what_if_retract()` and `what_if_assert()` (≈ lines 455–535) issue real `UPDATE` statements, but wrap everything in `try/finally: self.conn.rollback()` — those writes provably never persist.

## Vector 3: Multiline SQL

Both files are full of multiline SQL, but every such statement is a **static string literal with positional placeholders** (`?` for sqlite3, `%s` for psycopg) and a literal table name — e.g. the `INSERT INTO rms_nodes (…) VALUES (…)` in `PgApi._add_node_raw()` (≈ lines 190–210) and the `INSERT INTO nodes (…)` in `Storage.save()`. The only multi-statement executions are the fixed schema constants: `executescript(SCHEMA)` / `executescript(EMBEDDINGS_SCHEMA)` in `Storage._init_schema()` (≈ 162–163) and `cur.execute(SCHEMA)` / `cur.execute(INDEXES)` in `PgApi.init_db()` (≈ 130–131) — all enumerable, all chunks-free.

## Vector 4: Dynamic SQL

This is the vector that would defeat a literal grep, so it deserves the closest look. The only interpolated SQL in the examined code:

- `cur.execute(f"ALTER TABLE rms_nodes ADD COLUMN {col} TIMESTAMPTZ")` — `PgApi.init_db()` ≈ line 146, where `col` comes from the hardcoded tuple `("updated_at", "reviewed_at", "verified_at", "retracted_at")`
- `self.conn.execute(f"ALTER TABLE nodes ADD COLUMN {col} TEXT DEFAULT ''")` — `Storage._init_schema()` ≈ line 170, same pattern
- `Storage.load()`'s conditional column-list assembly (≈ lines 425–450) for schema-drift tolerance

In every case, **only column names are interpolated, from fixed tuples or `PRAGMA table_info` results — no statement ever composes a table name from a variable.** There is no `f"INSERT INTO {table}"` pattern anywhere. A runtime-assembled write to `chunks` cannot exist in this code because there's no slot where a table identifier could be injected.

## Vector 5: External scripts

No `subprocess`, `os.system`, `Popen`, or `shell=True` in either file. Both layers talk to their database through in-process Python drivers: `sqlite3.connect()` in `Storage.__init__` (≈ line 152) and `psycopg.connect(conninfo, autocommit=False)` in `PgApi.__init__` (≈ line 106). The `.github/workflows` directory contains exactly one file (`tests.yml`), and `.claude/skills/reasons/` contains one skill file — but **neither file's contents were actually read**, and given the sweeps' track record, their zero-match CI result proves nothing either.

## The verdict

Within the examined surface, the proof holds by a simple syllogism:

1. Neither engine will silently create a table on write — an `INSERT`/`UPDATE` against a missing relation raises `sqlite3.OperationalError` or a Postgres `relation does not exist` error.
2. The only DDL in the examined code creates the enumerable, chunks-free table set above, from fixed module constants.
3. Every DML statement targets one of those tables **by literal name**; no dynamic table names exist.
4. No out-of-process SQL execution vector exists in the Python layers.

**Therefore the examined code cannot write to a `chunks` table.** But be precise about scope: this is proven for `storage.py` in full and `pg.py` lines 1–800 — nothing more.

## What's still unproven

- **`pg.py` lines 800–3738 (~78% of the file)** — this window contains the actual write machinery referenced by the read portion: `_propagate`, `_compute_truth`, `_challenge_internal`, and `hash_sources` (which begins right at the cut, importing `reasons/check_stale.py` — also unread).
- **`reasons/embeddings.py`** — `storage.py`'s comments identify it as the owner of `node_embeddings` writes (the schema is created in `_init_schema`, but no `INSERT INTO node_embeddings` appears in `storage.py`). Since "chunks" is standard RAG/embedding vocabulary, this is the single most likely home of chunk-grain logic.
- **`PROPOSALS_SCHEMA`'s executor** — it's defined in `storage.py` (≈ 117–142) but never executed by `_init_schema()`, so some *other* module creates and writes the `proposals` table. That's concrete evidence of SQL execution sites beyond the two files read.
- **`SKILL.md` and `tests.yml` contents** — the remaining external-script vectors.
- **The sweep tooling itself** — must be fixed and re-run (case-insensitive, correct scope) before any repo-wide negative claim can be made.

## Topics to Explore

- [file] `reasons/pg.py` — Lines 800–3738 are unread and contain the write-heavy helpers (`_propagate`, `_compute_truth`, `_challenge_internal`, `hash_sources`) that the examined window only calls; sweep them for mutation verbs once the grep tooling is fixed.
- [file] `reasons/embeddings.py` — Identified by storage.py comments as the writer of `node_embeddings`; "chunks" is embedding/RAG vocabulary, making this the highest-priority file for chunk-grain writes.
- [file] `.claude/skills/reasons/SKILL.md` — Unread agent-skill file; skills can instruct an agent to run psql or shell commands, the one external-script vector not yet ruled out.
- [file] `.github/workflows/tests.yml` — The sole CI entry; verify manually that it runs no SQL or scripts, since the automated sweeps demonstrably underreport.
- [general] `proposals-schema-executor` — PROPOSALS_SCHEMA is defined in storage.py but never executed by `_init_schema()`, so another module creates and writes the `proposals` table; locate it to complete the write-surface inventory.

## Beliefs

- `schemas-define-no-chunks-table` — Neither persistence layer defines a `chunks` table: storage.py's three schema constants create 11 SQLite tables and pg.py's SCHEMA/INDEXES create 5 Postgres tables, none chunk-grained.
- `insert-or-replace-targets-network-meta-only` — The only REPLACE-family statement in the examined code is `INSERT OR REPLACE INTO network_meta` in `Storage.save()`; all other upserts use `INSERT OR IGNORE` (SQLite) or `ON CONFLICT DO NOTHING` (Postgres).
- `static-table-names-prevent-dynamic-writes` — Every SQL statement in the examined files names its target table as a string literal (only column names from fixed tuples are interpolated), so no statement can target a runtime-named table such as `chunks`.
- `content-sweeps-produce-false-negatives` — The three keyword sweeps reported zero matches for patterns that visibly occur in the read files (`execute(`, `REPLACE`, `sqlite3`), so their results cannot be used as audit evidence.
- `what-if-simulations-never-commit` — `PgApi.what_if_retract()` and `what_if_assert()` issue real UPDATE statements but always call `conn.rollback()` in a `finally` block, so simulation writes never persist.
