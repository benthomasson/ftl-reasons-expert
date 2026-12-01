---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: How `node_tags` / `node_sources` are preserved by `save` but not loaded into `Network`.

# How `node_tags` / `node_sources` survive `save` but are not loaded into `Network`

Based on the observed code, these are **side-channel SQLite tables**, not fields hydrated onto `Network`.

## 1. They are persisted as separate join tables

`reasons/storage.py` creates dedicated tables:

- `node_tags` at `reasons/storage.py:73`
- `node_sources` at `reasons/storage.py:80`

There are indexes for lookup at `reasons/storage.py:78` and `reasons/storage.py:92`. There is also migration logic for older databases at `reasons/storage.py:155-176`, which checks whether the tables exist and populates them.

So this metadata lives alongside nodes in the storage layer keyed by `node_id`, rather than necessarily being part of the in-memory graph object.

## 2. The save path explicitly preserves/rebuilds them

The save-related code in `reasons/storage.py` does work that protects these tables:

- It reads existing tag rows: `SELECT node_id, tag FROM node_tags` at `reasons/storage.py:213`
- It reads existing source rows from `node_sources` at `reasons/storage.py:218`
- It clears the side tables at `reasons/storage.py:222-223`
- It repopulates them later under the comment “Sync node_tags and node_sources” at `reasons/storage.py:268`
- Tag inserts occur at `reasons/storage.py:273`, `278`, and `303`
- Source inserts occur at `reasons/storage.py:283` and `310`

So `save` does not simply drop this metadata. It reads the old associations, clears the side tables during the broader node rewrite, and then reinserts the tags/sources as part of the save cycle.

The exact `def save(...)` signature and full function body are not in the observations, but the line sequence clearly shows read → delete → reinsert handling for these tables.

## 3. The API reads them directly from SQLite on demand

Instead of requiring `Network` to carry tags/sources, `reasons/api.py` reads them from the database when needed:

- `_get_node_tags()` at `reasons/api.py:49` loads tags into `{node_id: [tag, ...]}`.
- It queries `node_tags` at `reasons/api.py:56` and `reasons/api.py:62`.
- Filtering logic consumes those tags at `reasons/api.py:84`, `88`, `92`, and `97`.
- Node detail logic queries `node_tags` at `reasons/api.py:987`.
- Node detail logic queries `node_sources` at `reasons/api.py:1000`.
- Adding a tag inserts directly into `node_tags` at `reasons/api.py:1022`.

That means tags/sources are part of the API/storage contract, not necessarily part of the `Network` object contract.

## 4. `Network` does not appear to load them

The `Network` class is defined at `reasons/network.py:17`. The supplied search for `save|load|to_dict|from_dict|dumps|loads|node_tags|node_sources` found no matches in the observed `Network` area.

So based on the gathered observations:

- `node_tags` and `node_sources` are persisted by the storage layer.
- They are queried by the API layer when needed.
- The `Network` class has no observed code that loads those tables into itself or into its nodes.

That is the split: **storage/API preserves and reads the side tables; `Network` does not appear to hydrate them as graph-model state.**

## What is still missing

To fully confirm the load path, we would need:

- The full function containing `reasons/storage.py:213-310`, to see exactly how existing tags/sources are merged with in-memory node data.
- The full `Network` class body from `reasons/network.py`.
- The code that converts SQLite rows into `Network` instances.
- Any tests around save/load round-tripping for tags/sources; the supplied test search found no matches.

## Topics to Explore

- [file] `reasons/storage.py` — Inspect the full save function around lines 200-315 to confirm read/delete/reinsert ordering and whether API-added tags are merged with node-level tags.
- [file] `reasons/api.py` — Trace how `_get_node_tags` and the node detail queries at lines 987-1000 are used by callers.
- [file] `reasons/network.py` — Read the full `Network` class to confirm which attributes are considered part of the graph model and which stay in storage.
- [general] `network-load-path` — Find the SQLite-to-`Network` conversion code and verify whether it ever reads `node_tags` or `node_sources`.
- [general] `node-tags-sources-roundtrip-tests` — Search or add tests covering save/load of API-added tags and sources, since the supplied test search found no roundtrip coverage.

## Beliefs

- `node-tags-and-sources-are-sqlite-join-tables` — `node_tags` and `node_sources` are created as separate SQLite tables in `reasons/storage.py` at lines 73 and 80.
- `storage-save-preserves-existing-node-tags-and-sources` — The save path queries existing tags and sources at `reasons/storage.py:213` and `218`, clears them at `222-223`, and repopulates them at `268-310`.
- `storage-migration-populates-side-tables-for-existing-databases` — Migration code checks for missing `node_tags` / `node_sources` and inserts rows at `reasons/storage.py:155-176`.
- `api-reads-node-tags-directly-from-sqlite` — `_get_node_tags` in `reasons/api.py:49-62` queries `node_tags` directly rather than relying on `Network` state.
- `network-class-has-no-observed-node-tag-source-loading` — The observed `Network` class at `reasons/network.py:17` has no matching save/load methods or `node_tags` / `node_sources` references in the supplied search.
