---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Verify the exact JSON keys before writing a parser; the repo has no prior art here.

# Verifying the JSON keys before writing a parser

## Short version

The premise "the repo has no prior art here" is **only half true**. There is no *generic* JSON-schema registry, docs, or `.schema.json` file anywhere in the observations — but there **is** an explicit, hand-written JSON parser that enumerates every key the RMS export format uses, and it's the single best source of truth to copy from: **`reasons/import_agent.py:_normalize_json`** (and its sibling `_normalize_nogoods_json`). The `tests/test_import_json.py` round-trip suite asserts on the same keys through `api.export_network` ↔ `api.import_json`, which is the canonical pair used by `reasons import-json`.

So the correct action is: **do not invent keys — read `_normalize_json` first, then cross-check against `test_import_json.py` assertions.** If you're parsing an *external* JSON format that isn't the RMS export, then yes, there is genuinely no prior art and you'll have to derive keys from a sample.

---

## Where the keys are actually defined

### 1. The node/justification parser — `reasons/import_agent.py:_normalize_json`

This function is the most explicit key list in the entire codebase:

```python
nodes = data.get("nodes", {})              # top-level key: "nodes", a dict
...
for nid, ndata in nodes.items():           # keyed by node id
    is_out = ndata.get("truth_value") == "OUT"
    meta   = dict(ndata.get("metadata", {}))
    # reads: "text", "source", "source_url", "source_hash", "date"
    for j in ndata.get("justifications", []):
        # reads: "type" (default "SL"), "antecedents", "outlist", "label"
        ...
```

That yields a verified schema:

| Level | Keys |
|---|---|
| Top-level | `nodes` (dict), `nogoods` (list) |
| Node | `text`, `truth_value` (`"IN"`/`"OUT"`), `source`, `source_url`, `source_hash`, `date`, `metadata` (dict), `justifications` (list) |
| Justification | `type` (default `"SL"`), `antecedents` (list), `outlist` (list), `label` |
| Nogood | `id`, `nodes` (list), `discovered`, `resolution` |

### 2. The nogood parser — `reasons/import_agent.py:_normalize_nogoods_json`

```python
for ng in data.get("nogoods", []):
    {"id": ng["id"], "nodes": ng.get("nodes", []),
     "discovered": ng.get("discovered", ""), "resolution": ng.get("resolution", "")}
```

Note the asymmetry: `id` is required (`ng["id"]` will `KeyError`), the others default to empty.

### 3. The round-trip contract — `tests/test_import_json.py`

These tests assert exact key access on the output of `api.export_network`/`api.show_node`, which is what `api.import_json` consumes:

- `test_round_trip_justifications` — asserts `node_b["justifications"][0]["antecedents"] == ["a"]` and `["label"] == "test"`.
- `test_round_trip_outlist` — asserts `node_x["justifications"][0]["outlist"] == ["y"]`.
- `test_round_trip_metadata` — asserts `"challenges" in node_a["metadata"]`.
- `test_round_trip_premises` — asserts `node_a["source"] == "repo/a.md"`.
- Import result keys: `result["nodes_imported"]`, `result["nogoods_imported"]`.

### 4. The downstream consumer — `reasons/mcp_server.py`

Lines like `json.dumps(api.show_node(node_id, ...), indent=2)` (around line 82) confirm the same `show_node` dict shape is serialized directly to JSON-RPC, so any parser you write should be able to consume `show_node` output too.

---

## What is *missing* — verify these before shipping the parser

1. **`api.export_network` body is not in the observations.** Tests imply the shape but the function that builds the top-level dict (does it include `meta`, `schema_version`, `nogoods` even when empty?) is cut off. Grep for it in `reasons/api.py`.
2. **`api.import_json` body is not in the observations.** This is the primary parser (`reasons import-json <file>` per `export_card.py`); `_normalize_json` in `import_agent.py` is a *parallel* consumer, not necessarily identical (it drops `source_url`→wait, it does read it; but it also does not surface `schema_version`).
3. **`_normalize_json` / `_import_nogoods` are truncated** — only the first 250 of 600 `import_agent.py` lines are shown, cutting off the middle of `_import_nogoods`. See the tail of `reasons/import_agent.py`.
4. **`storage_json_usage` returned `total_count: 0`** with pattern `json|dict|serialize|deserialize`, yet the same repo clearly uses all of those. That observation is almost certainly a scoped/mis-rooted search — do not treat "no serialization hits" as evidence there is no schema. Re-run the search at the repo root.
5. **Is `schema_version` in the JSON envelope?** `reasons/export_card.py` (lines 83–89 of its frontmatter block) writes `schema_version`, `generator`, and stats via `build_meta(...)`, but only into *markdown* frontmatter. `build_meta` returning `schema_version` does **not** prove `export_network` embeds it in JSON. Confirm in `build_meta` and `api.export_network`.

Bottom line: you have enough to write a parser against the RMS export contract confidently (the `_normalize_json` table above is the contract). You do **not** have enough to claim arbitrary external JSON support — that requires a sample of the external payload.

---

## Topics to Explore

- [function] `reasons/api.py:export_network` — The producer side of the round-trip; confirms the exact top-level envelope (`nodes`, `nogoods`, and whether `meta`/`schema_version` are included).
- [function] `reasons/api.py:import_json` — The primary `reasons import-json` parser; the authoritative counterpart to `_normalize_json` and what your new parser most likely needs to mirror or replace.
- [function] `reasons/import_agent.py:_normalize_json` — The most explicit key list in the codebase; use it as the reference schema before writing any new JSON reader.
- [file] `reasons/storage.py` — Defines `Storage` and `PROPOSALS_SCHEMA`; shows the DB layer that `export_network`/`import_json` serialize from/to (`save`/`load`).
- [general] `schema-versioning` — Whether `build_meta`'s `schema_version`/`generator` fields (referenced in `reasons/export_card.py`) are embedded in JSON exports, which would govern parser compatibility rules.

## Beliefs

- `node-json-has-eight-keys` — `_normalize_json` reads exactly `text`, `truth_value`, `source`, `source_url`, `source_hash`, `date`, `metadata`, and `justifications` from each node.
- `justification-json-has-four-keys` — `_normalize_json` reads `type` (default `"SL"`), `antecedents`, `outlist`, and `label` from each justification object.
- `nogood-json-has-four-keys` — `_normalize_nogoods_json` requires `id` and defaults `nodes`/`discovered`/`resolution` to empty values.
- `nodes-is-a-dict-not-a-list` — `_normalize_json` calls `data.get("nodes", {}).items()`, so `nodes` must be a JSON object keyed by node id, not an array.
- `export-import-roundtrip-is-tested-with-exact-key-assertions` — `tests/test_import_json.py` asserts the same keys against `api.export_network`/`api.import_json`, making it a second source of truth after `_normalize_json`.
- `storage-json-usage-search-is-unreliable` — The `storage_json_usage` grep returned `total_count: 0` despite `json.loads`/`json.dumps` and `Storage` being present, so "no prior art" cannot be inferred from that search.
