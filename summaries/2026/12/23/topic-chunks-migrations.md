---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Search for a migrations directory (`migrations/`, `schema/`, `alembic/`) to confirm no `ALTER TABLE chunks` ever added/renamed columns outside the sampled patterns.

# Confirming No Hidden `ALTER TABLE chunks` Exists

## Summary

**Confirmed.** There is no migrations directory (`migrations/`, `schema/`, `alembic/`), no migration tooling of any kind, and the complete inventory of `ALTER TABLE` statements in this repo contains nothing targeting `chunks`. The `chunks` table is created only by test fixtures — never by application schema code — so no in-repo code path can have added or renamed its columns.

## Evidence

### 1. No migrations directory exists

The full repo tree contains exactly three top-level directories: `reasons/`, `reasons_lib/`, and `tests/`. The listing is alphabetically sorted (each directory immediately followed by its files), and `alembic/`, `migrations/`, and `schema/` would all sort *before* `tests/` — none appear in the visible, contiguous prefix of the listing.

This is corroborated by the grep for `alembic|migrat`, which returns **zero matches repo-wide** — not a filename, import, comment, or requirements entry. There is no migration framework in use anywhere.

### 2. No standalone SQL files exist

The grep for `chunks` scoped to SQL files returns zero matches — because there are no `.sql` files at all. Every piece of DDL in this repo is an inline Python string, so there is no separate schema artifact where a stray `ALTER TABLE` could hide.

### 3. The complete `ALTER TABLE` inventory

The repo-wide grep for `ALTER TABLE` yields **exactly 8 statements**:

| Location | Statement |
|---|---|
| `reasons/pg.py:139` | `ALTER TABLE rms_nodes ADD COLUMN source_url TEXT DEFAULT ''` |
| `reasons/pg.py:147` | `ALTER TABLE rms_nodes ADD COLUMN {col} TIMESTAMPTZ` |
| `reasons/storage.py:168` | `ALTER TABLE nodes ADD COLUMN source_url TEXT DEFAULT ''` |
| `reasons/storage.py:171` | `ALTER TABLE nodes ADD COLUMN {col} TEXT DEFAULT ''` |
| `reasons/storage.py:173` | `ALTER TABLE nodes ADD COLUMN supporting_justification INTEGER DEFAULT NULL` |
| `reasons/storage.py:185` | `ALTER TABLE nodes ADD COLUMN text_hash TEXT DEFAULT ''` |
| `reasons/storage.py:188` | `ALTER TABLE justifications ADD COLUMN content_hash TEXT DEFAULT ''` |
| `reasons/api.py:6001` | `ALTER TABLE proposals ADD COLUMN tags_json TEXT DEFAULT '[]'` |

None reference `chunks`. Note that in the two f-string statements (`pg.py:147`, `storage.py:171`) only the **column name** is interpolated — the table names are hardcoded, so a `chunks` target can't slip in through the f-string.

These are lazy *ensure-column* shims, not a migration framework. The `PRAGMA|table_info` grep returning zero matches indicates there's no schema introspection either — the guards around these statements (presumably try/except, in the unread `storage.py:150-200` region) are ad-hoc.

### 4. `chunks` is never created by application code

The production schemas define no `chunks` table:

- `reasons/storage.py` `SCHEMA` (lines 25–107): `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `nodes_fts`, `node_tags`, `node_sources`
- `EMBEDDINGS_SCHEMA`: `node_embeddings`
- `PROPOSALS_SCHEMA` (line 119): `proposals`
- `reasons/pg.py:23–70`: the `rms_*` Postgres tables

Every `CREATE TABLE chunks` in the repo is a **test fixture**: `tests/test_report_belief.py:171`, `tests/test_search_sources.py:15`, and `tests/test_ask.py:356, 599, 723, 776`. In production, `chunks` is an external table (a corpus database) whose DDL lives outside this repo. Combined with finding 3: nothing in this repo can add, rename, or drop `chunks` columns — the schema the application sees is exactly what that external database provides, and the inline test fixtures are the only in-repo definitions (e.g., `test_report_belief.py:171` defines `id, text, cluster, filename, section`).

## Caveats — what the observations don't establish

1. **Grep scope ambiguity.** The grep for `ADD COLUMN|RENAME COLUMN|RENAME TO|DROP COLUMN` returned *zero* matches despite 8 `ADD COLUMN` statements existing — so that grep was clearly scoped to a file subset (likely SQL/migration files) rather than all files. Treat `grep_alter_table_all_files` as the authoritative repo-wide inventory. The same ambiguity applies to the `PRAGMA` and chunks-in-SQL greps.
2. **Truncated tree.** The listing reports `total_entries: 151` but displays only ~99, cut off at `tests/test_embeddings.py`. Since the sort order means unseen entries come *after* that point, a top-level migrations directory would still have been visible — but a nested migration directory under an unseen top-level path can't be fully excluded from the tree alone. The zero-match `alembic|migrat` grep covers this gap if it was genuinely repo-wide.
3. **Unseen fixture column lists.** Only one of the six `CREATE TABLE chunks` statements is fully visible in the grep output (`test_report_belief.py:171`, a one-liner). The other five are multi-line definitions whose columns weren't captured — "the sampled patterns" may be incomplete.
4. **Production read paths unread.** We haven't looked at the code that *queries* `chunks` (`reasons/ask.py`, `cluster.py`, `report_belief.py`, `check_quotes.py`). The read-side `SELECT`s are the real column contract, and nothing here rules out the external DB carrying more columns than the fixtures model.
5. **`reasons_lib/` vs `reasons/` duplication.** All `ALTER TABLE` matches are in `reasons/` — `reasons_lib/` (which also lacks `embeddings.py`, `merkle.py`, `check_quotes.py`) appears to be an older snapshot without the ensure-column shims. This doesn't affect the `chunks` conclusion, but it matters for schema-drift questions generally.

## Topics to Explore

- [file] `reasons/ask.py` — The production reader of the `chunks` table; its `SELECT` statements define the real column contract the external corpus DB must satisfy.
- [file] `tests/test_ask.py` — Contains four multi-line `CREATE TABLE chunks` fixtures (lines 356, 599, 723, 776) whose full column lists weren't visible; comparing them reveals whether the test fixtures even agree on the schema.
- [file] `reasons/storage.py` — Lines 150–200 hold the ensure-column shims behind the `ALTER TABLE` statements; reading them shows the guard mechanism (try/except vs. introspection) used for ad-hoc migrations.
- [general] `reasons-vs-reasons-lib` — Why the repo carries two near-identical packages and which one is imported at runtime; `reasons_lib/` lacks the `ALTER TABLE` shims, so the lazy migrations only run in the `reasons` package.
- [general] `chunks-db-provenance` — Where the production `chunks` database comes from (built by `cluster.py`? imported externally?), since no in-repo DDL creates it.

## Beliefs

- `repo-lacks-migration-directory` — The repository contains no `migrations/`, `schema/`, or `alembic/` directory, and a repo-wide grep for `alembic|migrat` returns zero matches.
- `alter-table-inventory-excludes-chunks` — All eight `ALTER TABLE` statements (`reasons/pg.py:139,147`; `reasons/storage.py:168,171,173,185,188`; `reasons/api.py:6001`) target only `nodes`, `rms_nodes`, `justifications`, and `proposals`, never `chunks`.
- `chunks-creation-is-test-only` — The `chunks` table is created only by test fixtures (`tests/test_ask.py:356,599,723,776`; `tests/test_search_sources.py:15`; `tests/test_report_belief.py:171`); no production schema in `reasons/storage.py` or `reasons/pg.py` defines it.
- `all-ddl-is-inline-python` — The repo contains no `.sql` files; every `CREATE`/`ALTER` statement is an inline Python string, so there is no separate artifact where schema changes could be recorded.
- `reasons-lib-lacks-column-shims` — `reasons_lib/` omits the `ALTER TABLE` ensure-column shims (and `embeddings.py`, `merkle.py`, `check_quotes.py`) present in `reasons/`, so the lazy migrations exist only in the `reasons` package.
