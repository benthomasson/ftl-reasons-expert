---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search for where `summarized_by` is written and (if anywhere) cleaned up, since the observations do not show removal on invalidation or deletion.

`summarized_by` is a per-node metadata backlink: a covered node records which summary node(s) cover it. It is distinct from the summary node’s forward `summarizes` list, which is what `reasons/compact.py` uses when hiding covered nodes.

## Where `summarized_by` is written

There are two production write sites:

- `reasons/network.py:806-809`
  - Reads the existing list with `self.nodes[nid].metadata.get("summarized_by", [])`
  - Then writes it back with `self.nodes[nid].metadata["summarized_by"] = covered`
  - The actual mutation happens between those lines; the observation shows the read-then-write pattern, not the full surrounding function.

- `reasons/pg.py:1788-1791`
  - Parallel PostgreSQL-backed implementation:
    - `covered = meta.get("summarized_by", [])`
    - `meta["summarized_by"] = covered`

Both sites mutate the existing metadata list rather than replacing it with a fresh structure derived from the network graph. The tests confirm expected persistence and membership:

- `tests/test_summarize.py:66-67` asserts `"s"` is in `net.nodes["a"].metadata["summarized_by"]` and `net.nodes["b"].metadata["summarized_by"]`.
- `tests/test_summarize.py:157` asserts the same after loading, indicating `summarized_by` survives a save/load round trip.
- `tests/test_pg.py:1158` asserts the PostgreSQL-backed path behaves the same way.

## Where it is cleaned up

The observations show **no cleanup of `summarized_by` anywhere**.

The exact-reference search found only:

- reads/writes in `reasons/network.py` and `reasons/pg.py`
- assertions in `tests/test_summarize.py` and `tests/test_pg.py`

There is no `pop`, `remove`, `discard`, `del`, assignment to `[]`, or other literal cleanup of `summarized_by`.

The invalidation/deletion handler search also returned zero matches:

- `find_invalidation_or_deletion_handlers.total_count == 0`

That regex is narrow, so it does not prove there are no retraction/deletion flows. But combined with the absence of any `summarized_by` cleanup reference, the observed code does not remove the backlink when a node is invalidated or deleted.

`reasons/storage.py:save()` also does not clean it. It serializes `node.metadata` wholesale via `json.dumps(node.metadata)` into the `nodes` table. The save path clears and rewrites the whole database, but that is not selective cleanup: if a node’s metadata contains `summarized_by`, it is persisted as-is. The loaded-network assertion at `tests/test_summarize.py:157` is consistent with that.

One nuance: `reasons/compact.py` does not read `summarized_by`. It uses the forward `summarizes` field:

```python
summarizes = node.metadata.get("summarizes")
```

It builds `covered_by_summary` from that forward list and hides covered nodes. So `summarized_by` appears to be a backlink maintained separately; the compact summarizer does not depend on it.

## Bottom line

`summarized_by` is written by the summarization paths in `reasons/network.py` and `reasons/pg.py`, and persisted through normal metadata serialization. The observations show **no code that removes or repairs stale `summarized_by` entries on invalidation or deletion**. To fully verify whether that is a bug or intentional, the missing pieces are the exact enclosing functions around `reasons/network.py:806-809`, the retraction/deletion flows in `Network`, and the full `Storage.load()` path.

## Topics to Explore

- [file] `reasons/network.py` — Inspect the full function containing lines 806-809 to see exactly when and why backlinks are added.
- [file] `reasons/pg.py` — Compare the PostgreSQL implementation around lines 1788-1791 with the in-memory network path.
- [general] `invalidation-deletion-flows` — Trace retraction, invalidation, and node removal to check for generic metadata pruning that would not match `summarized_by` literally.
- [file] `reasons/storage.py` — Inspect `save()` and the omitted `load()` path to confirm metadata is persisted and restored without filtering.
- [file] `reasons/compact.py` — Confirm that `compact()` relies on `summarizes`, not `summarized_by`, when deciding which nodes are hidden.

## Beliefs

- `summarized_by-is-written-in-both-network-and-pg-paths` — `reasons/network.py:809` and `reasons/pg.py:1791` both assign to `metadata["summarized_by"]`.
- `summarized_by-has-no-observed-cleanup-site` — The exact-reference search contains no removal, reset, or deletion of `summarized_by`.
- `storage-persists-summarized_by-via-metadata-json` — `Storage.save()` serializes the entire `node.metadata` dict, including `summarized_by`.
- `summarized-by-round-trip-is-tested` — `tests/test_summarize.py:157` asserts `summarized_by` exists after loading.
- `compact-uses-summarizes-not-summarized-by` — `reasons/compact.py` reads `node.metadata.get("summarizes")` and does not reference `summarized_by`.
