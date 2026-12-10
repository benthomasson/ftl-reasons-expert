---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: The SL justification with empty antecedents and a negated outlist; the standard TMS idiom for "derived inverse."

# SL Justifications with Empty Antecedents and a Negated Outlist

## The core semantics (from `reasons/__init__.py`)

The `Justification` dataclass (defined at `reasons/__init__.py:7`) models Doyle-style SL (Support List) justifications. Its docstring (lines 11–17) states the rule precisely:

- **Inlist (`antecedents`)** — must all be **IN**.
- **Outlist (`outlist`)** — must all be **OUT**.
- A justification is *valid* iff both conditions hold; a node is **IN** if *any* of its justifications is valid (`reasons/__init__.py:30`).
- A node with **no** justifications at all is a *premise* and is IN by default (`reasons/__init__.py:31`).

Fields (lines 19–21):
```python
type: str                          # "SL" or "CP"
antecedents: list[str] = []        # inlist: must be IN
outlist: list[str] = []            # must be OUT
```

So the truth condition of an SL justification is:

```
valid  ⟺  (∀ a ∈ antecedents, a = IN)  ∧  (∀ o ∈ outlist, o = OUT)
```

## The empty-antecedents case

When `antecedents == []`, the first conjunct is vacuously true. The justification reduces to:

```
valid  ⟺  all outlist nodes are OUT
```

That is: **"believe X unless Y is believed."** If nothing is in the outlist, the justification is trivially valid and the node becomes an unconditional default (logically distinct from a *premise*, which has no justifications at all — a point the docstring makes explicit at line 31).

`tests/test_outlist.py` pins this down with four cases, all using `Justification(type="SL", antecedents=[], outlist=[...])`:

| Test | Configuration | Expected |
|------|---------------|----------|
| `test_outlist_valid_when_out` (lines ~20–35) | `y` retracted, `x` has `SL([], ["y"])` | `x` → IN |
| `test_outlist_invalid_when_in` (lines ~40–55) | `y` asserted → | `x` → OUT |
| `test_outlist_node_not_in_network` (lines ~75–85) | `outlist=["nonexistent"]` | `x` → IN (absent = OUT) |
| `test_multiple_outlist_nodes` (lines ~130–160) | `SL([], ["y","z"])` | valid only while *both* are OUT |

The file's own header (lines 1–5) explains why this matters: *"Doyle's key innovation: SL justifications have both an inlist (must be IN) and an outlist (must be OUT). 'Believe X unless Y is believed.'"*

### Cascading behavior

Asserting an outlist node **retracts** the default (it invalidates the justification), and retracting it **restores** the default:

- `test_assert_outlist_node_retracts_dependent` — assert `y` → `x` cascades OUT.
- `test_retract_outlist_node_restores_dependent` — retract `y` → `x` cascades back IN.
- `test_outlist_cascade_through_chain` — the flip propagates transitively (`z` derives from `x`).
- `test_alternate_justification_survives_outlist` — a *second* justification on `x` keeps it IN even when the default is invalidated, per the "ANY justification" rule at line 30.

## The "derived inverse" idiom

This is the TMS pattern for expressing **negation as a node**. In a monotonic TMS you cannot write `¬Y`; instead you create a node `not_Y` whose sole justification is:

```python
Justification(type="SL", antecedents=[], outlist=[Y])
```

Then:

```
not_Y = IN   ⟺   Y = OUT
not_Y = OUT  ⟺   Y = IN
```

`not_Y` is the **derived inverse** of `Y` — its truth value is the negation of `Y`, realized purely by the empty-antecedent / negated-outlist structure. This is not just a curiosity; it's how you regain non-monotonic negation inside a monotonic dependency graph.

### Where this repo actually uses it

The best concrete instance is the agent-import layer, `reasons/import_agent.py`:

- Module docstring (lines 7–11): the intent is stated — *"The agent:active premise is NOT placed in antecedents (which would provide [monotonic support]) … agent:inactive is placed in the outlist of each imported belief."*
- Line **62**: `justifications=[Justification(type="SL", antecedents=[], outlist=[active_id])]`
- Line **223**: `outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]`
- Line **232**: `type="SL", antecedents=[], outlist=[inactive_id]`
- Line **535**: commentary: *"inactive in their outlist — retracting active cascades everything OUT."*

The imported belief `prefix:x` is therefore **IN iff the sentinel node is OUT** — i.e., each imported belief is the *derived inverse* of its agent's sentinel gate. Retracting the sentinel makes every imported belief come back IN in one cascade; asserting it retracts them all. That's the "inverse" used as a bulk-retraction lever.

A second usage is the `test_add_justification_with_outlist` case at `tests/test_add_justification.py:82–96`: a node gets `Justification(type="SL", antecedents=[], outlist=["enemy"])`, stays OUT while `enemy` is IN, and returns IN when `enemy` is retracted.

A third usage, on the authoring side, is the `GATE` output format in `reasons/derive.py` (lines 80–87 and 370–371): the LLM is told to emit `- Unless: <ids>` for outlist-gated conclusions, which is then parsed back into exactly this construct. `reasons/derive.py:46–47` describes it as *"Connect positive and negative chains via outlist semantics."*

### Formal reading

For an imported belief `b` and sentinel `s`:

```
b IN  ⟺  SL([], [s]) is valid  ⟺  s is OUT  ⟺  ¬(s is IN)
```

`b` is literally `¬s` at the truth-value level, but with a non-monotonic affordance: if a *second* justification supports `b`, it survives even when `s` goes IN. That's the difference between "derived inverse" and strict logical negation — the inverse can be *overridden*, exactly as the multiple-justification test at `tests/test_outlist.py:TestOutlistWithMultipleJustifications` demonstrates.

### A caveat on the phrase

A grep for `inverse|derived_inverse|derived inverse` returned **zero** matches in the codebase. So "derived inverse" is the *name for what the pattern does* (a node whose truth value is the negation of another node's), not a term the code names. The construct itself is used pervasively — see `reasons/import_agent.py:62,232,223` and `tests/test_add_justification.py:82–96` — but is always written out as `Justification(type="SL", antecedents=[], outlist=[...])` rather than as a helper function.

### Two easily-confused siblings

- `Justification(type="SL", antecedents=[], outlist=[])` — the trivial always-valid justification. Logically distinct from "premise," which means `node.justifications == []` (line 31). The empty/empty pair is not exercised directly in the tests, but follows from the truth rule.
- `Justification(type="SL", antecedents=[Y])` — monotonic support: `X IN ⟺ Y IN`. This survives retraction of `Y` only if `X` has another valid justification. Used in `tests/test_add_justification.py:test_added_justification_keeps_node_in_after_retract`. The outlist version, by contrast, survives *assertion* of `Y` only if a second justification exists — the polarity of the two failure modes is mirrored.

## Topics to Explore

- [file] `reasons/network.py` — Contains the evaluator that actually applies the "all antecedents IN ∧ all outlist nodes OUT" rule; the observations show the *contract* but not the *implementation*.
- [file] `reasons/import_agent.py` — Read lines 1–100 and 200–240 for the full derived-inverse gate: sentinel creation, outlist wiring, and the `active` / `inactive` naming convention.
- [file] `tests/test_outlist.py` — The executable specification for empty-antecedent SL; also the fastest way to see the cascade-assert / cascade-retract symmetry.
- [function] `reasons/derive.py:_get_depth` — Notably iterates only `j.get("antecedents", [])` (line 133), so outlist nodes do **not** count toward reasoning depth; confirm the intended semantics before relying on depth in a gated chain.
- [general] `conditional-proof-cp-justifications` — `Justification.type` accepts `"CP"` (line 19) and `api.add_justification(..., cp=...)` appears in `tests/test_add_justification.py`, but the CP semantics are not visible in these excerpts; worth understanding how CP differs from SL before designing gated variants.

## Beliefs

- `sl-empty-antecedents-produces-default-belief` — A `Justification(type="SL", antecedents=[], outlist=[...])` is valid whenever every outlist node is OUT, so it expresses "believe X unless the outlist fires" rather than a positive dependency.
- `outlist-negation-enables-non-monotonic-defaults` — The `outlist` field is what makes SL justifications non-monotonic: asserting an outlist node invalidates the justification and cascades the dependent OUT, per `reasons/__init__.py:15–17` and `tests/test_outlist.py`.
- `derived-inverse-idiom-is-empty-antecedents-plus-outlist` — The TMS "derived inverse" is realized by the pattern `SL([], [Y])`, making the node's truth value the inverse of `Y`; it appears at `reasons/import_agent.py:62`, `:223`, `:232`.
- `inverse-justification-is-overridable-by-sibling-justification` — Because a node is IN if **any** justification is valid (`reasons/__init__.py:30`), an inverse-style justification is not strict negation; a second justification keeps the node IN despite the outlist node being asserted (`tests/test_outlist.py:TestOutlistWithMultipleJustifications`).
- `premise-differs-from-empty-antecedent-derivation` — A premise is a node with **no** justifications at all (`reasons/__init__.py:31`), whereas a node with `SL([], [])` is a derived default whose validity just happens to be unconditional.
