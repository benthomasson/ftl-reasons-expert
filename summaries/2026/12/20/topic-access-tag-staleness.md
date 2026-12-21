---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Explores what happens when justifications are removed or converted to premises, since `_inherit_access_tags` does not remove stale inherited tags.

# Stale Access Tags After Justification Removal or Premise Conversion

## TL;DR

`_inherit_access_tags` (`reasons/network.py:204`) is a **merge-only** operation: it seeds its working set with the node's *current* tags (line 208), unions in antecedent tags, and writes the result back (line 216). Nothing in the removal/conversion paths ever subtracts. Once a node inherits, say, `["finance"]`, that tag survives `remove_justification`, `retract`, and any rewrite/convert-to-premise flow — permanently narrowing `visible_to` filtering (fail-closed) and corrupting `trace_access_tags` provenance.

## The merge-only design

Reconstructed from the grep hits (interior lines inferred):

```python
# reasons/network.py:204-216
def _inherit_access_tags(self, node: "Node") -> None:
    """Merge access_tags from all justification antecedents into this node."""  # :205
    inherited = set(node.metadata.get("access_tags", []))           # :208 ← the seed
    for just in node.justifications:
        for ant_id in just.antecedents:
            inherited |= set(
                self.nodes[ant_id].metadata.get("access_tags", [])  # :213
            )
    if inherited:
        node.metadata["access_tags"] = sorted(inherited)            # :216 ← write-back
```

Two structural facts follow:

1. **Monotonicity.** Line 208 seeds with the node's *existing* tags. Even with zero justifications, existing tags flow through the union to line 216. The method is structurally incapable of removing a tag.
2. **No tag provenance.** Line 216 flattens explicitly-assigned and inherited tags into one sorted list. Nothing records which antecedent (or explicit assignment) contributed which tag — so you *can't* subtract on removal even in principle, because you can't attribute.

The `if inherited:` guard explains why premises and tag-free derivations have no key at all — `test_premise_does_not_inherit` and `test_no_tags_no_inheritance` assert `"access_tags" not in metadata`.

## Call-site asymmetry: add paths refresh tags, remove paths don't

Every call site in `network.py` is on an **additive** path:

- `network.py:136` — inside `add_node`, tags are set at creation time (and then persisted, per `test_tags_persist_through_storage`).
- `network.py:520-521` — inside `add_justification`: inherit, then `_propagate_access_tags(node_id)`. This is what makes `test_add_justification_propagates_tags_to_dependents` work: the `a → b → c` chain all pick up `finance`.
- `network.py:230` — inside `_propagate_access_tags` itself, re-inheriting each dependent.
- `pg.py:272, 332, 1768` — the Postgres persistence equivalents, calling `pg.py:3698`'s variant, which takes `(cur, node_id, justifications)` explicitly.

There are **no** call sites in `remove_justification`, `retract`, or any conversion path. (Caveat: the grep returned 217 matches with only a subset shown, so this is strong-but-not-conclusive from the grep alone — but it's moot, because the merge-only body means even calling it wouldn't remove anything.)

`_propagate_access_tags` (`network.py:218`) is delta-driven:

```python
old_tags = dep.metadata.get("access_tags", [])   # :229
self._inherit_access_tags(dep)                   # :230
new_tags = dep.metadata.get("access_tags", [])   # :231
```

It compares before/after and recurses on change. That machinery is direction-agnostic — it would happily cascade *shrinkage* — but its engine can only grow the set.

## Scenario A: `remove_justification` leaves stale tags

Using the shapes from `tests/test_remove_justification.py`:

```python
net = Network()
net.add_node("fin", "Finance source", metadata={"access_tags": ["finance"]})
net.add_node("pub", "Public source")
net.add_node("c", "Derived C", justifications=[
    Justification(type="SL", antecedents=["fin"]),  # index 0
    Justification(type="SL", antecedents=["pub"]),  # index 1
])
assert net.nodes["c"].metadata["access_tags"] == ["finance"]  # inherited via :136

net.remove_justification("c", 0)

# Only remaining justification cites the untagged "pub", but:
net.nodes["c"].metadata["access_tags"]  # still ["finance"] — stale forever
```

`remove_justification` does real maintenance work — truth recompute (`test_remove_causes_out`: IN→OUT), cascades (`test_remove_propagates_cascade`), dependents bookkeeping (`test_remove_cleans_dependents`) — but tags are untouched. Note the telling asymmetry: `test_remove_keeps_shared_dependant` proves dependents are maintained by *checking whether the antecedent still appears in remaining justifications*. That's exactly the recompute logic tags lack — and lack *because* explicit vs. inherited tags are indistinguishable in metadata.

Downstream nodes that derived from `"c"` also keep their inherited copies, since nothing triggers `_propagate_access_tags` on removal either.

## Scenario B: conversion to premise / rewrite freezes the tags

`reasons/api.py:690-691`:

```python
old_tags = old_node.metadata.get("access_tags")
metadata = {"access_tags": old_tags} if old_tags else {}
```

This node-replacement flow (the enclosing function isn't shown in the observations — it's presumably the edit/convert-to-premise path) copies old tags **unconditionally**. So a derived node carrying inherited `["finance", "hr"]` that gets rewritten as a premise is born with those tags. Per `test_premise_does_not_inherit`, premises normally carry only explicitly-assigned tags — after conversion, the stale inherited tags are indistinguishable from deliberate assignment, and they become the seed at line 208 for all future inheritance. This also makes tags *un-removable*: a rewrite that intends to drop tags can't, because old tags are copied even when the caller supplies none.

This is the flow the repair pipeline (`reasons/repair_premises.py`) would apply its "rewrite" results through. Repair targets premises (explicit tags, so preservation is legitimate there), but the same apply path is the freezing mechanism — and the "retract" action leaves tags on the retracted node.

## Scenario C: retract

`net.retract("fin")` (used throughout `test_remove_justification.py` as setup) flips the node OUT but leaves metadata alone. Truth is truth-maintained; tags are not. Two derived properties of the same justification graph, two different maintenance disciplines — that asymmetry *is* the bug.

## Blast radius

- **Visibility filters**: `visible_to` requires `tags ⊆ visible_to` (`api.py:39-42`, subset semantics per `test_list_nodes_multi_tag_requires_all`). Stale tags permanently hide nodes from entitled users; `show_node` raises `PermissionError` (`api.py:947`).
- **Provenance traces**: `trace_access_tags` (`network.py:236-253`) unions *stored* tags across the subgraph, so traces over-report dependency ("this claim uses finance data") after the dependency is gone.
- **Durability**: tags round-trip through storage (`test_tags_persist_through_storage`), so staleness is persisted, not in-memory-only.

## Failure direction: fail-closed

Precise security framing: this bug **cannot leak**. Tags are only ever added, and adding tags only narrows visibility. The failure mode is false *denials* and false provenance — an availability/reporting bug, not a confidentiality breach.

## Root cause and fix shape

Single-field storage (line 216) forces the monotonic merge (line 208 must preserve explicit tags, and can't tell them from inherited ones). The fix is either:

1. **Recompute-from-scratch**: store `explicit_tags` separately; effective tags = `explicit ∪ ⋃ antecedent tags`; recompute on every add *and* remove. The propagation machinery at `:229-231` already cascades deltas — removal then just needs the symmetric `_inherit_access_tags(node)` + `_propagate_access_tags(node_id)` pair that `add_justification` already has at `:520-521`.
2. **Contribution ledger**: record per-justification tag contributions and subtract on removal.

Option 1 mirrors how truth values are already maintained (recomputed from current justifications) at the cost of one extra metadata key.

## What the observations don't establish

- The body of `Network.remove_justification` — "no tag refresh" rests on grep coverage plus the merge-only body; the removal path's actual code wasn't read.
- The enclosing function of `api.py:690-691` — the premise-conversion claim needs this confirmed.
- The body of `pg.py:3698` — whether the Postgres variant also seeds from existing stored tags.
- `tests/test_access_tags.py` was only partially returned (first 200 of 351 lines); the shown portion contains only additive-flow tests, but a removal-related test class could exist in the unseen tail. `tests/test_remove_justification.py` was fully shown (188/188) and contains **zero** `access_tags` assertions.
- Interior lines of both helper methods (209-212, 215, 220-228, 232-235) are interpolated from grep hits and docstrings.

## Topics to Explore

- [function] `reasons/network.py:remove_justification` — Confirm the removal path's full body: what it recomputes (truth values, dependents) and verify it never invokes `_inherit_access_tags` or `_propagate_access_tags`, making tag staleness structural rather than incidental.
- [function] `reasons/pg.py:_inherit_access_tags` — The Postgres variant (line 3698) takes an explicit `justifications` argument at call sites 272/332/1768; check whether it also seeds from existing stored tags, meaning the same staleness exists in the persisted layer.
- [file] `reasons/api.py` — Identify the enclosing function for lines 690-691 (the unconditional old-tag copy), likely the rewrite/convert-to-premise path, and audit every caller for tag-freezing behavior.
- [function] `reasons/network.py:_propagate_access_tags` — The old/new diff at lines 229-231 shows the propagation machinery is delta-driven; study whether it would cascade tag removals unchanged if inheritance recomputed from scratch.
- [general] `tag-provenance-design` — Design options for distinguishing explicit vs. inherited tags (a separate `explicit_tags` metadata key, or a per-antecedent contribution ledger) to make recomputation on justification removal possible.

## Beliefs

- `inherit-access-tags-merges-never-removes` — `_inherit_access_tags` (network.py:204) seeds its union with the node's existing `access_tags` (line 208) and writes the merged set back (line 216), so the method can add tags but can never remove one.
- `remove-justification-retains-inherited-tags` — After `Network.remove_justification`, a node keeps any access tags inherited from the removed justification's antecedents, because the removal path recomputes truth values and dependents but never refreshes access tags.
- `stale-tags-fail-closed` — Since visibility requires `access_tags ⊆ visible_to` (api.py:39-42), stale inherited tags cause false `PermissionError`s and false hiding, never unauthorized disclosure.
- `node-replacement-copies-old-tags-unconditionally` — The flow at api.py:690-691 copies the old node's `access_tags` into new-node metadata even when no tags were requested, freezing inherited tags onto rewritten/premise nodes.
- `propagation-machinery-is-direction-agnostic` — `_propagate_access_tags` (network.py:218) compares old vs. new tags per dependent (lines 229-231) and recurses on change, so it would propagate tag removals without modification if `_inherit_access_tags` were changed to recompute.
