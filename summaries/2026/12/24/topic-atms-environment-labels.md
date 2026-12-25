---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Search for assumption sets, environment labels, or ATMS-style label propagation; current evidence shows none.

# Finding: No ATMS Machinery — This Is a Single-State RMS

**Bottom line:** The "none" conclusion is correct, but the greps are not what proves it — two of the four greps are flatly contradicted by the file reads. What actually establishes the finding is the content of the four files read: this codebase implements a Doyle/McAllester-lineage **Reason Maintenance System (RMS)** with a single IN/OUT belief state, SL justifications, and retraction cascades. It has **no assumption nodes, no environments, no labels-as-data-structures, and no label propagation**. The one ATMS-sounding concept it does have — **nogoods** — exists with entirely different semantics.

*(Line numbers below are 0-indexed offsets into the returned content, since the observations report `start_line: 0`; treat them as approximate.)*

## 1. The grep evidence is unreliable — don't lean on it

Two greps return zero for patterns that demonstrably exist in the files we read:

- `grep_nogood_implementation` (pattern `nogood|no_good|Nogood|NoGood`) returned 0 matches — yet `tests/test_nogood_id.py` imports `Nogood` (≈line 11) and calls `net.add_nogood` throughout, and `reasons/contradictions.py` defines `_NOGOOD_PATTERN` (≈line 62) and embeds `### NOGOOD` in its prompt (≈line 29).
- `grep_environment_label_propagation` returned 0 for `label` — yet `reasons/derive.py`'s `DERIVE_PROMPT` contains `- Label: <brief justification rationale>` twice (≈lines 77 and 86).

So those greps were scoped somewhere that excludes the modules read (possibly `docs/` only, or a wrong path). Only two greps are corroborated: "assumption" genuinely appears nowhere in the four files, and the doc-scoped ATMS/TMS grep is consistent with the code's own terminology. The negative claim has to be carried by the file reads.

## 2. What the code says it is: reason maintenance, not assumption-based truth maintenance

The `DERIVE_PROMPT` in `reasons/derive.py` (starting ≈line 20) explains the architecture to the LLM:

> "A Reason Maintenance System (RMS) tracks beliefs with justifications and automatic retraction cascades." (≈line 28)

The naming is deliberate lineage signaling. "Truth Maintenance System" is Doyle's 1979 term; "reason maintenance" is the later McAllester-style refinement — both are **single-state** systems. de Kleer's ATMS is a different architecture entirely, and nothing here references it.

The prompt's three node kinds (≈lines 31–34) are all TMS vocabulary:

1. Base premises (depth-0, no justifications)
2. Derived conclusions "justified by antecedents via **SL (support-list) rules**"
3. **Outlist-gated** conclusions — IN unless an "unless" node is IN (the GATE format at ≈line 84: `- Unless: <...IDs that must be OUT>`)

`_get_depth` (≈line 113) confirms the data model: derived nodes carry a `justifications` list plus a `supporting_justification` index (≈line 125) — "which justification *currently* supports this node." A supporting-justification pointer is a hallmark of single-state TMS; ATMS has no such notion because nodes hold labels across all contexts simultaneously.

## 3. Concept-by-concept against ATMS

**Assumption sets — absent.** The nearest analog is depth-0 premises (≈line 31) and the scope beliefs minted by `api.defeat_with_scope` (see `tests/test_defeat_with_scope.py:test_scope_beliefs_are_premises`, ≈line 40 — scope nodes have `truth_value == "IN"` and empty `justifications`). But nothing flags nodes as "assumptions," and no code enumerates subsets of premises — which is what an environment is.

**Environments / labels — absent.** No node carries a set of supporting premise-combinations. The only "Label" in the codebase is a prompt field: `- Label: <brief justification rationale>` in the DERIVE (≈line 77) and GATE (≈line 86) output formats. It's free text the LLM writes to justify a *proposed derivation* — a human/LLM annotation that is parsed and never propagated anywhere. An ATMS label is the opposite: a machine-maintained set of environments computed by unioning antecedent labels through justifications.

**Label propagation — absent.** The only propagation is the truth-value cascade: "When a base premise is retracted, all derived conclusions that depend on it cascade OUT automatically" (≈lines 36–37). `test_cascade_through_scope_defeat` and `test_challenge_scope_restores_target` verify this behaviorally: retracting a scope belief flips the defeater OUT and the target back IN. That's belief *revision*, not environment-set algebra.

**Nogoods — present, but different semantics.** This is the subtle trap. `reasons/contradictions.py` is entirely about producing nogoods: `detect_contradictions` (≈line 131) shuffles IN beliefs into batches of 50 (`CONTRADICTION_BATCH_SIZE`, ≈line 12), asks an LLM for "sets of beliefs that cannot all be true simultaneously" (≈lines 16–17), and `parse_contradiction_response` (≈line 69) extracts `### NOGOOD` blocks into `{id, claims, analysis, severity}` dicts. `detect_contradictions_semantic` (≈line 205) is a clustering variant of the same idea.

But compare: an ATMS nogood is an *inconsistent assumption environment* — an internal artifact that prunes environments from every node's label. A nogood here is a record about *currently-held beliefs*: content-addressed by sorted node IDs (`add_nogood(["b", "a"])` → `"nogood-a-b"`, duplicates get `-2`; `tests/test_nogood_id.py:test_id_from_sorted_nodes`, ≈line 25), persisted with `discovered` and `resolution` fields (see the JSON shape in `test_import_preserves_old_format_ids`, ≈line 76). A `resolution` field means nogods are **audit findings with a human workflow** — nothing in the observed code consults them during status computation.

## 4. The defeater machinery reinforces the conclusion

`api.defeat_with_scope` (per `tests/test_defeat_with_scope.py`) is the system's non-monotonicity mechanism: it mints scope-belief premises ("p1 establishes X, does not establish Y") plus a derived **defeater** node SL-justified by them (`test_defeater_is_derived`: `j["type"] == "SL"`, `j["antecedents"] == result["scope_belief_ids"]`), which knocks out a specific justification index of a target. Justification-level defeaters are Doyle's mechanism for handling contradictions in a single state. The ATMS answer to the same problem — keep both claims true in different contexts — is structurally absent.

## 5. What the evidence doesn't cover

The core engine was never read. If any assumption/label machinery exists, it would live in `reasons/network.py` (`Network`, `add_nogood`), `reasons/api.py` (the truth-maintenance loop, `defeat_with_scope` implementation, `write_contradiction_plan`), the `Nogood` class definition, or `reasons/storage.py` (schema-level check). Nothing in the four files read references or requires such machinery, and the derive prompt's own architecture summary describes a single-state RMS — but to make the negative claim airtight, re-run the greps with a verified scope (e.g., `rg -i 'assumption|environment|label' reasons/`) and read the engine.

---

## Topics to Explore

- [file] `reasons/network.py` — Core `Network` class (`add_node`, `add_nogood`, `nogoods`); the place where IN/OUT status is computed, and the definitive spot to confirm no label/environment structures exist in the engine.
- [function] `reasons/api.py:defeat_with_scope` — Implementation behind tests/test_defeat_with_scope.py; shows how scope premises, defeaters, and retraction cascades are actually wired.
- [function] `reasons/api.py:write_contradiction_plan` — Determines the fate of LLM-detected nogoods; whether they stay pure audit records or feed back into inference.
- [file] `reasons/storage.py` — SQLite persistence layer; schema inspection would expose any hidden environment/label columns on nodes or nogoods.
- [general] `tms-vs-atms-design-choices` — Compare Doyle's TMS/RMS (SL justifications, single belief state, defeaters) with de Kleer's ATMS (assumption environments, labels) to understand why this codebase chose cascades over contexts.

## Beliefs

- `system-maintains-single-belief-state` — Every node carries a single `truth_value` of "IN" or "OUT"; the system evaluates one global belief state, never multiple assumption contexts.
- `nogoods-are-llm-detected-contradiction-records` — `detect_contradictions` in reasons/contradictions.py produces nogoods by asking an LLM to find sets of IN beliefs that cannot all be true; they are audit records with `discovered`/`resolution` fields, not ATMS environment inconsistencies.
- `nogood-ids-derive-from-sorted-node-ids` — `add_nogood(["b", "a"])` yields ID "nogood-a-b"; duplicates get a "-2" suffix; content-based IDs survive save/load and both JSON and beliefs-markdown import.
- `derive-prompt-label-is-free-text-rationale` — The "- Label:" field in reasons/derive.py's DERIVE and GATE output formats is a brief justification rationale written by the LLM, not a propagated data structure.
- `defeat-with-scope-builds-premise-plus-defeater` — `api.defeat_with_scope` mints IN premise scope beliefs plus an SL-justified defeater node; retracting a scope belief cascades the defeater OUT and restores the defeated target.
