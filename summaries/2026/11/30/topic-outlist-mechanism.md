---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: How outlists enable reversible defeat (vs. retraction) and why this matters for the belief-revision workflow.

## How Outlists Enable Reversible Defeat

### The core mechanism

Every `Justification` in this codebase can carry two lists:

- `antecedents` (support-list / "inlist"): nodes that **must be IN**
- `outlist`: nodes that **must be OUT**

See `reasons/__init__.py:21` — `outlist: list[str] = field(default_factory=list)  # must be OUT` — and the module docstring at `reasons/__init__.py:12`, which states a justification holds when `... AND ALL outlist nodes are OUT`. The accompanying comment at `reasons/__init__.py:15` names the semantics: `"believe X unless Y is believed"`.

So an SL justification is roughly:

```
X is IN  ⇔  (all antecedents IN)  ∧  (all outlist nodes OUT)
```

This is the Doyle-style non-monotonic justification the test file header explicitly calls out (`tests/test_outlist.py:1-8`). The four truth-table cases are exercised directly in `TestOutlistBasic`:

- `test_outlist_valid_when_out` — Y OUT, X IN
- `test_outlist_invalid_when_in` — Y IN, X OUT
- `test_outlist_with_inlist` — A IN *and* Y OUT ⇒ X IN
- `test_outlist_with_inlist_both_fail` — A OUT ⇒ X OUT regardless of Y
- `test_outlist_node_not_in_network` — a referenced-but-absent outlist node is treated as OUT ("absent = not believed")

### Why this is *reversible* defeat, not retraction

A direct `net.retract("x")` is a one-way flip. To bring `x` back you have to explicitly `assert` it again — there is no record of *why* it was retracted that would automatically reverse.

An outlist turns defeat into a **structural, derivable** property. You don't retract `x`; you assert the *defeater* `y` that `x`'s justification depends on. `x` falls OUT as a consequence of `y` going IN. Then you retract `y`, and `x`'s truth value is recomputed from the justification graph — it flips back to IN automatically.

This is proven directly in `tests/test_outlist.py`:

- `test_assert_outlist_node_retracts_dependent` — asserting `y` drives `x` OUT via propagation
- `test_retract_outlist_node_restores_dependent` — retracting `y` restores `x` IN; both leave `"x"` in the returned `changed` set

The key property: `x`'s IN/OUT status is **computed from `y`'s status**, not stored. That's what makes defeat reversible while direct retraction is not.

### Cascades participate

Because `changed` sets are propagated, defeat behaves like retraction in terms of downstream impact. `test_outlist_cascade_through_chain` shows a chain `y → x → z`: asserting `y` puts both `x` and `z` OUT; the propagation is identical to the retraction cascade described in `reasons/derive.py:29-37` ("When a base premise is retracted, all derived conclusions that depend on it cascade OUT automatically").

### Backup justifications still win

`test_alternate_justification_survives_outlist` shows the crucial robustness property: if `x` has two justifications — one with `outlist=["y"]`, one with `antecedents=["a"]` — then asserting `y` invalidates only the first; `x` stays IN because `a` still supports it. A node goes OUT only when *every* justification fails (`test_alternate_justification_survives_outlist`, final assertion after retracting `a`). This matches the RMS "multiple justifications" model, and is the reason outlists compose well with backtracking/tracing (`tests/test_backtracking.py`).

### Why this matters for the belief-revision workflow

The strongest real-world example in the observations is `reasons/import_agent.py`. The docstring at lines 5–11 explains the design choice:

> "...a relay node (`agent:inactive`) that provides a kill switch — retracting ... an always-valid fallback defeating per-belief retraction. Instead, `agent:inactive` is placed in the outlist of each imported belief."

And the code shows exactly how: line 62 constructs each imported node with `Justification(type="SL", antecedents=[], outlist=[active_id])`, and line 223–232 reconstructs that pattern on re-import (`outlist = [inactive_id] + [...]`). This lets you toggle an entire agent's belief set with *one* node — assert `agent:inactive` and every imported belief defeats; retract it and every belief is restored. You can't get this with per-belief `retract`, because you'd lose the restore path.

Same pattern underlies `supersede` (mentioned in `CHANGELOG.md:101`) and `challenge` (`.claude/skills/reasons/SKILL.md:91`, which adds the challenger to the target's outlist). Both are "revision without erasure": the old belief is preserved, but defeated, and can be restored by retracting the challenger/superseder.

Contrast with backtracking (`tests/test_backtracking.py`): when a `nogood` is detected, `add_nogood` retracts the *least-entrenched premise* (`test_retracts_premise_not_derived`, `test_shared_premise_resolves_both`). That's the right tool when you have a hard contradiction. Outlist defeat is the right tool when you have a *defeasible* rule (a default) that should toggle between IN and OUT as evidence arrives and departs. The two are complementary: backtracking does premise surgery; outlist lets you install a reversible lever.

### Summary

- `retract` = direct, one-way status flip; requires explicit `assert` to undo.
- `outlist` defeat = structural; status derives from the defeater's status; toggles both ways by propagation.
- Cascades propagate through `antencedents` links identically in both cases — but outlist re-propagation *restores*, which retraction cannot.
- This is what makes `supersede`, `challenge`, and the `agent:inactive` kill switch (`reasons/import_agent.py:5-11, 62, 223-232`) safe: they record *why* a belief is currently off, so it can come back on when the reason goes away.

### What the observations do not show

- The actual propagation implementation in `Network.assert_node` / `Network.retract` / `Network.explain` (tests demonstrate behavior, but not the algorithm).
- Whether `challenge` (SKILL.md:91) creates a fresh node on each invocation or reuses one — that affects idempotency of defeat.
- How `supersede` (CHANGELOG.md:101) chains successive supersessions (does asserting the newest superseder require a graph of outlists, or just the most recent?).
- The `_retracted` metadata flag at `reasons/import_agent.py:311` — how it interacts with outlist-driven restoration on re-import.

## Topics to Explore

- [file] `reasons/network.py` — Propagate/assert/retract implementation; shows how IN/OUT is recomputed from `antecedents`+`outlist` on each change
- [function] `reasons/network.py:explain` — Explain traces (asserted in `tests/test_outlist.py::test_explain_shows_violated_outlist`) reveal which outlist node caused OUT
- [file] `reasons/import_agent.py` — Concretely demonstrates the `agent:inactive` kill-switch pattern built on outlists
- [file] `reasons/derive.py` — The `GATE <id>` prompt schema (lines ~80-100) shows how outlist-gated beliefs are generated by the LLM derive step
- [general] `supersede-and-challenge-design` — How outlist is reused for both supersession and challenge; worth checking whether they share a node shape

## Beliefs

- `outlist-requires-out` — An SL justification is valid only when every outlist node's `truth_value` is `OUT` (or the node is absent from the network).
- `outlist-enables-reversible-defeat` — Retracting an outlist node automatically restores dependent nodes to `IN` via propagation, unlike direct retraction which requires an explicit `assert`.
- `alternate-justification-survives-outlist` — A node with any remaining valid justification stays `IN` even when another justification's outlist is violated.
- `import-agent-uses-outlist-kill-switch` — Imported agent beliefs carry `agent:inactive` in their outlist rather than being retracted directly, enabling one-shot toggle of the whole agent.
- `outlist-cascades-through-chains` — Asserting an outlist node propagates `OUT` through antecedent chains exactly like a retraction cascade (verified by `test_outlist_cascade_through_chain`).
