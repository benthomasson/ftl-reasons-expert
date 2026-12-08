---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (37bc6551)

## Step 1: Relevance Check

The diff is **still relevant**. The current `reasons/api.py` `build_wiki` function (observed at lines ~4004–4083) contains exactly the added block from the diff: the `from .build_wiki import _used_by` import, the `with _with_network(db_path) as net:` block computing `truth` and `hidden`, the loop that sets `detail["used_by"] = _used_by(nid, net.nodes, hidden)`, and the extended `_build_wiki(...)` call passing `truth=truth, hidden=hidden`. The `_used_by` helper also exists in `reasons/build_wiki.py` with the described behavior. None of the changed lines have been superseded.

## Step 2: Extract Beliefs

The change moves wiki-enrichment logic into the API layer: rather than the internal page builder reaching into the network itself, the API `build_wiki` pre-computes the per-node `used_by` map and a global `truth` map (and a `hidden` set derived from `visible_to`) and hands them to `reasons.build_wiki.build_wiki`. This establishes a clear split: the API layer owns visibility filtering and network access; the build layer is a pure renderer that consumes pre-computed data. It also makes visibility a first-class concern of the new "Used by" listing — hidden nodes must never be named, so the hidden set is computed once and threaded through so the renderer can suppress names it cannot show.

## Beliefs

- `api-build-wiki-annotates-used-by` — `reasons.api.build_wiki` attaches a `used_by` key to every node detail dict via `_used_by(nid, net.nodes, hidden)` before calling the internal page builder.

- `internal-build-wiki-requires-truth-and-hidden` — `reasons.build_wiki.build_wiki` takes `truth` (node_id → truth_value for all network nodes) and `hidden` (set of IDs excluded by `visible_to`) keyword arguments supplied by the API layer, in addition to `model`, `timeout`, and `parallel`.

- `hidden-nodes-excluded-from-used-by` — When `visible_to` is provided, the `hidden` set contains every node failing `_is_visible`, and `_used_by` omits those IDs from its results; when `visible_to` is `None`, `hidden` is an empty set.

- `used-by-splits-antecedent-and-outlist-roles` — `_used_by` returns `{"antecedent": [...], "outlist": [...]}`, classifying each visible dependent by whether the node appears in its justification antecedents or outlist, derived from `node.dependents`.

- `api-build-wiki-reuses-cached-network` — The API `build_wiki` opens the network read-only via `_with_network(db_path)` (no `write=True`) to compute `truth` and `hidden`, so it benefits from the mtime-keyed `_network_cache` rather than forcing a fresh load.

- `truth-map-covers-all-nodes-not-just-visible` — The `truth` dict is built from `net.nodes.items()` unfiltered (unlike the `hidden`-filtered detail list), because OUT-reason computation needs the ground truth of premise/outlist nodes regardless of the caller's visibility.

## Belief Maintenance Signals

- No existing beliefs found via search. Potentially affected would be any belief asserting that `reasons.build_wiki.build_wiki` only accepts `model`/`timeout`/`parallel` (or that visibility filtering is confined to `show_node`/`list_nodes`), or that the internal builder itself loads the `Network` — those are now outdated, since visibility and network access have been hoisted to the API layer and threaded in as `truth`/`hidden`.
