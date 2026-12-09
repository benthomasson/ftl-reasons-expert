---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Find the SQLite-to-`Network` conversion code and verify whether it ever reads `node_tags` or `node_sources`.

## SQLite-to-`Network` conversion

The only production SQLite-side `Network()` construction shown in the observations is:

- `reasons/storage.py:385` — `network = Network()`

That is the likely SQLite-to-`Network` conversion entry point. The other production `Network()` calls are in `reasons/api.py` at lines `2629`, `2671`, `2700`, `2741`, and `3074`, which appear to be API-layer/filtering paths rather than initial SQLite loading. Tests instantiate `Network()` many times but are irrelevant to production DB conversion.

The `Network` class itself is defined at:

- `reasons/network.py:17` — `class Network:`

Its constructor at `reasons/network.py:17-24` only initializes in-memory state:

- `self.nodes`
- `self.nogoods`
- `self.repos`
- `self.log`
- `self.meta`

There are zero `sqlite|SQLite` matches in `reasons/network.py`, and `reasons_lib/network.py` is just a re-export (`from reasons.network import *`). So the `Network` class itself does not read `node_tags` or `node_sources`.

## Does the conversion read `node_tags` or `node_sources`?

From the supplied observations, we can only partially verify this.

### What we can verify

- `node_tags` is read in `reasons/api.py`:
  - `reasons/api.py:49-62` — `_get_node_tags()` executes `SELECT node_id, tag FROM node_tags`.
  - `reasons/api.py:987` — `SELECT tag FROM node_tags WHERE node_id = ?`.
- `node_sources` is read in `reasons/api.py`:
  - `reasons/api.py:1000` — `FROM node_sources WHERE node_id = ?`.
  - `reasons/api.py:1906` — selects from `node_sources`.
  - `reasons/api.py:2874` — selects from `node_sources`.
- `reasons/storage.py` also contains reads against both tables:
  - `reasons/storage.py:247` — `"SELECT node_id, tag FROM node_tags"`.
  - `reasons/storage.py:252` — `"FROM node_sources"`.

So the codebase definitely reads both tables somewhere.

### What we cannot fully verify

The observations do not include the enclosing function body for `reasons/storage.py:385`. We therefore cannot conclusively say whether the specific SQLite-to-`Network` conversion function calls a helper that executes the `storage.py:247` / `storage.py:252` selects.

Conclusion:

- If “conversion code” means the `Network` constructor and `reasons/network.py` behavior, then **no**, it does not read `node_tags` or `node_sources`.
- If “conversion code” means the full storage load path around `reasons/storage.py:385`, then the provided observations are insufficient to prove whether that enclosing function reads those tables. We need the surrounding lines and function name/boundaries for `reasons/storage.py:385`, plus any helper calls made from that function.

## Topics to Explore

- [file] `reasons/storage.py` — Inspect lines ~230–400 to identify the function containing `network = Network()` and all SQL executed during load.
- [function] `reasons/api.py:_get_node_tags` — Shows how `node_tags` are fetched independently from the `Network` object.
- [file] `reasons/storage.py` — Examine the migration/sync blocks around lines `189-344` to see when `node_tags` and `node_sources` are populated, read, and cleared.
- [general] `node-tags-sources-vs-network-model` — Determine whether `Network`/`Node` can represent multiple sources and tags, or whether the API must join these tables separately.
- [file] `reasons/network.py` — Confirm that the core network model has no SQLite or table-level dependencies.

## Beliefs

- `network-constructor-has-no-sqlite` — `Network.__init__` in `reasons/network.py` initializes only in-memory fields and contains no SQLite calls.
- `sqlite-to-network-entrypoint-is-storage-line-385` — The only non-API/test production `Network()` construction shown in storage is `reasons/storage.py:385`.
- `node-tags-are-read-by-api-helper` — `reasons/api.py:_get_node_tags` reads `node_tags` via `SELECT` statements at lines `56` and `62`.
- `node-sources-are-read-by-api-paths` — `reasons/api.py` reads `node_sources` at lines `1000`, `1906`, and `2874`.
- `storage-read-set-unverified` — The provided observations do not include the enclosing function body around `reasons/storage.py:385`, so the full read set of the conversion cannot be conclusively verified.
