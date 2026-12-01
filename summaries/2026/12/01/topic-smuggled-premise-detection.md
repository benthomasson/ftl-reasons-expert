---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Background on what a "smuggled premise" is and how the review LLM decides `valid=False`, to understand why repair tries to link existing premises rather than rewrite text.

## Background: what a "smuggled premise" is

A **smuggled premise** is an unstated assumption baked into a belief's conclusion: the derived claim asserts some fact that was not actually provided as an antecedent. Two observations pin this down:

- `reasons/propose_update.py:44` — `"- smuggled-premise: unstated assumption baked into the claim"`. This line is part of a failure-mode taxonomy; line 16 and line 70 show it is also a literal failure_mode tag that gets emitted:
  - `"failure_mode": "smuggled-premise"` (`reasons/propose_update.py:70`).
- `reasons/repair.py:21-23` elaborates: *"The belief's conclusion introduces a factual claim not supported by its antecedents (a smuggled premise)."* and *"identify the specific factual claim that the conclusion smuggles in — the fact it [does not have access to]"*.

So "smuggled" is intended literally: the extra fact has been sneaked into the conclusion without a corresponding link in the derivation.

## How the review LLM decides `valid=False`

The observations show the **output** of this decision but not the reviewer prompt itself:

- `reasons/repair.py:502` treats its input as `review_results: list of review dicts with valid=False`.
- `tests/test_repair.py:450` confirms the invariant: *"Only processes beliefs where valid=False."*
- `reasons/propose_update.py:70` shows the accompanying label `failure_mode: "smuggled-premise"`.

From the repair-side prompt we can infer the reviewer logic: the review LLM is given a derived belief together with its antecedents, and it checks whether the belief's conclusion asserts any fact that is not stated or directly implied by those antecedents. When it finds such a fact, it emits a review dict with `valid=False` and (in the smuggled case) `failure_mode: "smuggled-premise"`.

⚠️ **Gap in the observations:** the reviewer module itself — the prompt that actually *sets* `valid=False` and classifies the failure mode — is not shown. The `find_smuggled_premise_references` matches are all on the repair side (`reasons/repair.py`) and the taxonomy (`reasons/propose_update.py`), not the reviewer. To fully verify the exact decision rule (which phrases trigger `valid=False`, how the reviewer distinguishes a smuggled premise from, say, an under-generalized antecedent), we would need to read the reviewer source. That file is not named in the observations.

Also worth noting: `reasons/review_premises.py` is a *different* reviewer. Its docstring (`reasons/review_premises.py:1-8`) says it audits **premises against source documents** and returns `accurate` / `well_scoped` / `error_type` fields — it explicitly does **not** emit `valid=False` and it explicitly says premises "have no antecedents to validate against." So a `valid=False` review result comes from a separate, antecedent-based review stream that audits **derived beliefs**, not premises.

## Why smuggled-premise repair links existing premises rather than rewriting text

The distinguishing property of a smuggled belief: the missing fact is *not in the antecedents but may already exist elsewhere in the network as a premise* (grounded in a source document). The repair pipeline therefore does **two LLM calls**, then a linking step:

1. **Extract the smuggled claim** — `reasons/repair.py:170-172`, `extract_smuggled_claim(belief_context, review_comment, model="claude")`. Docstring: *"LLM call 1: extract the smuggled claim from an invalid belief."* Called from `repair.py:307` and `repair.py:544`.
2. **Match against existing premises** — `reasons/repair.py:181-196`, `find_matching_premises(smuggled_claim, candidates, model="claude")`. The prompt block at `reasons/repair.py:42-58` states:
   - *"You are matching a smuggled claim against existing premises in a belief network."*
   - *"A premise 'supports' the smuggled claim if it states or directly implies the same fact."*
3. **Link the matching premise as a new antecedent** — orchestrated by `reasons/repair_smuggled_beliefs` (`reasons/repair.py:496-546`) and exposed via `reasons/api.py:5050-5058`:
   - Docstring: *"Repair smuggled premises by searching for and linking existing premises."*

Why linking is the right move, in TMS terms:

- **Validity is a function of antecedents.** A derived belief has no source document; it only has support links (SL). Its truth value derives from the antecedents. If the conclusion needs that extra fact, the *structurally correct* fix is to add the supporting premise as an antecedent — not to change the conclusion's wording.
- **Grounding is preserved.** The matched premise is already anchored to a source document (premises are the TMS ground truth — see `reasons/review_premises.py:1-8`). Adding it as an antecedent reconnects the derivation to the source-backed premise it was implicitly relying on.
- **Rewriting would fabricate.** Rewriting the derived text could either duplicate knowledge already in the network, or introduce an unsourced belief, which the TMS explicitly avoids.

This is precisely the contrast with the *premise* repair path:

- `reasons/repair_premises.py` header: *"Takes premises flagged by review-premises and either **rewrites** them to accurately reflect the source material, or **retracts** them if the source doesn't support any version of the claim."* Rewriting is legitimate there because premises have a source document to rewrite *from* (see `reasons/repair_premises.py:REPAIR_PREMISES_PROMPT`, actions `rewrite` / `retract`).
- Smuggled-belief repair has no source document — only antecedents — so the only correct correction is either **adding a supporting premise** or (presumably) retracting the belief. `reasons/repair.py:56` makes the matching semantics explicit ("states or directly implies the same fact"), which is a match criterion, not a rewrite instruction.

## Topics to Explore

- [file] `reasons/repair.py` — Full smuggled-premise pipeline: `extract_smuggled_claim`, `find_matching_premises`, and `repair_smuggled_beliefs`; especially the exact prompt in lines 21–58.
- [function] `reasons/repair.py:repair_smuggled_beliefs` — Orchestrates the extract→match→link flow and decides what happens when no matching premise exists.
- [file] `reasons/propose_update.py` — Source of the failure-mode taxonomy that names `smuggled-premise`; shows how the reviewer's output is categorized.
- [general] belief-reviewer-source — The reviewer module that emits `valid=False` and `failure_mode: "smuggled-premise"` is not in the observations; locating its prompt is required to confirm the exact decision rule.
- [file] `tests/test_repair.py` — Pins down the `valid=False`-only contract (line 450) that smuggled-premise repair depends on.

## Beliefs

- `smuggled-premise-is-a-failure-mode` — `smuggled-premise` is one of the enumerated failure modes emitted by the review/update step (`reasons/propose_update.py:16,44,70`).
- `smuggled-review-flag-is-valid-false` — Smuggled-premise repairs consume review results where `valid=False` (`reasons/repair.py:502`, `tests/test_repair.py:450`).
- `smuggled-repair-requires-extracted-claim` — Repair depends on `extract_smuggled_claim` producing the smuggled fact before premise matching can run (`reasons/repair.py:170,307,544`).
- `smuggled-repair-links-existing-premise` — `repair_smuggled_beliefs` and `api.repair_smuggled` repair by finding and linking an existing premise, not by rewriting the derived text (`reasons/repair.py:42-58,496-546`; `reasons/api.py:5058`).
- `premise-repair-rewrites-vs-smuggled-repair-links` — `repair_premises` produces `rewrite`/`retract` actions against source documents (`reasons/repair_premises.py`), whereas smuggled-premise repair produces antecedent links because derived beliefs have antecedents but no source.
