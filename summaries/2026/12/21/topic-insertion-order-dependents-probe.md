---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Add a targeted regression test that adds a dependent before its antecedent and asserts the index is either already clean or repairable by `_rebuild_dependents`.

# Adding the Dependent-Before-Antecedent Regression Test

## What this task is

We're adding one focused regression test to `tests/test_dependents_integrity.py` that exercises a mutation ordering no visible test covers: adding a node whose justification cites an antecedent **that doesn't exist yet**, then adding the antecedent afterward. The assertion is deliberately disjunctive — after the sequence, the dependents index must be either **(a)** already consistent, or **(b)** inconsistent but fully repaired by one call to `_rebuild_dependents()` (defined at `reasons/network.py:27`). What it must never be is corrupt in a way the canonical rebuild cannot fix.

(Note the reading: "dependent before antecedent" means node arrival order — node `b` citing `a` is added before `a` exists. The other reading — injecting a `dependents` entry pointing at a nonexistent node — is already covered by `test_rebuild_clears_stale_entries` and `tests/test_dangling_dependents.py`.)

## Background: the index and its repair path

- Every node carries a `dependents` set — a reverse index of "who depends on me," derived from `Justification.antecedents` (the "inlist," per `reasons/__init__.py:20`) and `outlist` fields.
- `_rebuild_dependents()` (`reasons/network.py:27`) is the canonical repair. `test_rebuild_clears_stale_entries` (`tests/test_dependents_integrity.py:80–89`) shows it wipes every dependents set and recomputes purely from justifications — injected phantom entries vanish.
- `verify_dependents()` is the read-only checker: it reports "extra" and "missing" inconsistencies without mutating state (`TestVerifyDependents`, immediately after `TestRebuildDependents`).
- The index is treated as a rebuildable cache, not authoritative data: the storage load path (`reasons/storage.py:467`) and the import path (`reasons/import_agent.py:37`, `:84`) both call `_rebuild_dependents()` after constructing the network.

## The gap

Every visible test that creates a dependency adds the antecedent *first* — e.g., `test_single_dependency` (rebuild call at line 54) and `test_after_add_node_with_justification` in `TestMutationPathIntegrity`. Nothing covers the reverse order.

That ordering isn't hypothetical. It's precisely why the import/load paths rebuild defensively: imported data arrives in arbitrary order, and the derive pipeline has an explicit forward-reference check (`reasons/derive.py:627`: `missing = [a for a in p["antecedents"] if a not in nodes]`) — evidence the codebase treats "antecedent not yet a node" as a live ingestion hazard. The Network layer's own behavior, however, is unpinned by tests.

The consequence of a silently *missing* entry is worse than the guarded case. `_propagate` walks the dependents index on `retract`/`assert_node`. `tests/test_dangling_dependents.py` (issue #22) shows the *extra*-entry direction is guarded: references to nonexistent nodes produce a `"warn"` log entry and are skipped. The *missing*-entry direction has no guard and no diagnostic — retracting `a` would simply never visit `b`.

## Why the assertion is disjunctive

The "either already clean or repairable" formulation avoids over-specifying behavior we haven't confirmed:

- If `add_node` back-fills the index (when `b` is added with a dangling antecedent, or when `a` later arrives and scans existing justifications), the index is already clean after both adds.
- If `add_node` skips nonexistent antecedents, then once `a` exists, `verify_dependents()` reports a "missing" entry (the same shape as `test_detects_missing_dependent`) — and the test requires `_rebuild_dependents()` to fix it.

Both behaviors are acceptable; unrepairable corruption is not. That is also exactly the contract the defensive rebuilds at `storage.py:467` and `import_agent.py:37`/`:84` rely on.

## Sketch

```python
class TestOutOfOrderAddition:
    """Regression: a dependent added before its antecedent must leave the
    dependents index clean or repairable by _rebuild_dependents."""

    def test_dependent_before_antecedent(self):
        net = Network()
        # Dependent first — cites "a", which doesn't exist yet.
        net.add_node("b", "Derived B",
                     justifications=[Justification(type="SL", antecedents=["a"])])
        # Antecedent arrives afterwards.
        net.add_node("a", "Premise A")

        if net.verify_dependents() != []:
            net._rebuild_dependents()

        assert_clean(net)  # existing helper near the top of the file
        # Post-repair, the edge must be indexed so propagation cascades.
        assert "b" in net.nodes["a"].dependents
        net.retract("a")
        assert net.nodes["b"].truth_value == "OUT"
```

The last two assertions go slightly beyond the stated requirement, but they're justified: `test_detects_missing_dependent` shows `verify_dependents()` checks the missing direction, so "clean after both adds" implies the edge is indexed — and the retract check is the real-world consequence the index exists for. Keep the strictly minimal version (stop at `assert_clean(net)`) if you want zero assumptions.

## What the observations don't establish

- **The body of `_rebuild_dependents`** — the definition-locator returned zero definitions despite `reasons/network.py:27` showing the `def`. Clear-then-recompute is inferred from tests, not read from source.
- **`add_node`'s handling of dangling antecedents** (skip? warn? raise?) — this determines which disjunct fires on first run, and whether the test even reaches its assertion.
- **`verify_dependents`' tolerance** for antecedent IDs that aren't nodes (relevant to the intermediate state after only `b` exists).
- **`tests/test_dependents_integrity.py` lines 200–377** — unseen. The corruption-repair class starting at line 219 and the rebuild at line 319 (likely a storage round-trip, given the `tempfile`/`Path`/`Storage` imports) may already cover adjacent ground; check before adding to avoid duplication.
- **An anomaly worth flagging**: the grep for `"dependents"` in `reasons/storage.py` returned zero matches even though the reference search found `network._rebuild_dependents()` at `storage.py:467`. One tool result is wrong, so "the index isn't persisted" is an inference, not a confirmed fact.

## Topics to Explore

- [function] `reasons/network.py:add_node` — Its handling of justifications that cite nonexistent antecedents decides which branch of the disjunctive assertion the regression test exercises (already-clean vs. needs-rebuild).
- [function] `reasons/network.py:verify_dependents` — Confirm whether the checker validates the "missing" direction for antecedents that exist as nodes, and how it treats antecedent IDs with no node during the intermediate state.
- [file] `tests/test_dependents_integrity.py` — Lines 200–377 are unseen in the observations; the corruption-repair class at line 219 and the rebuild near line 319 must be checked so the new test doesn't duplicate existing coverage.
- [file] `reasons/import_agent.py` — The production motivator: imports deliver nodes in arbitrary order and defensively call `_rebuild_dependents()` at lines 37 and 84 — the contract this regression test formalizes.
- [general] `missing-vs-dangling-index-entries` — The asymmetry between guarded dangling references (warn + skip in `_propagate`, per `tests/test_dangling_dependents.py`) and silent missing entries that break retract/assert cascades.

## Beliefs

- `dependents-index-is-derived-cache` — The per-node `dependents` sets are a rebuildable cache, not authoritative data: `reasons/storage.py:467` and `reasons/import_agent.py:37`/`:84` call `_rebuild_dependents()` after load/import rather than trusting previously stored index state.
- `rebuild-clears-before-recompute` — `_rebuild_dependents` (`reasons/network.py:27`) empties every node's dependents set before recomputing from justifications, so directly injected phantom entries are removed (`tests/test_dependents_integrity.py:80–89`).
- `verify-dependents-is-read-only` — `verify_dependents()` returns human-readable error strings for both "extra" and "missing" inconsistencies and never mutates the index (`TestVerifyDependents` in `tests/test_dependents_integrity.py`).
- `visible-tests-add-antecedents-first` — Every visible test in `tests/test_dependents_integrity.py` that creates a dependency edge adds the antecedent node before the dependent (e.g., `test_single_dependency`, rebuild at line 54); dependent-before-antecedent ordering is untested.
- `dangling-entries-warn-missing-entries-silent` — `_propagate` logs a "warn" entry and skips dependents referencing nonexistent nodes (`tests/test_dangling_dependents.py`, issue #22), but a justified edge absent from the index produces no diagnostic and silently blocks retraction cascades.
