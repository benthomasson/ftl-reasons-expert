---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Compare Doyle TMS SL/CP/outlist rules against the implementation’s actual branching.

# Doyle's TMS Rules vs. This Implementation's Branching

## The reference model (Doyle 1979)

Doyle's "A Truth Maintenance System" defines nodes labeled IN/OUT, and **two justification kinds**:

- **SL(inlist, outlist)** — valid iff every inlist node is IN **and** every outlist node is OUT. A premise is the degenerate case `SL((), ())`. The outlist is the non-monotonic innovation: "believe X unless Y."
- **CP(inlist, outlist, consequent)** — valid iff the consequent node is IN in any state where the inlist is IN and the outlist is OUT. CP records the results of arguments, typically reductios, and is what justifies Doyle's *nogood* nodes.

A node is IN iff it has ≥1 valid justification. Doyle's labeling procedure is incremental (rules R1–R5) and includes special-case handling for anomalies: circular support, odd loops ("X unless X"), and contradictions (a nogood node going IN triggers dependency-directed backtracking to a culprit premise).

## A reliability caveat before comparing

Two gaps in the observations materially limit this comparison:

1. **The actual branching code was never read.** CLAUDE.md places propagation in `reasons/network.py`, which is absent from the observations. The observation labeled `read_derive_labeling_implementation` actually hit `reasons_lib/derive.py` — a 3-line shim (lines 0–2) re-exporting `reasons.derive`. The observation labeled `check_if_reasons_is_shim` dumped only the *imports* of the real `reasons/derive.py` (random, re, subprocess, sys, defaultdict, Path, api) — and `derive.py` isn't even listed in CLAUDE.md's project structure, so it's likely an LLM-derivation utility, not the labeling engine.
2. **The greps contradict the file contents.** `find_outlist_logic_in_code` reports 0 matches for `outlist|out_list|out-list`, yet `tests/test_outlist.py` uses `outlist=[...]` in nearly every test, and `reasons/__init__.py` must define that field (tests construct `Justification(..., outlist=["y"])` imported from `reasons`). Those searches were scoped or broken — treat their zero-match results as non-evidence. The CP search is similarly weak: it looked for lowercase `'sl'`, which cannot match the `type="SL"` used throughout.

So what follows compares Doyle's rules against the **behavior pinned down by the test suite plus CLAUDE.md**. Everything about implementation internals is inference and flagged as such.

## The implementation's branching, as implied by the tests

```python
# Inferred — the real code lives in reasons/network.py, unread
def justification_valid(j, nodes):
    if j.type == "SL":
        return (all(nodes[a].truth_value == "IN" for a in j.antecedents)  # inlist branch
                and all(is_out(a, nodes) for a in j.outlist))             # outlist branch
    # No other type is ever exercised — no CP branch is observable

def is_out(node_id, nodes):
    return node_id not in nodes or nodes[node_id].truth_value == "OUT"    # absent ⇒ OUT

def label(node):
    if not node.justifications:              return "IN"   # premise default
    if any(justification_valid(j) for j in node.justifications): return "IN"  # disjunction
    return "OUT"
```

Evidence per branch, from `tests/test_outlist.py`:

- **Inlist conjunction**: `test_outlist_with_inlist` (line ~36) — antecedent IN + outlist OUT ⇒ IN; `test_outlist_with_inlist_both_fail` (~47) — antecedent OUT ⇒ OUT regardless of outlist state.
- **Outlist conjunction**: `test_outlist_valid_when_out` (~17), `test_outlist_invalid_when_in` (~27), `test_multiple_outlist_nodes` (~117) — *every* outlist member must be OUT; asserting one kills the justification, retracting restores it.
- **Absent-node-as-OUT**: `test_outlist_node_not_in_network` (~59) — an outlist entry naming a nonexistent node satisfies the outlist condition. Only tested for outlist members; missing *antecedents* are unobserved.
- **Disjunction over justifications**: `test_alternate_justification_survives_outlist` (~141) — when justification 1's outlist is violated, justification 2 keeps the node IN; retracting its antecedent makes both fail ⇒ OUT.
- **Premise default-IN**: `test_outlist_invalid_when_in` depends on `y` being IN with zero justifications; CLAUDE.md states it explicitly.
- **Cascade wiring includes outlist edges**: `assert_node`/`retract` return changed-node sets, and `test_assert_outlist_node_retracts_dependent` (~71) proves the reverse-edge index covers outlist references, not just antecedents (see also ~86, ~100). CLAUDE.md confirms BFS as the mechanism.
- **Explain-side branching**: `explain` emits `"outlist": ["y"]` when valid and `"violated_outlist": ["y"]` when violated (`TestOutlistExplain`, ~165–184) — the implementation tracks *which* outlist members are IN when reporting failure.
- **API normalization**: `unless="y"` alone yields `type == "SL"` with empty antecedents (`test_unless_only_no_sl`, ~241–249); `sl="a", unless="y"` composes both lists (~232).

## Where it's faithful to Doyle

| Doyle's rule | Implementation | Evidence |
|---|---|---|
| SL(in, out) valid iff inlist all IN ∧ outlist all OUT | Identical (inlist renamed to `antecedents`) | `tests/test_outlist.py` throughout |
| Node IN iff ≥1 valid justification | Identical disjunction | ~141–159 |
| Outlist enables defaults | Identical; `--unless` is the surface syntax | ~218–249 |
| Retracted nodes persist for restoration | Kept in SQLite | CLAUDE.md design decisions |
| Contradiction → backtrack to premises | Present in spirit (nogood + culprits + entrenchment) | CLAUDE.md, `tests/test_backtracking.py` |

The test file's own docstring (lines 2–3) frames the outlist as "Doyle's key innovation" — the codebase's fidelity claim is specifically about SL/outlist, and that claim holds.

## Where it diverges

1. **CP justifications are gone entirely.** Nothing in CLAUDE.md, the CLI (only `--sl`/`--unless`), or any test constructs a CP — no consequent field, no conditional-validity branch. Upside: the known CP-related unsoundness in Doyle's original procedure cannot arise. Cost: "believe X *because* assuming ¬X yields a contradiction" is not representable as a justification.
2. **Nogoods are externalized.** Doyle encodes a contradiction as an ordinary node whose CP justification goes IN exactly when the contradictory set is IN; backtracking triggers off the labeling itself. Here, `Nogood` is a separate dataclass recorded via `reasons nogood A B`, and backtracking (`trace`, `find_culprits`, entrenchment scoring) is a separate operation. Inference: the truth-value computation probably has no contradiction branch at all — unverified without `network.py`.
3. **Premises are re-represented.** Doyle: premise = `SL((), ())`. Here: premise = *absence* of justifications plus a default-IN rule. Functionally equivalent, but it forces a hidden mechanism: `retract()` on a premise must override the default-IN branch (otherwise the next recompute flips it back IN). How that's represented is unobserved — and it's precisely the branching question at issue.
4. **Absent nodes default to OUT.** Doyle's TMS requires referenced nodes to exist. Here `outlist=["nonexistent"]` is silently satisfied (~59), making typos indistinguishable from genuinely absent beliefs.
5. **BFS recomputation instead of Doyle's incremental rules R1–R5.** Doyle's most delicate rules handle odd loops ("X unless X") and circular support. The implementation recomputes dependents to a fixpoint (CLAUDE.md). No observed test covers self-referential outlists or support cycles, so behavior there is unknown — this is the highest-risk divergence.
6. **Imperative `retract`/`assert_node`.** Doyle's labels are pure functions of justifications; the solver changes justifications, not labels. This implementation exposes direct label-forcing operations returning changed-node sets — a control layer added on top of the declarative core.

## What the observations can't settle

The actual `if/else` structure of the SL validity check in `reasons/network.py`; how retracted premises avoid immediate re-derivation; whether `Justification.type` accepts values other than `"SL"` in code; how (or whether) nogood records participate in propagation; odd-loop and circular-support behavior; and whether missing *antecedents* are tolerated like missing outlist entries. The grep results claiming "no outlist in code" are provably wrong given the test file's contents and should be re-run with corrected scoping.

---

## Topics to Explore

- [file] `reasons/network.py` — Contains the real SL validity branching, BFS cascade, and reverse-edge index (including outlist edges); the single biggest gap in these observations.
- [file] `reasons/__init__.py` — The `Justification` dataclass definition; check whether `type` is an open string and whether any CP-style consequent field exists in code despite being untested.
- [file] `tests/test_backtracking.py` — Shows how explicit `Nogood` records and entrenchment scoring replace Doyle's CP-justified contradiction nodes and dependency-directed backtracking.
- [general] `odd-loop-semantics` — What happens with self-referential outlists ("X unless X") and circular antecedent chains; Doyle needed rules R3–R5 for these and no observed test covers them.
- [file] `reasons/derive.py` — Undocumented in CLAUDE.md and importing subprocess/random/api; determine whether it constructs justifications, which would make its branching part of this comparison.

## Beliefs

- `sl-validity-conjoins-antecedents-and-outlist` — An SL justification is valid only when all antecedent nodes are IN and all outlist members are OUT; both conditions are conjunctions.
- `absent-outlist-node-satisfies-outlist-condition` — An outlist entry naming a node absent from the network is treated as OUT, so the justification remains valid (tests/test_outlist.py:59-65).
- `any-valid-justification-suffices-for-in` — A node is IN iff at least one of its justifications is valid; the justification list is disjunctive (tests/test_outlist.py:141-159).
- `unless-parameter-maps-to-sl-outlist` — The API `unless=` argument (CLI `--unless`) is normalized into the outlist of an SL justification, never a separate justification type (tests/test_outlist.py:241-249).
- `cp-justification-kind-absent` — No CP (conditional proof) justification appears in any observed doc, CLI flag, or test; only `type="SL"` is ever constructed.
