---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: the `active`/`inactive` two-node circuit breaker; trace how retracting `active` flows through `_compute_truth` to defeat every prefixed belief.

# The `active`/`inactive` Circuit Breaker: What the Observations Support — and What They Don't

## Bottom line

**The observations do not contain the circuit-breaker implementation.** All five targeted searches came back empty:

| Search | Target | Result |
|---|---|---|
| `locate_compute_truth` | `_compute_truth` | 0 definitions |
| `find_circuit_breaker_refs` | "circuit" | 0 matches |
| `find_active_inactive_handling` | "active" | 0 matches |
| `find_prefix_mechanism` | "prefix" | 0 matches |
| `find_retraction_paths` | "retract" | 0 matches |

And these zeros **cannot be trusted as evidence of absence**, because "retract" demonstrably appears in *both* files that were captured: `CLAUDE.md` documents `uv run reasons retract NODE # mark OUT + cascade`, and `tests/test_defeat_with_scope.py` calls `api.retract_node(scope_id, db_path=str(db))` at ≈ line 117. A search for "retract" returning 0 while both captured artifacts contain it means the searches were scoped to something other than the real source tree. The correct conclusion is **capture failure, not missing feature**.

So: below is (1) the breaker reconstructed from the Doyle-TMS semantics `CLAUDE.md` documents, (2) the closest captured analog — the `defeat_with_scope` cascade — which exercises the exact propagation path the breaker rides on, and (3) the specific artifacts we'd need to finish the trace.

## The breaker, reconstructed from documented semantics

`CLAUDE.md` pins down the rules `_compute_truth` must implement:

- *"Justification: … SL = all antecedents must be IN AND all outlist must be OUT"*
- *"Premise: A node with no justifications — IN by default"*
- *"Outlist: Non-monotonic reasoning — 'believe X unless Y is believed'"*
- *"A node is IN if ANY justification is valid"*
- *"BFS propagation ensures all dependents are recomputed when a node changes"*
- *"Retracted nodes stay in DB (Doyle's insight: enables restoration without rederivation)"*

Given those rules, the canonical two-node breaker is:

1. **`active`** — a premise (zero justifications), therefore IN by default. The breaker's handle.
2. **`inactive`** — the complement, encoded the way Doyle encodes negation: a single SL justification with **no antecedents and `active` in its outlist** — `SL()({active})`. By the SL rule, `inactive` is IN exactly when `active` is OUT. Exactly one of the pair is IN at any moment; that's the "two-node" toggle.

"Prefixed beliefs" are nodes whose support is routed through the breaker. Two wirings produce "retracting `active` defeats every prefixed belief":

- **Antecedent wiring**: each prefixed belief's SL justification lists `active` among its antecedents.
- **Outlist wiring**: each prefixed belief lists `inactive` in its outlist ("believe X unless `inactive` is believed").

## The retraction trace, step by step

1. **`retract active`** — the node is marked OUT and stays in the DB. BFS propagation is seeded with `active`'s dependents ("BFS propagation ensures all dependents are recomputed when a node changes").
2. **`_compute_truth(inactive)`** — empty antecedent list passes vacuously; `active` is now OUT, so the outlist condition is satisfied. `inactive` flips **OUT → IN**. Its dependents are enqueued.
3. **`_compute_truth(<each prefixed belief>)`** — every justification is re-evaluated. Under antecedent wiring, the `active` antecedent is OUT → invalid. Under outlist wiring, the `inactive` outlist member is IN → invalid. Because *"a node is IN if ANY justification is valid,"* the belief goes OUT only when **every** justification fails — so the breaker must gate all of them.
4. **Transitive cascade** — each newly-OUT prefixed belief enqueues *its* dependents; anything derived solely from prefixed beliefs also goes OUT.
5. **Restore** — `assert active` → `inactive` OUT → prefixed justifications revalidate → IN, with no rederivation, because the retracted nodes were retained.

That's the mechanism the documented semantics dictate. But I cannot show you the actual `_compute_truth` loop, the queue, or the prefix bookkeeping — none of it was captured. `_compute_truth` is almost certainly a method on the Network class in `reasons/network.py` (per `CLAUDE.md`: *"network.py — Network class — dependency graph + propagation"*), but that file wasn't read.

## The captured analog: `defeat_with_scope` rides the same path

`tests/test_defeat_with_scope.py` (306 lines; only the first 200 were captured) exercises the same propagation machinery with the polarity inverted. In `test_challenge_scope_restores_target` (≈ lines 95–122):

1. `target` is derived via `sl="p1,p2"` → IN.
2. `api.defeat_with_scope("target", 0, ...)` builds a three-part structure:
   - **Scope beliefs** — new *premises* (IN, `justifications == []` per `test_scope_beliefs_are_premises`, ≈ lines 41–65), with metadata `scope_of` and `for_defeater`.
   - **A defeater** — a *derived* node whose single justification is SL over the scope-belief IDs (`test_defeater_is_derived`, ≈ lines 68–92: `j["type"] == "SL"`, `j["antecedents"] == result["scope_belief_ids"]`), with metadata `defeats_node` and `defeats_justification == 0`.
   - Result: `target` flips IN → OUT (`test_defeat_with_scope_basic`, ≈ lines 7–38).
3. `api.retract_node(scope_id)` (≈ line 117) triggers the cascade, asserted in order: scope belief **OUT** → defeater **OUT** → `target` back **IN** (≈ lines 119–122).

Two structural facts fall out that matter for the breaker question:

- **Defeat is adjudicated per-justification, not per-node.** The defeater's metadata pins `defeats_justification == 0`. That implies the validity predicate inside `_compute_truth` is something like: `valid(j) = all antecedents IN ∧ all outlist OUT ∧ no IN defeater targeting j`. That is the exact hook a single `inactive` node could use to invalidate a whole family of justifications at once.
- **The support chain is premise → derived suppressor → suppressed beliefs.** The breaker is the same chain read in the opposite direction: retracting the premise raises the suppressor (`inactive`) and thereby defeats the prefixed beliefs; retracting a scope belief collapses the suppressor and restores the target.

Two more caveats worth flagging:

- `CLAUDE.md`'s project-structure test list does **not** include `test_defeat_with_scope.py` (it enumerates 13 test files and claims "211 tests covering all features"). The defeat-with-scope feature postdates the doc snapshot — a breaker feature could live in that same undocumented region.
- The test-file capture truncates at line 200, mid-`test_scope_ids_are_unique`. The remaining ~106 lines are unseen and could contain breaker-specific tests.

## What's missing

1. `reasons/network.py` — the Network class, `_compute_truth`, the BFS propagation loop, and the justification-validity predicate (including any defeater check).
2. `reasons/api.py` — implementations of `retract_node`, `defeat_with_scope`, `assert_node`, `propagate`.
3. Wherever "prefixed" beliefs get wired — possibly `reasons/import_beliefs.py` (the beliefs.md parser) or `reasons/cli.py`, if the prefix is an import-time convention.
4. Any test or doc mentioning `active`/`inactive`/prefix/circuit — lines 200–306 of `test_defeat_with_scope.py` are a start.

## Topics to Explore

- [file] `reasons/network.py` — Almost certainly defines `_compute_truth` and the BFS propagation queue; this is where the SL antecedent/outlist validity check and any defeater-awareness live.
- [function] `reasons/api.py:retract_node` — Step one of the trace: how a retraction is recorded and how the propagation seed set is built; the captured tests only show its effects.
- [function] `reasons/api.py:defeat_with_scope` — Constructs the premise → defeater → defeated chain that is the captured structural analog of the breaker wiring.
- [file] `tests/test_outlist.py` — Documents the non-monotonic outlist encoding that `inactive`'s `SL()({active})` justification depends on.
- [general] `circuit-breaker-wiring` — Determine whether prefixed beliefs gate on `active` as an SL antecedent or on `inactive` via the outlist, and where the prefix convention is applied (import time vs. explicit API).

## Beliefs

- `sl-justification-requires-antecedents-in-and-outlist-out` — An SL justification is valid only when every antecedent node is IN and every outlist node is OUT; this single rule drives both the retraction cascade and the breaker.
- `node-in-requires-any-valid-justification` — A derived node is IN iff at least one of its justifications is valid, and a node with no justifications (a premise) is IN by default, so defeating a node requires invalidating all of its justifications.
- `scope-belief-retraction-causes-target-restoration` — Retracting a scope belief flips its defeater OUT and restores the defeated node to IN, as asserted in sequence in `test_challenge_scope_restores_target` (tests/test_defeat_with_scope.py ≈ lines 116–122).
- `defeater-targets-justification-index` — `defeat_with_scope` defeaters are derived nodes whose metadata pins `defeats_node` and `defeats_justification`, meaning defeat is adjudicated per-justification inside truth computation, not per-node.
- `retracted-node-retention-enables-restoration` — Retracted nodes are kept in the SQLite DB, so re-asserting a support node restores dependents by recomputation rather than rederivation.
