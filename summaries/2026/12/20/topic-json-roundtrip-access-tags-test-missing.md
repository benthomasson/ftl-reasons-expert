---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: There is no test in `tests/test_import_json.py` asserting `access_tags` survive `export_network` → `import_json`; adding one closes the gap noted above.

# Why this claim holds — and what the new test needs to prove

## The short version

`tests/test_import_json.py` is the suite that pins the contract "`export_network` → `import_json` preserves full state" (it says so in its own docstring). I read all 193 lines of it: **none of its nine tests creates a node with `access_tags`, and none asserts tags are present after import.** Since `access_tags` are a *security control*, that's not just a coverage nicety — a silent tag loss on round trip would make restricted nodes visible to everyone, and every existing test would stay green.

## Where `access_tags` live and why losing them matters

- **Explicit assignment:** `api.add_node(..., access_tags=...)` (parameter at `reasons/api.py:288`, docs at `:307`) stores them as `metadata["access_tags"] = sorted(set(access_tags))` (`reasons/api.py:377-378`).
- **Inheritance:** `Network._inherit_access_tags` (`reasons/network.py:204-216`) merges antecedent tags into derived nodes, invoked whenever a node (`:136`) or justification (`:520-521`) is added; `_propagate_access_tags` (`:218`) pushes changes downstream.
- **Enforcement:** the visibility rule at `reasons/api.py:39-42` — a node is visible iff its `access_tags` ⊆ `visible_to`, and **untagged nodes are always visible**. `show_node` and friends raise `PermissionError` otherwise (`reasons/api.py:947`, `:1109`, `:1131`; confirmed behaviorally by `test_show_node_raises_on_forbidden` in `tests/test_access_tags.py`).

So if the round trip dropped `metadata["access_tags"]`, the imported copy's nodes would be untagged → always visible → a silent privilege leak with zero failing tests.

## What the suite covers today

| Test | Asserts |
|---|---|
| `test_round_trip_premises` | node/IN counts, `source` field |
| `test_round_trip_justifications` | truth value, antecedents, label |
| `test_round_trip_outlist` | outlist + post-import propagation |
| `test_round_trip_retracted_state` | OUT states + restoration |
| `test_round_trip_nogoods` | nogood count |
| `test_round_trip_metadata` | **only** `"challenges" in metadata` — the file's sole metadata assertion |
| `test_round_trip_full_network` | count parity (skips if physics-pi-meta absent) |
| `test_missing_file_raises` / `test_skip_duplicates` | error handling / idempotence |

## Why neighboring suites don't close it

- `tests/test_access_tags.py` covers inheritance (`TestInheritance`) and filtering (`TestVisibleTo`) thoroughly, and `test_tags_persist_through_storage` covers add→show *within one DB* — but the observed 200 of 351 lines contain **no export/import round trip**. (Lines 200–351 weren't observed; check before writing the new test.)
- `tests/test_roundtrip.py` pins field fidelity for a **different serializer** (markdown: `export_markdown` → `import_beliefs` — `source_url`, `accepted_pr`, etc.). Fidelity there says nothing about the JSON path.

There's also a subtle failure mode the test should distinguish: if `import_json` rebuilds by replaying justifications, *inherited* tags on derived nodes get recomputed for free via `_inherit_access_tags` — but **explicit premise tags survive only if the exporter serializes node metadata and the importer restores it**. The codebase already shows tags require manual handling on some paths (`reasons/api.py:690-691` re-attaches `old_tags` explicitly), so "the importer forgot metadata" is a realistic regression.

## The closing test, following the suite's own pattern

```python
def test_round_trip_access_tags(self, tmp_path):
    db1 = str(tmp_path / "src.db")
    db2 = str(tmp_path / "dst.db")
    json_file = str(tmp_path / "export.json")

    api.init_db(db_path=db1)
    api.add_node("fin", "Finance premise", access_tags=["finance"], db_path=db1)
    api.add_node("derived", "Derived from finance", sl="fin", db_path=db1)

    data = api.export_network(db_path=db1)
    Path(json_file).write_text(json.dumps(data))

    api.init_db(db_path=db2)
    api.import_json(json_file, db_path=db2)

    # Explicit premise tags survive (cannot be re-derived)
    assert api.show_node("fin", db_path=db2)["metadata"]["access_tags"] == ["finance"]
    # Inherited tags present post-import
    assert api.show_node("derived", db_path=db2)["metadata"]["access_tags"] == ["finance"]
    # Enforcement survives, not just the data
    with pytest.raises(PermissionError):
        api.show_node("fin", visible_to=["hr"], db_path=db2)
```

Two design notes:
1. **Use the default (unfiltered) export.** `export_network` itself accepts `visible_to` (`reasons/api.py:1886`), so a filtered export intentionally *omits* tagged nodes — not what this test is about.
2. **The premise assertion is the load-bearing one.** The derived-node assertion additionally verifies inheritance still runs over imported justifications; the `PermissionError` assertion verifies the security behavior end-to-end.

## What the observations don't establish

- We have **not read the bodies** of `export_network` (`reasons/api.py:1886+`) or `import_json` (`reasons/api.py:2176+`), so we can't say whether tags actually survive today. The test is valuable either way: it passes as a regression guard, or fails and exposes a live bug.
- "The gap noted above" refers to prior context not included here; these observations independently confirm the absence of the test.
- Lines 200–351 of `tests/test_access_tags.py` are unread — a round-trip tag test could exist there, though even then the claim about `test_import_json.py` (the canonical JSON round-trip suite) stands.

## Topics to Explore

- [function] `reasons/api.py:export_network` — Read the body (line 1886 onward) to confirm whether node metadata, including `access_tags`, is serialized per node, and how the `visible_to` parameter filters what gets exported.
- [function] `reasons/api.py:import_json` — Read the body (line 2176 onward) to see whether import replays operations through `add_node`/justifications (which would re-derive inherited tags) or restores state verbatim; this determines which assertions the new test can safely make.
- [file] `tests/test_access_tags.py` — Read lines 200–351 (beyond the observed portion) to check whether any export/import round-trip tag test already exists, to avoid duplication.
- [function] `reasons/network.py:_inherit_access_tags` — Understand the merge semantics (union of antecedent tags, sorted) that the derived-node assertion in a round-trip test depends on.
- [file] `tests/test_roundtrip.py` — The markdown-path round-trip suite; useful as a structural template for "field X survives round trip" tests and for spotting other metadata keys lacking JSON-path coverage.

## Beliefs

- `access-tags-stored-in-node-metadata` — `access_tags` live at `node.metadata["access_tags"]`, normalized to a sorted, deduplicated list by `api.add_node` (`reasons/api.py:377-378`) and merged from justification antecedents by `Network._inherit_access_tags` (`reasons/network.py:204-216`).
- `import-json-suite-lacks-access-tags-test` — None of the nine tests in `tests/test_import_json.py` creates a node with `access_tags` or asserts tags after import; the file's only metadata assertion is `"challenges"` in `test_round_trip_metadata`.
- `access-tags-gate-visibility` — `api.show_node` raises `PermissionError` when a node's `access_tags` are not a subset of `visible_to` (`reasons/api.py:947`), and nodes with no `access_tags` are always visible (`reasons/api.py:40`).
- `access-tag-loss-causes-silent-visibility-leak` — If the JSON round trip dropped `access_tags`, imported nodes would be untagged and therefore visible to all viewers, with no existing test failing.
- `premise-tags-require-serialization-derived-tags-are-re-derivable` — Inherited tags on derived nodes can be recomputed if `import_json` replays justifications (via `_inherit_access_tags`), but explicit premise tags survive only if `export_network` serializes and `import_json` restores node metadata.
