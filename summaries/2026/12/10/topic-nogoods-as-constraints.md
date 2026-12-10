---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: The mental model for what a "nogood with ≥2 nodes" means in this RETE-like dependency network, and why 0- and 1-node nogoods are rejected here but not in `add_nogood`.

# Mental model: what a "nogood with ≥2 nodes" means here

## The primitive: a nogood is a forbidden conjunction

`Nogood` is defined in `reasons/__init__.py:53` and carries `id`, `nodes: list[str]`, `discovered`. Semantically it is a **conflict clause**: the set of nodes must not all be `IN` at the same time. Read it as

```
NOT( n1 AND n2 AND ... AND nk )
```

That is the same role a "nogood" plays in an ATMS/RETE-style TMS: it records *why* a particular combination of beliefs is inconsistent, so the truth-maintenance engine can decide which assumption to give up. `Network.add_nogood` (`reasons/network.py:380`) is the place where this actually gets acted on:

1. Record the nogood (with de-duplicating ID generation — see `tests/test_nogood_id.py`).
2. Compute `all_in = all(node.truth_value == "IN" for node in node_ids)`.
3. If all are `IN`, call `find_culprits` (`reasons/network.py:340-378`) to rank candidate premises by entrenchment, retract the least entrenched one, and fall back to the least-dependent member of `node_ids` if no culprits are found.

## What "≥2 nodes" means in that mental model

With **two or more nodes** a nogood has actual content:

- **Semantically**, a contradiction is between *at least two* claims — it takes two to disagree.
- **Operationally**, there is a real choice. `find_culprits` returns a ranked list, and the fallback picks the least-dependent member of the set. The whole point of dependency-directed backtracking is to pick *which* assumption to drop. `tests/test_network.py` `TestNogood::test_nogood_retracts_one` shows this exactly: `["a", "d"]` ends with one of the two nodes `OUT`.

The ID of a 3-node nogood is `nogood-x-y-z` (see `tests/test_nogood_id.py::test_three_node_nogood`), confirming that the size of the set is meaningful to the data model.

## Why 0- and 1-node nogoods are degenerate

- **1 node** — `NOT(n1)` just says "n1 must never be IN." There is nothing to choose between. Worse, `find_culprits(["n1"])` on a *derived* node traces to n1's **premises** and would blame one of them, which is backwards for a constraint that says n1 itself is bad. A single-node nogood is conceptually identical to `retract("n1")` or `challenge("n1", ...)` (`reasons/network.py:402`/`reasons/network.py:590`), which already exist with clearer semantics.
- **0 nodes** — `NOT()` is vacuously false: the empty conjunction is always true, so "the empty set is forbidden" means nothing. It is also a latent crash in `add_nogood`: `all([])` is `True`, `find_culprits([])` returns `[]` because there are no premises to walk, and then the fallback executes `candidates = []; victim_id = candidates[0][0]` → `IndexError`.

So the `≥2` rule is not an arbitrary guard — it is the *minimum size at which the object has both meaning and non-degenerate resolution behavior*.

## Why the rejection lives *above* `add_nogood`

`add_nogood` (`reasons/network.py:380`) is a **mechanical primitive**. Its job is to faithfully record whatever nogood a caller asserts, then run the resolver. It validates **existence** (`if nid not in self.nodes: raise KeyError(...)`) and **uniqueness** (`tests/test_nogood_id.py::test_duplicate_gets_suffix`), but *not* cardinality or semantic "is this a real conflict." That is deliberate — the invariant is enforced at the layers that *derive* nogoods:

| Layer | Check | Why it belongs there |
|---|---|---|
| `reasons/contradictions.py:102` | `if len(claims) >= 2:` before emitting | Contradiction detection needs at least two claims to detect anything |
| `reasons/contradictions.py:235` | `if len(cluster_ids) < 2:` skip | Clustering a single node is not a contradiction |
| `reasons/import_agent.py:247` | `if len(valid_nodes) >= 2 and nogood_id not in existing_ids:` | Imported JSON/MD nogoods must have ≥2 resolvable nodes |
| `reasons/import_beliefs.py:284` | `if len(valid_nodes) >= 2:` | Same for markdown belief imports |
| `reasons/mcp_server.py:430` | docstring: "(at least 2)" | Public contract stated at the LLM-facing boundary |

The `api.add_nogood` at `reasons/api.py:1831` and the pg adapter at `reasons/pg.py:2037` likewise delegate to `Network.add_nogood` without re-validating size, so `add_nogood` remains a low-level "store + resolve" primitive. This is a **"primitive stores, callers enforce" split**: the resolver assumes a non-empty, conflict-shaped set; the detection/import layers guarantee that assumption before calling down.

A related design choice in the same codebase: `reasons/derive.py:635-636` rejects proposed conclusions with `len(antecedents) < 2` ("derived beliefs require at least 2 antecedents"). Same reasoning — a derivation needs at least two things to relate, and the derivation builder enforces it there rather than at `add_node`.

## Summary

A nogood is a **forbidden conjunction** over a set of `IN` nodes. It requires **≥2 nodes** because below that the clause either collapses to a plain retraction (1 node) or is vacuous (0 nodes), and because the backtracking resolver needs a set to choose among. `Network.add_nogood` is a permissive storage+resolution primitive; the ≥2 invariant is enforced by the layers that actually *infer* or *import* conflicts — `contradictions.py`, `import_agent.py`, `import_beliefs.py`, and documented in `mcp_server.py`.

### What the observations don't show

- The body of `reasons/api.py:1831` (`api.add_nogood`) — we only see the signature and the delegation at line 1850. It appears to be a thin wrapper, but that's inferred.
- The implementation of `reasons/pg.py:2037` — whether the Postgres backend also enforces a size check before delegating is not shown.
- Any negative test that feeds `[]` or a single-node list to `add_nogood`. The 0-node→`IndexError` behavior above is derived from reading `Network.add_nogood` and `find_culprits`, not from a test.

## Topics to Explore

- [function] `reasons/network.py:find_culprits` — Explains the entrenchment-ranked backtracking that consumes the nogood's node set; the ≥2 invariant exists to make this choice non-trivial
- [function] `reasons/network.py:add_nogood` — The primitive that shows exactly which checks it *does* perform (existence, uniqueness) and which it leaves to callers
- [file] `reasons/contradictions.py` — The detection pipeline that decides a set of claims becomes a nogood; see lines 102 and 235 for the ≥2 gates
- [file] `reasons/import_beliefs.py` — The markdown-import path that rejects `<2` valid nodes before ever reaching `add_nogood`
- [file] `reasons/pg.py` — The Postgres backend adapter; check whether `PgNetwork.add_nogood` mirrors the permissive primitive or adds validation

## Beliefs

- `nogood-requires-at-least-two-nodes-to-be-meaningful` — A `Nogood` is a forbidden conjunction; size <2 collapses to retraction or vacuous truth, which is why importers enforce `len(valid_nodes) >= 2`.
- `add-nogood-does-not-validate-cardinality` — `Network.add_nogood` (`reasons/network.py:380`) checks node existence and uniqueness but never `len(node_ids) >= 2`; callers must enforce the invariant.
- `contradiction-detection-gates-at-two-claims` — Both `reasons/contradictions.py:102` (`len(claims) >= 2`) and `reasons/contradictions.py:235` (`len(cluster_ids) < 2` skip) refuse to emit a nogood for fewer than two claims.
- `zero-node-nogood-crashes-in-fallback` — With `node_ids == []`, `all([])` is `True`, `find_culprits([])` returns `[]`, and the fallback `candidates[0][0]` in `add_nogood` raises `IndexError`.
- `one-node-nogood-is-equivalent-to-retract` — A single-node nogood has no choice to make and, on derived nodes, `find_culprits` would blame premises rather than the node itself — the role is already served by `retract` / `challenge`.
