---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Construct an explicit SL cycle via `net.add_node(..., justifications=[Justification(...)])` and observe whether the fixpoint produces `OUT`/`OUT` (Doyle-correct) or oscillates to `IN`/`OUT` depending on iteration order.

# Constructing an SL cycle to probe Doyle fixpoint behavior

## The experiment you're describing

An "explicit SL cycle" is a set of nodes whose SL justifications mutually reference each other. Two shapes matter:

| Shape | Arc pattern | What you test |
|---|---|---|
| **Positive cycle** | `A ← B` and `B ← A` (both inlist) | Doyle's skeptical fixpoint is `OUT/OUT` — no external grounding, so neither can be derived. A non-skeptical iterator starting from `IN` would land at `IN/IN`. |
| **Exclusive/default cycle** | `A unless B` and `B unless A` (both outlist) | Two stable fixpoints exist (`IN/OUT` and `OUT/IN`). Whichever you land on is decided by iteration order → no unique well-founded model. |

The Doyle-correct behavior is the first one (`OUT/OUT`), reached by a well-founded/skeptical fixpoint that starts from nothing-IN and only re-derives grounded nodes. The "oscillates to `IN/OUT`" you're worried about is what happens when `_compute_truth`/`_propagate` does an order-dependent confidence-propagating walk instead of a grounded reachability computation.

## How to construct it with `net.add_node`

The `Network.add_node` code shown in the observations is at `reasons/network.py` (the `def add_node(` around line 277 in that file). The upper-level `api.add_node` at `reasons/api.py:277` is a thin wrapper that accepts `--unless` and `--sl` flags (see `tests/test_outlist.py:TestOutlistAPI`). Both eventually end up here:

```python
from reasons import Justification
from reasons.network import Network

# --- Variant 1: positive cycle (expect OUT/OUT) ---
net = Network()
net.add_node("a", "A", justifications=[
    Justification(type="SL", antecedents=["b"]),
])
# 'b' doesn't exist yet → per test_outlist_node_not_in_network,
# missing nodes are treated as OUT → 'a' initialises to OUT
net.add_node("b", "B", justifications=[
    Justification(type="SL", antecedents=["a"]),
])
# 'a' exists and is OUT → 'b' initialises to OUT
print(net.nodes["a"].truth_value, net.nodes["b"].truth_value)
# If the code is Doyle-correct: OUT OUT

# --- Variant 2: exclusive/default cycle (expect oscillation / order dependence) ---
net2 = Network()
net2.add_node("a", "A", justifications=[
    Justification(type="SL", antecedents=[], outlist=["b"]),   # A unless B
])
# 'b' missing → OUT → 'a' initialises to IN
net2.add_node("b", "B", justifications=[
    Justification(type="SL", antecedents=[], outlist=["a"]),   # B unless A
])
# 'a' is IN → 'b' initialises to OUT. Now 'a' references 'b'
# (now OUT) — but add_node does NOT cascade, so 'a' stays IN.
print(net2.nodes["a"].truth_value, net2.nodes["b"].truth_value)
# Left IN/OUT. Now call net2.assert_node("a") and net2.retract("a")
# repeatedly to force _propagate across the cycle.
```

## What the code actually does on `add_node`

Look at the visible `Network.add_node` body:

1. It appends the new node's `id` into each antecedent's and outlist node's `dependents` set (the `for j in node.justifications: ... self.nodes[ant_id].dependents.add(id)` block).
2. It computes the *new* node's truth via `self._compute_truth(node)`.
3. **It does not call `_propagate`.** Compare with `retract`, `assert_node`, `supersede`, and `add_justification`, which all do. So a freshly-added node is not back-propagated into its antecedents. In Variant 2 above, adding `b` leaves `a` stale at `IN`.

That means the *only* place your cycle can actually be exercised is when a later `retract`/`assert`/`supersede` triggers `_propagate` starting from one of the cycle members. The description at `reasons/network.py:907` says it "Iterates to a fixpoint so cascading changes propagate regardless of" — that comment is the exact site you need to read.

## What determines `OUT/OUT` vs `IN/OUT`

The outcomes hinge on the bodies of two methods that **are not in the observation set**:

- `Network._compute_truth` (`reasons/network.py`) — how a node's value is decided from its justification list. A Doyle-correct implementation validates a justification as `IN` only if **all** antecedents are `IN` **and** **all** outlist nodes are `OUT`. A permissive implementation might instead just ask "any antecedent IN?" or "any outlist not IN?".
- `Network._propagate` (`reasons/network.py`, described at line 907) — the fixpoint loop. Two failure modes to look for:
  1. **No `visited` set**, so a cycle requeues forever → infinite loop or hitting an iteration cap mid-cycle → `IN/OUT`.
  2. **Depth-first / deque order dependence** with no re-check of "did the change actually shrink the set of supports" — you can converge on whichever of the two stable fixpoints the queue happens to hit first.

For a Doyle-correct fixpoint you need a **well-founded** computation (start from all-OUT and re-derive only nodes whose justification validates against *currently* `IN` supports), not a belief-propagation walk.

## Diagnostic checks to run

Once you have the two-node cycle loaded, run these three probes and record the truth values after each:

```python
state = lambda n: (n.nodes["a"].truth_value, n.nodes["b"].truth_value)

print("initial:        ", state(net2))        # after both add_node calls
net2.retract("a");  print("after retract a:", state(net2))
net2.assert_node("a"); print("after assert a: ", state(net2))
net2.retract("b");  print("after retract b:", state(net2))
net2.assert_node("b"); print("after assert b: ", state(net2))
```

If the sequence at any step flips `IN↔OUT` without settling, that's a non-well-founded fixpoint (order-dependent). If it always ends at `(OUT, OUT)` after assert-retract cycles, you have skeptical Doyle semantics.

## What the observations do *not* cover

- **`Justification` class body** — we only have the declaration at `reasons/__init__.py:7`. We cannot confirm the exact field defaults (`outlist` defaults to `[]`, `antecedents` to `[]`, `label`, `content_hash`).
- **`_compute_truth`** — not shown anywhere; this is the semantic core of skeptically evaluating a cycle.
- **`_propagate` body** — the comment at `reasons/network.py:907` is quoted but not the implementation.
- **A ready-made cycle test** — the search for `justifications=\[Justification` returned 0 regardless, but that's a false negative: `tests/test_outlist.py` and `tests/test_dialectical.py` both use the multi-line form `justifications=[\n    Justification(...)`. So the pattern exists; the regex simply misses newlines. Still, no test in the observed files constructs a **cycle** specifically. Every outlist test in `tests/test_outlist.py` uses an acyclic chain (Y → X → Z).
- **`Node` class** and its `dependents` semantics — shown only indirectly.

If you need a definitive answer, read `_compute_truth` and `_propagate` in `reasons/network.py` next.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — The core SL validator; decides whether a justification is satisfied given antecedents IN and outlist OUT, and whether the node as a whole is IN — this is what fixes the semantics of a cycle.
- [function] `reasons/network.py:_propagate` — The fixpoint loop that walks `dependents`; check for a `visited` set and whether the iteration is a monotone grounded walk or an order-dependent queue walk (which cause `OUT/OUT` vs `IN/OUT` respectively).
- [file] `reasons/network.py` — Contains the Doyle TMS algorithm, the truth-value computation, propagation, and the comment at line 907 about fixpoint iteration; the actual cycle behavior lives here.
- [file] `tests/test_outlist.py` — Canonical examples of `Justification(type="SL", ...)` construction with inlist/outlist; shows the missing-node-is-OUT convention (`test_outlist_node_not_in_network`) you'll rely on for cycle setup.
- [function] `reasons/__init__.py:Justification` — Dataclass/class signature for antecedents, outlist, type, label and content_hash — you need the exact field names and defaults to construct a correct cycle.

## Beliefs

- `add-node-does-not-propagate` — `Network.add_node` computes only the new node's truth value and never calls `_propagate`, so adding a node into an existing cycle does not retroactively update its antecedents.
- `missing-antecedent-treated-as-OUT` — A justification referring to a node not yet in `self.nodes` evaluates that antecedent/outlist member as OUT (confirmed by `tests/test_outlist.py:test_outlist_node_not_in_network`).
- `justification-class-is-in-reasons-init` — The `Justification` class is defined at `reasons/__init__.py:7`; the API-level `add_node` at `reasons/api.py:277` is a wrapper that maps `--unless`/`--sl` CLI args onto `Justification` instances.
- `sl-justification-has-two-conditions` — SL justifications require every antecedent IN **and** every outlist node OUT for the justification to be valid (docstring in `tests/test_outlist.py`, Doyle 1979 model referenced in `reasons/__init__.py:1`).
- `propagate-uses-dependents-graph` — `Network._rebuild_dependents` derives `dep.dependents` from all antecedent and outlist references, so any outlist change in one cycle member surfaces the other as a dependent and can be re-triggered during `_propagate`.
