---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: The exact CP consistency algorithm is not visible in the observations and should be traced in the network/evaluator implementation.

# Tracing the CP Consistency Algorithm

## Short answer

**The "CP consistency algorithm" described in `reasons/__init__.py:13` does not exist as a distinct algorithm in the observed code.** The only place justification type influences evaluation is `Network._justification_valid` in `reasons/network.py`, and there it groups CP with SL into a **single, identical branch**. The docstring promises "node is IN iff assumptions are consistent", but the code never performs a consistency check on the antecedents of a CP justification.

## What the observations actually show

### 1. Only one function cares about `type == "CP"`

```python
# reasons/network.py, ~line 975-990
def _justification_valid(self, j: Justification) -> bool:
    if j.type in ("SL", "CP"):
        inlist_ok = all(
            a in self.nodes and self.nodes[a].truth_value == "IN"
            for a in j.antecedents
        )
        outlist_ok = all(
            o not in self.nodes or self.nodes[o].truth_value == "OUT"
            for o in j.outlist
        )
        return inlist_ok and outlist_ok
    return False
```

- `reasons/network.py:982` matches the search pattern because it is the **only** line where `"CP"` affects behavior.
- The condition is `j.type in ("SL", "CP")` — CP and SL enter the **same branch**.
- The body is a pure inlist/outlist check: every antecedent must be IN, every outlist node must be OUT. Nothing else.
- A CP justification therefore behaves exactly like an SL justification. There is no attempt to verify that the *set* of assumptions is internally consistent (e.g., that no two antecedents participate in a nogood, or that `trace_assumptions` returns a contradiction-free set).

### 2. The truth-value evaluator treats all justifications uniformly

`_compute_truth` (around `reasons/network.py:950–970`) loops over all justifications, picks the newest valid one, and returns `"IN"`; otherwise `"OUT"`. It does not branch on `j.type`. So the "consistency" question never enters the evaluator path.

### 3. Downstream uses of CP are storage/serialization only

- `reasons/api.py:331` and `reasons/api.py:444` simply record `type="CP"` when constructing a `Justification` from user input (`--cp A,B` in `reasons/cli.py:3415/3433`).
- `reasons/pg.py:45` constrains the column with `CHECK (type IN ('SL', 'CP'))` and `reasons/pg.py:3685` emits a `"type": "CP"` payload — both are persistence, not evaluation.
- `tests/test_add_justification.py:167` only asserts that the stored type is `"CP"`. No test asserts any CP-specific consistency behavior.

### 4. The dedicated-search returned nothing

The `search_evaluator_definitions` query — `(class|def)\s+\w*(evaluat|consisten|propagat)\w*` — returned **zero matches**. That confirms:
- There is no class or function whose name mentions "evaluate", "consistent", or "propagate" at the top level.
- Propagation lives inside `Network._propagate`; consistency (such as it is) lives in `Network.add_nogood` / `find_culprits`, which operate on **nodes**, not on the antecedents of a CP justification.
- There is no `_check_cp_consistency` helper, no `consistent_assumptions()` method, no "conditional proof evaluator" class anywhere in the observed files.

## So what *is* the "consistency" mechanism, if any?

The closest thing to an assumption-consistency checker in the observed code is `Network.add_nogood` (`reasons/network.py`, discussed throughout `tests/test_backtracking.py`). It:

1. Records the contradictory node IDs.
2. Calls `find_culprits`, which uses `trace_assumptions` to walk back to premises.
3. Retracts the least-entrenched culprit.

But `add_nogood`:
- Is invoked **externally** (explicitly by a caller or a `--nogood` command), not auto-triggered by a CP justification.
- Looks at the **global** premise graph, not at the antecedent set of a single justification.
- Has no linkage back into `_justification_valid`. A CP justification can be "valid" under `_justification_valid` even if the entire set of antecedents is later declared nogood.

Therefore the phrase "node is IN iff assumptions are consistent" from `reasons/__init__.py:13` is **aspirational documentation** relative to the code in `reasons/network.py`. The real rule the code enforces for CP is the same one it enforces for SL: *all listed antecedents are IN and all listed outlist nodes are OUT*.

## What would need to exist for a "real" CP algorithm

A genuine conditional-proof consistency check would require something like one of the following — none of which appear in the observations:

- A method such as `Network.assumptions_consistent(antecedent_ids)` that checks whether the antecedent set triggers any active `Nogood`.
- A CP branch inside `_justification_valid` that calls such a method before accepting the justification.
- An "assumption environment" (a set of retracted/hypothetical premises treated as locally IN) scoped to the justification rather than the global graph.
- Tests that assert a CP justification goes OUT when its antecedents are contradictory but individually IN.

## Missing observations you would need to close the loop

- The **body** of `reasons/pg.py` around line 3685 (only the type field is captured; a query at that level could theoretically special-case CP).
- Any callers of `_justification_valid` besides `_compute_truth` and `_propagate`, in case a separate CP path is hidden.
- Any function in `reasons/api.py` between lines 300–450 that might pre-validate a CP antecedent set before constructing the justification (the observation only shows the two `Justification(type="CP", ...)` construction sites).
- Whether `nogood` resolution has any hook back into justification re-evaluation beyond `_propagate` calling `_compute_truth` (which is type-agnostic).

Without those, the best-supported conclusion is: **CP == SL in this implementation.** The "consistency algorithm" you were told to look for does not exist here as a separate piece of logic; it collapses into the same inlist/outlist test that SL uses.

## Topics to Explore

- [file] `reasons/network.py` — Home of `_justification_valid` and `_compute_truth`; the only functions where justification type affects evaluation, and where CP and SL are currently treated identically
- [function] `reasons/network.py:_justification_valid` — The exact truth rule CP is subject to; verify no CP-specific branch exists beyond the branch seen at line 982
- [file] `reasons/api.py` — The construction site of CP justifications (`~line 331`, `~line 444`); the place a pre-validation of antecedent consistency would most naturally live, and where the observations show none
- [function] `reasons/network.py:add_nogood` — The only contradiction/consistency mechanism in the network; worth checking whether it is intended to be the missing CP checker
- [general] `cp-vs-sl-semantics-gap` — Decide whether the docstring in `reasons/__init__.py:13` intended a distinct conditional-proof semantics that was never implemented, or whether CP is intentionally an alias for SL

## Beliefs

- `cp-collapses-to-sl-in-justification-valid` — `Network._justification_valid` (`reasons/network.py:982`) groups `"CP"` and `"SL"` into the same branch, so a CP justification is evaluated by the identical inlist/outlist predicate as an SL justification.
- `cp-consistency-semantics-not-implemented` — No code in the observed files performs a consistency check over the antecedents of a CP justification; the "assumptions are consistent" claim in `reasons/__init__.py:13` has no operational counterpart.
- `justification-validity-requires-antecedents-in-and-outlist-out` — For both SL and CP, validity requires every antecedent to be `IN` and every outlist node to be `OUT` (or absent) in `reasons/network.py:_justification_valid`.
- `nogood-is-the-only-consistency-mechanism` — Contradiction handling in the observed code is confined to `Network.add_nogood` / `find_culprits`, which operate on the global node graph and are not invoked by `_justification_valid`.
- `no-dedicated-evaluator-module` — The `(class|def)\s+\w*(evaluat|consisten|propagat)\w*` search returned zero matches, confirming that justification evaluation is inlined inside `reasons/network.py` and there is no standalone CP evaluator class or function.
