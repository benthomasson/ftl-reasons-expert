---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Verify SQLite’s exact behavior for `TEXT PRIMARY KEY` NULLs and decide whether `NOT NULL`/`STRICT`/`WITHOUT ROWID` is needed.

# Verifying SQLite’s `TEXT PRIMARY KEY` NULL behavior and deciding on `NOT NULL` / `STRICT` / `WITHOUT ROWID`

## The rule in SQLite

SQLite intentionally deviates from the SQL standard here. Unless one of the following is true, a `PRIMARY KEY` column is **not** implicitly `NOT NULL`:

1. it is an `INTEGER PRIMARY KEY` (rowid alias), or
2. the table is `WITHOUT ROWID`, or
3. the table is `STRICT`, or
4. the column is explicitly declared `NOT NULL`.

Otherwise SQLite **allows NULL values** in a primary key column (documented on `lang_createtable.html`). Additionally, because a non-`INTEGER` `PRIMARY KEY` on an ordinary rowid table is implemented as a unique index, and SQLite treats NULLs as distinct inside unique indexes, **multiple rows with NULL primary keys are allowed**. That is the exact behavior to worry about.

## What the codebase actually declares

Inspecting `reasons/storage.py` (from the schema in `read_main_storage_schema_code`):

| Table | Location | PK declaration | Currently rejects NULL? |
|---|---|---|---|
| `nodes` | `reasons/storage.py:26` | `id TEXT PRIMARY KEY` | **No** |
| `nogoods` | `reasons/storage.py:54` | `id TEXT PRIMARY KEY` | **No** |
| `repos` | `reasons/storage.py:61` | `name TEXT PRIMARY KEY` | **No** |
| `network_meta` | `reasons/storage.py:74` | `key TEXT PRIMARY KEY` | **No** |
| `proposals` | `reasons/storage.py:120` (`PROPOSALS_SCHEMA`, also executed at `reasons/api.py:5996`) | `id TEXT PRIMARY KEY` | **No** |
| `justifications`, `propagation_log`, `node_sources` | `reasons/storage.py:44, 66, 88` | `INTEGER PRIMARY KEY AUTOINCREMENT` | **Yes** (rowid alias; can never be NULL) |
| `node_tags`, `node_embeddings` | `reasons/storage.py:83, 114` | `PRIMARY KEY (node_id, …)` with `node_id … NOT NULL` | **Yes** (all key columns are explicitly `NOT NULL`) |

So every `TEXT PRIMARY KEY` in `reasons/storage.py` silently accepts `NULL` today. The code never declares `WITHOUT ROWID` or `STRICT` — the `find_without_rowid_strict_not_null_usage` search confirms **zero** occurrences of either keyword in the repo.

## How this interacts with the rest of the code

- `save()` writes `node.id` directly (`reasons/storage.py:239`, `INSERT INTO nodes (id, …) VALUES (?, …)`), and re-inserts it into `nodes_fts`. Nothing at this layer prevents `id` being `None`.
- `justifications.node_id TEXT NOT NULL REFERENCES nodes(id)` (`reasons/storage.py:45`) is safe regardless — the child column cannot be NULL, so a NULL parent id would simply make the FK unreachable (a real orphan, not an FK violation per se, because `PRAGMA foreign_keys=ON` is enabled at `reasons/storage.py:155`).
- The reverse constraint order matters: SQLite requires the parent key to be UNIQUE, and `TEXT PRIMARY KEY` provides that implicit unique index even if it does not enforce NOT NULL.
- `proposals` is a particularly exposed case because `_init_schema` in `reasons/storage.py:163` only runs `SCHEMA` and `EMBEDDINGS_SCHEMA`; the `proposals` table is created by `PROPOSALS_SCHEMA` executed at `reasons/api.py:5996`. So the same NULL-PK hole exists in a code path that may be reached independently of `Storage.__init__`.

## The Postgres side is already stricter

`reasons/pg.py` declares:

- `id TEXT NOT NULL` (`reasons/pg.py:24, 53, 71`) with the primary key as a separate table-level `PRIMARY KEY (id, domain_id)` clause (`reasons/pg.py:38, 58, 74`).
- `name TEXT NOT NULL` / `key TEXT NOT NULL` at the same sites.

That is the canonical `NOT NULL` form. The SQLite schema in `reasons/storage.py` omits it, which means the two adapters today have **different NULL semantics for the same logical table**. That inconsistency is the actual defect: the same program running against `reasons/storage.py` and `reasons/pg.py` can legally produce a row with a NULL id in SQLite and cannot in Postgres.

## Decision matrix

| Option | Enforces NOT NULL? | Migration cost | Other side effects |
|---|---|---|---|
| Add `NOT NULL` to column | Yes | Cannot be done via `ALTER TABLE` on an existing column — needs a table rebuild migration. New DBs are cheap. | None else; matches `reasons/pg.py` exactly. |
| `STRICT` | Yes (PK is implicitly NOT NULL) | Same table rebuild. | Also rejects non-TEXT values in TEXT columns. Requires SQLite ≥ 3.37, not proven by the observations. Could break callers that pass ints/bool for text columns (e.g., `truth_value`, `date`). |
| `WITHOUT ROWID` | Yes (PK is implicitly NOT NULL) | Same table rebuild; cannot be applied via `ALTER TABLE`. | Removes the redundant rowid + separate PK index — good for small tables (`network_meta`, `repos`, `node_tags`), but for `nodes` with 15 columns the PK index becomes the row itself, which changes the cost of non-PK scans. Also interacts with `_init_schema`'s `ALTER TABLE nodes ADD COLUMN` loop at `reasons/storage.py:166–182` — that migration strategy works on WITHOUT ROWID tables in modern SQLite, but should be tested explicitly. |
| `INTEGER PRIMARY KEY` | Yes | n/a | Already used on `justifications` etc. |

## Recommendation

1. **Add explicit `NOT NULL` to every `TEXT PRIMARY KEY` column** in `reasons/storage.py` (`nodes.id`, `nogoods.id`, `repos.name`, `network_meta.key`, `proposals.id` in `PROPOSALS_SCHEMA`) and to the same statement executed at `reasons/api.py:5996`. This is the minimal change that matches the already-stricter `reasons/pg.py` schema and eliminates the `NULL`-primary-key hole for new databases.
2. **Do not chase `STRICT` / `WITHOUT ROWID` as the fix for this bug.** Both are valid but are bigger structural changes with their own migration story. `WITHOUT ROWID` only makes sense for the small tables (`repos`, `network_meta`, `node_tags`, `node_embeddings`); `STRICT` should be a separate decision after auditing every insert.
3. **Plan the migration.** There is no `ALTER TABLE … ADD NOT NULL` in SQLite, and `_init_schema` currently migrates by `ALTER TABLE nodes ADD COLUMN` (`reasons/storage.py:166–182`) — that pattern cannot add NOT NULL to `id`. A rebuild migration (create `nodes_new` with `NOT NULL`, `INSERT … SELECT`, `DROP TABLE nodes`, `ALTER TABLE nodes_new RENAME TO nodes`, recreate indexes and the `nodes_fts` virtual table as `save()` does at `reasons/storage.py:224–228`) is needed for existing databases. If the application has ever allowed `id=None` to slip through, that migration must also decide what to do with such rows — but the tests in `tests/test_storage.py` (`test_premises`, etc.) all supply string ids, so the practical risk may be low.

## What the observations don’t yet prove

- Whether `Node.id` (see `Network.add_node` used in `tests/test_storage.py`) can ever be `None`, or only empty string `""`. Empty string is not NULL and is currently accepted by the `TEXT PRIMARY KEY` columns.
- Whether any insert site for `proposals`, `repos`, or `network_meta` passes `None`.
- The SQLite version in use (needed for `STRICT`).
- Whether existing on-disk databases contain any NULL ids, which would determine whether the rebuild migration needs to sanitize data.

## Topics to Explore

- [file] `reasons/storage.py` — All SQLite table definitions, the `SCHEMA`/`EMBEDDINGS_SCHEMA`/`PROPOSALS_SCHEMA` constants, and the `_init_schema` migration loop
- [function] `reasons/storage.py:Storage._init_schema` — Determines whether `ALTER TABLE ADD COLUMN`-based migration is compatible with a future `WITHOUT ROWID` / `STRICT` conversion
- [function] `reasons/network.py:Network.add_node` — Where `Node.id` originates; confirms whether `None` ids are impossible at the application layer
- [file] `reasons/pg.py` — Reference for the intended NOT NULL semantics and `PRIMARY KEY` layout that the SQLite schema should match
- [general] `sqlite-not-null-migration` — Concrete steps to rebuild tables to add `NOT NULL`, including recreating indexes, FKs, and the FTS5 mirror

## Beliefs

- `sqlite-text-pk-allows-nulls` — The `TEXT PRIMARY KEY` columns on `nodes`, `nogoods`, `repos`, `network_meta`, and `proposals` in `reasons/storage.py` accept NULL because none of them are declared `NOT NULL`, `WITHOUT ROWID`, or `STRICT`.
- `sqlite-multiple-nulls-allowed` — Because a non-`INTEGER` primary key on a rowid table is a unique index and SQLite treats NULLs as distinct in unique indexes, multiple rows with NULL primary keys can coexist in those five tables.
- `pg-schema-requires-not-null-sqlite-schema-does-not` — `reasons/pg.py` declares `id TEXT NOT NULL` (`reasons/pg.py:24, 53, 71`) alongside a table-level `PRIMARY KEY`, while the parallel SQLite tables in `reasons/storage.py` omit `NOT NULL`, producing divergent NULL semantics between the two storage backends.
- `without-rowid-and-strict-prevent-null-pk` — Switching any of these tables to `WITHOUT ROWID` or `STRICT` would implicitly enforce `NOT NULL` on the primary key.
- `without-rowid-strict-requires-table-rebuild` — `_init_schema` migrates columns via `ALTER TABLE … ADD COLUMN` (`reasons/storage.py:166–188`); there is no `ALTER TABLE` path to add `NOT NULL`, `WITHOUT ROWID`, or `STRICT`, so existing databases would need a full table rebuild, index recreation, and `nodes_fts` rebuild (as done in `save()` at `reasons/storage.py:224–228`).
- `integer-primary-key-is-not-null` — `justifications`, `propagation_log`, and `node_sources` use `INTEGER PRIMARY KEY AUTOINCREMENT` (`reasons/storage.py:44, 66, 88`), which is a rowid alias and therefore cannot be NULL.
