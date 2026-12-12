---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Keys `defeater_type` and `defeats_node` asserted in `test_basic_migration`; confirms the shape canonicalization must produce.

# The `defeater_type` / `defeats_node` contract in `test_basic_migration`

## What the assertion actually checks

`test_basic_migration` in `tests/test_migrate_defeaters.py` ends with:

```python
defeater = api.show_node("migrated-retraction-derived-j0", db_path=db)
assert defeater["metadata"]["defeater_type"] == "migrated-retraction"
assert defeater["metadata"]["defeats_node"] == "derived"
```

So the migration produced a **new node** whose ID is `migrated-retraction-derived-j0`, and that node's metadata must contain exactly two linkage fields:

- **`defeats_node`** — the ID of the node being attacked (`"derived"` in this example). This is the *edge* of the defeat graph: a defeater exists only in relation to a target.
- **`defeater_type`** — the *categorization* / provenance string of the defeater (`"migrated-retraction"` here, meaning "this defeater was synthesized by the retraction-migration path").

Together they turn a flat Node into an "external defeater" for the target, which is why the earlier assertion `node["truth_value"] == "OUT"` still holds after `retract_reason` is removed.

## Where these keys are produced

The same shape is emitted by **all** defeater-creation paths in `reasons/api.py`, which is what makes it "canonical":

| Producer | Lines | `defeater_type` source | `defeats_node` value |
|---|---|---|---|
| `migrate_retract_to_defeaters` | `api.py:1693-1694` | literal `"migrated-retraction"` | `nid` (the origin node) |
| `defeat_justification` (primary path) | `api.py:1451-1452` and `api.py:1578-1579` | the `defeater_type` argument | `node_id` |
| direct invocation via same function signature | `api.py:1480`, `api.py:1614` | the `defeater_type` argument | `node_id` |

And the ID convention is uniform: `defeater_id = f"{defeater_type}-{node_id}-j{justification_index}"` (`api.py:1444`, `api.py:1542`, `api.py:1693` uses the same prefix). That is why the test can predict `"migrated-retraction-derived-j0"` without inspecting it.

## Where these keys are consumed

The pair is the *only* way downstream code detects a defeater:

- `reasons/api.py:1755` — `classify_defeat_reason_types` skips any node where `meta.get("defeats_node")` is falsy.
- `reasons/api.py:1760-1761` — optional `defeater_type_filter` compares against `meta.get("defeater_type")`.
- `reasons/api.py:1771` — reads `defeats_node` to report which node was defeated.
- `reasons/export_markdown.py:86-87` — scans nodes for `o_node.metadata.get("defeats_node") == node.id`, then reads `defeater_type` (defaulting to `"defeater"`).
- `reasons/build_wiki.py:199,203` — the same scan pattern with the same defaults.

## What "the shape canonicalization must produce" means

Whatever canonicalization pipeline is built (whether it reuses `defeat_justification`, replaces `migrate_retract_to_defeaters`, or normalizes existing nodes), it must emit nodes with **both** metadata keys set and follow the ID pattern, otherwise:

1. `classify_defeat_reason_types` will silently skip the node (`api.py:1755`),
2. `export_markdown.py` and `build_wiki.py` won't draw the defeat edge, and
3. filters like `defeater_type_filter="migrated-retraction"` in `tests/test_classify_defeaters.py::test_filters_by_defeater_type` will fail.

The migration test also implicitly fixes two behavioral requirements on the canonicalizer:

- After migration the **original node** must no longer carry `retract_reason` / `_retracted` (`test_metadata_cleared`, `test_basic_migration`), because retraction is now expressed by the defeater node, not legacy metadata.
- Retracting the freshly-created defeater must return the target to `IN` (`test_reversibility`), i.e. defeaters must participate in normal propagation via the target's justification outlist.

## What the observations don't show

- The literal body of `migrate_retract_to_defeaters` beyond lines 1693-1694 — we infer the rest from the test and from the sibling `defeat_justification` code.
- The definition of `DEFEAT_REASON_TYPES` (imported in `tests/test_classify_defeaters.py` from `reasons/review.py`); we know it has 7 hyphenated entries but not the exact list.
- Any unified "canonicalize_defeaters" entry point distinct from `migrate_retract_to_defeaters`; the observations only show producer/consumer sites.

## Topics to Explore

- [function] `reasons/api.py:defeat_justification` — The primary defeater-creation path; reading it end-to-end (lines ~1398-1614) shows the exact metadata dict both producer branches share, so any canonicalizer must mirror it.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — The migration path exercised by `test_basic_migration`; see how it iterates candidates, builds `defeater_id`, and strips `retract_reason` / `_retracted`.
- [function] `reasons/api.py:classify_defeat_reason_types` — The strictest consumer of the shape; its `defeats_node`-required check and `defeater_type_filter` are the de facto validation contract.
- [file] `reasons/review.py` — Home of `DEFEAT_REASON_TYPES` (7 values asserted by `test_classify_defeaters.py`); the allowed universe of `defeater_type` strings.
- [general] `defeater-id-scheme` — Audit every `f"{defeater_type}-{node_id}-j{index}"` site (`api.py:1444`, `1542`, `1693`) to confirm the scheme is truly invariant across producers.

## Beliefs

- `defeater-type-is-a-taxonomy-string` — `metadata["defeater_type"]` holds one of the `DEFEAT_REASON_TYPES` values (e.g. `invalid-inference`, `migrated-retraction`, `over-generalizes`, `unsupported-conjunct`, `scope-mismatch`).
- `defeats-node-links-defeater-to-target` — `metadata["defeats_node"]` stores the ID of the target node; without it, `classify_defeat_reason_types` skips the node (`api.py:1755`).
- `defeater-id-embeds-type-and-target` — Defeater node IDs follow `f"{defeater_type}-{node_id}-j{justification_index}"`, so provenance and target are recoverable from the ID alone.
- `migrate-retract-produces-canonical-defeater` — `migrate_retract_to_defeaters` emits a defeater node with `defeater_type="migrated-retraction"` and `defeats_node=<origin id>`, then removes `retract_reason` from the origin node.
- `renderers-depend-on-defeater-metadata-shape` — `export_markdown.py` (lines 86-87) and `build_wiki.py` (lines 199-203) reconstruct the defeat graph solely from the `defeats_node`/`defeater_type` metadata pair.
