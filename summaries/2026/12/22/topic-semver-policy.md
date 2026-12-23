---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Whether `"2.0"` is intended to signal breaking read incompatibility (gate required) or just an additive field bump (gate optional); this policy determines the whole answer.

# `"2.0"`: breaking-read signal (gate required) or additive bump (gate optional)?

## Short answer

The observations **cannot answer this definitively, and it's important to be explicit about why**: the string `"2.0"` does not appear anywhere in the gathered evidence — zero matches in code, zero in docs — and the changelog tops out at **0.18.0** (CHANGELOG.md line ~7, dated 2026-04-25). Likewise, the `[Gg]ate` sweep returned zero matches. Whatever `"2.0"` is meant to signal, that intent is *not recorded in the repository*; it must live in a PR, issue, or design conversation outside what was observed.

What the code **does** establish is the project's *de facto* compatibility policy, and it only supports one of the two readings:

> **Migrations are driven by structure introspection, never version comparison. Reads never check a version. A gate would be net-new code.**

If a diff introduces `"2.0"` without adding comparison logic, it's an additive bump — metadata-only. If the diff adds a check that refuses to open data on version mismatch, *that* is the breaking signal. Nothing in the observed tree does the latter.

## The evidence for the additive reading

**1. `_init_schema` upgrades old databases transparently on open — with no version check anywhere.**
`Storage.__init__` (storage.py ~149–156) opens any database and immediately calls `_init_schema` (~158), which reconciles schema differences feature-by-feature:

- `PRAGMA table_info(nodes)` column detection plus `ALTER TABLE ... ADD COLUMN` for `source_url`, the five timestamps, `supporting_justification`, and `text_hash` (~165–173, ~184), and `content_hash` on `justifications` (~186–188)
- An FTS index rebuild (~176–183) decided by **parsing the stored `CREATE TABLE` SQL from `sqlite_master`** to detect an old tokenizer — introspection of the artifact itself, not a version number
- A `node_tags` backfill from `metadata_json.access_tags` (~190–199), gated on `pre_tables` from `sqlite_master` (~159–162)

There is no `if stored_version > X: raise` branch. This is the opposite of a gate: old data is silently upgraded in place, in both directions of idempotency (`IF NOT EXISTS`, `INSERT OR IGNORE`).

**2. `SCHEMA_VERSION` is imported but never enforced in the observed code.**
storage.py ~13 does `from .metadata import SCHEMA_VERSION, build_meta`, but neither symbol appears in the first 200 of 516 lines. `Storage.__init__` does set `self._is_new = not self.db_path.exists()` (~151), which suggests fresh databases get meta stamped somewhere in the unobserved half — i.e., the version is **write-side metadata** (presumably into the `network_meta` key-value table, ~73–76, and the JSON export), not a read-side barrier.

**3. Even the one genuinely *semantic* migration is an opt-in command, not a barrier.**
`api.migrate_retract_to_defeaters` (tests/test_migrate_defeaters.py) converts `retract_reason` metadata into outlist defeater nodes. It's explicit, filtered (`node_ids`), reversible (`test_reversibility`), supports `dry_run` without touching data (`test_dry_run`), and — critically — **both pre- and post-migration states remain valid, readable data** (`test_skip_no_retract_reason` shows unmigrated nodes are simply skipped). The project's precedent for invasive change is "provide a migration command," never "block the reader."

**4. The one structural incompatibility risk (FTS tokenizer) was handled by rebuild-on-open, not versioning.**
The comment at ~174–175 dates the old tokenizer by release ("releases up to 0.59.0") — but the *code* checks the stored SQL, not a version. That's the strongest architectural signal: this codebase doesn't use version numbers to drive anything at read time.

## Practical guidance for reviewing a `"2.0"` change

Since the repo states no policy (Keep a Changelog format is followed, but no semver or schema-compatibility contract is declared anywhere in the observed docs), the policy is whatever the diff implements. Three tells:

- **A compare-and-raise** against a stored version (in `load()`, `import_json`, etc.) → breaking-read intent, gate required.
- **The constant only flows outward** (into `network_meta` / export) → additive bump, gate optional.
- **Old-data reads change meaning silently** under new rules → the only case where a gate is *justified* — and even then, this project's precedent says: ship a `migrate-*` command instead.

## Caveats about the observations themselves

- **The regex sweeps are provably incomplete.** The `VERSION`-pattern search returned zero matches despite `storage.py` itself containing `SCHEMA_VERSION` at ~line 13. Treat "zero matches" as "zero matches in the searched scope," not proof of absence.
- **The changelog is not a complete version record.** It skips 0.11.0 (0.10.0 → 0.12.0), the storage.py comment references "0.59.0" while the changelog maxes at 0.18.0, and the `node_embeddings`/`proposals` tables (~106–143) have no changelog entries at all. Don't reconstruct release history from CHANGELOG.md alone.

## What's missing to answer definitively

1. **`reasons/metadata.py`** — the actual `SCHEMA_VERSION` value and `build_meta` implementation. Is `"2.0"` hypothetical, or already the current value? Is it even a string?
2. **storage.py lines 200–516** — `save()`/`load()` (the embeddings comment at ~102–105 confirms a `save()` exists that "rewrites the nodes table"). Any version comparison on read lives here; we observed none of it.
3. **The JSON round-trip path** — `import-json` has been "lossless" since 0.2.0 (CHANGELOG.md). If exports carry a schema version, `import_json` is the most plausible home for a read gate on *external* data.
4. **The PR/issue proposing `"2.0"`** — intent is a human decision; the tree shows capability, not intention.

## Topics to Explore

- [file] `reasons/metadata.py` — Defines `SCHEMA_VERSION` and `build_meta`; the single source of truth for the current version value and how (or whether) it's stamped into `network_meta` and exports.
- [function] `reasons/storage.py:save` — Confirmed to exist by the embeddings comment ("save() rewrites the nodes table"); the write-side counterpart where meta stamping likely happens — check whether it ever reads a version back.
- [function] `reasons/api.py:import_json` — The lossless JSON round-trip (CHANGELOG 0.2.0) is the most plausible home for a read gate on external data; if version validation exists anywhere, it's here.
- [diff] `0.17.0...0.18.0` — The access_tags release added the `node_tags` table plus a metadata-to-table backfill in `_init_schema`; the most recent worked example of how this team lands additive schema changes, and the template a "2.0" bump would follow.
- [general] `versioning-policy` — The repo declares no semver or schema-compatibility contract; deciding whether "2.0" means breaking requires writing the policy down (README/CONTRIBUTING) before the code can be reviewed against it.

## Beliefs

- `storage-open-upgrades-old-dbs-in-place` — `Storage.__init__` always calls `_init_schema`, which detects missing columns via `PRAGMA table_info` and adds them with `ALTER TABLE`, so older databases are upgraded transparently on open with no version comparison.
- `schema-ddl-is-idempotent` — Every `CREATE TABLE`/`CREATE INDEX` in `SCHEMA`, `EMBEDDINGS_SCHEMA`, and `PROPOSALS_SCHEMA` (storage.py ~24–143) uses `IF NOT EXISTS`, so schema creation is a no-op against existing tables.
- `migrations-run-on-structure-not-version` — `_init_schema` decides what to migrate from `sqlite_master` and `PRAGMA table_info` introspection (including parsing the stored FTS `CREATE` SQL for the tokenizer), never from a stored version number.
- `migrate-defeaters-preserves-pre-migration-readability` — `api.migrate_retract_to_defeaters` is opt-in with `dry_run` and `node_ids` filters, and both the `retract_reason`-in-metadata state and the defeater-node state remain valid readable data (tests/test_migrate_defeaters.py).
- `version-regex-sweeps-undercount` — The `VERSION`-pattern search reported zero matches despite `reasons/storage.py` importing `SCHEMA_VERSION`, so the zero-match results for `2\.0` and `[Gg]ate` indicate limited search scope, not proven absence.
