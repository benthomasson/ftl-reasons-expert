---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Why `outlist` edges are excluded from the trace and how that affects what "support" means for a belief with exceptions

# Why `outlist` edges are excluded from the trace

## The two halves of an SL justification have opposite polarity

Every SL justification in this system has two kinds of edges (`reasons/__init__.py:12,21`):

- **Antecedents (inlist)** — must be IN. Status propagates *positively*: antecedent IN → contributes to conclusion IN.
- **Outlist** — must be OUT (`reasons/__init__.py:21`: `# must be OUT`). Status propagates *negatively*: `reasons/derive.py:35` states it explicitly — "the conclusion is OUT while the outlist node is IN, and flips IN when it goes OUT."

"Believe X unless Y" (`reasons/__init__.py:15`) means X's IN-ness depends on Y's **absence**. The derivation-authoring guidance in `reasons/derive.py:46,57` reinforces this split: antecedents are "positive claims," the unless-clause is the negative chain.

## What `trace` promises

`reasons/mcp_server.py:238` defines `trace(node_id: str) -> str`, and CLAUDE.md documents the CLI as *"find all premises it rests on."* That phrase is the whole contract: **support = premises whose truth flows into the node.** Truth only flows through antecedent edges. Traversing an outlist edge would mean asserting "X rests on Y" when Y being believed is precisely what destroys X.

Three concrete reasons the exclusion is correct, each visible in the tests:

1. **Polarity inversion** (`reasons/derive.py:35`). A support edge transmits IN-ness; an outlist edge transmits a *negation* of IN-ness. Mixing them in one traversal makes the result uninterpretable — you can't tell which edges are "must be true" vs. "must be false."
2. **Retraction asymmetry.** A support premise is something whose *retraction* takes the belief OUT. Retracting an outlist node *restores* the belief (`test_retract_outlist_node_restores_dependent`); *asserting* it retracts (`test_assert_outlist_node_retracts_dependent`). Outlist nodes are assertion-sensitive — the exact opposite of "rests on."
3. **The exception usually has nothing to trace.** In the normal valid case, the outlist node is OUT — or absent from the network entirely (`test_outlist_node_not_in_network`: absent = OUT). An OUT node has no positive support chain to walk. And OUT nodes are hidden from model-facing retrieval by default (`tests/test_hide_out.py`, the `include_out` flag), so the trace's usual consumers wouldn't see them anyway.

Note this is specific to the *trace abstraction* — the propagation layer is fully outlist-aware. `test_assert_outlist_node_retracts_dependent` shows `assert_node("y")` returns `"x"` in its `changed` set, so the dependency graph itself carries outlist edges. Propagation asks "what must be recomputed when this changes"; trace asks "what truth does this rest on." Different questions, different edge sets.

## What this does to "support" for a belief with exceptions

```
x = SL(antecedents=[a], outlist=[y])   # "a, unless y"
z = SL(antecedents=[x])                # monotonic dependent
```

**1. Support under-determines status.** `trace(x)` returns the premises under `a`. But x is IN iff support(a) is IN **and** y is OUT. A belief can have complete support and still be OUT. Trace answers "where's the evidence," not "is it currently valid" — that's `explain`'s job: its steps carry `outlist` (standing exceptions) and `violated_outlist` (fired exceptions) — see `test_explain_shows_outlist_on_valid` and `test_explain_shows_violated_outlist`.

**2. The attack surface is invisible.** For a monotonic belief, "what holds it up" and "what can bring it down" are the same set. Exceptions break that identity: in `test_outlist_cascade_through_chain`, asserting y topples both x and z — yet nothing in `trace(x)` or `trace(z)` mentions y or anything supporting y. The premises that would make y IN are x's real vulnerabilities, and you only find them by tracing y *and knowing to look*. (Challenge/defend, per CLAUDE.md, is the intended venue for attack reasoning.)

**3. Exceptions can switch which chain is the live support.** With multiple justifications — "a node is IN if ANY justification is valid" (CLAUDE.md) — `test_alternate_justification_survives_outlist` shows x surviving `SL([], outlist=[y])` being killed because `SL([a])` takes over. Outlist status *selects* which antecedent chain is the operative support, even though outlist edges never appear in the trace.

**4. Case study: agent imports hide the kill-switch entirely.** `reasons/import_agent.py` gates an entire imported agent's contribution using only outlist edges: `agent:inactive` is placed in each imported belief's outlist (line 11; line 223 prepends `inactive_id`), and the active/inactive pair gate each other via empty-antecedent justifications (lines 62, 232). Line 535: "retracting active cascades everything OUT." Trace any imported belief and you'll see its original support chain — and nothing about the single node whose retraction erases the whole import. This is the sharpest consequence of the design: a dependency that dominates the belief's fragility lives entirely outside its "support."

## Where exceptions do surface

The exclusion is an abstraction boundary, not an information loss:

- `explain` — per-step `outlist` / `violated_outlist` fields (`TestOutlistExplain`)
- Authoring/rendering — `reasons/derive.py:371` emits "- Unless: ..."; the legacy format even named these sections `### GATE (outlist):` (`derive.py:414`)
- Reference validation — `reasons/derive.py:476` unions outlist IDs into `referenced`, so exceptions are tracked as structural references even though they aren't support edges

So: **trace = monotonic foundation; explain = full status accounting including non-monotonic conditions.**

## What the observations don't establish

- The body of `trace` at `reasons/mcp_server.py:238` was **not captured**. The antecedents-only traversal is inferred from the documented contract ("premises it rests on") and the explain/trace division in the tests — it should be verified in the source.
- `reasons/network.py` itself wasn't read (only the `reasons_lib/network.py` shim), and no CLI/API-level trace implementation appears in the observations.
- `tests/test_backtracking.py` (which per CLAUDE.md covers trace + `find_culprits` + entrenchment) wasn't provided, so the implication that backtracking candidates come only from positive support chains is plausible but unverified.
- `grep "support"` in `derive.py` returned zero matches — the term's definition lives elsewhere, likely in `network.py` or `mcp_server.py` docstrings.

## Topics to Explore

- [function] `reasons/mcp_server.py:trace` — Read the implementation body to confirm the traversal is antecedents-only and whether it follows just currently-valid justifications or all of them
- [file] `reasons/network.py` — Where `explain` builds `outlist`/`violated_outlist` steps and where propagation tracks outlist dependents; compare its edge handling against trace's
- [file] `tests/test_backtracking.py` — How trace feeds `find_culprits` and entrenchment scoring; whether an exception's support chain can ever be selected as a culprit
- [file] `reasons/import_agent.py` — The active/inactive gate pair (lines 62, 232) as a pure-outlist dependency — a live example of fragility that trace cannot see
- [general] `non-monotonic-support-semantics` — Doyle 1979's foundedness notion and mutual-default cycles ("X unless Y; Y unless X"), the theory behind separating support from validity conditions

## Beliefs

- `sl-justification-requires-antecedents-in-and-outlist-out` — An SL justification is valid only when every antecedent is IN and every outlist entry is OUT (`reasons/__init__.py:12,21`; `tests/test_outlist.py`)
- `absent-outlist-node-is-out` — An outlist node that does not exist in the network is treated as OUT, so a default whose exception was never mentioned is IN (`test_outlist_node_not_in_network`)
- `explain-contains-outlist-and-violated-outlist-fields` — `explain` steps expose `outlist` when a justification is valid and `violated_outlist` when it is defeated; exceptions are surfaced by explain, not trace (`TestOutlistExplain`)
- `asserting-outlist-node-cascades-gated-node-out` — Asserting an outlist node flips the gated node OUT and cascades through its antecedent dependents; retracting it restores them (`TestOutlistCascading`)
- `agent-import-gates-beliefs-via-outlist` — Beliefs imported from another agent carry `agent:<name>:inactive` in their outlist, so retracting the agent's active node collapses the entire import without changing any antecedent (`reasons/import_agent.py:11,223,232,535`)
