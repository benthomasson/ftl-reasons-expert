---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Understand the SL/CP distinction, outlist ("unless") semantics, and how challenge/defend/supersede all reuse the same outlist-violation mechanism to flip truth.

# SL vs CP, Outlist Semantics, and the Shared Outlist-Flip Mechanism

## 1. The two justification types

Every node in the network carries zero or more `Justification` objects (`reasons/__init__.py:19-21`). Each one has:

- `type`: `"SL"` or `"CP"` (see also the DB constraint at `reasons/pg.py:45`)
- `antecedents`: the inlist — nodes that must be IN
- `outlist`: nodes that must be OUT

The header comments summarize the two types:

- **SL (Support List)** — `reasons/__init__.py:11-12`: a node is IN iff **all** antecedents are IN **and all** outlist nodes are OUT.
- **CP (Conditional Proof)** — `reasons/__init__.py:13`: a node is IN iff its **assumptions are consistent**. This is the case-analysis / hypothetical-reasoning side of Doyle's TMS.

The truth-evaluation entry point that decides validity lives around `reasons/network.py:979-982`; both types are handled by the same dispatch:

```python
# reasons/network.py:979-982
SL: all antecedents (inlist) must be IN AND all outlist must be OUT.
...
if j.type in ("SL", "CP"):
```

The important architectural detail is that a node is **IN if *any* of its justifications is valid**. `tests/test_outlist.py::TestOutlistWithMultipleJustifications::test_alternate_justification_survives_outlist` confirms this: a node with one outlist-defeated justification and one positive antecedent justification stays IN when the outlist defeater flips IN — as long as the second justification survives.

> **Gap in observations:** the *internals* of CP evaluation (what "assumptions are consistent" means concretely, and whether CP is truly distinct or currently a synonym of SL at line 982) are not shown. You'd need to read the full method around `reasons/network.py:979` to confirm.

## 2. Outlist = "believe X unless Y"

The outlist is the non-monotonic primitive. As stated at `reasons/__init__.py:15`:

> The outlist enables non-monotonic reasoning: "believe X unless Y is believed."

Operationally (from `tests/test_outlist.py`):

| Situation | X truth |
|---|---|
| `outlist=["y"]`, y is OUT | **X = IN** (`test_outlist_valid_when_out`) |
| `outlist=["y"]`, y is asserted | **X = OUT** (`test_outlist_invalid_when_in`) |
| `outlist=["y","z"]`, both OUT | X = IN (`test_multiple_outlist_nodes`) |
| one of `y`/`z` asserted | X = OUT (`test_multiple_outlist_nodes`) |
| `outlist=["nonexistent"]` | X = IN — absent node counts as OUT (`test_outlist_node_not_in_network`) |
| inlist `["a"]` + outlist `["y"]` | X = IN only if `a` IN *and* `y` OUT (`test_outlist_with_inlist`) |

Two consequences that matter for the next section:

1. **Defeaters cascade automatically.** The standard propagation in `test_assert_outlist_node_retracts_dependent` / `test_retract_outlist_node_restores_dependent` shows that asserting the outlist node drives the dependent OUT and propagates to its dependents (`test_outlist_cascade_through_chain`), and retracting it restores everything. No special "un-assert" code is needed — the normal SL evaluation re-runs and flips the value.
2. **The lever is a node's truth value.** Any operation that wants to flip a target only needs to create a node, put it in the target's outlist, and then assert/retract that node. That is the entire mechanism.

## 3. One mechanism, three operations

Challenge, defend, and supersede are all implemented as **"attach an empty-antecedent SL justification whose outlist contains the lever node."** The lever is the only thing that differs.

| Operation | Node receiving the SL justification | Inlist | Outlist (lever) | Net effect |
|---|---|---|---|---|
| **challenge** (`reasons/network.py:547-588`) | the target being challenged | `[]` | `[challenge_id]` | challenge asserted → target OUT |
| **defend** (`tests/test_dialectical.py::TestDefend`) | the *challenge* node | `[]` | `[defense_id]` | defense asserted → challenge OUT → target restored |
| **supersede** (`reasons/network.py:429-489`, esp. line 472) | the **old** node | `[]` | `[new_id]` | new node asserted → old node OUT |

The common shape is:

```python
Justification(type="SL", antecedents=[], outlist=[<lever_id>])
```

- **Challenge (network.py:586-588):** the docstring literally describes it as attaching "an SL justification with the challenge in the outlist" and constructs `Justification(type="SL", antecedents=[], outlist=[challenge_id])`. Test evidence: `test_challenge_premise` asserts `a` goes OUT immediately; `test_dismiss_challenge_restores_target` shows retracting the challenge restores the target — precisely outlist behaviour.
- **Defend (network.py lines not directly shown; inferred from `tests/test_dialectical.py::TestDefend`):** defend does not add positive evidence to the *target*. Instead it flips the *challenge* OUT by giving the challenge node its own SL justification with the defense node in the outlist. Once the challenge goes OUT, the target's original outlist justification becomes valid again. `test_retract_defense_reinstates_challenge` confirms the symmetry: retracting the defense brings the challenge back IN and the target OUT.
- **Supersede (network.py:429-489):** the method docstring says "Mark old_id as superseded by new_id using the outlist mechanism," and line 472 constructs the same empty-antecedent SL justification with `new_id` in the outlist. On top of that, supersede also stores `metadata["superseded_by"]` on the old node (line 477) and walks the `metadata["supersedes"]` chain (line 456) to support transitive supersession, logging via `self._log("supersede", ...)` (lines 484, 487).

### Why this matters

There is **no separate "dialectical mode"** in the truth engine. The dialectical story in `tests/test_dialectical.py` (challenge → defend → counter-challenge → counter-defense, `test_three_level_chain`) is just nested outlist rules — each level is a lever into the previous level's outlist. The truth code at `reasons/network.py:979-982` never special-cases "this is a challenge"; it only ever evaluates the same `inlist ∧ ¬outlist` predicate. Consequently:

- **Retraction is universal.** `retract(...)` on a challenge, defense, or superseding node just flips that node's truth and the cascade re-evaluates every dependent — which in turn flips anything that had it in its outlist. `test_dismiss_challenge_restores_target` and `test_retract_defense_reinstates_challenge` are two faces of the same rule.
- **Chains just work.** `test_defend_cascades_restoration` shows dependents of the target (a `b` with `SL(["a"])`) are restored automatically because once `a` is back IN, `b`'s ordinary SL justification becomes valid — no extra propagation code.
- **Orthogonality with CP.** CP justifications are a separate path (`reasons/network.py:982`) for hypothetical/consistency-based support; the outlist machinery above is SL-only. If you want to reason under a hypothesis, use CP; if you want default behaviour that can be overridden by evidence, use SL + outlist.

### Concrete recipe used by all three

1. Create (or reuse) a **lever node** and assert it (challenge, defense, or replacement).
2. Attach `Justification(type="SL", antecedents=[], outlist=[lever_id])` to whatever you want the lever to defeat.
3. Call the normal network evaluation — the outlist rule flips the defeated node to OUT, which cascades through every SL dependent via `reasons/network.py:979-982`.
4. Undo by retracting the lever; the same evaluation path restores the defeated node and cascades.

## 4. What the observations don't cover

- The exact method name and body containing `reasons/network.py:979-982` (likely the truth-recompute routine) — we know the semantics but not the surrounding loop / fixpoint termination.
- How CP "assumptions are consistent" is actually evaluated — the surface docstring is the only clue.
- The defend method body itself (we inferred the mechanism from test behaviour).
- The `_log` API used by `supersede` (lines 484, 487).

## Topics to Explore

- [function] `reasons/network.py:_evaluate_justification` — Locate the routine around line 979 that implements `inlist ∧ ¬outlist` for SL and the consistency check for CP; confirm whether CP is fully distinct or aliased.
- [function] `reasons/network.py:defend` — See the concrete code that attaches the outlist justification to the challenge node; the observations only infer it from `tests/test_dialectical.py`.
- [file] `tests/test_outlist.py` — The authoritative behavioural spec for the outlist semantics, including the "multiple justifications save a node" case at line ~155.
- [file] `reasons/derive.py` — Shows the *user-facing* construction of outlist-gated nodes (the "GATE" syntax at lines 382-429), tying the low-level mechanism to how derived beliefs are authored.
- [general] `supersession-transitivity` — Trace `metadata["supersedes"]` (network.py:456) and `metadata["superseded_by"]` (network.py:477) to see how multi-hop replacement is modelled on top of the single-step outlist flip.

## Beliefs

- `sl-justification-requires-inlist-in-and-outlist-out` — An SL justification is valid only when every antecedent is IN and every outlist node is OUT (`reasons/network.py:979-982`).
- `outlist-implements-defeasible-default-reasoning` — Outlist entries are defeaters ("believe X unless Y"); asserting one flips the dependent OUT and retracting it flips the dependent back IN.
- `node-truth-is-disjunction-of-justifications` — A node is IN if any one of its justifications is valid; alternate justifications survive outlist violations (`tests/test_outlist.py::test_alternate_justification_survives_outlist`).
- `challenge-reuses-outlist-with-challenge-as-defeater` — `Network.challenge` attaches `Justification(type="SL", antecedents=[], outlist=[challenge_id])` to the target (`reasons/network.py:586-588`).
- `supersede-reuses-outlist-with-replacement-as-defeater` — `Network.supersede` attaches the same shape with `new_id` in the outlist to the old node and records `metadata["superseded_by"]` (`reasons/network.py:472-477`).
