---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Need the exact node-data shape required to build a valid shared fixture.

# Node-Data Shape for a Shared Fixture

## Short answer

The codebase implies a **node-data dict** is the per-node entry in the dict returned by `api.export_network()["nodes"]` (and, in `derive.py`, the `derived` mapping uses the same shape). A shared fixture that builds these dicts must include, at minimum, the keys that every consumer reads.

## Where the shape is consumed

The observations show the same "node data" contract read from several places:

- `reasons/derive.py:124-126`
  ```python
  node_data = derived[node_id]
  all_justifications = node_data.get("justifications", [])
  si = node_data.get("supporting_justification")
  ```
- `reasons/cli.py:2672-2673`
  ```python
  node_data = api.export_network(db_path=args.db)["nodes"].get(r["id"], {})
  if node_data.get("truth_value") == "OUT":
  ```
- `tests/test_api.py:1232-1234`
  ```python
  node_data = result["nodes"]["ts-f"]
  assert "created_at" in node_data
  assert node_data["created_at"] != ""
  ```
- `reasons/contradictions.py:128`, `reasons/repair_premises.py:134`, `reasons/review.py:221`, `reasons/review_justifications.py:117`, `reasons/review_premises.py:134` all document the input as *"Dict of node_id -> node data from export_network()"*. That docstring tells you the shape is the export shape — not an ad-hoc dict.

## Correlation with the persistence layer

Two sources constrain the exact fields:

1. **SQLite node row** — `reasons/storage.py:25-39` (`CREATE TABLE nodes`) and `Storage.save` at `reasons/storage.py:252-274` write these columns:
   `id, text, truth_value, supporting_justification, source, source_url, source_hash, text_hash, date, metadata_json, created_at, updated_at, reviewed_at, verified_at, retracted_at`.

2. **`Node` object** — `reasons/__init__.py:27` defines `class Node`; `Storage.load` (around line 430 of `storage.py`) reconstructs the same fields, with `metadata=json.loads(meta_json)`. So when exported, `metadata_json` becomes a dict (typically `{"access_tags": [...], "tags": [...], "source_type": ..., "pinned_sha": ..., "pinned_lines": ...}`, per the migration loops in `_init_schema`).

3. **Justification shape** — from `Storage.save` (`storage.py:277-282`) and `Storage.load`, each justification dict carries:
   `type`, `antecedents` (list, from JSON), `outlist` (list, from JSON), `label`, `content_hash`.

4. **PgApi side** — `reasons/pg.py:215` (`add_node(self, node_id, text, sl="", cp="", unless="", label="", ...)`) and the `rms_nodes` schema at `reasons/pg.py:23` show the PG backend stores the same node-level attributes, so the exported dict shape is backend-agnostic.

## Minimal valid node-data dict

Combining the required keys (what consumers read) with the full SQLite row shape:

```json
{
  "id": "ts-f",
  "text": "Some claim text",
  "truth_value": "IN",

  "justifications": [
    {
      "type": "premise",
      "antecedents": [],
      "outlist": [],
      "label": "",
      "content_hash": ""
    }
  ],
  "supporting_justification": null,

  "source": "",
  "source_url": "",
  "source_hash": "",
  "text_hash": "",
  "date": "",
  "metadata": {},
  "created_at": "2024-01-01T00:00:00+00:00",
  "updated_at": "",
  "reviewed_at": "",
  "verified_at": "",
  "retracted_at": ""
}
```

**Strictly-required keys** (every consumer that reads a node-data dict touches at least one):

| Key | Evidence |
|---|---|
| `justifications` | `derive.py:125` uses `.get("justifications", [])` |
| `supporting_justification` | `derive.py:126` uses `.get("supporting_justification")` (int index into `justifications`, or `null`) |
| `truth_value` | `cli.py:2673` compares against `"OUT"` |
| `created_at` (non-empty) | `test_api.py:1233-1234` |

**Shape/type notes:**
- `supporting_justification` is an `INTEGER` column in `storage.py:29`, so treat it as an **index into `justifications`** or `None` — not as a nested object.
- `created_at` must be a **non-empty string** (ISO timestamp is what `Storage._init_schema` writes via `datetime.now(timezone.utc).isoformat(timespec="seconds")`).
- `metadata` must be a `dict` (the on-disk column is `metadata_json`).
- `justifications[].antecedents` and `justifications[].outlist` must be **lists**.

## What is *not* derivable from these observations

To pin the shape with 100% confidence, the following are missing:

- The body of `api.export_network()` in `reasons/api.py` — it determines the *actual* key set (e.g., whether `text_hash` and the five `*_at` timestamps are included, and whether `metadata` is flattened).
- The definition of `class Node` in `reasons/__init__.py:27-…` — its `__init__`/`to_dict` (if any) is the canonical shape.
- The full signatures of `network.add_node` (`reasons/network.py:71`) and `api.add_node` (`reasons/api.py:277`) — these reveal which fields a fixture can let the library default rather than build by hand.

## Practical implication for the shared fixture

`tests/conftest.py` currently exposes only `pg_api` (lines 17-40). There is **no shared fixture that yields pre-built node-data dicts** — each test file (`test_derive.py:25`, `test_contradictions.py:262`, `test_repair_premises.py:171`, etc.) rolls its own. A shared factory should:

1. Accept overrides for the required keys (`truth_value`, `justifications`, `supporting_justification`, `created_at`).
2. Default `justifications` to `[]` and `supporting_justification` to `None` so the shape is valid even for empty nodes.
3. Default `created_at` to a non-empty ISO timestamp (to satisfy `test_api.py:1233-1234`).
4. Alternatively, delegate to `network.add_node(...)` / `api.add_node(...)` and then call `export_network()` so the shape is **produced** by the real code path rather than hand-copied.

## Topics to Explore

- [file] `reasons/api.py` — Read `export_network()` (around the site referenced by `cli.py:2672`) to confirm the exact serialized key set, including whether `text_hash` and all five `*_at` fields are emitted.
- [function] `reasons/__init__.py:Node` — The `Node` dataclass/class attributes are the authoritative source of the node-data shape.
- [function] `reasons/network.py:add_node` — Signature-driven alternative to hand-built dicts; a factory fixture can call this then `export_network()`.
- [function] `reasons/pg.py:add_node` — Shows the PG-backend argument names (`sl`, `cp`, `unless`, `label`) that map to justification-related fields.
- [general] `shared-fixture-factory-pattern` — Decide whether the fixture should yield raw dicts or a callable whose defaults come from the real `export_network()` contract.

## Beliefs

- `node-data-output-comes-from-export-network` — The canonical node-data dict is the per-node value of `api.export_network()["nodes"]`, as documented in the docstrings of `contradictions.py:128` and five other modules.
- `node-data-requires-justifications-and-supporting-justification` — `reasons/derive.py:125-126` reads `node_data["justifications"]` and `node_data["supporting_justification"]` from the same dict, so both keys must be present.
- `node-data-requires-truth-value` — `reasons/cli.py:2673` branches on `node_data.get("truth_value") == "OUT"`, so exported dicts must carry `truth_value`.
- `node-data-requires-nonempty-created-at` — `tests/test_api.py:1233-1234` asserts `"created_at" in node_data` and that the value is non-empty.
- `pg-api-fixture-isolates-tests-by-domain-id` — The `pg_api` fixture in `tests/conftest.py` creates a fresh `uuid.uuid4()` `domain_id`, calls `init_db()`, and deletes rows from all six `rms_*` tables on teardown, so any node-data fixture built on top of it is scoped per test.
