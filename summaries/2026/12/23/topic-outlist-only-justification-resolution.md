---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Explore what happens when a node has `antecedents=[]` and only an `outlist`, since there may be no premise to retract.

# `antecedents=[]` + outlist: a default with nothing to retract

**Short answer:** a justification like `Justification(type="SL", antecedents=[], outlist=["y"])` is a *default/assumption*, not a derived belief. Its inlist condition is vacuously satisfied, so its truth value is purely a function of its outlist: IN iff every outlist node is OUT. Because it has no supporting premise, "retraction" for it cannot mean support-removal — the codebase instead gives it three exit paths: **defeat** (assert an outlist node), **tombstone** (`_retracted` metadata), or a **manufactured kill-switch premise** routed through a negation relay.

## 1. What the justification actually means

An SL justification is a conjunction of two conditions (`reasons/__init__.py:11–12`):

> node is IN iff **ALL antecedents (inlist) are IN** **AND** **ALL outlist nodes are OUT**

With `antecedents=[]`, the first condition is vacuously true — `all([])` holds — so the rule collapses to the outlist alone: *"believe X unless Y is believed"* (`reasons/__init__.py:15`). The tests pin down both polarities (`tests/test_outlist.py`):

- `test_outlist_valid_when_out` — Y retracted → X IN
- `test_outlist_invalid_when_in` — Y IN (the `add_node` default) → X OUT

Two degenerate cases matter for the retraction question:

- `test_outlist_node_not_in_network` — an outlist ID with no node in the network is treated as OUT ("absent = not believed"), so `SL(antecedents=[], outlist=["nonexistent"])` is *unconditionally valid* — a premise in justification clothing.
- `SL(antecedents=[], outlist=[])` — always valid by definition. Also unretractable.

Both are exactly the "always-valid fallback" that the `import_agent.py` docstring warns about (lines 9–10).

## 2. Why normal retraction doesn't apply

Normal retraction is support removal: `derive.py:37` — "When a base premise is retracted, all derived conclusions that depend on it cascade OUT." The cascade travels down *antecedent* edges. A node with `antecedents=[]` has no support to remove: its IN-ness is grounded in an **absence** (outlist nodes being OUT), not a presence. The codebase handles this three ways.

### a. Defeat — assert the counter-evidence

`net.assert_node("y")` makes Y IN, invalidates X's justification, and cascades (`test_assert_outlist_node_retracts_dependent` — X goes OUT, `"x" in changed`). X's own dependents retract normally: `test_outlist_cascade_through_chain` shows Z (`SL(antecedents=["x"])`) going OUT with X. So "no premise to retract" only affects the default node itself; everything downstream still cascades through its antecedent edge.

This path is also **self-restoring**: `test_retract_outlist_node_restores_dependent` and `test_multiple_outlist_nodes` show X flipping back IN automatically when the outlist node is retracted again — outlist-only nodes are reversible defaults, the mirror image of monotonic premise retraction.

### b. Tombstone — direct retraction + `_retracted`

If you retract the default itself while its justification is still locally valid, propagation would revive it. The comment at `reasons/import_agent.py:402` says exactly this: the node's gating "flips it to IN. `_retracted` is set so both `_propagate()` …" (grep-fragmented). Both import paths therefore do a two-phase dance: collect stale node IDs into `retract_after` (lines 309, 399), stamp `metadata["_retracted"] = True` (line 311), and only after the network is fully built call `network.retract(node_id)` (lines 319–321, tallied into `"claims_retracted"` at line 330). The flag is what keeps a still-justified node OUT.

### c. Kill switch — manufacture a premise, route it through a negation relay

Since a default has no premise, `import_agent.py` builds one. Each imported agent gets:

- `agent:active` — a real, retractable premise, plus
- `agent:inactive` — a relay with `Justification(type="SL", antecedents=[], outlist=[active_id])` (line 62).

The relay is IN exactly when active is OUT — **a negation encoded as an empty-antecedent default**. Every imported belief then gets `inactive_id` prepended to its outlist (line 223: `outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]`), so retracting the single `agent:active` premise flips the relay IN and defeats every imported belief at once (line 535: "retracting active cascades everything OUT").

The docstring (lines 9–11) explains why active isn't put in the beliefs' antecedents instead: that "would provide an always-valid fallback defeating per-belief retraction" — an inlist entry that holds in the normal state can never fail, so a directly retracted belief would just be revived by its own justification. Putting the relay in the **outlist** makes the agent's status a *defeater* rather than a *support*, which composes with the `_retracted` tombstone for per-belief retraction of stale beliefs. (A second `antecedents=[]` construction appears at line 232, `outlist=[inactive_id]` — the same relay-gated pattern.)

Note the consequence: imported agent "premises" — claims with no resolvable `depends_on` — become *defaults* locally, not premises: `import_agent.py:113–116` builds antecedents by filtering `depends_on` to known claim IDs (empty if none) and takes the outlist from `unless`, with both later filtered to existing node IDs (line 149).

## 3. Composition rules that affect retractability

- **OR over justifications**: a node is IN if *any* justification is valid. `test_alternate_justification_survives_outlist` gives X both `SL(antecedents=[], outlist=["y"])` and `SL(antecedents=["a"])`; asserting Y kills only the first, and X survives until A is retracted. Corollary: an outlist-only justification with no live outlist nodes is a permanent escape hatch — it makes a node immune to premise retraction.
- **AND within a justification**: multiple outlist entries are OR-defeat (any one IN is enough, per `test_multiple_outlist_nodes`); antecedents and outlist combine conjunctively (`test_outlist_with_inlist_both_fail`).
- **Explain surfaces the distinction**: `net.explain("x")` returns `outlist` on a valid node and `violated_outlist` on a defeated one (`test_explain_shows_outlist_on_valid`, `test_explain_shows_violated_outlist`) — "IN because supported" vs "IN because not yet defeated" is inspectable.
- **Rendering hides the emptiness**: `compact.py:143–144` only prints the ` <- deps` suffix `if j.antecedents` (and never for `label == "summarizes"`), so an outlist-only justification renders with no dependency line. OUT nodes show a `(stale: …)` reason from `retract_reason`/`stale_reason` metadata (`compact.py:100–102`, `export_markdown.py:102–105`).
- **Persistence**: `TestOutlistPersistence` confirms outlists (and labels) survive the SQLite round-trip.

## 4. Where the pattern may and may not originate

The derivation pipeline *bans* it: `derive.py:635–636` skips any proposal with fewer than two antecedents ("derived beliefs require at least 2 antecedents"), the prompt demands ≥2 (`derive.py:52`), and outlist-gated (GATE) conclusions must pair a positive antecedent with an unless (`derive.py:57`). `antecedents=[]`-with-outlist nodes are therefore a **systems-level primitive** — relays and imported defaults — never LLM-proposed content.

## 5. Gaps in the observations

The reads of `reasons_lib/network.py`, `reasons_lib/storage.py`, and `reasons_lib/repair_premises.py` returned only 3-line re-export shims; the real modules weren't captured. So the mechanics of `Network.retract`, `assert_node`, `_propagate`, and how `_propagate` consults `_retracted` are inferred from tests and comments, not verified. Also missing: the full `import_agent.py` docstring and context around lines 277–330 / 359–410, the last 51 lines of `tests/test_outlist.py`, and any test that calls `retract()` on a node whose justification is still valid.

## Topics to Explore

- [file] `reasons/network.py` — The real propagation engine behind the `reasons_lib/network.py` shim; `retract`, `assert_node`, and `_propagate` here decide whether a still-justified default can be held OUT.
- [function] `reasons/network.py:_propagate` — Named in the comment at `import_agent.py:402`; the place where the `_retracted` tombstone must be honored to prevent revival of outlist-only defaults.
- [file] `reasons/import_agent.py` — The `agent:active`/`agent:inactive` relay kill switch and the `retract_after` + `_retracted` two-phase retraction flow (lines ~277–330 and ~359–410).
- [file] `reasons/repair_premises.py` — Shimmed out in the observations; the name suggests it handles dangling antecedent references — the inverse problem of a node with no premises at all.
- [general] `doyle-tms-non-monotonicity` — Original RMS semantics for SL justifications: empty inlist = assumption, and how Doyle's contradiction handling differs from simple defeat.

## Beliefs

- `empty-antecedents-vacuously-supported` — An SL justification with `antecedents=[]` satisfies its inlist condition vacuously, so the node's status depends only on its outlist; outlist IDs with no corresponding node are treated as OUT.
- `asserting-outlist-node-causes-out-cascade` — `net.assert_node(y)` on a node appearing in X's outlist forces X OUT and cascades to X's antecedent-dependents in the same propagation pass.
- `retracting-active-cascades-imported-beliefs-out` — Retracting the `agent:active` premise flips the `agent:inactive` relay (`SL(antecedents=[], outlist=[active_id])`, `import_agent.py:62`) to IN, defeating every imported belief carrying `inactive_id` in its outlist (`import_agent.py:223`).
- `retracted-flag-prevents-revival` — Nodes stamped `metadata["_retracted"] = True` before `network.retract()` stay OUT even though their justifications remain locally valid; without the flag, `_propagate()` would flip them back IN (`import_agent.py:311, 402`).
- `derive-requires-two-antecedents` — The derivation pipeline skips any proposed conclusion with fewer than two antecedents (`derive.py:635–636`), so `antecedents=[]` outlist-only nodes can only originate from imports or direct API use.
