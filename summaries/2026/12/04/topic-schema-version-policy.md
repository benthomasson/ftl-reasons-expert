---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Decide exact-vs-major comparison, missing-version behavior, warning-vs-error semantics, and migration expectations before adding a gate.

## Current state

The codebase currently has **no schema-version gate**.

- `reasons/metadata.py` defines `SCHEMA_VERSION = "1.0"`, and `build_meta` emits it at `reasons/metadata.py:49`.
- SQLite/Postgres initialization writes the current version: `reasons/storage.py:195`, `reasons/pg.py:151`.
- Import-style code copies metadata keys including `schema_version`: `reasons/import_beliefs.py:183`, `reasons/api.py:2199`, `reasons/pg.py:2250`, `reasons/pg.py:2398`.
- `reasons/storage.py:326` does `meta.setdefault("schema_version", SCHEMA_VERSION)`, so a missing version may be silently filled with the current version on load.
- The searches found **zero** `major` version comparisons and no real schema-version compatibility helper. The `version_compat|compatible|...` matches are mostly docstrings, aliases, and unrelated tests.
- The warning/error search found no schema-version warning or error logic. Existing warning patterns are unrelated, e.g. `logger.warning` in `reasons/api.py:2549`, `_warn_regex_experimental` in `reasons/api.py:3345`, and `net._log("warn", ...)` in `reasons/network.py:942`.
- Tests enforce exact `"1.0"` for generated metadata/export/storage: `tests/test_metadata.py:19`, `tests/test_metadata.py:43`, `tests/test_metadata.py:192`, `tests/test_metadata_extended.py:50`, `tests/test_metadata_extended.py:236`, `tests/test_metadata_extended.py:295`.

## Decisions before adding a gate

### 1. Exact-vs-major comparison

There is no existing major-version comparison implementation, so this is a new policy decision. The current tests prove that **produced** metadata must be exactly `"1.0"` today, but they do not establish how **incoming** metadata should be compared.

You need to decide:

- **Exact match**: accept only `schema_version == "1.0"`. This is simplest and matches current output assertions, but it will reject future `1.1` files even if they are compatible.
- **Major-only match**: parse `major.minor`, accept the same major, reject different majors. This is more flexible, but requires a new parser/helper and tests because none exists today.
- If you choose major-only, define behavior for malformed or non-semver strings. The observations do not show an existing parser contract.

My recommendation: use **exact matching only for canonical export/DB tests**, and use a **major-version compatibility gate for incoming imports** only if the project is willing to promise compatibility within a major schema version. Otherwise use exact matching and make future schema changes explicit breaking changes.

### 2. Missing-version behavior

Current behavior is intentionally backward-compatible:

- JSON without a `meta` key imports successfully: `tests/test_metadata.py` `TestJsonImportMeta.test_import_without_meta_is_safe`.
- JSON without `meta` re-exports with current default metadata: `tests/test_metadata_extended.py` `test_import_json_without_meta_uses_defaults`.
- Old Markdown without frontmatter imports successfully: `tests/test_metadata.py` `TestMarkdownRoundTrip.test_frontmatter_ignored_gracefully`.
- Incomplete frontmatter is treated as no frontmatter by `strip_frontmatter`: `tests/test_metadata_extended.py` `test_incomplete_frontmatter_no_closing`.
- `Storage` fills a missing version with the current version via `meta.setdefault("schema_version", SCHEMA_VERSION)` at `reasons/storage.py:326`.

This is the most important placement issue: **if the gate runs after `Storage.load()` or after `setdefault`, it cannot distinguish “missing version” from “current version.”** To warn or error on missing versions, the gate must run on raw JSON/frontmatter before `setdefault`, or the `setdefault` behavior must change.

Given current tests, the least disruptive decision is:

- Missing version = legacy input.
- Accept it, optionally warn once, and normalize to current schema version on re-export/save.
- Do **not** hard-error on missing version unless you also update the legacy-import tests and provide a migration path.

### 3. Warning-vs-error semantics

There is no existing schema-version warning/error contract. Existing warnings are scattered and unrelated, and the migration API uses structured `result["errors"]` rather than exceptions for missing node IDs in `tests/test_migrate_defeaters.py` `test_error_on_missing_node`.

You need to decide a consistent contract:

- Missing version: likely **warning + accept** to preserve current backward compatibility.
- Same major but older minor version: likely **warning + accept**, if you use major compatibility.
- Different major version: likely **hard error**, because accepting unknown schema formats silently is risky.
- Malformed version string: decide whether that is missing-equivalent, warning, or error.

Also decide **where** the error appears:

- If import APIs are expected to return result dicts, put version issues in `result["errors"]` or `result["warnings"]`.
- If import APIs are expected to raise on invalid input, raise a clear `ValueError`/custom exception.
- Do not silently ignore incompatible major versions.

The observations do not show the exact `import_json`/`import_beliefs` error-return contract, so this needs to be inspected before choosing implementation details.

### 4. Migration expectations

The existing migration test `tests/test_migrate_defeaters.py` is about `api.migrate_retract_to_defeaters`, **not** schema-version migration. There is no schema-version migration command or helper in the observed code.

Current implicit migration behavior is:

- Missing metadata is accepted.
- Re-export/save uses the current `SCHEMA_VERSION`.
- Storage `setdefault` fills missing versions with the current version.

Before adding a gate, decide whether:

- Old/missing versions are **accepted and normalized** to current.
- Old versions are **accepted with warnings** but not rewritten until save/export.
- Incompatible versions are **rejected**, requiring an explicit migration command.
- The gate is only a validation layer and does not change data.

If you choose rejection, you must add migration tooling and update tests that currently expect legacy inputs to import successfully.

## Recommended gate policy based on current evidence

A safe, test-compatible policy would be:

1. Compare `schema_version` only when it is present.
2. Treat missing version as legacy: accept, warn once, and normalize on save/export.
3. For present versions, compare major version if compatibility is promised within a major; otherwise compare exact.
4. Warn on older same-major versions; error on different major versions.
5. Run the check before `Storage.setdefault` if missing-version warnings matter.
6. Add tests for missing version, same major, different major, malformed version, JSON import, Markdown frontmatter, and `Storage.load()`.

## Topics to Explore

- [file] `reasons/storage.py` — Inspect `Storage.load()` around line 326 to see where missing `schema_version` is defaulted and whether a gate can run before that.
- [function] `reasons/import_beliefs.py:strip_frontmatter` — Confirm how Markdown frontmatter parsing behaves for missing, incomplete, and quoted `schema_version`.
- [file] `reasons/api.py` — Trace `import_json` around line 2199 to determine the actual return/error contract for import failures.
- [general] `schema-version-migration-policy` — Decide whether schema upgrades are automatic normalization or explicit migration commands.
- [file] `tests/test_metadata_extended.py` — Review legacy JSON and frontmatter tests that constrain missing-version behavior.

## Beliefs

- `schema-version-single-source` — `SCHEMA_VERSION` is defined in `reasons/metadata.py` and emitted by `build_meta` at `reasons/metadata.py:49`; SQLite/Postgres init also write it at `reasons/storage.py:195` and `reasons/pg.py:151`.
- `no-existing-schema-version-gate` — The observed code searches found zero `major` comparisons and no real schema-version compatibility helper.
- `missing-schema-version-normalized-on-load` — `Storage` uses `meta.setdefault("schema_version", SCHEMA_VERSION)` at `reasons/storage.py:326`, so a missing version may be filled before a naive gate sees it.
- `legacy-inputs-expected-to-import` — `tests/test_metadata.py` and `tests/test_metadata_extended.py` assert that JSON without meta and Markdown without frontmatter import successfully.
- `retract-migration-is-unrelated-to-schema-version` — `tests/test_migrate_defeaters.py` tests `api.migrate_retract_to_defeaters`, not schema-version migration.
