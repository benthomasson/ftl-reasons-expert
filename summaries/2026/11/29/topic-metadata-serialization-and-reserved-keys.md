---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Investigate how keys like `_retracted`, `access_tags`, and other metadata fields are treated by export, storage, and access control.

## How metadata fields are treated by export, storage, and access control

There are **two different "metadata" concepts** in this codebase, and conflating them is the main source of confusion:

1. **Network-level metadata** built by `reasons/metadata.py:build_meta` (`schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`). Used only by exporters and the DB init path.
2. **Per-node metadata** — a free-form dict stored on `node.metadata` (and serialized as `metadata_json` / `metadata JSONB`). This is where `_retracted`, `access_tags`, `stale_reason`, `retract_reason`, `beliefs_type`, `defeats_node`, `duplicate_of`, `superseded_by`, etc. live.

Below is a per-key breakdown.

### `_retracted` — internal retraction state, not an export field

`_retracted` is a boolean flag set on `node.metadata` that marks a belief as retracted/OUT. It shows up in three places:

**Set/cleared by mutation logic (`reasons/network.py`)**
- Lines 163, 169: `node.metadata["_retracted"] = True` when a node is retracted.
- Line 194: `node.metadata.pop("_retracted", None)` when re-asserted to IN.
- Line 915: `if node.justifications and not node.metadata.get("_retracted")` — propagation skips justifications that are "legalized" by a retraction.
- Line 946: `if dep.metadata.get("_retracted")` — dependents of retracted nodes are treated accordingly.

**Set/cleared by import (`reasons/import_agent.py`)**
- Lines 311, 411–412, 467, 478, 498–499: imported nodes that were OUT/STALE in the source get `_retracted=True`.
- Lines 425–426, 485: `_retracted` is cleared when the remote flip is to `IN`.
- Comments at 402–404, 464–466, 537, 578 document the intent: `_retracted` is the durable "why is this OUT?" marker used during `_propagate()` and re-import.

**Mirrored in PostgreSQL (`reasons/pg.py`)**
- Lines 373 (set), 421 (clear), 1618 (propagation check), 2106 (bulk set) — same semantics as the SQLite/in-memory backend.

**Export treatment:** `_retracted` is *not* emitted by either exporter. `reasons/export_markdown.py:63–68` derives the exported `STALE` label from `truth_value == "OUT"` **plus** `stale_reason`/`retract_reason`; `export_card.py` only counts `IN` vs `OUT` via `n.truth_value`. So the flag is an **internal representation of an already-public status**, and the public face is `truth_value` + reason fields.

**Storage treatment:** In SQLite it lives inside `metadata_json` only. Note that `storage.py`'s `nodes` table *also* has a separate `retracted_at TEXT` column (schema near line 40) — that is a timestamp, not the boolean flag, and migration code adds both. Postgres has an analogous `retracted_at TIMESTAMPTZ` column (`pg.py` schema, lines ~30) plus the JSONB `metadata` field, again separate.

### `access_tags` — provenance tags that fan out through justifications

`access_tags` is a list of strings stored on `node.metadata["access_tags"]`. It's maintained two ways:

**In-memory inheritance (`reasons/network.py`)**
- `_inherit_access_tags` (lines 204–216): merges the node's explicit tags with tags from every justification antecedent (`self.nodes[ant_id].metadata.get("access_tags", [])`) and writes back a `sorted` list.
- `_propagate_access_tags` (lines 218–234): after a change, walks dependents and re-runs `_inherit_access_tags`; if the tag list changed, recurses.
- `trace_access_tags` (lines 236–253): returns the union of `access_tags` across every node in a dependency subgraph (not just premises).
- Called from `add_node` (line 520) and `add_justification` (line 521).

**Storage — two representations**
- **SQLite:** original JSON key lives in `metadata_json`. On first schema upgrade, `reasons/storage.py` `_init_schema` migrates them into a dedicated `node_tags` table, prefixing each tag with `access:` (`INSERT OR IGNORE INTO node_tags (node_id, tag) VALUES (?, ?)`, `(nid, f"access:{t}")`). The `node_tags`/`idx_node_tags_tag` schema is defined in `SCHEMA`.
- **Postgres:** stays in the JSONB `metadata` column; filtering uses JSONB containment. `reasons/pg.py:1202–1205` builds a visibility predicate like:
  ```
  n.metadata->'access_tags' IS NULL
    OR n.metadata->'access_tags' = 'null'::jsonb
    OR jsonb_array_length(n.metadata->'access_tags') = 0
    OR n.metadata->'access_tags' <@ %s::jsonb
  ```
  The final `<@` operator is **subset** — the node's tags must be contained in the caller's visible set, so a multi-tag node requires *all* tags (matches the test `test_list_nodes_multi_tag_requires_all`).

**Access-control treatment (`reasons/api.py`, exercised in `tests/test_access_tags.py`)**
- `api.list_nodes(visible_to=...)`, `api.show_node` (raises `PermissionError`), `api.lookup`, `api.search`, and neighbor expansion all accept `visible_to`.
- Semantics (from tests): untagged nodes are always visible; tag matching is **all-of** not any-of.
- `reasons/pg.py:trace_access_tags` (lines 2142–2164) is the Postgres-specific equivalent of `Network.trace_access_tags`, recursing through the dependency chain via `_trace_access_tags_recursive`.

### Other per-node metadata fields that export *does* consume

`reasons/export_markdown.py` reads several metadata keys that never appear in `metadata.py`:
- `stale_reason` / `retract_reason` → `STALE` status and `- Stale reason:` line (lines 66–68, 109–112).
- `beliefs_type` → `[DERIVED|OBSERVATION]` suffix, with a fallback to `DERIVED if node.justifications else OBSERVATION`.
- `defeats_node` + `defeater_type` + `defeat_reason_type` → `- Defeated by: <id> (<type>, <reason_type>)` (lines 96–108).
- `duplicate_of`, `superseded_by`, `accepted_pr` → labelled lines.
- `source_type`, `source_hash` — note these are lifted to dedicated columns (`source_hash`) *and* remain in metadata.

`export_card.py` deliberately **ignores all per-node metadata** — it only aggregates counts off `truth_value`, `justifications`, and `nogoods`, and writes network-level fields from `build_meta`.

### Asymmetries worth flagging

- **SQLite normalizes `access_tags` into `node_tags` but does not obviously read from it for filtering** — the migration exists, but the visible query path shown in `pg.py:1202–1205` is JSONB-based, and the SQLite side isn't in the observations. Whether `node_tags` is used at query time (or only for indexing/reporting) is an open question.
- **`_retracted` and `retracted_at` are different things**: the former is a boolean gate that affects propagation; the latter is a timestamp column used for auditing. They're kept in sync by convention, not by a trigger.
- **Exporters do not take `visible_to`** — `export_markdown(network, repos)` and `export_card(network, ...)` operate on the whole `Network`. Access control is enforced at the API/query layer only, so an export built from a fully-loaded `Network` will include tagged nodes regardless of the caller's tags.
- **`build_meta` is network-level only** and never inspects `node.metadata` — any per-node field you want in the export must be added explicitly in the exporter.

## Topics to Explore
- [file] `reasons/storage.py` — Confirm whether `list_nodes` / `show_node` filter using `metadata_json` JSON parsing or the normalized `node_tags` table (and what `access:` prefix is used for at query time).
- [function] `reasons/network.py:_inherit_access_tags` — Read the full merge and propagation logic, especially how `_propagate_access_tags` handles removals when an antecedent's tags shrink.
- [function] `reasons/pg.py:trace_access_tags` — See how the Postgres version computes the dependency-chain union and whether it respects `visible_to`.
- [general] `retracted-vs-retracted-at` — Reconcile the boolean `_retracted` metadata flag with the `retracted_at` timestamp column; find who writes the timestamp and whether they can drift.
- [general] `json-export-roundtrip` — Locate the JSON export/import path (e.g. `reasons/import_agent.py` + any `export_json`) to verify `_retracted` and `access_tags` survive a full round-trip.

## Beliefs
- `access-tags-inherit-through-sl-antecedents` — A derived node's `access_tags` is the sorted union of its own explicit tags and the tags of every antecedent in its justifications, maintained by `_inherit_access_tags`.
- `multi-tag-access-requires-all` — The Postgres filter uses JSONB `<@` (subset), so a node tagged `["finance","hr"]` is visible only when both tags are in `visible_to`; this is asserted by `test_list_nodes_multi_tag_requires_all`.
- `retracted-flag-gates-propagation` — `network.py:915` and `:946` (and the PG equivalents at `pg.py:1618`) short-circuit propagation for justifications/antecedents where `metadata["_retracted"]` is truthy.
- `export-markdown-does-not-emit-retracted-or-access-tags` — `export_markdown.py` derives `STALE` from `stale_reason`/`retract_reason` and never reads `_retracted` or `access_tags`; `export_card.py` only aggregates `truth_value`.
- `sqlite-migrates-access-tags-to-node-tags` — `Storage._init_schema` copies each `metadata["access_tags"]` entry into `node_tags` as `access:<tag>` during the first schema upgrade.
- `build-meta-is-network-level-only` — `reasons/metadata.py:build_meta` produces only network-level fields and is used exclusively by `export_markdown.py` and `export_card.py`; per-node metadata is never routed through it.
