---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_derive.py (ede27de2)

## Step 1: Relevance Check

The diff is **relevant**. The added test `test_validate_proposals_min_antecedents` appears in the current `tests/test_derive.py` (line 300) with identical content, and the fixture updates in `test_derive_no_report_flag`/`test_derive_exhaust_report_has_rounds` are preserved. More importantly, the observations confirm the corresponding implementation change is live in `reasons/derive.py`:

```python
if len(p["antecedents"]) < 2:
    skipped.append((p, "derived beliefs require at least 2 antecedents"))
    continue
```

Both callers in `reasons/cli.py` (`_derive_one_round` at line 1606 and `cmd_accept` at line 1807) still route through `validate_proposals`, so the effect of this commit persists.

## Step 2: Beliefs

### Explanation

The commit closes the gap between prompt-level guidance and code-level enforcement. Previously the DERIVE_PROMPT instructed the LLM that "Each proposed conclusion must have at least 2 antecedents," but a malformed or sloppy LLM response could still yield a single-antecedent node that would sail through `validate_proposals` and land in the database. The fix adds an explicit `len(p["antecedents"]) < 2` guard.

Notably, the guard is placed **after** the missing-node and duplicate-ID checks but **before** `find_similar_out`. This ordering matters: a proposal with a single antecedent that references a nonexistent node will be reported as "missing nodes" (not "at least 2 antecedents"), and existing IDs short-circuit first. The test `test_validate_proposals_missing_antecedent` still passes because its "good" case already has 2 antecedents.

Also worth noting: the check is applied unconditionally, so it fires for **GATE** proposals too — even though the prompt implies the min-2 rule is for "conclusions." `test_apply_proposals_with_gate` shows a GATE with only one antecedent (`["fact-a"]`), but that test calls `apply_proposals` directly, bypassing `validate_proposals`. If such a GATE went through `cmd_accept`, it would now be rejected. The commit's new test only exercises `kind == "derive"`.

Finally, the test file changes reveal a coverage constraint: existing integration tests that mocked single-antecedent proposals (`test_derive_no_report_flag`, `test_derive_exhaust_report_has_rounds`) had to be bumped to two antecedents to keep passing — surfacing a hidden dependency on the validation rule that was previously enforced only by prompt discipline.

## Beliefs

- `derived-beliefs-require-two-antecedents` — `validate_proposals` skips any proposal whose `antecedents` list has fewer than 2 entries with the message `"derived beliefs require at least 2 antecedents"`, regardless of `kind`.
- `min-antecedents-check-runs-after-existence-checks` — The min-2 guard is evaluated after missing-node and duplicate-ID checks but before `find_similar_out`, so its skip reason only surfaces for proposals whose antecedents all exist and whose ID is new.
- `min-antecedent-rule-enforced-in-code-not-only-prompt` — The DERIVE_PROMPT's "at least 2 antecedents" rule is now backed by a code guard, closing a path where LLM-malformed single-antecedent proposals could previously reach the database.
- `accept-and-derive-share-min-antecedent-enforcement` — Both `reason accept` (via `cmd_accept`) and `reason derive` (via `_derive_one_round`) call the same `validate_proposals`, so the min-2 rule applies to manually accepted proposal files as well as auto-derived ones.
- `gate-proposals-subject-to-min-antecedent-rule` — Because the check does not branch on `p["kind"]`, GATE proposals with a single antecedent are also rejected when routed through `validate_proposals`, even though the prompt only describes the rule for "conclusions."

## Belief Maintenance Signals

- A prior belief along the lines of "`validate_proposals` only checks antecedent existence, duplicate IDs, and similarity to retracted beliefs" is now outdated — a fourth check (minimum antecedent count) has been added at that layer.
- Any belief asserting "the LLM prompt is the sole enforcement point for the min-2-antecedents rule" is invalidated by this commit.
- Beliefs describing test fixtures that model derived nodes with only one antecedent (e.g., the old `test_derive_no_report_flag` / `test_derive_exhaust_report_has_rounds` payloads) are outdated — those fixtures now supply `["fact-a", "fact-b"]` to satisfy validation.
- A belief about `apply_proposals` accepting single-antecedent GATE proposals may still hold (via direct calls), but any belief implying that path also passes `validate_proposals` should be revised — the two functions now diverge on this rule.
