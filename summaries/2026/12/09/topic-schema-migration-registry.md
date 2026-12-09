---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: The missing abstraction: a `{version: migrator}` chain plus `WRITE_VERSION` / `MIN_SUPPORTED_VERSION` that both `Storage` and `PgStorage` and markdown import call.

## The missing abstraction: a `{version: migrator}` chain plus `WRITE_VERSION` / `MIN_SUPPORTED_VERSION`

### What the abstraction would be

A single, shared schema-version protocol with three pieces:

1. **`WRITE_VERSION`** — the current schema version this codebase writes. Any write (SQLite `network_meta`, PostgreSQL `rms_network_meta`, or markdown frontmatter) stamps this value.
2. **`MIN_SUPPORTED_VERSION`** — the oldest version this process is willing to read. Any read below it must fail loudly instead of silently interpreting bytes it doesn't understand.
3. **`{version: migrator}`** — a dict mapping an old version number to a function that upgrades one step. Applying a chain from the file's version to `WRITE_VERSION` covers every supported gap.

All three consumers would call the same registry:

- `Storage` (SQLite) on `open()`
- `PgStorage`/`PgApi` (PostgreSQL) on `__init__` / schema bootstrap
- `import_beliefs.py` on frontmatter parse

### What exists today (fragments, not the abstraction)

**The write side is half-implemented, only for markdown.** `reasons/export_markdown.py:28-30` emits `schema_version: "{meta['schema_version']}"` in the YAML frontmatter. That string comes from `SCHEMA_VERSION` in `reasons/metadata.py`, imported at `reasons/export_markdown.py:1` and at `reasons/storage.py:11`.

**The read side is unimplemented.** `reasons/import_beliefs.py:24-52`'s `strip_frontmatter` parses frontmatter as a flat `key: value` dict and returns it, but the caller never inspects `schema_version`. The `grep_markdown_import` for `schema_version|version` returned **0 matches** across the import path, which matches a version tag that is written but never checked. A file from an incompatible older format would import silently with missing attributes.

**Neither storage backend enforces a version at all.**

- `reasons/storage.py:20-118` builds the whole schema from `CREATE TABLE IF NOT EXISTS …` statements. There are no `ALTER TABLE`s, no version rows written into `network_meta`, and no check on open. `grep_write_version` returned **0 matches**.
- `reasons/pg.py:20-76` mirrors this: `SCHEMA` and `INDEXES` use `CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS`, no version stamp, no migrator registry.
- The only acknowledgement of migration at the storage layer is a comment at `reasons/storage.py:159`: *"Check which tables exist before SCHEMA creates them (for migration)"*. That is the anti-pattern the abstraction replaces — per-call introspection of table existence instead of a numeric version and a chain of migrators.

**The one existing "migration" is unrelated to schema versioning.** `reasons/api.py:1621` `migrate_retract_to_defeaters` and `reasons/cli.py:285` `cmd_migrate_defeaters` are *data* migrations: they rewrite node metadata (`retract_reason` → `migrated-retraction-…` defeater nodes, per `tests/test_migrate_defeaters.py`). They are invoked as one-shot CLI commands, not checked automatically on open, and `reasons/cli.py:287` explicitly refuses them under `--pg` — evidence that migration today is **per-backend and per-feature, not per-version**. They are also not driven by `SCHEMA_VERSION`.

### Why the omission is a problem

The lack of a `{version: migrator}` chain has three concrete consequences visible in the observations:

1. **A cursor moved before the schema did.** `export_markdown.py` already writes `schema_version`, but the reader (`import_beliefs.py`) can't act on it. Adding a new field to the markdown format is fine; adding a *semantic* change becomes unsafe the day someone ships it.
2. **SQLite and PostgreSQL drift.** Because neither backend records a version, an old `reasons.db` and an old `rms_*` schema both address the "am I compatible?" question by table introspection (`storage.py:159`) or by luck. Adding a column to `nodes` on SQLite requires a hand-written `ALTER` that is not derivable from `SCHEMA` (which is `CREATE TABLE IF NOT EXISTS`, so it can't add columns to existing tables). On Postgres the same change requires a parallel hand-written `ALTER`.
3. **Two backends, two migration stories.** `migrate_retract_to_defeaters` is a case study: the API implements it for SQLite, `reasons/cli.py:287` refuses it under PgApi, and neither path is guarded by a version number. Any future migrator would inherit this shape unless it goes through a shared `{version: migrator}` registry that both backends and markdown import use.

### Where each consumer would plug in

- **SQLite (`Storage`)** — call the chain in the constructor after opening the connection, before `SCHEMA` runs. Read the stored version from `network_meta`, run `migrators[old]` up to `WRITE_VERSION`, and raise if `old < MIN_SUPPORTED_VERSION`. Then stamp `WRITE_VERSION` into `network_meta`.
- **PostgreSQL (`PgApi`)** — the same bootstrap against `rms_network_meta`, ideally invoked from `PgApi.__init__` (the excerpt at `reasons/pg.py:101-118` opens the connection but runs no schema bootstrap at all, so today nothing enforces `SCHEMA`/`INDEXES` there either).
- **Markdown import** — in `strip_frontmatter` (`reasons/import_beliefs.py:24`), read the `schema_version` key the exporter already writes, consult the same registry, and either refuse below `MIN_SUPPORTED_VERSION` or run the migrators on the parsed dict before constructing `Node`s.

None of those calls exist. That is the abstraction that is missing.

### Evidence summary

| Piece | Status | Where |
|---|---|---|
| `WRITE_VERSION` / `MIN_SUPPORTED_VERSION` symbols | absent | `grep_write_version` → 0 matches |
| `{version: migrator}` chain | absent | no such registry anywhere; only one-off `migrate_retract_to_defeaters` in `reasons/api.py:1621` |
| SQLite schema version | no stamp, no check | `reasons/storage.py:20-118` uses `CREATE TABLE IF NOT EXISTS` only |
| PostgreSQL schema version | no stamp, no bootstrap in `__init__` | `reasons/pg.py:20-76`, `reasons/pg.py:101-118` |
| Markdown write of version | present | `reasons/export_markdown.py:30` |
| Markdown read of version | absent | `reasons/import_beliefs.py:24-52` parses but never consults |

## Topics to Explore

- [file] `reasons/metadata.py` — Where `SCHEMA_VERSION` and `build_meta` live; the would-be source of truth for `WRITE_VERSION` and the markdown frontmatter writer/reader.
- [function] `reasons/storage.py:storage.open` (or the `Storage.__init__` in `reasons/storage.py`) — The natural place to run the migrator chain and stamp `WRITE_VERSION` into `network_meta` before `SCHEMA`.
- [function] `reasons/pg.py:PgApi.__init__` — The PgStorage entry point; note it currently never runs `SCHEMA`/`INDEXES`, so a shared migrator chain would also have to bootstrap the schema, not just upgrade it.
- [function] `reasons/import_beliefs.py:strip_frontmatter` — Where a `schema_version` check on incoming markdown would be added (the exporter already writes the key, `export_markdown.py:30`).
- [general] `schema-version-chain-design` — Sketch the `{version: migrator}` registry, `WRITE_VERSION`, and `MIN_SUPPORTED_VERSION` and thread them through the three call sites in a single PR.
- [file] `tests/test_migrate_defeaters.py` — Shows the shape and reversibility guarantees of the current one-off migration; useful as a template for what a schema migrator's own test suite should assert.

## Beliefs

- `no-write-or-min-supported-version-symbols` — `grep` for `WRITE_VERSION|MIN_SUPPORTED_VERSION|write_version|min_supported` returns 0 matches, so neither SQLite nor PostgreSQL enforces a write or read version today.
- `storage-and-pg-both-use-idempotent-create-table` — `reasons/storage.py:20-118` and `reasons/pg.py:20-76` declare schema exclusively through `CREATE TABLE/INDEX IF NOT EXISTS`, meaning a new column cannot be added to an existing database by re-running them.
- `export-writes-schema-version-but-import-does-not-read-it` — `reasons/export_markdown.py:30` emits `schema_version:` frontmatter, while `reasons/import_beliefs.py:24-52` parses frontmatter as a flat dict and never inspects that key.
- `migrate-defeaters-is-a-data-migration-not-a-schema-migration` — `reasons/api.py:1621` and `reasons/cli.py:285-318` rewrite node metadata one command at a time; `reasons/cli.py:287` refuses them under `--pg`, so the existing migration is neither versioned nor backend-shared.
- `storage-migration-is-table-introspection` — `reasons/storage.py:159` documents an ad-hoc "which tables exist" check, confirming there is no versioned migrator chain in the storage layer today.
