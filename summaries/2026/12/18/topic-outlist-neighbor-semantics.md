---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Decide whether anchors' `outlist` targets should be included as neighbors; if yes, this function needs an extra branch.

## Explanation

Assuming “anchors” means the matched/search-result seed nodes used by the neighbor-expansion logic in `reasons/api.py` around lines 3350–3394, **yes: outlist targets should be included as neighbors**. They are first-class dependency edges in the TMS, not just metadata.

The network layer already treats outlist targets as graph neighbors for propagation:

- `Network._rebuild_dependents` and `Network.add_node` register outlist edges by doing:
  `self.nodes[out_id].dependents.add(node.id)`
  So if `x` has `outlist=["y"]`, then `y.dependents` contains `x`.
- `Network.verify_dependents` expects that same reverse-index shape.
- `tests/test_outlist.py` verifies the behavior contract: `test_assert_outlist_node_retracts_dependent`, `test_retract_outlist_node_restores_dependent`, and `test_outlist_cascade_through_chain` all show that an outlist target change cascades into the dependent node’s truth value.

The neighbor-expansion code currently adds:

- `ant_id` at `reasons/api.py:3363` for justification antecedents
- `dep_id` at `reasons/api.py:3367` from `node.dependents`

That misses one direction: if the matched node itself has an `outlist` target, that target is not an antecedent and is not in the matched node’s `dependents`. The reverse direction is covered by `dependents` only when the matched node is the outlist target. So the traversal is asymmetric.

The function needs an extra branch inside the justification loop, roughly:

```python
for j in node.justifications:
    for ant_id in j.antecedents:
        ...
    for out_id in j.outlist:
        if out_id in net.nodes and out_id not in visited:
            neighbor_ids.add(out_id)
            # enqueue if this is an iterative BFS
```

Caveat: `reasons/api.py:3375` filters OUT neighbors. That matters because outlist semantics often make the outlist target OUT when the gated belief is IN. If the goal is to show why a default belief holds, blindly filtering OUT neighbors can hide the most relevant outlist target. So the extra branch may also require an exception or explicit handling for outlist targets if OUT neighbors are normally excluded.

Also: the only literal `anchor` matches in the observations are in `tests/test_build_wiki.py:665`, validating Markdown links like `file.md#anchor`. That is unrelated to TMS outlist edges. If “anchor” refers to that wiki-link code, the observations do not include enough source to decide; if it refers to search-result seeds, the answer above applies.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full neighbor-expansion block around lines 3350–3394 and confirm where the outlist branch should be inserted and how OUT filtering should treat outlist targets.
- [function] `reasons/network.py:_rebuild_dependents` — Canonical reverse-index construction; confirms that outlist targets are treated as real dependency edges.
- [function] `reasons/network.py:_propagate` — Trace how changes to an outlist target cascade through `dependents` to gated nodes.
- [file] `tests/test_outlist.py` — Behavior contract for outlist cascades, restoration, multiple justifications, and API-level `unless` handling.
- [general] `anchor-vs-neighbor-terminology` — Clarify whether “anchor” means a search seed node, a Markdown heading anchor, or another graph concept before changing the wrong traversal.

## Beliefs

- `outlist-targets-are-registered-as-dependents` — `Network.add_node` and `Network._rebuild_dependents` add the gated node to the outlist target’s `dependents` set.
- `neighbor-expansion-lacks-outbound-outlist-branch` — The search neighbor expansion in `reasons/api.py` adds antecedents and dependents but has no explicit loop over `j.outlist`.
- `outlist-target-changes-cascade` — Tests in `tests/test_outlist.py` verify that asserting an outlist node retracts its dependent and retracting it restores the dependent.
- `search-neighbor-filter-drops-out-nodes` — `reasons/api.py:3375` filters OUT neighbors, which can hide OUT outlist targets even though they may explain a default belief.
- `literal-anchor-usage-is-wiki-links` — The only literal `anchor` match is a Markdown-link regex in `tests/test_build_wiki.py:665`, not TMS dependency logic.
