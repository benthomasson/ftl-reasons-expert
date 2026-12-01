---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Why the wrapper re-checks visibility on premises instead of trusting `trace_access_tags`-style union.

The wrapper re-checks each premise’s visibility because `trace_access_tags` returns an **aggregate union** of tags across the entire dependency subgraph, which is insufficient for per‑premise filtering.

- `trace_access_tags` (see `reasons/network.py:236`) is documented as returning “the union of all access_tags in the dependency subgraph” (`reasons/network.py:237`) and explicitly includes tags from every visited node, not just premises (`reasons/network.py:240`). It loses the mapping between a tag and the specific node that contributed it.
- The wrapper in question (the function with docstring “Filters returned premises by visible_to” at `reasons/api.py:1132`) needs to return only the premises that are individually visible. At `reasons/api.py:1147` it does exactly that:  
  `premises = [p for p in premises if p in net.nodes and _is_visible(net.nodes[p], visible_to)]`
- If the wrapper trusted the union, it could only make an all‑or‑nothing judgement:  
  - If the union contains any tag outside `visible_to`, you know *some* node in the subgraph is invisible, but you cannot tell which premises are affected.  
  - The union may also include tags from intermediate derived nodes, further muddying premise-level visibility.
- Therefore the wrapper must inspect each premise’s own `access_tags` via `_is_visible` to selectively drop only the non‑visible premises. The union is useful for computing a derived node’s effective tags, not for filtering a list of premises.

The observations are sufficient to reach this conclusion; no critical pieces are missing for the explanation.

## Topics to Explore

- [file] `reasons/api.py` — Examine the full wrapper function around lines 1132–1147 to see its exact contract and callers.
- [function] `reasons/pg.py:_is_visible` — Understand the precise visibility predicate (subset match) used throughout the codebase.
- [function] `reasons/network.py:trace_access_tags` — See how the union is computed and why it includes intermediate nodes.
- [general] `access-tag-inheritance` — Explore how tags propagate through justifications (`_inherit_access_tags` and `_propagate_access_tags` in `reasons/network.py`).
- [file] `tests/test_access_tags.py` — Read the visibility tests to confirm expected filtering semantics.

## Beliefs

- `trace_access_tags-returns-union` — `trace_access_tags` returns a union of `access_tags` from all nodes in the dependency subgraph, not a per-node mapping.
- `premise-filter-requires-per-node-check` — Filtering premises by visibility requires checking each premise’s own metadata because the union loses which tag belongs to which node.
- `_is_visible-implements-subset-match` — `_is_visible` checks that a node’s `access_tags` are a subset of the provided `visible_to` list (supported by `tests/test_access_tags.py`).
- `trace_access_tags-includes-intermediate-nodes` — The union includes tags from intermediate derived nodes, not just premises, making it unsuitable for premise-level filtering.
- `api-trace_access_tags-dispatches-to-pg-or-network` — `api.trace_access_tags` dispatches to PostgreSQL or falls back to `Network.trace_access_tags` (see `reasons/api.py:1160` and `reasons/api.py:1169`).
