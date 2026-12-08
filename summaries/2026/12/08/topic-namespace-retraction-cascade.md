---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Trace how retracting `ns:active` propagates OUT to namespace-scoped justifications and dependent beliefs.

## Trace: retracting `ns:active`

> Caveat: the observations do not include the exact bodies of `Network.retract`, `api.retract_node`, or the recomputation loop. The trace below is what the observed API contracts, docstrings, reverse-index code, and tests imply.

### 1. Namespace scope is encoded as an ordinary dependency on `ns:active`

Namespace scoping is not a separate inference mechanism. It is lowered into normal justifications:

- `_resolve_namespace(node_id, namespace)` prefixes an unqualified node ID with the namespace, e.g. `foo` becomes `ns:foo`, but leaves already-qualified IDs alone because they contain `:` (`reasons/api.py:105-112`).
- `ensure_namespace(namespace)` ensures a `namespace:active` premise exists. Its docstring explicitly says namespace beliefs depend on it and retracting it cascades OUT (`reasons/api.py:216-221`).
- `api.add_node(..., namespace=...)` says the namespace prefix is applied and a dependency on `ns:active` is added (`reasons/api.py:305,337`).
- More specifically, `add_node` adds `ns:active` as an antecedent to the justification (`reasons/api.py:350`).
- If no explicit justification was supplied, it creates an SL justification depending on `ns:active` (`reasons/api.py:357`).

So a namespace-scoped justification becomes something like:

```text
SL(antecedents=[ns:active, ...other antecedents...])
```

or, when no SL was supplied:

```text
SL(antecedents=[ns:active])
```

`ns:active` is therefore an **inlist** antecedent, not an outlist member. The SL validity rule requires all antecedents to be IN and all outlist nodes to be OUT (`reasons/__init__.py:12-21`; confirmed by `tests/test_outlist.py`).

### 2. The reverse dependency index records who depends on `ns:active`

`Network._rebuild_dependents()` rebuilds the `dependents` reverse index from justifications (`reasons/network.py:27-39`). For each justification antecedent, the antecedent node gets the dependent node ID added to its `node.dependents` set (`reasons/network.py:39`).

Thus after namespace-scoped nodes are created, `ns:active.dependents` contains the IDs of namespace-scoped nodes whose justifications mention `ns:active` as an antecedent. This is what lets the network find affected nodes when `ns:active` changes.

The `Belief` structure also stores `dependents` as a reverse index (`reasons/__init__.py:38`).

### 3. Retracting `ns:active` flips it OUT and triggers recomputation

Retraction is documented as a cascade operation:

- `mcp_server.py:147` describes retracting a belief as “cascading OUT to all dependents.”
- `network.py:6-7` says retraction cascades: when a node goes OUT, dependents are recomputed.

Tests exercise the same mechanism via `Network.retract(...)` and observe a returned `changed` set containing affected nodes, e.g. `test_retract_outlist_node_restores_dependent` and `test_outlist_cascade_through_chain` in `tests/test_outlist.py`.

So retracting `ns:active` sets `ns:active.truth_value = "OUT"` and schedules recomputation of nodes listed in `ns:active.dependents`.

### 4. Namespace-scoped justifications become invalid

Because `ns:active` was injected as an antecedent, retracting it violates the SL antecedent requirement. Any justification that lists `ns:active` as an antecedent is no longer valid while `ns:active` is OUT.

For a namespace-scoped node `ns:foo` whose justification is:

```text
SL(antecedents=[ns:active, ...])
```

the recomputation sees `ns:active` is OUT, so that justification fails. If no other valid justification supports `ns:foo`, the node’s truth value becomes OUT.

If the node has an alternate valid justification, it can remain IN. The test `test_alternate_justification_survives_outlist` demonstrates the general multiple-justification rule: a node stays IN if at least one justification remains valid (`tests/test_outlist.py`).

### 5. The OUT status then propagates to dependent beliefs

Once a namespace-scoped node goes OUT, the cascade continues:

1. `ns:active` goes OUT.
2. Namespace-scoped nodes with `ns:active` in their inlist are recomputed; those without alternate support go OUT.
3. Nodes that depend on those namespace-scoped nodes are recomputed in turn.
4. The process repeats until no more truth values change.

This is the same cascade shape demonstrated by `test_outlist_cascade_through_chain`, where a status change to one node causes a dependent node to change, and then a further dependent to change (`tests/test_outlist.py`). The `derive.py` documentation also states the general rule: when a base premise is retracted, derived conclusions depending on it cascade OUT (`reasons/derive.py:37`).

### 6. Important contrast: `ns:active` is an antecedent, not an outlist node

If `ns:active` were in a justification’s `outlist`, retracting it would have the opposite effect: the dependent would become valid because outlist nodes must be OUT. The tests show this explicitly:

- `test_retract_outlist_node_restores_dependent`: retracting an outlist node restores the dependent (`tests/test_outlist.py`).
- `test_outlist_with_inlist_both_fail`: an SL justification with an antecedent that is OUT fails regardless of the outlist (`tests/test_outlist.py`).

For namespace scoping, the observed `add_node` comments say `ns:active` is added as an **antecedent** (`reasons/api.py:350`), so retracting it propagates OUT, not IN.

### Summary path

```text
api.add_node(namespace="ns")
  -> ensure ns:active premise
  -> prefix node id as ns:<id>
  -> add ns:active to justification antecedents
  -> Network._rebuild_dependents records ns:active.dependents += {ns:<id>}

retract ns:active
  -> ns:active.truth_value = OUT
  -> recompute nodes in ns:active.dependents
  -> SL justifications containing ns:active fail
  -> affected namespace-scoped nodes go OUT unless alternate justification exists
  -> their dependents are recomputed recursively
  -> cascade continues through ordinary dependent beliefs
```

## Topics to Explore

- [function] `reasons/network.py:retract` — Shows the exact cascade algorithm: how the changed set is collected, how dependents are queued, and recomputation order.
- [function] `reasons/network.py:_rebuild_dependents` — Builds the reverse dependency index used by retraction; inspect whether outlist edges are also indexed.
- [function] `reasons/api.py:add_node` — Confirms exactly how `ns:active` is injected into explicit justifications and what happens with multiple justifications.
- [function] `reasons/api.py:ensure_namespace` — Shows how the `namespace:active` premise is created and whether it is idempotent.
- [general] `cross-namespace-dependencies` — Investigate how `_resolve_namespace`’s “skip prefix if `:` present” rule affects dependencies on another namespace’s active gate.

## Beliefs

- `ensure-namespace-creates-namespace-active-premise` — `ensure_namespace(namespace)` ensures a `namespace:active` premise exists (`reasons/api.py:216-221`).
- `namespace-scoped-add-node-requires-ns-active` — `api.add_node(..., namespace=...)` adds `ns:active` as an antecedent or creates an SL justification on it (`reasons/api.py:337-357`).
- `retraction-cascades-through-dependents` — Retraction recomputes nodes recorded in the `dependents` reverse index and returns changed nodes (`reasons/network.py:6-7,27-39`; `tests/test_outlist.py`).
- `sl-justification-requires-all-antecedents-in` — An SL justification fails when any antecedent is OUT (`tests/test_outlist.py:test_outlist_with_inlist_both_fail`).
- `alternate-justification-prevents-out` — A dependent remains IN if another valid justification still supports it (`tests/test_outlist.py:test_alternate_justification_survives_outlist`).
