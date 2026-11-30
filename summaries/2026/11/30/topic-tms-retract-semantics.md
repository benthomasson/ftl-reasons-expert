---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: How `Network.retract` cascades and why rewrite-before-retract avoids losing derived beliefs.

# How `Network.retract` Cascades and Why Rewrite-Before-Retract Saves Derived Beliefs

## 1. The retraction entry point

`Network.retract` (in `reasons/network.py`, inside `class Network`, roughly the middle of the visible excerpt) is deliberately small:

- Validates the node exists, raising `KeyError` otherwise.
- If the node is already `OUT`, it refreshes `metadata["_retracted"]`, `retracted_at`, and `updated_at` and returns `[]` — a no-op cascade.
- Otherwise it flips `truth_value` to `"OUT"`, stamps the same metadata, records an optional `retract_reason`, logs `("retract", node_id, reason)`, then does two crucial things:

```python
changed = [node_id]
self._log("retract", node_id, reason or "OUT")
# Propagate to dependents
changed.extend(self._propagate(node_id))
return changed
```

So `retract` is a **seeder**, not the cascade itself. It returns the retracted node ID plus everything `_propagate` reports. `assert_node` (in the same file, immediately after `retract`) is its mirror image — it flips to `IN`, clears `_retracted`, and calls `self._propagate(node_id)` again.

## 2. Where the causal fan-out lives

The module docstring at the top of `reasons/network.py` is explicit:

> "Retraction cascades: when a node goes OUT, dependents are recomputed."
> "Restoration: when a node comes back IN, dependents are recomputed."
> "Retracted nodes stay in the network (enables restoration without rederivation)."

`_propagate` is the routine that implements that. It is **not visible in the 500-line excerpt** (the file is 1,002 lines and the returned content cuts off right after `add_justification`), but its input contract is well constrained by the surrounding code:

- It must walk the **`dependents` reverse index** (`node.dependents`), because that is the only forward-link structure in the object model.
- It must decide whether each dependent's truth value changes by re-evaluating its justifications against current antecedents/outlist — i.e., calling `_compute_truth(node)`.
- When a dependent's value changes it must recurse into *its* dependents (same pattern as `_propagate_access_tags`, which uses a `deque` + `visited` set at lines ~232–250).
- Everything whose value changed is appended to the returned list, which `retract` concatenates with `[node_id]`.

The behavioural evidence in `tests/test_backtracking.py::TestBacktrackingInNogood::test_shared_premise_resolves_both` confirms the shape: with `A → B` and `A → C`, retracting `A` leaves `b` and `c` both `OUT`. `test_cascade_from_retracted_premise` shows the opposite: retracting `D` (which has zero dependents) does *not* cascade to `C` even though `C` is in the surrounding graph — cascade is strictly along the dependent edges, not along the whole graph.

## 3. The reverse index that makes cascade possible

Two places build `node.dependents`:

1. **`add_node`** — for every justification on the new node, it adds `id` to `self.nodes[ant_id].dependents` for each antecedent, and to `self.nodes[out_id].dependents` for each outlist entry. This is why `a.dependents == {"b"}` right after `add_node("b", ..., antecedents=["a"])` in `tests/test_dependents_integrity.py::TestRebuildDependents::test_single_dependency`.
2. **`_rebuild_dependents`** (`reasons/network.py`, line ~33) — the canonical recompute: it zeroes every `dependents` set, then re-derives it from `node.justifications[*].antecedents` and `[*].outlist`. `test_rebuild_clears_stale_entries` proves it wipes injected garbage.

`verify_dependents` (line ~63) is the read-only, no-repair checker; it compares the live `dependents` index against the implied one and returns error strings. The whole `tests/test_dependents_integrity.py::TestMutationPathIntegrity` class asserts `_propagate`'s input is clean across `add_node`, `retract`, `assert_node`, `add_justification`, `supersede`, `challenge`, `convert_to_premise`, `add_nogood`, and `summarize`. **If that index were stale, `_propagate` would walk the wrong graph and the cascade would silently miss dependents** — which is precisely the invariant those tests are guarding.

## 4. Why a naive retraction loses derived beliefs

Given a derived node `Y` whose SL justification has `D` in its antecedent list, when `retract(D)` runs:

1. `D.truth_value = "OUT"`.
2. `_propagate("D")` visits `Y` (because `D.dependents` contains `Y`).
3. `_compute_truth(Y)` evaluates the SL justification: the antecedent `D` is now OUT, so the justification fails.
4. If no other justification keeps `Y` IN, `Y.truth_value` becomes `"OUT"`.
5. `_propagate` recurses into `Y.dependents` — a transitive cascade.

`test_shared_premise_resolves_both` is the canonical example: retracting `A` kills `b` and `c` even though neither was the target. That is the "derived belief loss" the question is about — the belief `Y` didn't change semantically, but it lost its only support in the graph.

Restoration (`assert_node`) can revive `Y` *if* the support is intact and `_compute_truth` still produces `IN`. The docstring's "Retracted nodes stay in the network (enables restoration without rederivation)" is exactly this — nodes are never deleted, only flipped OUT — so re-asserting `D` re-propagates and `Y` can flip back. But this is fragile: if `Y`'s justification was edited/recomputed while `D` was OUT, or if `Y` was consumed by a dedup flow that *expected* `Y` to be IN, restoration may not return `Y` to its original state.

## 5. Why rewrite-before-retract fixes this

The dedup/repair flow is documented across four places:

- `reasons/repair_premises.py:41` — `"action" must be either "rewrite" or "retract".`
- `reasons/api.py:1842` — `# Find culprits before retraction for reporting`
- `reasons/api.py:4790` — `and either rewrites premises to match source material or retracts them.`
- `reasons/api.py:5573` — `"""Apply a reviewed dedup plan: rewrite justifications and retract duplicates."""`

The plan has two ordered phases:

1. **Rewrite justifications first** — for every dependent `Y` of the duplicate `D`, mutate `Y.justifications` so any antecedent/outlist entry that pointed at `D` now points at the surviving duplicate `D'`.
2. **Then retract `D`** via `Network.retract`.

Ordering matters because of §4. If you retract `D` first:

- `_propagate("D")` fires immediately, `_compute_truth(Y)` sees `D` is OUT, `Y` flips OUT, and the cascade runs to `Y`'s dependents.
- Rewriting `Y`'s justification *after* the fact is purely cosmetic: it changes what `_compute_truth(Y)` would compute on the *next* propagation, but `Y` is currently OUT and nothing will re-evaluate it unless someone calls `assert_node("Y")` (which itself needs an `_propagate` from a live source). The original derived belief value is lost as an observable of the retraction.

By contrast, if you rewrite first:

- `Y`'s justification now lists `D'` (still IN) as its antecedent.
- `D.dependents` may still contain `Y` (rewrite only touches justification edges, not the index — `_rebuild_dependents` or an equivalent update should be re-run; note `tests/test_dependents_integrity.py` is the place that catches drift).
- `retract(D)` runs `_propagate("D")`. It visits `Y`, calls `_compute_truth(Y)`, sees the antecedent set is now `{D'}` which is IN, and returns `IN`. `Y.truth_value` is unchanged → it is **not added to `changed`** → cascade stops at `Y`. Derived beliefs and everything downstream survive.

The tests encode exactly this contract:

- `tests/test_derive.py:751` — `"""Derived beliefs that depended on a retracted duplicate survive via rewrite."""`
- `tests/test_derive.py:852` — `"""Apply a dedup plan: rewrites justifications and retracts."""`

The invariant is: **only retract a node whose support has already been redirected.** Retraction is a destructive graph operation under `_propagate`; rewrite is the non-destructive edge surgery that preserves truth-value semantics for downstream nodes.

## 6. One additional funnel

`add_nogood` (in `reasons/network.py`, after `find_culprits`) resolves contradictions by choosing a premise with the lowest `_entrenchment` and calling `self.retract(victim_id)` — not a bespoke path. So the same `_propagate` cascade that runs on an explicit `retract` also runs after dependency-directed backtracking. That means any correctness improvement to the cascade (e.g., pre-rewrite justifications) automatically applies to nogood resolution too, and any bug in `_propagate` poisons both `retract` and `add_nogood`.

## 7. What the observations don't show

- The body of `_propagate` (below the 500-line excerpt cutoff) — the actual BFS, `visited` set, and change-detection logic are inferred, not observed.
- `_compute_truth` itself, which is where "antecedent OUT → justification fails" is decided.
- The implementation of `apply_dedup_plan` at `reasons/api.py:5573` — the rewrite step is described only by docstring and test names.
- Whether the dependents index is rebuilt between the rewrite phase and the retract phase (this is the integrity gap `tests/test_dependents_integrity.py` is designed to catch, but the specific call site isn't shown).

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The cascade walker; its `visited`/ordering guarantees determine whether diamond graphs retract correctly and whether restoration is symmetric with retraction.
- [file] `reasons/network.py` — Especially `_compute_truth` and `add_justification`: these define what "a dependent stays IN" means, which is the predicate rewrite-before-retract is trying to preserve.
- [function] `reasons/api.py:apply_dedup_plan` — The two-phase rewrite-then-retract implementation; check whether `_rebuild_dependents` is called between phases.
- [file] `tests/test_derive.py` — Lines ~751 and ~852 encode the survivor-of-rewrite invariant; useful as a specification you can generalize.
- [general] `dependents-index-integrity` — How `verify_dependents` is wired into save/load and mutation paths, since `_propagate` correctness depends entirely on this reverse index being clean.

## Beliefs

- `retract-is-single-funnel-for-backtracking` — `Network.add_nogood` resolves contradictions by calling `Network.retract(victim_id)`, so explicit retraction and nogood backtracking share the same `_propagate` cascade.
- `retract-propagates-via-dependents-index` — `Network.retract` sets the node OUT, seeds `changed = [node_id]`, and extends it with `self._propagate(node_id)`, which walks the forward `node.dependents` sets populated by `add_node` and `_rebuild_dependents`.
- `retract-preserves-node-in-network` — `retract` only flips `truth_value` and metadata; it never removes the node from `self.nodes`, which is what lets `assert_node` restore it without rederivation.
- `retract-is-idempotent-and-metadata-only-on-repeat` — A second `retract` on an already-OUT node returns `[]` after only refreshing `_retracted`, `retracted_at`, and `updated_at`; it does not re-run `_propagate`.
- `rewrite-before-retract-prevents-derived-cascade` — Dedup plans rewrite a dependent's justifications to point at a surviving duplicate before calling `retract` on the old duplicate, so `_compute_truth` returns IN for the dependent and `_propagate` halts at that node instead of cascading OUT to it and its dependents.
