---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Find real nested `metadata` fields such as `example` to test key order, duplicate keys, and NaN behavior across both backends.

# Finding Real Nested `metadata` Fields for Cross-Backend Fidelity Tests

## What the task is actually asking

Before writing tests that verify how the two persistence backends — SQLite (via `reasons/api.py` + `reasons/storage.py`) and PostgreSQL (via `reasons/pg.py`) — serialize the per-node nested `metadata` dict, you want fixtures built from keys that actually occur in production, not invented ones. Three adversarial properties are under test:

1. **Key order** — does insertion order of nested metadata keys survive a write→read cycle?
2. **Duplicate keys** — what happens when the serialized JSON text contains the same key twice?
3. **NaN** — `float('nan')` serializes to the non-standard `NaN` token; which backend accepts it, which rejects it?

("Both backends" = SQLite vs. PostgreSQL, per the harness in `tests/conftest.py`. JSON export and markdown frontmatter are additional serialization surfaces the same data flows through.)

## The answer: `example` is the only real nested field

The grep for `"example"` found exactly one production write path into per-node `metadata`, mirrored across both backends:

| Location | Code | Role |
|---|---|---|
| `reasons/api.py:380` | `metadata["example"] = example` | SQLite-backed API write |
| `reasons/pg.py:223` | `metadata["example"] = example` | PostgreSQL `PgApi` write |
| `reasons/cli.py:59` | `example=getattr(args, "example", None)` | CLI input plumbing (optional) |
| `reasons/cli.py:573-574` | `.get("example")` then `.replace("\n", "\n  ")` | CLI display — assumes a string |
| `tests/test_example.py:36,42,49,62,69` | assertions | present when provided, absent otherwise |

Consequences for test design:

- Because both backends write `example` at mirrored sites, "set `example` on both backends, export from both, compare" is the natural parity smoke test.
- `example` is always a **string or absent** (it comes from a CLI arg, and the display path calls `.replace` on it). So NaN/order/duplicate cases can't be built through the CLI path alone — you need the raw-JSON import path (see below) plus synthetic sibling keys.
- Hidden hazard: `float('nan')` is *truthy*, so a NaN landing under `"example"` passes the `if node["metadata"].get("example"):` guard at `reasons/cli.py:573` and then crashes with `AttributeError` on `.replace` at line 574.

## Don't conflate the two "metadata" layers

The observations show two distinct things both called "metadata":

- **Network-level `meta`** — built by `build_meta()` from `reasons.metadata` (`schema_version`, `project_name`, `node_count`, `generator`, `created_at`, `updated_at`); stored in the SQLite `network_meta` table (`TestSqliteMeta` in `tests/test_metadata.py`) and PG `rms_network_meta`; rendered as markdown frontmatter.
- **Per-node nested `metadata`** — one of eight fields on each node record (`text`, `truth_value`, `justifications`, `source`, `source_url`, `source_hash`, `date`, `metadata`), as shown in the legacy-JSON fixture in `tests/test_metadata.py` (~lines 84–99, `TestJsonImportMeta.test_import_without_meta_is_safe`) and `tests/test_metadata_extended.py` (`test_import_json_without_meta_uses_defaults`).

The key order / duplicate / NaN tests target the **per-node** dict. Note that every existing metadata test only ever uses `"metadata": {}` — nothing currently populates or round-trips nested node metadata.

## What the greps prove about the three properties

The repo-wide grep for `NaN|allow_nan|sort_keys|duplicate` returned **zero matches**, which means:

- Nothing sets `sort_keys` → Python's `json.dumps` preserves dict insertion order, and `json.loads` preserves document order. Any key-order divergence can only come from the **storage layer** (a PG `jsonb` column reorders keys; PG `json` and SQLite TEXT do not).
- Nothing configures NaN handling → Python defaults apply: `json.dumps` emits bare `NaN` (`allow_nan=True`), and `json.loads` parses it back. PostgreSQL's JSON parser rejects the `NaN` token in both `json` and `jsonb` columns — so the same crafted import can succeed on SQLite and fail on PG. That divergence is exactly what the tests must characterize.
- **Duplicate keys are unreachable from existing fixtures**: every test builds its JSON via `json.dumps(dict_literal)` (e.g., `tests/test_metadata.py` ~line 100), and a Python dict physically cannot hold duplicate keys. Duplicates exist only in hand-written JSON text and collapse at `json.loads` (last one wins). To test them you must write literal JSON to a file and feed it through `api.import_json` — the injection pattern already proven by `TestJsonImportMeta` and `TestJsonRoundTripMeta`.

## The harness for "both backends"

`tests/conftest.py` defines the dual-backend setup: SQLite tests call `api.*` with a `db_path`; the `pg_api` fixture (~line 47) skips unless `DATABASE_URL` is set (`pg_available`, ~line 43), instantiates `PgApi(conninfo, domain_id=uuid4())`, and on teardown deletes the test's rows from `rms_nodes`, `rms_network_meta`, `rms_nogoods`, `rms_justifications`, and `rms_propagation_log`. A cross-backend test parametrizes over both APIs, injects identical crafted JSON via each backend's import, exports, and compares.

## Where the observations run out

1. **The storage representation of node metadata is unknown — this is the critical gap.** The greps labeled `grep_pg_backend_metadata_handling` and `grep_storage_backend_metadata_handling` (pattern `metadata`) returned 0 matches, yet `reasons/pg.py:223` literally contains the word `metadata`. Those searches were clearly scoped to something other than the full files, so they carry no information. The decisive facts — the SQLite column type for node payloads (TEXT + `json.dumps`?) and the PG column type (`json` vs. `jsonb`) — are not in evidence. All three properties hinge on those types.
2. **`reasons/api.py` around line 380 wasn't read** — we don't know whether `add_node` accepts arbitrary metadata dicts or only the `example` kwarg, which determines whether the API path can inject ordered/NaN dicts or only `import_json` can.
3. **Only the shim was read**: `reasons_lib/metadata.py` is a 3-line re-export of `reasons.metadata`; the real module (`build_meta`, `SCHEMA_VERSION`, `_get_generator`) is unseen. When grepping or reading, target `reasons/metadata.py`, not `reasons_lib/`.
4. **Both test files were truncated** (200 of 224 lines, 200 of 328). The extended file's docstring promises "Frontmatter edge cases (partial, malformed, single-quoted)" and "Metadata via CLI" tests in the unread tail — possibly adjacent to what you're about to write.
5. **Markdown round-trip fidelity of node metadata is untested**: `TestMarkdownRoundTrip.test_export_import_preserves_beliefs` only asserts `claims_imported == 2`, and no `"example"` matches appear in `reasons/export_markdown.py` or `reasons/import_beliefs.py`.
6. `tests/test_example.py` was only seen via grep — whether it exercises the PG backend at all is unknown.

## Topics to Explore

- [file] `reasons/pg.py` — Read the node write path around line 223 and the `init_db` DDL; whether `rms_nodes` stores metadata as `json` or `jsonb` single-handedly decides key-order, duplicate-key, and NaN behavior on the PG backend.
- [function] `reasons/api.py:import_json` — The only channel that ingests raw JSON text (where duplicate keys and `NaN` tokens can physically exist); confirm how node `metadata` flows from `json.loads` into storage.
- [file] `reasons/storage.py` — The SQLite backend's `load`/`save`; find where node metadata is serialized (e.g., `json.dumps` into a TEXT column) to predict order/duplicate/NaN fidelity on the SQLite side.
- [file] `tests/conftest.py` — The `pg_api` fixture (≈line 47) with `DATABASE_URL` gating and `domain_id`-scoped cleanup is the template for writing one test that runs against both backends.
- [general] `json-vs-jsonb-semantics` — PostgreSQL `jsonb` sorts and dedupes keys and rejects `NaN`; PG `json` preserves text but still rejects `NaN`; Python's `json` module allows `NaN` and resolves duplicate keys last-wins — this divergence matrix is what the new tests must pin down.

## Beliefs

- `example-key-is-written-by-both-backends` — Both the SQLite API (`reasons/api.py:380`) and the PostgreSQL API (`reasons/pg.py:223`) write the nested per-node metadata key `example` via the identical assignment `metadata["example"] = example`.
- `example-display-assumes-string-value` — `reasons/cli.py:573-574` guards on truthiness and calls `.replace()` on `node["metadata"]["example"]`, so any non-string value under that key (including NaN, which is truthy) crashes CLI display.
- `no-code-handles-nan-key-order-or-duplicates` — A repo-wide grep for `NaN|allow_nan|sort_keys|duplicate` returns zero matches, so serialization behavior is entirely Python `json` defaults plus raw column semantics.
- `duplicate-key-fixtures-require-raw-json-text` — Python dicts cannot hold duplicate keys, and every existing metadata fixture is built with `json.dumps(dict)`, so duplicate-key tests must hand-write JSON text and inject it through `api.import_json`.
- `node-metadata-is-distinct-from-network-meta` — Per-node `metadata` dicts (one of eight node fields in the JSON export shape) are a separate layer from network-level `meta` (`build_meta`; SQLite `network_meta` table; PG `rms_network_meta`).
