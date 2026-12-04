---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Identify top-level keys, units, currencies, aggregation granularity, and versioning, since this defines the actual data contract.

# Data Contract Analysis: `ftl-reasons` Belief Network

## Top-Level Keys

The data contract lives in `reasons/metadata.py`, which the module docstring explicitly calls the "single source of truth for field names" (`metadata.py:1-4`). `build_meta()` (`reasons/metadata.py:build_meta`) returns the canonical metadata dict:

| Key | Type | Source |
|---|---|---|
| `schema_version` | str | `SCHEMA_VERSION` constant (`metadata.py:11`) |
| `project_name` | str | caller-supplied |
| `created_at` | ISO 8601 str | preserved if set, else `now` |
| `updated_at` | ISO 8601 str | always `now` |
| `node_count` | int | caller-supplied total |
| `generator` | str | `ftl-reasons/<pkg-version>` from `importlib.metadata` (`metadata.py:_get_generator`) |

**Minimum required subset.** Import paths validate only these three keys: `("schema_version", "project_name", "created_at")` at `reasons/import_beliefs.py:183`, `reasons/pg.py:2250`, `reasons/pg.py:2398`, and `reasons/api.py:2199`. So `updated_at`, `node_count`, and `generator` are non-critical enrichments — safe to drop for a minimal payload.

**Where it appears as a top-level envelope:**
- **JSON export**: tests read `data["meta"]["schema_version"]` (`tests/test_metadata.py:43`, `tests/test_metadata_extended.py:108`), confirming the export is `{ "meta": {...}, "nodes": [...] , ... }` and `meta` is the metadata dict above.
- **SQLite**: the same fields are flattened into `network_meta(key, value)` rows (`reasons/storage.py:195`, `reasons/storage.py:326`).
- **HuggingFace EEM card (YAML frontmatter)**: a superset — `schema_version`, `type: eem`, `project_name`, `domain`, `license`, `base_network`, `source_repos`, plus network-level counters `beliefs_total`, `beliefs_in`, `beliefs_out`, `premises`, `derived`, `nogoods`, `generator` (`reasons/export_card.py:66-89`).
- **In-memory**: `Network.meta: dict[str, str]` (`reasons/network.py:25`).
- **MIND service push payload** is *not* the full envelope — it is `{node_id, text, sl?, source?}` (`reasons/mind_service.py:push_belief`).

## Units and Currencies

**There are no currency or physical-unit fields in this contract.** The search pattern for `currency|unit` matched only incidental prose (e.g. "more specific/detailed version" at `reasons/ask.py:303`), not actual schema fields. This is a Truth Maintenance System (`README.md:1-2`) — beliefs are boolean truth values (`IN`/`OUT`), not quantities.

What fills the "units" role:

- **Timestamps**: ISO 8601, UTC, second precision — enforced by `datetime.now(timezone.utc).isoformat(timespec="seconds")` (`reasons/metadata.py:build_meta`). Do not assume sub-second precision.
- **Counts**: `node_count`, `beliefs_*`, `premises`, `derived`, `nogoods` are all plain integer counts of nodes (`reasons/export_card.py:33-37`), not weighted aggregates.
- **Token budget**: the `compact --budget N` command (README) is measured in *tokens*, not bytes or nodes.
- **Truth value**: only `IN`/`OUT`, defined in the SQLite `nodes.truth_value` column default `'IN'` (`reasons/storage.py:20`).

## Aggregation Granularity

Two distinct granularities exist, and they must not be conflated:

1. **Per-node detail** — the `nodes` table (`reasons/storage.py:15-32`): one row per belief with `text`, `truth_value`, `supporting_justification`, `source`, `source_url`, hashes, timestamps, `metadata_json`. Justifications are a separate child table keyed by `node_id` (`storage.py:34-42`).
2. **Whole-network snapshot** — everything in `build_meta` and the EEM frontmatter counters. These are computed once per export over the entire network (`reasons/export_card.py:33-37`) and are *not* per-project or per-tag bucket sums.

There is **no sub-network / per-domain aggregation** in the contract — the `domain` list in the EEM card (`reasons/export_card.py:74-79`) is a label, not an aggregation key. If you need per-domain rollups you must compute them yourself from `nodes.metadata_json`.

Also note: `export_markdown.py:25` and `export_card.py:68` emit the same `schema_version` string in a different serialization (YAML/markdown frontmatter). The metadata dict is the invariant; the wrap?ing format is a view.

## Versioning

- **One constant**: `SCHEMA_VERSION = "1.0"` (`reasons/metadata.py:11`), re-imported everywhere (`reasons/pg.py:129`, `reasons/storage.py:13`).
- **Assertions in tests lock it to the literal `"1.0"`** (`tests/test_metadata.py:19`, `tests/test_metadata_extended.py:51`) — bumping the schema version is a coordinated change across storage, PG, export, and tests.
- **Writes**: SQLite `network_meta` on fresh DB init (`reasons/storage.py:195`), PG equivalent (`reasons/pg.py:151`), plus a defensive `meta.setdefault("schema_version", SCHEMA_VERSION)` at `reasons/storage.py:326` for legacy rows that lack the key.
- **Reads/validation**: `reasons/import_beliefs.py:183`, `reasons/pg.py:2250`, `reasons/pg.py:2398`, `reasons/api.py:2199` all check the key is present — but the observations show **no comparison against `SCHEMA_VERSION`**, so an older `"0.9"` payload would pass the presence check. That is a real gap in the version contract.
- **Separate package version**: `generator` (`ftl-reasons/0.40.0`-style) is the *library* version, distinct from `schema_version`. Do not infer schema compatibility from the generator string.

## What's Missing

- The full structure of the JSON `nodes` array (and whether `justifications`/`nogoods` are top-level or nested) is not shown in the observations. I can only confirm `data["meta"]` from tests.
- No explicit migration logic between schema versions beyond column-addition in `Storage._init_schema` (`reasons/storage.py:135-190`) — but no `schema_version` gating of those migrations.
- No currency/unit fields exist, so nothing further to inventory.

---

## Topics to Explore

- [function] `reasons/api.py:export` — Find the actual export builder to confirm the complete top-level JSON shape (`meta`, `nodes`, `nogoods`, etc.) not visible in these snippets.
- [file] `reasons/pg.py` — Compare PostgreSQL `network_meta` writes (`pg.py:151`, `pg.py:2250`) with SQLite to confirm the two backends enforce the same contract.
- [function] `reasons/storage.py:_init_schema` — The migration path (`storage.py:135-190`) shows how columns were added over time; check whether it consults `schema_version` to gate migrations (it appears not to).
- [file] `tests/test_metadata.py` — The test suite pins down the exact expected shape of `meta`, YAML frontmatter, and SQLite rows; useful as an executable spec.
- [general] `schema-version-enforcement` — Investigate whether any import path actually *rejects* mismatched `schema_version` values, since all observed checks only test presence.

## Beliefs

- `build-meta-is-single-source-of-truth` — `reasons/metadata.py:build_meta` is the only function that constructs the canonical `schema_version/project_name/created_at/updated_at/node_count/generator` dict used by JSON, markdown, card, SQLite, and PG exports.
- `schema-version-is-pinned-to-1-0` — `SCHEMA_VERSION` is the literal `"1.0"` and is asserted by both `tests/test_metadata.py:19` and `tests/test_metadata_extended.py:51`.
- `import-validation-requires-three-keys` — Import and PG/api loaders require exactly `schema_version`, `project_name`, and `created_at` (`import_beliefs.py:183`, `pg.py:2250`, `pg.py:2398`, `api.py:2199`); the other meta fields are optional.
- `timestamps-are-utc-second-precision` — All `created_at`/`updated_at` values are ISO 8601 UTC strings truncated to seconds via `isoformat(timespec="seconds")` in `metadata.py:build_meta`.
- `no-currency-or-unit-fields` — The contract has no monetary or physical-unit fields; the only quantitative fields are integer node counts and a token budget used by `reasons compact`.
- `meta-version-check-is-presence-only` — No observed import path compares `schema_version` against `SCHEMA_VERSION`, so mismatched versions are accepted as long as the key exists.
