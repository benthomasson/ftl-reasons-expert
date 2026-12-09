---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Search or add tests covering save/load of API-added tags and sources, since the supplied test search found no roundtrip coverage.

# Search or Add Tests: Save/Load of API-Added Tags and Sources

## TL;DR

The original "no roundtrip coverage" conclusion is only half right. Looking at the files the search dug up, **`source`, `source_url`, `source_type`, and `accepted_pr` already have markdown roundtrip tests**. What is genuinely missing is a roundtrip test for **`access_tags`**, and it's not even clear whether `export_markdown`/`parse_beliefs` currently support them.

## What the search actually found

The pattern `def .*(tag|source)|add_(tag|source)|tags|sources` was too literal — the tests use vocabulary like `persist` / `roundtrip` / `survive` / `storage`, not `save` / `load`:

| Feature | Save→load (SQLite) | Markdown export→import |
|---|---|---|
| `source` | `tests/test_api.py::TestShowNode::test_show` | `tests/test_roundtrip.py::TestFullRoundTrip::test_all_fields_survive` |
| `source_url` | — | `tests/test_roundtrip.py::TestSourceUrlRoundTrip` (4 tests) |
| `source_type` | `tests/test_source_type.py::TestAddNodeSourceType::test_source_type_persists` | `tests/test_source_type.py::TestImportBeliefs::test_roundtrip_export_import` |
| `accepted_pr` | `tests/test_roundtrip.py::TestAcceptedPrRoundTrip::test_add_with_accepted_pr` | `tests/test_roundtrip.py::TestAcceptedPrRoundTrip::test_accepted_pr_round_trip` |
| **`access_tags`** | `tests/test_access_tags.py::TestInheritance::test_tags_persist_through_storage` | **None** |

So the only genuine hole in the "tags + sources" matrix is `access_tags` markdown roundtrip.

## Why `test_tags_persist_through_storage` is not a roundtrip

```python
def test_tags_persist_through_storage(self, db_path):          # tests/test_access_tags.py
    api.add_node("a", "Premise A", access_tags=["finance"], db_path=db_path)
    api.add_node("b", "Derived B", sl="a", db_path=db_path)
    node_a = api.show_node("a", db_path=db_path)
    node_b = api.show_node("b", db_path=db_path)
    assert node_a["metadata"]["access_tags"] == ["finance"]
    assert node_b["metadata"]["access_tags"] == ["finance"]
```

That verifies `Storage.save` → `Storage.load` inside SQLite. It does **not** verify:

1. That `export_markdown` emits an `- Access tags: …` line (nothing in the observations shows that it does).
2. That `parse_beliefs` / `import_beliefs.import_into_network` reads such a line.
3. That a derived node does not accidentally **duplicate** inherited tags when re-imported onto a network where its antecedents already carry tags (the propagation logic in `Network.add_justification` from `test_add_justification_propagates_tags_to_dependents` makes this non-trivial).
4. That **explicit** tags on a derived node are not lost or overwritten by recomputation at import time.

## Where a test would likely fail today

Because the observations don't include `reasons/export_markdown.py`, `reasons/import_beliefs.py`, or `reasons/api.py` (only the 3-line re-export shims `reasons_lib/api.py` and `reasons_lib/storage.py`), we cannot assume the feature works. Writing the roundtrip test first is, in fact, the right move: it will either (a) pass, proving parity with `source_type`, or (b) fail with a missing `Access tags:` line in the markdown or a `KeyError` in `parse_beliefs`, which documents exactly what needs to change in `export_markdown` / `parse_beliefs`.

## Tests to add

Mirror the `TestAcceptedPrRoundTrip` / `TestSourceUrlRoundTrip` shape in `tests/test_roundtrip.py`:

```python
class TestAccessTagsRoundTrip:
    def test_export_includes_access_tags(self, db): ...
    def test_access_tags_round_trip(self, db): ...
    def test_inherited_tags_round_trip(self, db): ...
    def test_explicit_and_inherited_tags_not_duplicated_on_import(self, db): ...
    def test_parse_access_tags(self):  # pure parse_beliefs unit test
        ...
```

Also worth a `test_export_only_when_nonempty` analogous to `test_accepted_pr_omitted_when_empty`, since the existing `source_type` / `accepted_pr` / `source_url` tests all assert omission when the field is empty.

## What the observations don't show (and would change the plan)

- The body of `reasons/api.py` (the real `add_node` signature and the `access_tags` → `metadata["access_tags"]` plumbing). Only the shim `reasons_lib/api.py` was read.
- `reasons/export_markdown.py` — needed to know whether `access_tags` are currently emitted at all.
- `reasons/import_beliefs.py` — needed to know whether `parse_beliefs` returns an `access_tags` key.
- `reasons/network.py::add_node` and `add_justification` bodies — the inheritance logic is exercised by `tests/test_access_tags.py`, but its handling of *pre-existing* stored tags during a second `Network` construction (i.e. an import) is untested.

## Topics to Explore

- [file] `reasons/export_markdown.py` — Verify whether `access_tags` are serialised to markdown at all; the roundtrip test will pass or fail based on this.
- [file] `reasons/import_beliefs.py` — Check that `parse_beliefs` returns an `access_tags` key and `import_into_network` writes it back into `node.metadata`.
- [function] `reasons/network.py:add_node` — Understand whether inherited tags are merged at construction time or recomputed on each read; this determines whether re-import duplicates tags.
- [function] `reasons/api.py:add_node` — Confirm the `access_tags=` kwarg plumbing and whether it writes metadata before or after storage save.
- [general] `access-tag-inheritance-strategy` — Whether stored tags on derived nodes should be treated as authoritative or as a cache to be recomputed on load.

## Beliefs

- `access-tags-stored-in-metadata` — `access_tags` are stored as a list under `node.metadata["access_tags"]` and surfaced via `api.show_node(...)["metadata"]["access_tags"]`.
- `access-tags-lack-markdown-roundtrip-coverage` — No test in `tests/` exports a network to markdown and re-imports to verify `access_tags` survive; only the SQLite save/load path is covered by `test_tags_persist_through_storage`.
- `source-type-is-roundtripped-through-markdown` — `tests/test_source_type.py::TestImportBeliefs::test_roundtrip_export_import` verifies `source_type` survives `export_markdown` → `import_into_network`.
- `source-field-is-roundtripped-through-markdown` — `tests/test_roundtrip.py::TestFullRoundTrip::test_all_fields_survive` asserts `source`, `source_url`, `source_type`, `accepted_pr`, `source_hash`, and `date` all survive export→import.
- `derived-tags-are-merged-at-add-node` — `Network.add_node` merges explicit tags with predecessors' inherited tags (`test_derived_merges_explicit_and_inherited_tags`), which is the behaviour a roundtrip test must not regress.
