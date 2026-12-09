---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Decide whether `SCHEMA_VERSION` should become a load-time gate before it's bumped to `"2.0"`; today it's cosmetic for readers.

# Should `SCHEMA_VERSION` become a load-time gate before the `"2.0"` bump?

## Short verdict

**Yes — but only after you decide what the gate means.** Today `SCHEMA_VERSION` is write-only metadata. Bumping it to `"2.0"` without a reader that inspects it would make the version string an outright lie: `"2.0"` would signal nothing to any consumer. Before the bump you need at least one load path that reads `schema_version` and either rejects, warns, or migrates on a mismatch.

## What `SCHEMA_VERSION` does today

Read-only roles:

- **Exported** into `meta["schema_version"]` by `build_meta()` (`reasons/metadata.py:49`), which surfaces in JSON and markdown exports (`reasons/export_card.py:68`, `reasons/export_markdown.py:25`).
- **Persisted** into SQLite as `network_meta.schema_version` on save (`reasons/storage.py:229`, `reasons/storage.py:360`) and into PostgreSQL (`reasons/pg.py:151`).
- **Copied verbatim** on import — the three `for key in ("schema_version", "project_name", "created_at")` loops at `reasons/import_beliefs.py:183`, `reasons/api.py:2199`, `reasons/pg.py:2252`, and `reasons/pg.py:2400` only preserve/strip the key; none compare it against `SCHEMA_VERSION`.

What it does **not** do:

- No writer is shown reading `network_meta.schema_version` to validate.
- The `Storage` constructor (`reasons/storage.py:139`) runs `_init_schema()` which performs column-presence migrations (`ALTER TABLE ... ADD COLUMN`, FTS rebuild at lines 165–187), but nowhere consults `SCHEMA_VERSION`. Migrations are inferred from schema shape, not from a version field.
- `tests/test_storage.py` (all 153 lines) round-trips data but never asserts schema-version behavior on load.
- Tests `test_hf_default_org.py:20` and `test_import_hf.py:17` import fixtures with `"schema_version": "1.0"` and never exercise a mismatch path — meaning imports currently accept *any* version silently.
- `tests/test_metadata_extended.py:51` hard-asserts `SCHEMA_VERSION == "1.0"`, so the constant is a test fixture, not a runtime guardrail.

Net: **`SCHEMA_VERSION` is purely cosmetic for readers.** It's produced on write and echoed on read, but no consumer branches on its value.

## Why this matters at the `"2.0"` boundary

A version field that no reader inspects has no enforcement value. If you bump to `"2.0"` and an old `"1.0"` SQLite DB (or a `"1.0"` JSON export, or a `"1.0"` markdown card) is loaded by 2.0 code, the loader will happily consume it. Two consequences:

1. **Silent corruption risk** — if 2.0 changed column semantics (e.g. `truth_value` codes, justification schema, FTS tokenizer at `storage.py:29`), a 1.0 file may parse but mean something different. The migration logic in `_init_schema` only adds columns; it can't reinterpret changed ones.
2. **Version inflation** — bumping a version that nothing reads teaches downstream tools (and future you) that the field is decorative. Consumers who wanted to trust it stop.

The alternative — *don't* gate, keep `"1.0"` — is only defensible if you're willing to say "this field is documentation only, never enforce it." If that's the plan, consider removing it rather than bumping it.

## Where the gate should live

The observations show at least three ingress points that would need to consult `SCHEMA_VERSION`:

1. **`Storage.load`** — the method body wasn't captured (`find_storage_load_symbols` and `find_schema_tests` both returned 0 matches, which looks like a regex miss because `tests/test_storage.py` clearly calls `store.load()`). This is the natural home: after `_init_schema()` creates `network_meta`, read `SELECT value FROM network_meta WHERE key='schema_version'` and compare against `SCHEMA_VERSION` before hydrating `Node`/`Justification`/`Nogood` rows.
2. **Import paths** — the loops at `reasons/import_beliefs.py:183`, `reasons/api.py:2199`, `reasons/pg.py:2252`, `reasons/pg.py:2400` currently copy through the field. They should branch on it.
3. **Markdown/JSON frontmatter readers** — `reasons/export_card.py:68` and `reasons/export_markdown.py:25` emit the field; the corresponding import path (used by `tests/test_metadata.py:134–136`) parses it but doesn't validate.

## Decision you actually need to make

Before writing the gate, decide the policy that `"2.0"` encodes:

- **Reject** on mismatch (safest, but breaks reads of old DBs unless you ship a migrator).
- **Warn** + best-effort migrate (matches the current additive `_init_schema` style at `storage.py:151–187`; risk is silent misparse of changed columns).
- **Auto-migrate** with an explicit `1.0 → 2.0` step, then update `network_meta`. Requires a migration framework the codebase doesn't currently have (migrations are shape-inferred, not versioned).

If 2.0 is purely additive (new optional columns), a hard gate is overkill — you could keep the field as a soft signal. If 2.0 renames or reinterprets anything (e.g. `truth_value` values, FTS tokenizer changes), you *must* gate and migrate; the current `_init_schema` won't save you.

## Recommendation

1. Add a `storage.schema_version()` read + a single `_check_schema_version()` call in `Storage.load` (or wherever `load` lives — confirm the body since the capture missed it).
2. Centralize the compatibility rule in `reasons/metadata.py` next to `SCHEMA_VERSION` so the three import loops (`import_beliefs.py:183`, `api.py:2199`, `pg.py:2252`, `pg.py:2400`) share one comparator.
3. Pick warn vs. reject before bumping; write one test that opens a `1.0`-stamped DB with `SCHEMA_VERSION="2.0"` and asserts the chosen behavior. Today `tests/test_metadata_extended.py:51` only pins the constant; there's no mismatch test anywhere.
4. If you decide *not* to gate, don't bump to `"2.0"` — leave it `"1.0"` or delete the field. A cosmetic `"2.0"` is worse than no version.

## Topics to Explore

- [file] `reasons/storage.py` — Read the full `load()` method (lines ~300–516) to confirm whether `network_meta` is ever queried on read; the observation slice stops at line 220.
- [function] `reasons/storage.py:Storage._init_schema` — The current migration strategy is column-presence inference; decide whether this is sufficient for a "2.0" or whether you need a versioned runner.
- [file] `reasons/import_beliefs.py` — Examine the loop at line 183 to see how imported `schema_version` is currently consumed and where a comparison would slot in.
- [file] `reasons/pg.py` — The Postgres counterparts at lines 151, 2252, and 2400; ensure any gate is mirrored across both backends or abstracted.
- [general] `semver-policy` — Whether `"2.0"` is intended to signal breaking read incompatibility (gate required) or just an additive field bump (gate optional); this policy determines the whole answer.

## Beliefs

- `schema-version-is-a-write-once-constant` — `SCHEMA_VERSION` is defined in `reasons/metadata.py:11` and imported by storage, pg, and tests but never compared to stored values in any observed reader.
- `storage-writes-schema-version-to-network-meta` — `Storage` persists `SCHEMA_VERSION` into the `network_meta` table key `schema_version` at `reasons/storage.py:229` and via `meta.setdefault` at `reasons/storage.py:360`.
- `build-meta-produces-schema-version-field` — `build_meta()` at `reasons/metadata.py:49` embeds `SCHEMA_VERSION` as `meta["schema_version"]`, which flows into JSON and markdown exports.
- `import-paths-copy-schema-version-without-validation` — The `for key in ("schema_version", "project_name", "created_at")` loops at `reasons/import_beliefs.py:183`, `reasons/api.py:2199`, `reasons/pg.py:2252`, and `reasons/pg.py:2400` preserve the field without branching on it.
- `storage-migrations-are-shape-inferred-not-versioned` — `Storage._init_schema` (`reasons/storage.py:139` onward) migrates by checking `PRAGMA table_info` and `sqlite_master`, not by consulting `network_meta.schema_version`.
- `schema-version-has-no-mismatch-test` — No test in the observations loads a dataset whose `schema_version` differs from `SCHEMA_VERSION`; the only constant assertion is `tests/test_metadata_extended.py:51`.
