---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: If you intend to reject `!= "1.0"`, you need a plan for how version bumps (e.g. `"2.0"`) migrate existing on-disk registries

# Why `!= "1.0"` requires a migration plan

## Baseline: what exists today

There is **one** version constant in the codebase:

- `reasons/metadata.py:11` — `SCHEMA_VERSION = "1.0"`
- Emitted into every metadata dict via `build_meta()` at `reasons/metadata.py:49`
- Written to SQLite at `reasons/storage.py:195` (`("schema_version", SCHEMA_VERSION)`)
- Written to PostgreSQL at `reasons/pg.py:151`
- Emitted to markdown frontmatter at `reasons/export_markdown.py:25` and `reasons/export_card.py:68`

Two things are conspicuously **absent** from the observations:

1. There is **no** `if schema_version != ...` or `if schema_version == ...` check anywhere. The `find_version_or_migration_code` results (127 hits) are dominated by the word "version" in comments and by `importlib.metadata.version`. Nothing rejects, filters, or migrates on `schema_version`.
2. There is **no** document-level migration registry. The closest thing is `Storage._init_schema` (`reasons/storage.py:135–192`), which is a *column* migration (adds `source_url`, `created_at`, `text_hash`, back-fills `node_tags`/`node_sources`). It never touches `network_meta.schema_version`.

So today, `schema_version` is essentially a **decorative label**. That has two consequences:

- A DB with **no** `schema_version` key is silently treated as current via `storage.py:326`:
  ```
  meta.setdefault("schema_version", SCHEMA_VERSION)
  ```
- A markdown registry with **any** `schema_version` (including `"2.0"` or `"0.1"`) is passed straight through, because `import_beliefs.py:183` just copies the key:
  ```
  for key in ("schema_version", "project_name", "created_at"):
  ```
  (same loop repeated at `pg.py:2250` and `pg.py:2398`).

Adding a `!= "1.0"` rejection changes a **lenient** deserializer into a **strict** one. That is why a plan is mandatory rather than nice-to-have.

## Why the current design cannot absorb a rejection

### 1. Old DBs would fail to open
`Storage._init_schema` opens **any** existing file (`self._is_new = not self.db_path.exists()` at `storage.py:127`). If you add `raise` on `schema_version != SCHEMA_VERSION` inside `load()`, then every DB created by an earlier release is bricked on next open. The column migrations at `storage.py:135–192` show the intended pattern is *forward transform*, not *reject*. A hard rejection would contradict that established behavior.

### 2. The version stamp is already lossy
`storage.py:326` uses `setdefault(..., SCHEMA_VERSION)`. That means a DB without a stamp gets one **equal to whatever the currently running binary is** — not to the version the file was actually written by. Once you bump to `"2.0"`, a `"1.0"`-era DB that happens to be opened once by `"2.0"` code will be **relabelled** `"2.0"` on disk. If you then add `!=` rejection, the same DB is rejected by a `"1.0"` binary — which is correct given the file may now have `"2.0"`-only columns, but it demonstrates that the "schema_version" field is not a reliable discriminator as-is. Rejection would rely on a field that has already been silently rewritten.

### 3. Two backends, two on-disk registries
- SQLite: `network_meta` table, written at `storage.py:195`.
- PostgreSQL: the same key at `pg.py:151`, and read at `pg.py:2250` / `pg.py:2398`.

Any migration you write for one backend can silently not run for the other. A `!= "1.0"` check would need to live in a shared function so that `Storage.load()` and the PG equivalents call it.

### 4. Markdown / JSON round-trip
`export_markdown.py:25` and `export_card.py:68` stamp the **current** version into every export. `tests/test_roundtrip.py::TestFullRoundTrip::test_double_round_trip_stability` (line ~234) asserts that export→import→export is byte-identical, so the version field must round-trip. `tests/test_import_json.py:147` explicitly re-imports a real on-disk registry. If `"2.0"` exists in the wild (any user's `.md` or `.json` produced by the next release), a strict `!= "1.0"` reads will make those files unimportable with a generic parse error, not a helpful error.

### 5. Hard-coded `"1.0"` in tests will not tell you anything useful
The grep matched `"1.0"` in **10 test locations** including:

- `tests/test_metadata_extended.py:51` — `assert SCHEMA_VERSION == "1.0"` (this is the trap line: it will fail as soon as you bump the constant, before you even write the migration)
- `tests/test_metadata.py:19, 113, 134, 136, 240`
- `tests/test_hf_default_org.py:20`, `tests/test_import_hf.py:17`, `tests/test_mind_service.py:15`, `tests/test_pg_dispatch.py:106`

These are all fixture *inputs* except `test_metadata_extended.py:51` (an assertion). If you bump, you must change both the fixtures (to whatever the new literal is) and the assertion (to reference the constant, not a literal). Otherwise you will know the version bump "worked" from a test failure rather than from a passing migration test.

## What a migration plan would need to look like

1. **Split the concern.** `SCHEMA_VERSION` (`metadata.py:11`) is the *document* version (markdown/JSON/`network_meta`). The column migrations in `storage.py:135–192` are a *storage* version. Document-level migration belongs in a new registry; column migrations stay where they are.

2. **Define three roles per version:**
   - `WRITE_VERSION` — the value `export_markdown.py:25`, `export_card.py:68`, `storage.py:195`, `pg.py:151` should always write (today `SCHEMA_VERSION`).
   - `SUPPORTED_READ_VERSIONS` — versions for which a `migrate_meta()` step exists.
   - `MIN_SUPPORTED_VERSION` — the floor below which a helpful "please upgrade via v1.x" error is returned.

3. **Migrate forward instead of rejecting.**
   - `Storage.load()` (`storage.py`, just after line 326): read the *stored* value, treat absent as `"1.0"` (legacy), run `migrate_meta()` from that value to `WRITE_VERSION`, stamp the result back into `network_meta`, commit. Only reject if the stored value is **strictly greater** than `WRITE_VERSION` (i.e. written by a future release).
   - `import_beliefs.py:183`: validate `meta["schema_version"]` before copying it into the in-memory `Network.meta` (see `network.py:25`). Same rule: absent → legacy `"1.0"`; present and known → migrate; present and future → reject with an actionable message.
   - `pg.py:2250` and `pg.py:2398`: same `migrate_meta()` call, same policy, or the two persistence backends will diverge.

4. **Write a shared `migrate_meta()` that does not care about the backend.** It takes the dict and returns `(new_dict, changed: bool)`. `Storage.load` decides whether to `UPDATE network_meta`; `pg.py` does the equivalent; markdown import just keeps the returned dict.

5. **Never reject "older" unless there is no migrator for that version *and* the version is below `MIN_SUPPORTED_VERSION`.** That is the only case where the "please open with v1.x" error is legitimate — everything else should silently upgrade.

6. **Fixtures for the migration itself.** The current `tests/test_storage.py` (round-trip tests only, lines 1–153) has **no versioned fixture**. Add one that:
   - builds a v1 DB (columns as of the v1 schema, `network_meta.schema_version = "1.0"`),
   - opens it with the new code,
   - asserts `network_meta.schema_version == "2.0"`,
   - asserts `_init_schema`'s column additions and the new document migration both ran.
   Mirror that test in the PG suite next to `tests/test_pg_dispatch.py:106`.

7. **Update the hard-coded literals in tests** so the version-bump test is a *green* signal, not a *red* one. The one that must change is `tests/test_metadata_extended.py:51`; leave the others as legacy-shaped inputs, but switch them to import `SCHEMA_VERSION` so they express "the current version".

8. **Do not carry the `setdefault("schema_version", SCHEMA_VERSION)` behavior.** It launders old files into "current" and defeats the plan. Replace it with explicit `meta.get("schema_version") or "1.0"` plus the migrator.

## What the observations do not tell you

- The body of `Storage.load()` (only line 326 is visible; everything past the 300-line window is unseen). You need to see whether that `setdefault` result is ever written back to `network_meta`, because that determines whether the current behavior is "relabel silently" or "in-memory only".
- Whether `import_beliefs.py:183` (the `for key in (...)` loop) does anything beyond straight copy, or whether there's a validator just above it. Nothing in the grep indicates a check, but the surrounding lines are not shown.
- Whether PostgreSQL has a `network_meta`-equivalent table or is using the same DDL. `pg.py:151` writes the pair, but the read side (`pg.py:2250`, `pg.py:2398`) is what matters.
- Whether `tests/test_import_json.py:147`'s "real physics-pi-meta registry" contains a `schema_version` field; if it does, it's an on-disk fixture that will break on a strict read path.
- Whether any code path writes a **different** schema version unconditionally (a ratchet). No such path appears in the observations, but the 127-hit grep was noisy enough that it could be hiding a setter.

## Topics to Explore

- [file] `reasons/storage.py` — Read `load()` and `_init_schema()` in full; the `setdefault` at line 326 and the column-migration loop at lines 135–192 define the template a document migration should follow.
- [function] `reasons/storage.py:_init_schema` — Shows the existing style of "detect out-of-date state, transform forward, commit"; the new schema_version migrator should be a sibling, not a replacement.
- [file] `reasons/import_beliefs.py` — Around line 183; verify whether frontmatter `schema_version` is copied unvalidated before designing the import-side rejection.
- [file] `reasons/pg.py` — Confirm PostgreSQL also persists `network_meta` (lines 151, 2250, 2398) so the migration can be shared and backend divergence is testable.
- [general] `schema-migration-registry` — The missing abstraction: a `{version: migrator}` chain plus `WRITE_VERSION` / `MIN_SUPPORTED_VERSION` that both `Storage` and `PgStorage` and markdown import call.

## Beliefs

- `schema-version-constant-is-single-source` — Every export and storage write of `schema_version` flows through `reasons/metadata.SCHEMA_VERSION` (`metadata.py:11`), referenced at `export_markdown.py:25`, `export_card.py:68`, `storage.py:195`, `pg.py:151`.
- `storage-load-defaults-missing-schema-version-to-current` — `Storage.load` calls `meta.setdefault("schema_version", SCHEMA_VERSION)` (observed at `storage.py:326`), so an unversioned DB is silently treated as current rather than migrated.
- `schema-version-not-validated-anywhere` — The observation set contains no `==` or `!=` check against `schema_version`; `import_beliefs.py:183` copies the field through without inspecting its value.
- `store-migrations-are-column-level-only` — `Storage._init_schema` (`storage.py:135–192`) performs `ALTER TABLE`-style additions for missing columns but registers no document-level migration for `schema_version`.
- `tests-hard-code-schema-version-1-0` — Ten test locations embed `"1.0"` literally, including the assertion `assert SCHEMA_VERSION == "1.0"` at `tests/test_metadata_extended.py:51`, making a bump fail before any migration test can pass.
