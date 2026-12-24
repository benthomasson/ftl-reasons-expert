---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: SL vs. CP vs. outlist semantics and how multiple justifications combine for a node's truth value.

# SL vs. CP vs. Outlist Semantics, and How Justifications Combine

## The frame: Doyle's TMS

This codebase implements Doyle's 1979 Truth Maintenance System (per `CLAUDE.md`). A **node** is a belief with truth value `IN` or `OUT`. A **justification** is a reason for believing a node. A node with *zero* justifications is a **premise** and is `IN` by default. Everything else is computed from its justifications, and a BFS propagation pass recomputes dependents whenever anything changes (CLAUDE.md design notes).

There are two levels to keep straight:

1. **Within one justification**: everything is AND (conjunction).
2. **Across a node's justifications**: everything is OR (disjunction).

---

## SL: one justification = one conjunction

SL ("support list") is the workhorse justification type. It carries two lists:

- **antecedents** (the "inlist"): nodes that must be `IN`
- **outlist**: nodes that must be `OUT`

```
valid(SL(antecedents=[a₁..aₙ], outlist=[o₁..oₘ]))
    = (∀i: aᵢ is IN)  ∧  (∀k: oₖ is OUT)
```

CLAUDE.md states this directly: "SL = all antecedents must be IN AND all outlist must be OUT." The tests confirm both sides are independently fatal — `tests/test_outlist.py::test_outlist_with_inlist_both_fail` shows that if `a` is OUT, `x` is OUT *regardless* of the outlist.

A consequence of conjunction-within-a-justification: `api.add_node("x", sl="a,b,c")` creates **one** SL justification with antecedents `[a, b, c]` (`tests/test_any_mode.py::test_without_any_single_justification`), so retracting `a` alone drops `x`. That's exactly why `retract_node` returns `restoration_hints` listing `all_premises` and `surviving_premises` for such nodes (`TestRestorationHints::test_hint_when_multi_premise_cascades`).

## The outlist: non-monotonic defaults ("believe X unless Y")

The outlist is Doyle's defeasibility mechanism. Semantics pinned down by `tests/test_outlist.py`:

1. **Outlist nodes must be OUT.** `x` with `outlist=["y"]` is IN when `y` is OUT (`test_outlist_valid_when_out`), OUT when `y` is IN (`test_outlist_invalid_when_in`).
2. **Absence = not believed.** An outlist entry naming a node that doesn't exist in the network counts as OUT, so the justification is valid (`test_outlist_node_not_in_network`).
3. **Multiple outlist entries are ANDed**: `outlist=["y","z"]` means "unless y OR z" — *all* must be OUT (`test_multiple_outlist_nodes`).
4. **Cascades run in both directions**, because outlist nodes register the justified node as a dependent. `tests/test_add_justification.py::test_add_justification_registers_dependents` shows both `net.nodes["a"].dependents` and `net.nodes["e"].dependents` contain `"b"` after adding `SL(antecedents=["a"], outlist=["e"])`. So:
   - `assert_node("y")` → justification breaks → `x` and its dependents go OUT (`test_assert_outlist_node_retracts_dependent`, `test_outlist_cascade_through_chain`)
   - `retract("y")` → justification re-satisfies → `x` restored (`test_retract_outlist_node_restores_dependent`)
5. `explain()` surfaces which side you're looking at: `steps[0]["outlist"]` when valid, `steps[0]["violated_outlist"]` when OUT (`TestOutlistExplain`).

API sugar: `unless="enemy"` compiles to an SL with empty antecedents and `outlist=["enemy"]` — see `test_add_unless_only_justification` (API level) and the network-level equivalent in `test_add_justification_with_outlist`, where `enemy` being IN makes the justification invalid and retracting `enemy` restores `b`.

## CP: present, but its evaluation is unobserved

CP is the weakest part of the evidence, so flag it as such:

- `api.add_justification("b", cp="a", db_path=db)` creates a justification stored with `type == "CP"`, and the node (already IN via `sl="a"`) stays IN (`tests/test_add_justification.py::TestAPIAddJustification::test_add_cp_justification`).
- The MCP server's `add_justification` (`reasons/mcp_server.py:204`) exposes only `sl`, `unless`, and `label` in its signature — **no `cp`** — so CP appears reachable only via the Python API, not the MCP tool surface.
- In Doyle's original design, CP ("conditional proof") encodes conditionals — "if A then B" is believed when the consequent holds under the antecedent's hypothesis — and his TMS *compiles* CPs into SLs. Whether `reasons/network.py` evaluates CP directly or compiles it to SL here is **not determinable from these observations**.

⚠️ One observation is unreliable: the grep for `\b(SL|CP|conditional)\b` returned **zero matches**, yet the test files we read are full of `type="SL"` and `"CP"`. That search was mis-scoped or failed, which is why we never saw the core evaluation code.

## How multiple justifications combine: disjunction

**A node is IN if ANY of its justifications is valid** (CLAUDE.md). Putting it all together:

```
truth(N) = IN  if justifications(N) == []          # premise, IN by default
         = IN  if ∃ j ∈ justifications(N): valid(j)
         = OUT otherwise
```

So: **AND inside a justification, OR across justifications.** The tests demonstrate this precisely:

- `tests/test_outlist.py::test_alternate_justification_survives_outlist` — `x` has `SL(∅; y)` (default) and `SL(a)` (backup). Asserting `y` invalidates justification 1, but justification 2 keeps `x` IN. Retracting `a` then invalidates justification 2, and only then does `x` go OUT.
- `test_added_justification_keeps_node_in_after_retract` — a second justification is a survival route when one antecedent is retracted.
- `test_add_justification_restores_out_node` + `test_add_justification_cascades` — adding a *valid* justification to an OUT node flips it IN (result carries `old_truth_value`/`new_truth_value`/`changed`) and BFS-cascades to its dependents. This is Doyle's "restoration without rederivation."
- `test_add_justification_to_premise` — "premise" is not a fixed category; it just means "currently has zero justifications." Adding one gives it a derived route.
- `test_add_justification_no_args_raises` — the API requires at least one of `sl`/`unless`/`cp`, raising `ValueError: "Must provide..."` otherwise.

### The `--any` flag: OR expressed as multiple justifications

There is no OR operator *inside* an SL. Instead, `any_mode=True` **expands** one SL into N per-premise justifications:

- `api.add_node("x", sl="a,b,c", any_mode=True)` → three SL justifications, each with one antecedent (`test_any_creates_separate_justifications`), each inheriting the outlist (`test_any_preserves_outlist`).
- `x` survives retraction of any single premise (`test_any_survives_single_retraction`) and only goes OUT when all are retracted (`test_any_goes_out_when_all_retracted`).
- Same expansion on `api.add_justification` can restore an OUT node (`test_any_add_justification_restores_out_node`).

So "x if a AND b AND c" vs. "x if a OR b OR c" is *one justification vs. three* — the disjunction lives at the node level. Side effect: `--any` nodes never produce `restoration_hints` (each justification has one premise; `test_hint_with_any_flag_no_false_alarm`).

## What's missing from the observations

- The actual validity predicate and BFS propagation loop in `reasons/network.py` — never read.
- The `Justification` dataclass in `reasons/__init__.py` — unknown whether CP carries a consequent field beyond `type`/`antecedents`/`outlist`/`label`.
- The body of `api.add_justification` (`reasons/api.py:406`) — only the signature line was captured, so the `sl`/`unless`/`cp`/`any_mode` → `Justification` compilation is inferred from tests, not read.
- How a retracted *premise*'s OUT-ness is represented (status override vs. implicit justification).

---

## Topics to Explore

- [file] `reasons/network.py` — The Network class holds the actual SL/CP validity predicate and the BFS propagation loop; the single most important unread file for this topic.
- [file] `reasons/__init__.py` — The Node/Justification/Nogood dataclasses; reveals what fields a CP justification carries (e.g., a consequent) beyond the observed `type`/`antecedents`/`outlist`/`label`.
- [function] `reasons/api.py:add_justification` — The full implementation behind line 406; shows how `sl`/`unless`/`cp`/`any_mode` strings compile into Justification objects and how `premise_count` is computed.
- [file] `tests/test_network.py` — Propagation, cascading, and diamond-dependency tests that pin down recomputation ordering when multiple justifications interact.
- [general] `doyle-1979-cp-semantics` — The original TMS paper's conditional-proof justification and its CP→SL compilation, needed to interpret what `type="CP"` means in this codebase.

## Beliefs

- `sl-validity-conjoins-antecedents-and-outlist` — An SL justification is valid iff every antecedent is IN and every outlist node is OUT; failing either side independently invalidates it.
- `node-truth-is-disjunction-over-justifications` — A node is IN if any one of its justifications is valid; a node with zero justifications is a premise and is IN by default.
- `absent-outlist-node-counts-as-out` — An outlist entry naming a node that does not exist in the network satisfies the outlist condition, because absence equals not-believed.
- `any-mode-expands-sl-into-per-premise-justifications` — `any_mode=True` rewrites `sl="a,b,c"` into three single-antecedent SL justifications (each inheriting the outlist), expressing OR-of-premises as multiple justifications.
- `outlist-node-registers-justified-node-as-dependent` — Adding a justification registers the justified node in the `dependents` of both its antecedent nodes and its outlist nodes, so outlist changes cascade exactly like antecedent changes.
