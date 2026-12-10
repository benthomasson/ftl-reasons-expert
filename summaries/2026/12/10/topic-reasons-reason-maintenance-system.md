---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Understanding the IN/OUT cascade semantics behind `find_similar_out` explains why retracted-belief collisions are treated specially.

## Why `find_similar_out` cares about OUT nodes

`find_similar_out` lives in the derivation/import path, not in the core TMS propagation loop:

- Defined at `reasons/derive.py:605` as `find_similar_out(proposal_id, nodes, threshold=0.5)`.
- Called during derivation at `reasons/derive.py:638`: `similar = find_similar_out(p["id"], nodes)`.
- When a match is found, the proposal is skipped at `reasons/derive.py:641` with a reason like `"similar to retracted belief: {best_id} ({best_sim:.0%} overlap)"`.

The function’s name and tests show its scope: it finds proposals whose IDs are similar to existing **OUT** beliefs, not IN beliefs. The tests at `tests/test_derive.py:634` verify it catches variant IDs; `tests/test_derive.py:647` verifies it ignores IN beliefs; `tests/test_derive.py:657` verifies no-match behavior.

That OUT-only behavior is not arbitrary. It follows from how IN/OUT cascading works.

## IN/OUT is a computed graph state

In this RMS, `IN` means “currently believed” and `OUT` means “retracted / not currently believed” (`reasons/ask.py:23`, `:58`, `:82`). A node’s truth value is computed from its justifications:

- An SL justification requires all antecedents to be IN and all `outlist` nodes to be OUT (`reasons/__init__.py:12`, `:21`).
- The outlist gives non-monotonic “believe X unless Y” semantics (`reasons/__init__.py:15`).
- When a premise is retracted, derived conclusions that depend on it cascade OUT (`reasons/derive.py:37`).
- Conversely, when an outlist node goes IN, the dependent belief goes OUT; when that outlist node is retracted again, the dependent can be restored. This is covered by the cascading tests in `tests/test_outlist.py`, e.g. `test_assert_outlist_node_retracts_dependent` and `test_retract_outlist_node_restores_dependent`.

The core `Network` makes this propagation explicit:

- `Network.retract` marks a node OUT and calls `_propagate` to update dependents.
- `Network.assert_node` marks a node IN and propagates restoration.
- `Network._rebuild_dependents` registers dependents for both `j.antecedents` and `j.outlist`, so both positive and negative dependencies can trigger recomputation.

Retracted nodes are not deleted. The `reasons/network.py` module docstring says retracted nodes stay in the network so they can be restored without rederivation. `retract` also records metadata such as `_retracted` and `retracted_at`. That means an OUT node is still a live graph object with its original ID, justifications, dependents, and possible future restoration path.

## Why a variant ID colliding with an OUT belief is dangerous

Because OUT nodes remain alive, a new proposal whose ID is merely similar to an existing OUT node is not just a naming issue. It can create a semantic duplicate of a dormant belief:

1. The old node remains OUT and may later be restored by an outlist change or antecedent restoration.
2. The new variant node might be added as a separate IN belief.
3. The dependency graph is ID-based: antecedents and outlist entries reference exact IDs. A new variant ID does not participate in the old node’s justification edges, so it bypasses the old node’s retraction/restoration semantics.
4. Later, both the old restored node and the new variant node could represent the same belief, violating the TMS invariant that a belief has a single current truth value and a single dependency identity.

Exact ID collisions are already blocked by `Network.add_node`, which raises `ValueError(f"Node '{id}' already exists")`. But similar-but-not-identical IDs can slip past that guard. `find_similar_out` exists to catch that case specifically for OUT beliefs, where the collision would effectively resurrect or fork a retracted belief.

This is why `reasons/derive.py:641` treats the collision specially: rather than adding a duplicate variant of a retracted belief, derivation records a skip reason. The retracted belief stays retracted, and its future restoration semantics remain intact.

The exact similarity metric behind `find_similar_out` and the body of `_propagate` are not included in the observations, but the cascade contract is clear from the docs, `Network.retract` / `assert_node` calls, and the outlist tests.

## Topics to Explore

- [function] `reasons/derive.py:find_similar_out` — Inspect the similarity metric, threshold behavior, and how it filters to OUT nodes only.
- [function] `reasons/network.py:_propagate` — See the actual queue-based cascade implementation behind `retract` and `assert_node`.
- [file] `tests/test_outlist.py` — Confirms outlist-driven retraction and restoration behavior, including multi-justification survival.
- [file] `tests/test_derive.py` — Shows the intended contract of `find_similar_out`: catches variant OUT IDs, ignores IN beliefs, and returns no match when appropriate.
- [general] `retraction-restoration-semantics` — Explore how OUT nodes persist in the network and later become IN again without rederivation.

## Beliefs

- `find-similar-out-is-out-only` — `find_similar_out(proposal_id, nodes, threshold=0.5)` is intended to match similar OUT beliefs and is tested to ignore IN beliefs at `tests/test_derive.py:647`.
- `outlist-invalidates-when-in` — An SL justification is valid only when every outlist node is OUT; if an outlist node goes IN, the dependent belief goes OUT.
- `retraction-propagates-to-dependents` — `Network.retract` marks a node OUT and calls `_propagate`, returning the changed node IDs.
- `outlist-nodes-are-cascade-dependencies` — `Network._rebuild_dependents` adds reverse dependency edges for both `j.antecedents` and `j.outlist`.
- `retracted-nodes-remain-restorable` — Retracted nodes stay in `self.nodes` with metadata such as `_retracted` and `retracted_at`, enabling later restoration.
- `derive-skips-similar-retracted-beliefs` — At `reasons/derive.py:641`, derivation skips a proposal when `find_similar_out` finds a similar retracted belief, recording overlap in the skip reason.
