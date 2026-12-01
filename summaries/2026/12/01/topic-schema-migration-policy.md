---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Decide whether the project should reject unknown schema versions, auto-migrate, or continue treating `schema_version` as informational metadata.

## Decision

**Continue treating `schema_version` as informational metadata for now.**  
Do **not** reject unknown schema versions, and do **not** auto-migrate based on `schema_version` until there is an explicit compatibility contract and version-keyed migration path.

### Why this is the right call from the observed code

1. **`schema_version` is emitted and stored, but never validated.**
   - `reasons/metadata.py:49` puts `"schema_version": SCHEMA_VERSION` into `build_meta()`.
   - `reasons/export_card.py:68` and `reasons/export_markdown.py:25` write it into exported frontmatter.
   - `reasons/storage.py:195` writes it into a new SQLite database’s `network_meta`.
   - `reasons/storage.py:326` uses `meta.setdefault("schema_version", SCHEMA_VERSION)` during save.
   - `reasons/api.py:2199`, `reasons/pg.py:2250`, and `reasons/pg.py:2398` filter/treat it as metadata.
   
   None of the observed Python references compare the stored value to `SCHEMA_VERSION` or reject an unknown value. That means the current contract is already “metadata,” not “format gate.”

2. **The project has deliberate backward compatibility for missing metadata.**
   - `tests/test_metadata.py::TestJsonImportMeta::test_import_without_meta_is_safe` verifies JSON without a `meta` key still imports.
   - `tests/test_metadata.py::TestMarkdownRoundTrip::test_frontmatter_ignored_gracefully` verifies old markdown without frontmatter still imports.
   - `reasons/import_beliefs.py:183` strips known frontmatter keys, including `schema_version`, rather than using them to branch import behavior.
   
   Rejecting unknown versions would be inconsistent with this already-permissive import design.

3. **Existing migrations are not keyed by `schema_version`.**
   - `reasons/storage.py:_init_schema` performs ad hoc SQLite migrations by checking `PRAGMA table_info(...)` and adding missing columns, e.g. `source_url`, timestamps, `supporting_justification`, and `text_hash`.
   - It does not read `network_meta.schema_version` and decide what migration to run.
   
   Auto-migration would require a deterministic mapping from old `schema_version` values to transformations across JSON, markdown, SQLite, and PostgreSQL. That mapping does not exist in the observed code.

4. **There is no documented schema-version policy.**
   - The docs search returned zero `schema_version` references.
   - `CLAUDE.md` describes design decisions and commands but no compatibility or migration policy.
   - `CHANGELOG.md` documents many behavioral changes but does not describe schema-version bumps or migration semantics.
   
   Without a policy, rejecting or auto-migrating would invent a contract the project has not defined.

### What I would do instead

Keep `schema_version` informational, but make that explicit:

- **Warn on mismatch**, do not reject: e.g. “file schema_version 2.0 differs from supported 1.0; attempting import as best-effort.”
- Preserve the existing version on round-trip where practical, as `Storage.save` already does via `setdefault`.
- Document that `schema_version` is currently informational.
- Only move to rejection or auto-migration when there is a breaking format change, a migration registry, and tests for old/new version combinations.

In short: **informational today; enforceable only after a real compatibility contract exists.**

## Topics to Explore

- [file] `reasons/storage.py` — Inspect `_init_schema`, `save`, and `load` to confirm SQLite migrations are column-presence-based and not driven by `schema_version`.
- [file] `reasons/import_beliefs.py` — Review frontmatter handling around line 183 to see how imported metadata keys are stripped or ignored.
- [function] `reasons/metadata.py:build_meta` — Central metadata builder and the source of the hardcoded `SCHEMA_VERSION = "1.0"`.
- [general] `schema-version-compatibility-policy` — The missing policy that would need to exist before rejecting or auto-migrating unknown versions.
- [file] `tests/test_metadata.py` — Backward-compatibility tests that define the current permissive import behavior.

## Beliefs

- `schema-version-is-informational` — Observed Python references emit, store, filter, or parse `schema_version`; none compare it to `SCHEMA_VERSION` or reject unknown values.
- `storage-migrations-do-not-use-schema-version` — `Storage._init_schema` migrates SQLite by checking `PRAGMA table_info` and adding missing columns, not by reading `network_meta.schema_version`.
- `imports-accept-missing-meta` — Tests `test_import_without_meta_is_safe` and `test_frontmatter_ignored_gracefully` assert that files without metadata or frontmatter import successfully.
- `save-preserves-existing-schema-version` — `Storage.save` uses `meta.setdefault("schema_version", SCHEMA_VERSION)` before writing meta, preserving an existing value from `network.meta`.
- `schema-version-constant-is-1-0` — `reasons/metadata.py:SCHEMA_VERSION` is `"1.0"`, and `build_meta()` emits it at line 49.
