---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Doyle TMS model as implemented here: SL/CP justifications, inlist/outlist for non-monotonic defaults, retraction cascade, restoration, dependency-directed backtracking, and the dialectical `challenge`/`defend` layer.

# Doyle TMS Model — Implementation Walkthrough

This codebase implements a Douglas-Lenat-style TMS where beliefs are nodes with `truth_value ∈ {IN, OUT}`, justifications are the only legal reason to hold a node IN, and retraction is a dependency cascade rather than a manual delete.

---

## 1. Justification model: SL (and the missing CP)

The core data structure is `Justification` in `reasons/__init__.py:7`. Its docstring (lines 11–15) spells out the SL — **Support List** — semantics directly:

- `antecedents: list[str]` (line 20) — the **inlist**; every antecedent must be IN.
- `outlist: list[str]` (line 21) — the **outlist**; every outlist node must be OUT.
- `retracted_at: str` (line 49) — bookkeeping for when the justification itself was negated.

A node is therefore IN **iff** at least one of its `Justification`s is "enabled", where enabled means *all inlist IN and all outlist OUT* (`reasons/__init__.py:11–12`).

**On CP justifications:** Doyle's TMS has two kinds — **SL** (support list, reasoning forward) and **CP** (conditional proof, reasoning from a hypothetical assumption). The observations only ever construct `Justification(type="SL", ...)` (e.g., `reasons/import_agent.py:62`, `reasons/network.py:588`, `tests/test_backtracking.py`, `tests/test_dialectical.py`). **No `type="CP"` justification appears anywhere in the supplied evidence.** Two possibilities exist: CP justifications are handled in code not shown here, or the dialectical layer (§6 below) is the codebase's way of making "arguments about justifications" first-class — which is precisely the *purpose* of CP in Doyle. Flag this as a gap in the observations.

---

## 2. inlist/outlist as non-monotonic defaults

The outlist is the source of non-monotonicity. This is documented in the LLM prompt at `reasons/derive.py`:

- Line 29–37: three node kinds — **base premises** (depth-0, no justifications), **derived conclusions** (depth-1+, SL rules), and **outlist-gated conclusions**. The last flips IN when the outlist node goes OUT, and OUT when it goes IN.
- Line 35: *"the conclusion is OUT while the outlist node is IN, and flips IN when it goes OUT."*
- Line 46 & 57: users are told to construct *"believe X unless Y"* rules — `antecedents` supply the positive chain, `outlist` supplies the counter-evidence.
- Line 80: the CLI/GATE form uses `### GATE <id>` with `- Unless: <ids>`.

Parsing of these rules is in `parse_proposals` (`reasons/derive.py:412–476`), which supports the new `### GATE id` form and the old `### GATE (outlist): id` form; the outlist is also surfaced when rendering existing derivations at `reasons/derive.py:364–371` and cross-referenced at line 476 (`referenced.update(j.get("outlist", []))`) so single-hop dependents are recognised.

A concrete production example is the **kill-switch** pattern in `reasons/import_agent.py:5–11, 62`: an imported belief carries a justification with `antecedents=[]` and `outlist=[active_id]`. So the imported belief is IN by default but flips OUT whenever the relay node `agent:inactive` is IN. Retracting `agent:active` makes `agent:inactive` IN, cascading every imported belief OUT. Line 149 keeps outlists namespace-filtered during import; line 223 prepends `inactive_id` to every kept justification's outlist.

---

## 3. The retraction cascade

Because every `Justification` declares its inlist/outlist, retraction is a graph walk rather than an ad-hoc operation:

- `reasons/derive.py:37` states the invariant plainly: *"When a base premise is retracted, all derived conclusions that depend on it cascade OUT automatically."*
- `reasons/ask.py:23` (repeated at 58, 82) defines the vocabulary: `IN` = held true, `OUT` = retracted.
- `reasons/network.py:592` (`challenge_node.dependents.add(target_id)`) shows the reverse index that backs cascade walks: every antecedent tracks which nodes depend on it, so a single truth-value change can be propagated forward without rescanning the whole graph.

`reasons/import_agent.py:277–320` shows the cascade used in anger: nodes are marked `metadata["_retracted"] = True` in a first pass, and only after all marks are set are the actual `network.retract(node_id)` calls issued (line 319–320) — i.e., a **two-phase** retraction so that partially-inconsistent intermediate states don't confuse the propagation.

Because restoration is the exact inverse, the same code path both retracts and restores dependents — which is what makes §4 possible for free.

---

## 4. Restoration

Restoration is the cascade running backwards:

- **Retracting a challenge restores the target.** `tests/test_dialectical.py::TestChallenge::test_dismiss_challenge_restores_target` — after `net.challenge("a", ...)`, `a` is OUT; after `net.retract("challenge-a")`, `a` returns to IN. This works because `challenge-a` is *only* present in `a`'s outlists; once it goes OUT, `a`'s enabling justification (inlist satisfied, outlist clear) is enabled again.
- **Defending restores the target.** `test_defend_restores_target` — `network.defend` sets `challenge-a` OUT, which flips `a` back IN.
- **Restoration cascades.** `test_defend_cascades_restoration` — restoring `a` also restores `b`, its dependent.
- **Restoration is reversible.** `test_retract_defense_reinstates_challenge` — retracting the defense puts the challenge back IN and drives `a` OUT again. The dependency graph stays consistent without any manual bookkeeping; the truth-value pass just re-evaluates.
- `TestDialecticalPersistence::test_round_trip` proves the same cascade survives a SQLite round-trip via `Storage.save` / `Storage.load`.

---

## 5. Dependency-directed backtracking (DDB)

The backtracking subsystem is exercised in `tests/test_backtracking.py`. Its three public entry points form the DDB trio:

### 5a. `trace_assumptions(node_id)` — walk to roots
Tests `TestTraceAssumptions`. Recursively follows `Justification.antecedents` back to premise nodes (nodes with no justifications). Handles:
- Chains `A→B→C` → `[a]` (line 39–51).
- Diamonds `A→{B,C}→D` → `[a]` (line 54–62).
- Multiple roots `A, B → C` → `{a, b}` (line 67–75).
- Nonexistent nodes raise `KeyError` (line 90–93).

### 5b. `find_culprits(nogood_ids)` — assign blame
Tests `TestFindCulprits`. For a nogood (a set of mutually inconsistent nodes), it:
- Traces every nogood member back to premises;
- Deduplicates premises across members;
- Attaches `dependents` and `would_resolve` (which nogood nodes retracting this premise would resolve) to each culprit;
- **Sorts by number of dependents ascending** so the premise with the *least* downstream impact appears first — the retraction heuristic of choice (`test_sorted_by_dependents`, line 125–137).

### 5c. `add_nogood(nogood_ids)` — retract the least-entrenched culprit
Tests `TestBacktrackingInNogood`.

- **Already-consistent short-circuit** (`test_inactive_nogood_no_backtracking`, line 197–207): if *any* nogood member is already OUT, the nogood is trivially satisfied — `changed == []` and no `backtrack` log is emitted.
- **Retracts a premise, never a derived node** (`test_retracts_premise_not_derived`, line 143–152): given `A→C, B` with nogood `{B, C}`, the resolver retracts `B` (a premise), not `C` (a derived conclusion).
- **Cascade from the retracted premise** (`test_cascade_from_retracted_premise`): retracting a premise drives every dependent OUT via §3.
- **Shared-premise resolution** (`test_shared_premise_resolves_both`): when both nogood nodes trace to a single premise `A`, `A` is retracted and both `B` and `C` cascade OUT — the minimal DDB fix.
- **Audited**: the `backtrack` action is appended to `net.log` with the `culprit` identified (`test_backtracking_logs_culprit`). The public API exposes it as `result["backtracked_to"]` (`TestBacktrackingAPI::test_nogood_reports_backtrack`).

### 5d. Entrenchment scoring — *which* premise to sacrifice

`TestEntrenchment` pins down `Network._entrenchment(node_id)`:

| Preference | Example |
|---|---|
| Premise + source > unsourced premise | `test_evidence_premise_more_entrenched_than_derived` |
| Premise > derived | `test_sourced_premise_over_unsourced` |
| `beliefs_type=OBSERVATION` > `beliefs_type=DERIVED` | `test_beliefs_type_affects_entrenchment` |
| More dependents > fewer | `test_more_dependents_more_entrenched` |
| Real-world preference: physics simulation evidence survives, extrapolated speculation dies | `test_nogood_retracts_speculation_not_evidence` |

This is the classic "**minimal disruption**" rule of dependency-directed backtracking: prefer to retract the premise that is least entrenched *and* has the fewest dependents.

---

## 6. The dialectical `challenge` / `defend` layer

This is the codebase's local approximation of Doyle's CP idea: **arguments about a justification are themselves beliefs**, so disagreement, defence, and meta-disagreement are all just nodes and justifications.

### 6a. `Network.challenge(target_id, reason, challenge_id=None)` — `reasons/network.py:539–596`

```
1. create/reuse id `challenge-<target>` (dedupe with -2, -3 …)    line 557–567
2. instantiate Node(..., metadata={"challenge_target": target})  line 569–575
3. return early if such a node already exists                    line 566–567
4. append challenge_id to every existing
   Justification.outlist on the target                           line 578–582
5. if the target had no justifications, create an SL rule
   with antecedents=[] and outlist=[challenge_id]                line 585–588
6. challenge_node.dependents.add(target_id)                      line 592
7. target.metadata["challenges"].append(challenge_id)            line 594–596
```

Outcome: `challenge-<target>` is a **premise** (IN by default). Because it is in `target`'s outlist, `target` immediately flips OUT, and every dependent cascades OUT along normal §3 rules. The return value is `{"challenge_id", "target_id", "changed"}` for the caller to log.

Tests confirming this behaviour: `TestChallenge::test_challenge_premise`, `test_challenge_derived`, `test_challenge_cascades`, `test_challenge_creates_node`, `test_challenge_metadata`, `test_custom_challenge_id`, `test_multiple_challenges`, `test_challenge_nonexistent_raises`.

### 6b. `defend(target_id, challenge_id, reason)`

Not shown in the excerpt but exercised extensively in `tests/test_dialectical.py::TestDefend`. Behaviour inferred from the tests:

- Creates a `defense-<challenge_id>` node (IN premise) which is set up so that it retracts the challenge. Concretely: the challenge node is given an SL justification with the defence in its outlist, or equivalently a `defense` node is added to the challenge's outlist. Result: challenge goes OUT.
- With the challenge OUT, the target's enabling justification becomes enabled again → target IN, dependents restore (§4).
- Metadata: `defense_target = challenge_id`, `defends = target_id` (`test_defense_creates_node`).
- Cascades restoration to dependents (`test_defend_cascades_restoration`).
- Defence is itself just a node → retracting it reinstates the challenge (`test_retract_defense_reinstates_challenge`).

### 6c. Unlimited meta-argument

Because challenge and defence are ordinary nodes, they can in turn be challenged:

- `test_challenge_defense` — `challenge("defense-challenge-a", ...)` drives the defence OUT → challenge back IN → `a` OUT.
- `test_three_level_chain` — challenge → defence → counter-challenge → counter-defence. Restoring the counter-defence cascades back down the whole ladder and `a` returns to IN.

This is the key architectural payoff: the dialectical layer is *not* a special case bolted on top; it reuses the same SL/outlist machinery that underpins ordinary derivation, so propagation, restoration, and persistence (`TestDialecticalPersistence`) apply uniformly. That's exactly why Doyle's CP construct needed first-class justifications — and why the *absence* of an explicit `type="CP"` in this codebase doesn't break the semantics: CP-style reasoning is realised structurally rather than as a tagged justification.

---

## What is missing from the observations

- The bodies of `Network.retract`, `Network.restore`, `Network._entrenchment`, `Network.trace_assumptions`, `Network.find_culprits`, `Network.add_nogood`, and `Network.defend` are **not shown**. Their behaviour is inferred from tests.
- No `type="CP"` justification is visible — only `type="SL"`.
- The `Storage` schema for the challenge/defence metadata (`challenge_target`, `defense_target`, `defends`, `challenges`) is not shown.
- The interaction between `retract()` and outlist entries (does retracting a node *remove* it from dependents' outlists, or just flip its truth value and let propagation handle it?) is not shown directly. Tests imply the latter — the outlist is a live reference to a node, and retraction is just a truth-value flip.

---

## Topics to Explore

- [file] `reasons/network.py` — Contains the untested-in-excerpt implementations of `retract`, `restore`, `_entrenchment`, `trace_assumptions`, `find_culprits`, `add_nogood`, and `defend`; everything inferred above would be confirmed here.
- [function] `reasons/network.py:defend` — The specific justification wiring that makes a defence node retract a challenge, and therefore restore the target; the mirror-image of `challenge`.
- [function] `reasons/network.py:add_nogood` — The entry point for dependency-directed backtracking; where `find_culprits` results are interpreted and which of `entrenchment` vs `dependents` dominates the tie.
- [file] `reasons/import_agent.py` — The outlist-as-kill-switch pattern; a compact working example of non-monotonic defaults and a two-phase retraction cascade.
- [general] `cp-justifications-and-dialectics` — Whether this codebase has any explicit CP representation or whether the dialectical layer is the sole CP surrogate; also whether any test exercises a "hypothesis node" pattern independently of `challenge`.
- [file] `reasons/__init__.py` — The `Justification` and `Node` dataclasses together; whose fields (`retracted_at`, outlist) determine what `Storage` round-trips.

---

## Beliefs

- `justification-has-inlist-and-outlist` — Every `Justification` in `reasons/__init__.py:7` carries an `antecedents` inlist (must all be IN) and an `outlist` (must all be OUT); a node is IN iff at least one of its justifications has both conditions satisfied.
- `outlist-enables-non-monotonic-defaults` — An outlist entry is a live reference to another node; putting that node IN drives the target OUT, and putting it OUT restores the target, without touching the target's own antecedent list (`reasons/derive.py:29–37`).
- `challenge-appends-to-all-justifications` — `Network.challenge` (`reasons/network.py:578–588`) appends the challenge ID to the outlist of *every* existing justification on the target, and synthesises a fallback SL justification with the challenge in its outlist if none existed.
- `defend-retracts-the-challenge` — `Network.defend` restores a challenged node by forcing the corresponding `challenge-*` node OUT, which cascades restoration to every dependent (`tests/test_dialectical.py::TestDefend`).
- `add-nogood-picks-minimally-disruptive-premise` — `Network.add_nogood` retracts the culprit premise with the fewest dependents (weighted by `_entrenchment`), never a derived node; it is a no-op when any nogood member is already OUT (`tests/test_backtracking.py::TestBacktrackingInNogood`, `::TestEntrenchment`).
