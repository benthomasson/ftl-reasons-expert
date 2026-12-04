---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: test_round_trip_metadata in tests/test_import_json.py

## Purpose

`test_round_trip_metadata` is a pytest test method in `TestImportJson`. It verifies that node metadata survives a full JSON round trip:

`source DB -> api.export_network() -> JSON file -> api.import_json() -> destination DB`

Specifically, it ensures that after adding a node, challenging it, and defending it, the exported/imported node still has a `"challenges"` key in its `metadata` dictionary and remains truth-valued `"IN"`.

This exists as a regression test for metadata loss during export/import.

## Contract

### Preconditions

- `tmp_path` is provided by pytest and points to a writable per-test temporary directory.
- `reasons.api` is importable and exposes:
  - `init_db`
  - `add_node`
  - `challenge`
  - `defend`
  - `export_network`
  - `import_json`
  - `show_node`
- The source database can be initialized and mutated.
- Node `"a"` exists before `api.challenge("a", ...)` and `api.defend("a", ...)` are called.
- `api.export_network()` returns a JSON-serializable object.
- `api.import_json()` can read the written JSON file and populate a fresh destination database.
- `api.show_node("a", ...)` returns a dictionary containing at least:
  - `"metadata"`
  - `"truth_value"`

### Postconditions

If the test passes:

- The destination database contains node `"a"`.
- `node_a["metadata"]` contains the key `"challenges"`.
- `node_a["truth_value"] == "IN"`.

### Invariants

- The source and destination databases are separate files.
- The destination database is freshly initialized before import.
- The JSON file is an intermediate artifact under `tmp_path`.
- The test does not verify full metadata equality, challenge contents, defense contents, source metadata, or import counts.

A key nuance: `assert "challenges" in node_a["metadata"]` only checks for key presence. It would pass even if the challenge list/value were empty, as long as the key exists.

## Parameters

- `self`: The pytest test instance. Required because this is a method inside `TestImportJson`.
- `tmp_path`: A `pathlib.Path` fixture supplied by pytest. It provides a unique temporary directory per test invocation.

The test converts paths to strings:

```python
db1 = str(tmp_path / "src.db")
db2 = str(tmp_path / "dst.db")
json_file = str(tmp_path / "export.json")
```

Edge cases handled implicitly:

- Isolation between test runs is provided by pytest’s `tmp_path`.
- File names are fixed within the temporary directory, so no collision with other tests is expected.
- `Path.write_text()` is called without an explicit encoding, so the platform default encoding is used.

## Return Value

`test_round_trip_metadata` returns `None` implicitly.

It reports success/failure through assertions:

- `AssertionError` if `"challenges"` is missing from `node_a["metadata"]`.
- `AssertionError` if `node_a["truth_value"] != "IN"`.

Any exception raised by the API calls also fails the test. The caller is pytest, not application code.

## Algorithm

1. Build paths inside `tmp_path`:
   - `src.db`
   - `dst.db`
   - `export.json`
2. Initialize the source database at `db1`.
3. Add node `"a"` with label `"Premise A"` and source metadata `"repo/a.md"`.
4. Challenge node `"a"` with reason `"reason"`.
5. Defend the challenge identified as `"challenge-a"` with defense text `"defense"`.
6. Export the source network via `api.export_network(db_path=db1)`.
7. Serialize the exported object with `json.dumps(data)`.
8. Write the serialized JSON to `export.json`.
9. Initialize a fresh destination database at `db2`.
10. Import `export.json` into `db2` via `api.import_json(json_file, db_path=db2)`.
11. Fetch node `"a"` from `db2` via `api.show_node("a", db_path=db2)`.
12. Assert that `"challenges"` is a key in `node_a["metadata"]`.
13. Assert that `node_a["truth_value"] == "IN"`.

## Side Effects

- Creates two SQLite-style database files under `tmp_path`.
- Mutates `db1`:
  - initializes it
  - adds node `"a"`
  - adds challenge metadata
  - adds defense metadata
- Reads `db1` during export.
- Writes a JSON file to disk.
- Initializes and mutates `db2` during import.
- Reads `db2` via `show_node`.
- Does not manually clean up files; pytest’s `tmp_path` lifecycle handles that.

## Error Handling

There is no explicit `try/except` in the test.

Exceptions propagate and fail the test, including:

- API errors from `init_db`, `add_node`, `challenge`, `defend`, `export_network`, `import_json`, or `show_node`.
- `TypeError` if `api.export_network()` returns something `json.dumps()` cannot serialize.
- `OSError` or related filesystem errors if writing `export.json` fails.
- `FileNotFoundError` or JSON parsing errors if `import_json` cannot read the file.
- `KeyError`/`TypeError` if `show_node` does not return the expected shape.
- `AssertionError` if the metadata key or truth value is wrong.

The return value of `api.import_json(...)` is ignored. The test does not assert import counts or error-reporting fields.

## Usage Patterns

This method is normally invoked by pytest:

```bash
pytest tests/test_import_json.py::TestImportJson::test_round_trip_metadata
```

It is not intended to be called directly by application code, because it depends on pytest’s `tmp_path` fixture and assertion rewriting.

The test exercises the public API rather than internal database tables, so it is a high-level integration/regression test for serialization behavior.

## Dependencies

- `json` for serialization.
- `pathlib.Path` for writing the export file.
- `pytest` for test discovery, `tmp_path`, and `assert` reporting.
- `reasons.api` for all database and network operations.
- The test file also imports `Justification` and `Network`, but this particular test does not directly use them.

## Assumptions Not Enforced by the Type System

- `api.show_node()` returns a dictionary with a `"metadata"` mapping and a `"truth_value"` field.
- The metadata field is a dictionary, not `None`, a string, or another object.
- `api.challenge()` and `api.defend()` persist information under the `"challenges"` key.
- `"challenge-a"` is a valid challenge identifier accepted by `api.defend()` after the prior `api.challenge("a", "reason")` call.
- `api.export_network()` returns JSON-safe data.
- `api.import_json()` preserves metadata values well enough that the `"challenges"` key remains present.
- The destination DB is empty/fresh enough that importing node `"a"` does not conflict with an existing node.
- A challenged/defended premise node still has `truth_value == "IN"`.
- The test does not verify the actual challenge reason or defense text after import.

## Topics to Explore

- [function] `reasons/api.py:export_network` — Defines the JSON payload shape and which node metadata fields are serialized.
- [function] `reasons/api.py:import_json` — Defines how metadata and challenge/defense records are restored into a destination database.
- [function] `reasons/api.py:challenge` — Defines how challenge metadata and challenge identifiers are created.
- [function] `reasons/api.py:defend` — Defines how defense records are attached to challenges and persisted.
- [file] `reasons/network.py` — Contains the `Network`/`Justification` model that the public API likely wraps.

## Beliefs

- `test-round-trip-metadata-uses-temporary-paths` — It stores `src.db`, `dst.db`, and `export.json` under pytest’s `tmp_path`.
- `test-round-trip-metadata-exercises-challenge-and-defend` — It calls `api.challenge("a", "reason")` and `api.defend("a", "challenge-a", "defense")` before exporting.
- `test-round-trip-metadata-requires-challenges-metadata-key` — It asserts that the imported node’s `metadata` dictionary contains the key `"challenges"`.
- `test-round-trip-metadata-preserves-in-truth-value` — It asserts that imported node `"a"` has `truth_value == "IN"`.
- `test-round-trip-metadata-ignores-import-return-value` — It does not inspect the return value of `api.import_json`.
