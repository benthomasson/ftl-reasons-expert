---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Since the observed test search found no `nogood` matches, add tests distinguishing add-time application from propagation-time re-checking.

# Why this instruction exists

## What the observations actually show

The observation labeled `read_nogood_id_tests` returns the full contents of `tests/test_nogood_id.py` (126 lines). Reading it carefully, every test in that file covers a **structural** property of nogoods, never a **timing** property:

| Class | What it verifies |
|---|---|
| `TestContentBasedIds` | `net.add_nogood([...])` derives an ID from sorted node IDs (e.g. `nogood-a-b`, `nogood-a-b-2`) |
| `TestPersistence` | The ID survives `Storage.save` → `Storage.load` |
| `TestImportJson` | Importing JSON nogoods preserves old-format IDs; a subsequent `add_nogood` gets the content-derived ID |
| `TestImportBeliefs` | Same, but via markdown `import_into_network` |

None of these tests check **what happens to node truth values** when a nogood is added, or what happens when a node flips `IN` after a nogood already exists. That's the gap this instruction is targeting.

Similarly, `tests/test_add_justification.py` (from `find_justification_add_paths`) tests `add_justification` cascades and outlist behavior — but again not how justifications interact with nogoods. And `tests/test_access_tags.py:80,94` tests tag propagation from `add_justification`, still not nogood enforcement.

## The two semantics we need to disambiguate

The network has at least 8 entry points that call `_propagate` (`reasons/network.py:178, 201, 485, 521, 529, 608, 693, 749`), plus `_mark_out` (`:149`) and `add_node` (`:87`). `_propagate` itself is defined at `reasons/network.py:927` as *"BFS propagation of truth value changes through dependents."*

A `Nogood` records a set of node IDs that cannot all be `IN`. That gives two possible enforcement models:

### Model A — Add-time application
Adding the nogood (`Network.add_nogood`) **immediately** inspects the current truth values of its members and, if they're all `IN`, retracts one (or pitches a contradiction). Propagation downstream then flows from that retraction.

- Test shape: add nodes `a` and `b`, make both `IN`, then `add_nogood(["a","b"])`, and assert `a` or `b` becomes `OUT` **synchronously**, without any intervening `add_justification` / `add_node` call.
- Failure mode you're catching: the nogood is stored on `network.nogoods` but never applied until the next propagation event, so a fresh contradiction can sit `IN` indefinitely.

### Model B — Propagation-time re-checking
Adding a nogood just records it. The next time any node's truth value changes and `_propagate` runs, the network re-evaluates every `nogood` against current truth values and retracts any that have gone fully `IN`.

- Test shape: add `a`, `b` (both `OUT` initially), add `add_nogood(["a","b"])`, then `add_justification` on `a` that lifts it `IN` while `b` is already `IN`. Assert that the subsequent propagation (triggered by the justification) retracts one of them.
- Failure mode you're catching: if `_propagate` doesn't iterate `network.nogoods`, a node can flip `IN` and violate a nogood without any error.

The existing tests in `tests/test_nogood_id.py` don't distinguish these. A test like `test_duplicate_gets_suffix` (line 39) adds a nogood over two nodes but never inspects their truth values; and `reasons/import_agent.py:239–243` (`_import_nogoods`) appends to `network.nogoods` in a loop with no visible call to `_propagate` / `recompute_all` — so import is a third path worth pinning down.

## What the tests should look like

A pair of tests that fail under one model and pass under the other:

```python
class TestNogoodApplicationTiming:
    def test_add_time_application_retracts_existing_ins(self):
        net = Network()
        net.add_node("a", "A"); net.add_node("b", "B")
        net.add_justification("a", Justification(type="SL", antecedents=["x"]))
        net.add_justification("b", Justification(type="SL", antecedents=["y"]))
        assert net.nodes["a"].truth_value == "IN"
        net.add_nogood(["a", "b"])
        # at least one must already be OUT — no external propagation trigger
        assert "OUT" in (net.nodes["a"].truth_value, net.nodes["b"].truth_value)

    def test_propagation_time_recheck_catches_late_violation(self):
        net = Network()
        net.add_node("a", "A"); net.add_node("b", "B")
        net.add_nogood(["a", "b"])           # both OUT right now → no-op
        net.add_node("x", "X")
        net.add_justification("a", Justification(type="SL", antecedents=["x"]))
        net.add_justification("b", Justification(type="SL", antecedents=["x"]))
        # required semantics: _propagate sees a&b both IN, retracts one
        assert "OUT" in (net.nodes["a"].truth_value, net.nodes["b"].truth_value)
```

Run both. If only the first passes, the implementation is add-time-only. If only the second passes, it's propagation-only. If both pass, the network enforces nogoods at both points. If neither passes, `Network._propagate` at `reasons/network.py:927` is not consulting `self.nogoods` at all — which is the real defect to surface.

## What's missing from the observations

The observation bundle does **not** include:

- The body of `Network.add_nogood` — we can only infer its signature from `tests/test_nogood_id.py:26` (`net.add_nogood(["b", "a"])`) and `reasons/import_agent.py:239–243`.
- The body of `Network._propagate` (`reasons/network.py:927`) — we know its docstring says "BFS propagation of truth value changes through dependents," but not whether it iterates `self.nogoods` or only `self.nodes` and their justifications.
- The body of `Network.add_justification` (`reasons/network.py:496`) — we know it ends with `changed.extend(self._propagate(node_id))` at line 529, but not whether it re-checks nogoods before propagating.
- Any test in `tests/` that asserts a node goes `OUT` *because of* a nogood (as opposed to `_mark_out` at `reasons/network.py:149`). The `find_nogood_references` match count (625) is overwhelmingly in `reasons/*.py`, not in `tests/`.

Reading those three function bodies is the prerequisite to writing the tests above with correct expected values.

## Topics to Explore

- [function] `reasons/network.py:add_nogood` — Determines whether nogoods are applied at insertion time or merely stored; needed to anchor the "add-time" test.
- [function] `reasons/network.py:_propagate` — The single BFS chokepoint invoked from 8 mutation paths; must inspect whether it iterates `self.nogoods` to confirm "propagation-time re-checking."
- [function] `reasons/import_agent.py:_import_nogoods` — Appends to `network.nogoods` directly; check whether import bypasses any `_propagate` call and therefore encodes a third timing model.
- [file] `reasons/contradictions.py` — Detects nogoods post-hoc (line 82 parses `nogood_id`); may reveal whether contradictions are expected to persist in the network or be resolved immediately.
- [general] `nogood-enforcement-semantics` — Whether nogoods are assertions applied at add-time, constraints re-checked during propagation, or both; this determines which of the two proposed tests is the "correct behavior" baseline.

## Beliefs

- `test-nogood-id-has-no-timing-coverage` — Every test in `tests/test_nogood_id.py` (classes `TestContentBasedIds`, `TestPersistence`, `TestImportJson`, `TestImportBeliefs`) asserts ID derivation, persistence, or import — none asserts a truth-value change triggered by a nogood.
- `propagate-is-the-single-rechecking-chokepoint` — `Network._propagate` (`reasons/network.py:927`) is invoked from at least 8 distinct mutation entry points (`:178, :201, :485, :521, :529, :608, :693, :749`), making it the natural place for any propagation-time nogood re-check.
- `add-justification-triggers-propagate` — `Network.add_justification` (`reasons/network.py:496`) ends with `changed.extend(self._propagate(node_id))` at line 529, so any propagation-time nogood check would fire on justification addition.
- `import-nogoods-mutates-nogoods-list-directly` — `_import_nogoods` (`reasons/import_agent.py:239–243`) appends to `network.nogoods` and has no visible `_propagate` call in the observed lines, suggesting import may bypass add-time enforcement.
- `add-justification-tests-exclude-nogoods` — `tests/test_add_justification.py` covers derived-node restoration, cascades, and outlist semantics (lines 10, 43, 62, 85) but never asserts a nogood interaction.
