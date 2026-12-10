---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: The missing policy that would need to exist before rejecting or auto-migrating unknown versions.

# The missing policy before rejecting or auto-migrating unknown versions

## What exists today

**A version constant that is never compared.**

`reasons/metadata.py:10` defines the only version identifier in the codebase:

```python
SCHEMA_VERSION = "1.0"
```

There is no `SUPPORTED_SCHEMA_VERSIONS`, no minimum/maximum, no parser, and no comparison function. A naive `search` for `version` returns zero matches in the non-test source (per `search_version_handling.matches: []`), and `migrat|unknown|unsupported` likewise returns zero (`search_migration_and_unknown_version_policy.matches: []`). The constant is written, never read back against a stored/imported value.

**Metadata is always re-stamped with the current constant.**

`reasons/metadata.py:build_meta()` (lines ~24–55) unconditionally returns `"schema_version": SCHEMA_VERSION` on every export. Both the JSON export path and the markdown frontmatter path route through this function — so whatever version a source file *claimed* is overwritten with `"1.0"` on the way out. Combined with `Storage.save()`'s `DELETE FROM network_meta` (visible in `reasons/storage.py`, in the `save()` body), a DB loaded from a future schema gets relabeled `"1.0"` on the next write.

**Schema migrations are structural, not version-gated.**

`reasons/storage.py:_init_schema()` runs on *every* `Storage(...)` construction, before any load, and decides what to do by introspection rather than by version:

- `PRAGMA table_info(nodes)` → adds `source_url`, `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`, `supporting_justification`, `text_hash` when absent.
- `PRAGMA table_info(justifications)` → adds `content_hash` when absent.
- Queries `sqlite_master.sql` for `nodes_fts` and rebuilds the FTS table if the tokenizer string doesn't match `FTS_TOKENIZE` (`porter unicode61`).
- Backfills `node_tags` / `node_sources` from `metadata_json` guarded only by `if "node_tags" not in pre_tables`.

Each step is idempotent for *older* schemas, but nothing distinguishes "old DB that needs upgrading" from "future DB written by a newer release." A DB stamped `schema_version = "2.0"` gets the same `ALTER TABLE` treatment as a `0.59` DB.

**The version is written only for new databases.**

At the end of `_init_schema()` in `reasons/storage.py`, the write is gated on `if self._is_new:` and inserts `schema_version`, `project_name`, `created_at`, `updated_at` into `network_meta`. There is **no corresponding read/compare** on the existing-database branch — that is the exact hole the policy would fill.

**The import path is demonstrably lenient.**

`tests/test_metadata_extended.py:TestJsonRoundTripMeta::test_import_json_without_meta_uses_defaults` proves it: JSON with no `meta` key at all is accepted, imported, and re-exported with `SCHEMA_VERSION`. `TestSqliteMetaExtended::test_meta_survives_load_save_cycle` asserts that after a full `Storage → save → Storage` cycle, `loaded.meta["schema_version"] == SCHEMA_VERSION`. Both encode the "accept anything, stamp 1.0" behavior — and neither tests a *future* or *garbage* version string.

**The one migration that does have policy is not a schema migration.**

`api.migrate_retract_to_defeaters` (exercised in `tests/test_migrate_defeaters.py`) is a semantic data migration — retraction metadata → defeater nodes. It is the *model* a schema policy should copy:

- `dry_run` flag (`test_dry_run`) returns candidates without writing.
- `node_ids` allowlist `test_node_ids_filter`.
- Structured results: `migrated` / `skipped` / `errors` (`test_error_on_missing_node`).
- Reversibility (`test_reversibility`).

None of these affordances exist for schema versions.

## What the missing policy would need to specify

1. **Which versions are readable.** A declaration in `reasons/metadata.py` such as `SUPPORTED_SCHEMA_VERSIONS = {"1.0"}` and a `check_schema_version(raw: str)` helper.
2. **How to reject unknown values.** A dedicated `UnsupportedSchemaVersionError`, raised centrally, rather than the current silent coercion via `build_meta()` + `save()`.
3. **Where the check runs, and in what order.** It must run **before** `_init_schema`'s DDL/backfill block — otherwise a future-version DB is partially mutated before anyone notices.
4. **How the user opts in.** A `dry_run` / `inspect` mode mirroring `migrate_retract_to_defeaters(dry_run=True)`, plus an explicit `--allow-unknown-schema` flag rather than implicit acceptance.
5. **A version → migration registry.** The current ad-hoc `if 'source_url' not in cols:` detection should become ordered `1.0 → 1.1 → …` functions, so "old DB" and "future DB" are distinguishable.
6. **The same gate at import boundaries.** `api.import_json` and `api.import_beliefs` (frontmatter `schema_version`) need the same check, given `test_import_json_without_meta_uses_defaults` shows no such check exists.

## Insufficient observations

`reasons/storage.py` is 516 lines but only the first 300 were returned — `Storage.load()` and the tail of `Storage.save()` (where `network_meta` is re-inserted after `DELETE FROM network_meta`) were not shown. So I cannot confirm *exactly* what `save()` writes back as `schema_version`. But since `_init_schema` (fully visible, and runs first) performs no version comparison, and no other shown symbol does either, the gap is well-supported.

## Topics to Explore

- [function] `reasons/storage.py:_init_schema` — The structural migration block that would need to be gated by a version check before it runs any DDL
- [function] `reasons/metadata.py:build_meta` — The single stamp-point that overwrites `schema_version` on every export; a policy must coordinate with it to avoid silent relabeling
- [file] `tests/test_metadata_extended.py` — Contains the lenient-import and load/save-normalization tests that enshrine the current "accept anything" behavior
- [function] `reasons/api.py:migrate_retract_to_defeaters` — Reference implementation of `dry_run`, allowlist, and structured `migrated/skipped/errors` results that a schema-migration policy should mirror
- [general] `schemas-version-registry-design` — How to replace structural introspection in `_init_schema` with an ordered version → migration-function registry

## Beliefs

- `schema-version-is-never-read-back` — `Storage._init_schema` only writes `SCHEMA_VERSION` on new databases (`if self._is_new:`) and never compares a stored `network_meta.schema_version` on existing ones.
- `build-meta-forces-current-version` — `reasons/metadata.py:build_meta` unconditionally stamps `"schema_version": SCHEMA_VERSION`, overwriting any version a source supplied.
- `import-json-accepts-missing-meta` — `test_import_json_without_meta_uses_defaults` confirms JSON lacking a `meta` key is imported and re-exported with `SCHEMA_VERSION`.
- `_init-schema-migrates-structurally-not-versionally` — Column additions and FTS rebuilds in `Storage._init_schema` are keyed off `PRAGMA table_info` and `sqlite_master.sql`, not off a version number.
- `no-unsupported-version-signal-exists` — Zero matches for `migrat|unknown|unsupported` and `version` in non-test source means there is no exception type, flag, or dry-run for unknown schema versions.
