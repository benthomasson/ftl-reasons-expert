---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Locate the JSON export/import path (e.g. `reasons/import_agent.py` + any `export_json`) to verify `_retracted` and `access_tags` survive a full round-trip.

# Locating the JSON Export/Import Round-Trip Path

## The path is not `reasons/import_agent.py`

`reasons/import_agent.py` is a **markdown/JSON → agent-namespaced network ingestion** path, not the export/import fidelity path. It reads from an external beliefs file, prefixes node IDs (`agent:belief-id`), creates `active`/`inactive` premise nodes, and sets `_retracted` **from truth-value state**, not from a preserved metadata flag (see `import_agent.py:411-498`, where `_retracted` is set/cleared based on `truth_value` evaluation, and `import_agent.py:166-198` where `_normalize_json` reads `metadata` verbatim but doesn't treat `_retracted` as authoritative).

The actual round-trip is:

1. **Export:** `api.export_network(db_path=...)` → returns a dict (containing `"nodes"`, `"nogoods"`, etc.).
2. **Import:** `api.import_json(json_file, db_path=...)`.

Both are exercised in `tests/test_import_json.py` (whole file), e.g. `test_round_trip_retracted_state:99-118` and `test_round_trip_metadata:140-158`.

The `export_json` grep match in `tests/test_cli.py:443` (`test_export_json`) indicates a CLI wrapper exists, but the underlying function name in `reasons/api.py` is `export_network` (not `export_json`), which is why that pattern only hit a test.

## What actually proves `_retracted` and `access_tags` survive

### `_retracted`

- `reasons/network.py:163,169` — `retract`/`assert` set `node.metadata["_retracted"] = True`.
- `reasons/network.py:194` — `assert` clears it via `node.metadata.pop("_retracted", None)`.
- `reasons/network.py:915,946` — truth evaluation honors `_retracted` when deciding justification satisfaction.
- `tests/test_import_json.py:99-118` — `test_round_trip_retracted_state` retracts `a`, exports, imports into a fresh DB, and asserts `a` and `b` are `OUT`; then `assert_node("a")` is called and `b` becomes `IN`. This is the *only* test that explicitly exercises `_retracted` across `export_network` + `import_json`.

**Caveat:** this test asserts `truth_value`, not the literal `metadata["_retracted"]` key. If the serializer were to drop the metadata key but the imported `a` re-evaluates to `OUT` for another reason (e.g., an OUT justification), the test would still pass. So the coverage is *behavioral*, not *structural*. The implementation that would confirm structural preservation is **not in the observations**.

### `access_tags`

- `reasons/network.py:136,204-253,520-521` — tags are inherited from antecedents and propagated to dependents on every `add_node`.
- `reasons/pg.py:220-221` — `add_node` folds the `access_tags` kwarg into `metadata["access_tags"]`.
- `tests/test_access_tags.py:140-148` — `test_tags_persist_through_storage` verifies tags survive **SQLite storage** (`api.add_node` → `api.show_node`).
- **There is no JSON round-trip test for `access_tags`** in `tests/test_import_json.py`.

Given `test_round_trip_metadata:140-158` proves generic `metadata` keys (e.g. `challenges`) survive export/import via `import_agent`-style copying, it is *very likely* `access_tags` survives too—because it's just a `metadata` entry—but this is inferred, not directly tested.

## What's missing from the observations

To fully verify both keys survive, we still need:

- `reasons/api.py` — the bodies of `export_network` and `import_json` (whether they serialize `node.metadata` verbatim or filter keys).
- `reasons/storage.py` — the `to_dict`/`from_dict` (or `load`/`save`) used by `export_network`, which determines whether `_retracted` is emitted as a metadata field or reconstructed from `truth_value`.
- `reasons/cli.py` around line 443 — the `export_json` CLI command's wiring.
- `reasons/network.py:150-200` — exact function names around the retract/assert `_retracted` mutations.

## Topics to Explore

- [function] `reasons/api.py:export_network` — Confirms whether the serializer emits `node.metadata` wholesale (including `_retracted` and `access_tags`) or normalizes it.
- [function] `reasons/api.py:import_json` — Determines whether import rebuilds nodes via `add_node` (which would re-run `_inherit_access_tags` at `network.py:520-521`) or assigns state directly.
- [file] `reasons/storage.py` — Likely holds the node-to-dict serialization used by `export_network`; this is where round-trip fidelity is actually decided.
- [function] `reasons/network.py:retract` / `reasons/network.py:assert` — Where `_retracted` is set/popped in-memory; needed to know if it's a metadata key or a derived truth-value that the serializer would need to preserve.
- [general] `json-roundtrip-access-tags-test-missing` — There is no test in `tests/test_import_json.py` asserting `access_tags` survive `export_network` → `import_json`; adding one closes the gap noted above.

## Beliefs

- `retraction-state-is-metadata-key` — `_retracted` is stored as `node.metadata["_retracted"] = True` (set at `network.py:163,169`, cleared via `.pop` at `network.py:194`), not as a separate node attribute.
- `access-tags-are-metadata-key` — `access_tags` lives in `node.metadata["access_tags"]` (written at `network.py:216`, `pg.py:221`), so any serializer that copies `metadata` verbatim preserves them.
- `export-network-is-the-json-exporter` — The exported JSON function called in round-trip tests is `api.export_network`, not `export_json`; the only `export_json` match is the CLI test name at `tests/test_cli.py:443`.
- `import-json-round-trip-tests-cover-retracted-via-truth-value` — `tests/test_import_json.py:99-118` (`test_round_trip_retracted_state`) verifies retracted state via `truth_value == "OUT"` after import, not by asserting `metadata["_retracted"]` directly.
- `access-tags-have-no-json-roundtrip-test` — `tests/test_access_tags.py:140-148` covers SQLite persistence only; no test in `tests/test_import_json.py` asserts `access_tags` survive `export_network` → `import_json`.
