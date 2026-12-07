---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: How per-node metadata differs from `reasons/metadata.py:build_meta` export metadata and where taxonomy keys are serialized.

## How per-node metadata differs from `build_meta` export metadata

The codebase has **two distinct metadata concepts** that should not be conflated:

### 1. Export/network metadata — `reasons/metadata.py:build_meta`

`build_meta` (defined at `reasons/metadata.py:24`) is a **single, network-scoped metadata block** produced at export/storage time. Its return dict (lines ~51–56) contains exactly six fixed keys:

- `schema_version` (from `SCHEMA_VERSION = "1.0"`)
- `project_name`
- `created_at` (preserved if supplied)
- `updated_at` (always regenerated as UTC ISO-8601)
- `node_count`
- `generator` (e.g. `ftl-reasons/<version>`)

It is invoked by:
- `reasons/export_card.py:46`
- `reasons/export_markdown.py:17`
- `reasons/pg.py:1433`
- `reasons/api.py:1943`
- and indirectly via `reasons/storage.py:13` (imports `SCHEMA_VERSION, build_meta`)

This one dict is what becomes:
- the `"meta"` key in JSON exports (`tests/test_metadata.py:TestJsonExportMeta`),
- YAML frontmatter in Markdown (`tests/test_metadata.py:TestMarkdownExportMeta` asserts `schema_version`, `node_count`, `generator`),
- key/value rows in the SQLite `network_meta` table (`tests/test_metadata.py:TestSqliteMeta`, `test_metadata_extended.py:TestSqliteMetaExtended`).

Crucially, `build_meta` knows nothing about individual nodes — it only receives `project_name`, `node_count`, and `created_at` as scalar arguments.

### 2. Per-node metadata — a free-form dict attached to each node

Inside an exported node, the node object itself carries a `"metadata"` field. This is visible in the legacy-JSON fixtures used by the import tests, e.g. `tests/test_metadata.py` (unquoted part of `test_import_without_meta_is_safe`) and `tests/test_metadata_extended.py` (`test_import_json_without_meta_uses_defaults`), where each node looks like:

```json
"a": {
  "text": "Premise A",
  "truth_value": "IN",
  "justifications": [],
  "source": "",
  "source_url": "",
  "source_hash": "",
  "date": "",
  "metadata": {}
}
```

So per-node metadata differs from `build_meta` output in several ways:

| Aspect | `build_meta` export metadata | Per-node `metadata` |
|---|---|---|
| Scope | One dict per network/export/database | One dict per node |
| Schema | Fixed six keys, enforced by `SCHEMA_VERSION` | Empty/arbitrary dict — no schema constant in observations |
| Timestamps | `created_at` / `updated_at` managed automatically | No automatic timestamp keys observed |
| Location in JSON | Top-level `"meta"` | Nested inside each node, sibling to `text`, `truth_value`, `justifications`, etc. |
| Serialization path | `build_meta` → export/import/storage layer | Node serialization (not through `build_meta`) |
| Persistence | `network_meta` key/value table | Per-node record (exact column/table not observed) |
| Mutability contract | `created_at` preserved, `updated_at` refreshed | Free-form; caller-controlled |

Because `build_meta` only counts nodes (`node_count`) and never inspects them, any node-level metadata must be serialized elsewhere — likely as a JSON/blob column on the node table, but the supplied observations do not include that code.

### A note on the observation gap

`search_node_metadata_storage` and `search_node_metadata_api` both returned **0 matches** for `metadata`, despite the tests clearly showing a `"metadata"` field on nodes. That strongly suggests the search was scoped or patterned incorrectly (e.g., restricted to a narrow path, or tripped by a case/regex rule). As a result, the actual serialization code for per-node metadata is **not in these observations** — only the tests that exercise it indirectly through `import_json` / `export_network`.

### Where taxonomy keys are serialized

Based on the observations, **taxonomy serialization cannot be located**. The only hit for `taxonomy` is a docstring in `reasons/propose_update.py:4`:

> "…and dependents. Returns structured proposals with failure mode taxonomy,"

There is:
- no `taxonomy` reference in `reasons/metadata.py`,
- no occurrence in any of the export, storage, or API usages listed for `build_meta`,
- no test asserting a taxonomy key in `meta`, node metadata, or frontmatter.

So either taxonomy keys are serialized under a different identifier (e.g., `failure_mode`, `category`, `kind`), live in `reasons/propose_update.py`'s return structures only (not persisted), or the search simply missed them. The observations are insufficient to answer this part.

**What to look at next** (not present in the observations):
- The node-storage column/schema (likely in `reasons/storage.py` or `reasons/pg.py`) that backs the per-node `"metadata"` dict.
- The node serialization function(s) used by `api.export_network` and `api.import_json`.
- `reasons/propose_update.py` around line 4 to see how the "failure mode taxonomy" is represented — whether it is a `Dict[str, ...]` attached to node metadata or only to proposals.
- A full repo search for `failure_mode`, `category`, or `taxon` if `taxonomy` yielded one hit.

## Topics to Explore

- [file] `reasons/storage.py` — Imports `SCHEMA_VERSION, build_meta`; likely contains the per-node serialization and the `network_meta` table access that split network vs. node metadata.
- [function] `reasons/storage.py:Storage.load` — Tests show it round-trips `net.meta`; inspecting it should reveal whether per-node `metadata` is rehydrated the same way.
- [file] `reasons/api.py` — Lines around 1943 call `build_meta`; the surrounding export/import code should show where node `metadata` is attached and whether taxonomy is emitted there.
- [file] `reasons/propose_update.py` — The only file mentioning "taxonomy"; clarifies whether taxonomy is proposal-only or persisted per node.
- [general] `node-metadata-schema` — Determine whether the per-node `"metadata": {}` dict has any hidden conventions (timestamps, taxonomy keys) by examining how `import_json` consumes it.

## Beliefs

- `build-meta-produces-network-meta-only` — `build_meta` returns a single six-key dict (`schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`) and never inspects individual nodes.
- `network-meta-persisted-in-network-meta-table` — Network-level metadata is stored as key/value rows in the SQLite `network_meta` table, verified by `TestSqliteMeta` and `TestSqliteMetaExtended`.
- `node-metadata-is-free-form-dict` — Each serialized node carries its own `"metadata": {}` field alongside `text`, `truth_value`, `justifications`, `source`, and `date`.
- `build-meta-enables-markdown-frontmatter` — `reasons/export_markdown.py:17` uses `build_meta` to emit YAML frontmatter whose keys (`schema_version`, `node_count`, `generator`) are asserted in `TestMarkdownExportMeta`.
- `taxonomy-serialization-unverified` — The only `taxonomy` occurrence is a docstring in `reasons/propose_update.py:4`; no serialization of taxonomy keys is observed in `build_meta` or any export/storage test.
