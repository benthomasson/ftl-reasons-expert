---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Investigate whether any import path actually *rejects* mismatched `schema_version` values, since all observed checks only test presence.

## Investigation: Does anything *reject* a mismatched `schema_version`?

**Short answer: No. No observed import path compares the incoming `schema_version` against `SCHEMA_VERSION`. Every check is a presence/truthiness test that at most *copies* the value through.**

### What each observed site actually does

**1. `reasons/import_beliefs.py:183` — `import_into_network`**

```python
if frontmatter:
    for key in ("schema_version", "project_name", "created_at"):
        if key in frontmatter and frontmatter[key]:
            network.meta[key] = frontmatter[key]
```

The condition is `key in frontmatter and frontmatter[key]` — a presence + non-empty test. There is no `if frontmatter["schema_version"] != SCHEMA_VERSION: raise/return`. A file with `schema_version: "0.1"` is silently accepted and its value overwrites `network.meta["schema_version"]`. In fact `tests/test_metadata.py:134` exercises frontmatter with `schema_version: "1.0"` and asserts it survives into `fm["schema_version"]` — the test *expects* the value to be preserved, not rejected.

**2. `reasons/import_agent.py` — neither normalizer reads schema_version**

- `_normalize_markdown` delegates to `parse_beliefs`, which parses claim bodies only.
- `_normalize_json` does `nodes = data.get("nodes", {})` and `_normalize_nogoods_json` does `data.get("nogoods", [])`. It **never touches `data.get("meta")`**. This matters because the JSON fixture in `tests/test_hf_default_org.py:20` and `tests/test_import_hf.py:17` shows a top-level `"meta": {"schema_version": "1.0", ...}`. So `import-agent` doesn't even header-check the field — a mismatched (or missing) `schema_version` in a JSON export is dropped without notice.

**3. `reasons/storage.py:360` — `Storage.save`**

```python
meta.setdefault("schema_version", SCHEMA_VERSION)
```

This only backfills when the key is absent. If `network.meta["schema_version"]` already holds a stale value from an import, `setdefault` leaves it untouched.

**4. `reasons/storage.py` — `Storage.load`**

The metadata block reads every key from `network_meta` into `network.meta` (skipping `next_nogood_id`), with no comparison against `SCHEMA_VERSION`. A DB written by an older release loads without warning.

**5. `reasons/storage.py:229`**

Inserts `SCHEMA_VERSION` only at initial DB creation. No read-side enforcement.

**6. `reasons/api.py:2199` and `reasons/pg.py:2252, 2400`**

Same shape as (1) — the `("schema_version", "project_name", "created_at")` tuple is copied when present. No equality check anywhere in the visible excerpts.

### Reading the tests for intent

The tests consistently treat `schema_version` as **descriptive metadata to round-trip**, not as a gate:

- `tests/test_metadata_extended.py:64` — "Export→file→import→re-export: project_name and schema_version survive" (asserts equality of the two exports' values).
- `tests/test_metadata_extended.py:80` — `data2["meta"]["schema_version"] == data1["meta"]["schema_version"]`.
- No test constructs a deliberately stale version (e.g. `"0.9"`) and asserts a rejection. The closest, `tests/test_metadata.py:134`, uses `"1.0"`, which is the current `SCHEMA_VERSION` (see `tests/test_metadata.py:19`).

### What would need to exist for rejection

Nothing resembling any of these appears in the observations:

- An `if incoming != SCHEMA_VERSION: raise SchemaVersionError` in `import_into_network` or `import_agent`.
- A gate in `Storage.load` / `Storage.__init__` that compares `network_meta["schema_version"]`.
- A migration dispatcher keyed on version.

### Gaps in the observations

`find_api_import_paths` returned `0` matches despite `api.py:2199` clearly containing `schema_version`, so the search tool is unreliable here and I can't confirm there is no check elsewhere in `api.py`. Likewise, `reasons/import_hf.py` and the remainder of `reasons/pg.py` (past line 2400) are not shown and could theoretically contain a rejection. Based on everything visible, however, the pattern is uniform: **presence-pass-through, no version gate.**

## Topics to Explore

- [file] `reasons/import_hf.py` — Not included in the observations; the only plausible place a hidden version rejection could live.
- [function] `reasons/api.py:import_agent` (around line 2199) — The user-facing wrapper; confirm whether it forwards `meta` or validates before delegating to `import_agent.py`.
- [file] `reasons/metadata.py` — Defines `SCHEMA_VERSION` and frontmatter helpers; a version gate would most naturally import from here.
- [general] schema-version-enforcement — Where the check *should* live (likely `Storage.load` and `import_into_network`) if it's ever added.
- [general] migration-strategy — `Storage._init_schema` migrates columns but not schema versions; check how bumps are handled today.

## Beliefs

- `import-beliefs-copies-schema-version-without-validation` — `import_into_network` (reasons/import_beliefs.py:183) stores `frontmatter["schema_version"]` into `network.meta` if truthy, with no comparison to `SCHEMA_VERSION`.
- `import-agent-drops-json-meta` — `_normalize_json` in reasons/import_agent.py reads only `data["nodes"]` and `data["nogoods"]`; a top-level `meta.schema_version` is never inspected or preserved.
- `storage-save-defaults-schema-version` — `Storage.save` (reasons/storage.py:360) uses `meta.setdefault("schema_version", SCHEMA_VERSION)`, so an already-present stale value is persisted unchanged.
- `storage-load-does-not-validate-schema-version` — `Storage.load` copies all `network_meta` rows into `network.meta` without comparing `schema_version` to `SCHEMA_VERSION`.
- `schema-version-checks-are-presence-only` — Every observed check iterates `("schema_version", "project_name", "created_at")` and gates on key presence/non-empty, not value equality.
