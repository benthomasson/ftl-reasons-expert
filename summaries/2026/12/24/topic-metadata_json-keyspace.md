---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Since `metadata_json` is a free-form blob, audit every write site (`save()`, `_init_schema` migrations, `api.py`) to build the actual key set that CLI output names.

# Auditing the `metadata_json` Write Sites

The short version: **the storage layer contains exactly one write to `metadata_json`, it's a pure passthrough, and the real authors of the blob live in files we don't have in these observations.** Here's the audit, piece by piece.

## First, untangle three different "metadata" stores

The question implicitly conflates two data structures that both get called "metadata":

1. **`nodes.metadata_json`** — the free-form per-node blob, defined at `reasons/storage.py:35` (`metadata_json TEXT DEFAULT '{}'`). This is what we're auditing.
2. **`network_meta`** — a separate string key/value table for *network-level* state. `_init_schema()` seeds `schema_version`, `project_name`, `created_at`, `updated_at` on new DBs; `save()` rewrites it from `Network.meta`.
3. **The export `meta` dict** — built by `build_meta()` in `reasons/metadata.py` with keys `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`.

This distinction matters because **the keys that export/frontmatter actually name** (`schema_version`, `project_name`, `node_count`, `generator`, timestamps — confirmed by `tests/test_metadata.py`'s `TestMarkdownExportMeta`) **come from stores (2) and (3), never from `metadata_json`.** The blob only surfaces indirectly, through the normalized `node_tags` and `node_sources` tables.

## The write-site audit

### `Storage.save()` — one writer, pure passthrough

Of the eight `metadata_json` touch points in `reasons/storage.py`, only one is a write: the `INSERT INTO nodes` in `save()`, with `metadata_json` in the column list at **line 270**, bound to `json.dumps(node.metadata)`. Storage never authors, validates, or normalizes keys — the blob is byte-for-byte whatever the in-memory `Node.metadata` holds, and `load()` restores it verbatim (`json.loads(meta_json) if meta_json else {}`, via the SELECTs at lines 397/405/413/418).

So storage.py tells us the blob's **readers**, and the readers imply the key contract:

| Key | Read by | Destination |
|---|---|---|
| `access_tags` (list) | `save()` tag sync; `_init_schema` migration at :193 | `node_tags` as `access:<t>` |
| `tags` (list) | `save()` tag sync **only** | `node_tags` |
| `source_type` (str) | `save()`; migration at :204 | `node_sources.source_type` |
| `pinned_sha` (str) | `save()`; migration at :204 | `node_sources.pinned_sha` |
| `pinned_lines` (str) | `save()`; migration at :204 | `node_sources.pinned_lines` |

Anything else in the blob round-trips opaquely. Note the straddle: a "source" record is split across real columns (`source`, `source_url`, `source_hash`) and blob keys (`source_type`, `pinned_sha`, `pinned_lines`).

### `_init_schema()` migrations — readers, never writers

Lines 193 and 204 are extraction migrations into the normalized tables. Two consequences:

- **The blob keeps its keys after migration.** Migrated keys persist in `metadata_json` *and* in `node_tags`/`node_sources`; `save()` dual-writes both from the blob every time. That's a standing drift risk.
- **Migration asymmetry:** the `node_tags` migration (line 193) copies only `access_tags`, not `tags` — even though `save()` syncs both. On an in-place upgrade, legacy plain `tags` reach `node_tags` only after the next load+save cycle; until then, tag queries miss them.

### `api.py` — the audit dead-ends here

The grep for `metadata` in `api.py` returned **zero matches**, yet the tests prove the blob flows through the API (`TestJsonImportMeta::test_import_without_meta_is_safe` feeds a node dict with `"metadata": {}`). Zero literal occurrences means api.py never names the field — it must populate `Node.metadata` by indirection: `**`-unpacking, delegation to `Network.add_node` in `reasons/network.py`, or `import_into_network` in `reasons/import_beliefs.py` (which the test file imports). **Those files are the actual blob authors, and they're absent from the observations — the audit cannot be completed from what we have.**

There's also a parallel write path hiding in a `save()` comment: `add_tags()`/`add_source()` write directly to `node_tags`/`node_sources`, "bypassing the in-memory Network." `save()` therefore snapshots `ext_tags`/`ext_sources` before its DELETE cascade and restores them for surviving nodes. Practical consequence: **tags/sources created via the API/CLI may never appear in `metadata_json` at all** — they live only in the normalized tables. The "actual key set" depends on which path created the data: import path → blob + tables; direct-add path → tables only.

## What the CLI actually names

`reasons/report_belief.py` (`_build_structured_report`, `_format_data_for_prompt`) renders only `node_detail`/step/premise fields — `truth_value`, `text`, `source`, `node`, `reason`, `antecedents`, `label`, `outlist`, `id`, `filename`, `section`. **Not one is a `metadata_json` key.** The CLI grep for `metadata` also returned zero matches, so no CLI command in the observations names blob keys directly.

Two loose threads worth chasing: `load()` skips `next_nogood_id` when copying `network_meta` into `Network.meta`, directly under a comment claiming "persisted counter takes priority" — a comment/code mismatch. And `reasons_lib/storage.py` is a pure `from reasons.storage import *` re-export, so the writer set is defined solely in `reasons/storage.py`, though caller-greps must cover both package roots.

## Verdict

Established: (1) one write site at `save()` line 270, pure passthrough; (2) five interpreted keys; (3) migrations are read-only and don't prune; (4) network-meta keys are disjoint from the blob and are what export output names. **Missing to finish the audit:** `reasons/network.py`, the real `reasons/api.py`, `reasons/import_beliefs.py`, the CLI node-rendering command, and manual verification of the two zero-match greps.

## Topics to Explore

- [file] `reasons/network.py` — Where `Node.metadata` is born; `Node.__init__` and `Network.add_node` define default keys and are the upstream authors that storage merely persists.
- [file] `reasons/api.py` — Resolve the zero-match grep anomaly: find how `add_node`/`import_json`/`export_network` move the blob without ever naming it (kwargs passthrough vs. delegation).
- [file] `reasons/import_beliefs.py` — `import_into_network` builds Node objects from markdown/JSON and is the likely author of `tags`, `source_type`, and `pinned_*` keys in the blob.
- [function] `reasons/storage.py:save` — The `ext_tags`/`ext_sources` snapshot-and-restore dance; understand why direct-write tags bypass the blob and who actually owns tag data.
- [general] `blob-table-drift` — The dual representation: `access_tags`/`source_type`/`pinned_*` live in both `metadata_json` and the normalized tables; trace what keeps them consistent.

## Beliefs

- `save-is-sole-metadata-json-writer` — `Storage.save()` (INSERT column list at `reasons/storage.py:270`) is the only code in the storage layer that writes `metadata_json`, and it writes `json.dumps(node.metadata)` verbatim with no key construction or validation.
- `metadata-json-has-five-interpreted-keys` — `access_tags`, `tags`, `source_type`, `pinned_sha`, and `pinned_lines` are the complete set of `metadata_json` keys interpreted by storage.py; every other key round-trips opaquely through save()/load().
- `init-migrations-never-write-or-prune-the-blob` — The `_init_schema()` migrations at lines 193 and 204 only read the blob to populate `node_tags`/`node_sources`; migrated keys remain in `metadata_json`, creating a dual representation.
- `plain-tags-bypass-init-migration` — The `node_tags` migration copies only `access_tags` from legacy blobs, so plain `tags` reach the `node_tags` table only after the next load+save cycle.
- `network-meta-is-disjoint-from-node-blob` — The keys named in exports and frontmatter (`schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator` from `build_meta()`) live in `network_meta`, never in per-node `metadata_json`.
