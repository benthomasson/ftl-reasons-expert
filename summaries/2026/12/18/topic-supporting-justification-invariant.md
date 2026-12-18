---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Define and property-test the invariant that every `IN` node with justifications has a valid, current supporting index.

## The invariant, defined

The phrase "supporting index" most literally maps to a schema-level fact in this codebase: `nodes` has a column `supporting_justification INTEGER DEFAULT NULL`, migrated by `_init_schema()` in `reasons/storage.py`. On the in-memory side that field is `node.supporting_justification`, and it is persisted verbatim by `Storage.save()`:

```python
# reasons/storage.py, save()
self.conn.execute(
    "INSERT INTO nodes (id, text, truth_value, supporting_justification, ...)",
    (... node.supporting_justification ...),
)
```

That integer is an index into `node.justifications`. It answers the question **"of the possibly-many justifications on this node, which one is currently keeping it IN?"** — i.e., which single justification is the *current* reason the node has `truth_value == "IN"`.

The invariant to state, then, is a three-part conjunction. Let `n` range over `network.nodes.values()` in `reasons/network.py`. Call a justification `j` on node `n` **satisfied** iff, given the current `truth_value` of every node:

- `SL`/`CP`: every `a in j.antecedents` has `truth_value == "IN"`, and every `o in j.outlist` has `truth_value == "OUT"` (per `reasons/__init__.py:20` — antecedents "must be IN").
- `ANY`: at least one such group holds (per the docstring at `reasons/__init__.py:30`: "A node is IN if ANY of its justifications is valid").

### Invariant I_support (validity)

For every node `n`:

- **Premise case.** If `n.justifications == []` then `n.truth_value == "IN"` is permitted with `n.supporting_justification is None` — premises are IN by default (`reasons/__init__.py:31`). The invariant is silent here.
- **Derived-but-IN case.** If `n.truth_value == "IN"` **and** `n.justifications` is non-empty, then:
  1. `n.supporting_justification is not None`;
  2. `n.supporting_justification` is an `int` with `0 <= n.supporting_justification < len(n.justifications)`;
  3. `justification_is_satisfied(n.justifications[n.supporting_justification], net)` is true.

### Invariant I_currency (currentness)

Part (3) above is what makes the index *current*. A stale index — pointing at a justification whose antecedents have since gone OUT — is the failure mode that propagation (`_propagate`, not shown in the observations) is supposed to prevent. So the invariant also carries a temporal claim: **any transition of a node's `truth_value` to `"IN"` must set `supporting_justification` to a justification that is satisfied in the new state**, and **any cascade that invalidates that justification must clear or repoint the index** (usually by flipping `truth_value` to `"OUT"`, which takes the node out of the antecedent set).

### Companion invariant I_dependents (already tested)

There is a closely related but **distinct** invariant already covered by tests: for every node `m` and every `a` in any of `m`'s justifications' `antecedents`/`outlist`, `m.id ∈ network.nodes[a].dependents`. This is the reverse index maintained by `Network._rebuild_dependents()` (`reasons/network.py:27`) and checked by `Network.verify_dependents()` (`reasons/network.py:44`). It is **not** the same as `supporting_justification` — `_rebuild_dependents()` only touches `node.dependents` (line 34), never `supporting_justification`. So the existing tests in `tests/test_dependents_integrity.py` and `tests/test_dangling_dependents.py` validate the reverse index, not the supporting-index invariant.

That distinction is the key insight: **the supporting index is under-tested**.

## Where the invariant lives (and where it doesn't)

| Location | Role |
|---|---|
| `reasons/storage.py` `SCHEMA` + migration in `_init_schema()` | Defines `supporting_justification INTEGER DEFAULT NULL` on the `nodes` table; adds the column if an older DB lacks it. |
| `reasons/storage.py` `Storage.save()` | Persists `node.supporting_justification` for each node. |
| `reasons/__init__.py:30–35` | Semantics of `truth_value` (`"IN"`/`"OUT"`) and the "premise is IN by default" rule that scopes the invariant. |
| `reasons/__init__.py:7` `Justification` | The object whose `type`/`antecedents`/`outlist` define "satisfied". |
| `reasons/network.py:27` `_rebuild_dependents()` | Rebuilds the **dependents** reverse index only — does not verify or repair the supporting index. |
| `reasons/network.py:44` `verify_dependents()` | The only existing invariant checker on `Network`; there is **no** analogous `verify_supporting_indices()` in the observations. |
| `reasons/import_agent.py:31` `_fixup_dependents()` | Called after bulk import (`lines 316, 481`); only rebuilds dependents. |

## Property-testing it

The repo has **zero** property tests today — `grep_property_tests` returned `total_count: 0` for `hypothesis|@given|st\.`. Every existing test in `tests/test_dependents_integrity.py` and `tests/test_dangling_dependents.py` is a hand-written deterministic case. So property testing this invariant is greenfield work.

The recipe:

### 1. Add a strategy that produces small, structured networks

Networks must be built incrementally so justifications reference *already-existing* ids (matching how `reasons/import_beliefs.py:193` "Sort claims so that dependencies are added before dependents" is required to work). A `@composite` strategy is the natural shape:

```python
from hypothesis import given, strategies as st, settings, HealthCheck
from reasons import Justification
from reasons.network import Network

@st.composite
def networks(draw):
    size = draw(st.integers(min_value=0, max_value=10))
    net, ids = Network(), []
    for i in range(size):
        nid = f"n{i}"
        if ids and draw(st.booleans()):
            ants = draw(st.lists(st.sampled_from(ids), min_size=1,
                                 max_size=min(3, len(ids)), unique=True))
            outs = draw(st.lists(st.sampled_from(ids), min_size=0,
                                 max_size=min(2, len(ids)), unique=True))
            net.add_node(nid, f"node {i}",
                         justifications=[Justification(type="SL",
                                                       antecedents=ants,
                                                       outlist=outs)])
        else:
            net.add_node(nid, f"node {i}")
        ids.append(nid)
    return net
```

### 2. Assert the invariant directly, node by node

Because `verify_dependents()` is the *pattern* for a read-only checker but there is no `verify_supporting_indices()`, keep the check inside the test:

```python
def justification_is_satisfied(j, net):
    ant_ok = all(net.nodes[a].truth_value == "IN" for a in j.antecedents)
    out_ok = all(net.nodes[o].truth_value == "OUT" for o in j.outlist)
    return ant_ok and out_ok        # SL/CP; ANY needs any-group check

@given(networks())
@settings(max_examples=200,
          suppress_health_check=[HealthCheck.filter_too_much])
def test_in_nodes_with_justifications_have_valid_supporting_index(net):
    for n in net.nodes.values():
        if n.truth_value == "IN" and n.justifications:
            idx = n.supporting_justification
            assert idx is not None, f"{n.id}: IN with justifications but no supporting index"
            assert 0 <= idx < len(n.justifications), \
                f"{n.id}: index {idx} out of range of {len(n.justifications)}"
            assert justification_is_satisfied(n.justifications[idx], net), \
                f"{n.id}: index {idx} points at a stale justification"
```

### 3. Assert **currency** after every mutation

Validity alone is not enough — a stale-but-in-range index would still pass step 2 if the code forgot to update the pointer. Close the loop with a mutating property, applied to each lifecycle path already enumerated in `tests/test_dependents_integrity.py::TestMutationPathIntegrity` (`add_node`, `retract`/`assert_node`, `add_justification`, `supersede`, `challenge`/`defend`, `convert_to_premise`, `summarize`):

```python
@given(networks(), st.data())
def test_supporting_index_is_current_after_retract_and_restore(net, data):
    assert net.verify_dependents() == []      # companion invariant

    target = data.draw(st.sampled_from(list(net.nodes)) if net.nodes else st.none())
    if target is None:
        return

    if net.nodes[target].truth_value == "IN":
        net.retract(target)
        for n in net.nodes.values():
            if n.truth_value == "IN" and n.justifications:
                idx = n.supporting_justification
                assert idx is not None and 0 <= idx < len(n.justifications)
                assert justification_is_satisfied(n.justifications[idx], net)
        assert net.verify_dependents() == []

        net.assert_node(target)
        for n in net.nodes.values():
            if n.truth_value == "IN" and n.justifications:
                idx = n.supporting_justification
                assert idx is not None and 0 <= idx < len(n.justifications)
                assert justification_is_satisfied(n.justifications[idx], net)
        assert net.verify_dependents() == []
```

### 4. Pair the property test with the existing deterministic suite

The existing cases in `tests/test_dependents_integrity.py` (`test_after_retract_and_restore`, `test_after_add_justification`, `test_after_summarize`, etc.) already serve as **worked examples / counterexample-minimization oracles** for anything Hypothesis shrinks down to. Conversely, if Hypothesis finds a violating network, add it as a named example in that file so both suites stay in sync.

## What the observations do *not* show (and you must find)

- The `Node` dataclass in `reasons/__init__.py` is only partially visible. `supporting_justification`'s type, default, and whether it's a `field(...)` on `Node` are not shown. Confirm it exists on `Node` before writing the assertion `n.supporting_justification`.
- The `_propagate` recompute path — where `truth_value` and `supporting_justification` are actually set on transition — is **not in the observations**. It is what makes the invariant hold or fail at runtime; the property test in step 3 is the only thing that will exercise it.
- `verify_dependents()`'s full body is elided (`reasons/network.py:44` is shown by name; content is truncated). Its error-string format (`"missing"`/`"extra"`) is referenced in `tests/test_dependents_integrity.py::TestVerifyDependents`, but the analogous `verify_supporting_indices()` error shape doesn't exist yet — you'll need to invent it if you add a helper.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The recompute path that must set/clear `supporting_justification` on every IN↔OUT flip; without reading it, the "currency" half of the invariant cannot be proved.
- [file] `reasons/__init__.py` — Full `Node` definition (only lines 7–54 are observable here) to confirm the type, default, and semantics of `supporting_justification`.
- [function] `reasons/network.py:verify_dependents` — Read the complete body to mirror its error-string style when adding an analogous `verify_supporting_indices()` helper.
- [general] `hypothesis-testing` — Repo has zero property tests; add a `tests/test_supporting_index_property.py` with a `networks()` composite strategy to be reused by future invariant tests.
- [file] `reasons/storage.py` — Confirm `supporting_justification` round-trips unchanged through `Storage.save()` / `Storage.load()` (the `save()` insert was visible; the load-side `SELECT` was not).

## Beliefs

- `in-node-supporting-index-is-integer-schema-column` — The `nodes` table in `reasons/storage.py` declares `supporting_justification INTEGER DEFAULT NULL`, and `_init_schema()` adds it to legacy DBs; it is an index into the node's justifications list.
- `supporting-justification-persisted-by-save` — `Storage.save()` copies `node.supporting_justification` into the `nodes` row alongside `truth_value`, so any invariant held in memory is expected to survive a round-trip.
- `premises-exempt-from-supporting-index-invariant` — Per `reasons/__init__.py:30–31`, a premise has no justifications and is IN by default, so the invariant only constrains nodes with `len(node.justifications) > 0`.
- `rebuild-dependents-does-not-repair-supporting-index` — `Network._rebuild_dependents()` (`reasons/network.py:27`) mutates only `node.dependents` (line 34); it never touches `supporting_justification`, so the two invariants need disjoint tests.
- `network-has-no-supporting-index-invariant-checker` — `Network` exposes `verify_dependents()` (`reasons/network.py:44`) but no observed `verify_supporting_indices()`, meaning the supporting index has no production-side consistency check.
- `repo-has-no-hypothesis-property-tests` — A grep for `hypothesis|@given|st\.` returned zero matches; all invariant coverage in `tests/test_dependents_integrity.py` and `tests/test_dangling_dependents.py` is deterministic, and none of it exercises `supporting_justification`.
