---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: reasons/derive.py (ede27de2)

## Step 1: Relevance Check

The diff is **still relevant**. Evidence from the observations:

- `validate_proposals` still exists at `reasons/derive.py:622` and still has the same signature `(proposals, nodes)` returning `(valid, skipped)`.
- The new test `test_validate_proposals_min_antecedents` (tests/test_derive.py:300) is present and asserts the exact behavior introduced here: a single-antecedent proposal is skipped and the reason string contains `"at least 2 antecedents"` (line 315).
- Both production call sites from the diff (`_derive_one_round` at `reasons/cli.py:1606` and `cmd_accept` at `reasons/cli.py:1807`) are still live.

The changed logic is intact, so I'll proceed to extract beliefs.

## Explanation

The change closes a gap between intent and enforcement: the "≥2 antecedents" rule lived only in the LLM prompt (`DERIVE_PROMPT`, "Each proposed conclusion must have at least 2 antecedents"), so a model that ignored the instruction could still produce a single-antecedent derived belief that would pass validation and be written to the database. Moving the rule into `validate_proposals` makes it a code-level invariant enforced on every path that consumes proposals.

Notable mechanics:

- The new guard sits **after** the missing-node and already-exists checks and **before** the `find_similar_out` similarity check. So ordering of skip reasons is deterministic: missing nodes → duplicate ID → too few antecedents → similar-to-retracted.
- It is an unconditional `len(p["antecedents"]) < 2` check — it does not branch on `p["kind"]`, so it applies equally to `GATE` proposals (which pair a positive antecedent with `unless` nodes) as to plain `DERIVE` proposals.
- Because both the derive round loop and the `accept` CLI path funnel through `validate_proposals`, a single choke point now enforces the rule for both generated and hand-approved proposals.
- Rejected proposals flow into `skipped` and are surfaced as `SKIP <id>: <reason>` lines on stderr, so the rule is user-observable.

## Beliefs

- `validate-proposals-enforces-min-two-antecedents` — `validate_proposals` rejects any proposal whose `antecedents` list has fewer than 2 entries, appending it to `skipped` with the reason "derived beliefs require at least 2 antecedents" instead of adding it to `valid`.

- `min-antecedent-rule-is-code-enforced-not-prompt-only` — The ≥2-antecedents requirement is now an invariant of `validate_proposals`; `DERIVE_PROMPT` still restates it, but the prompt is no longer the sole enforcement mechanism.

- `validate-proposals-is-single-choke-point-for-proposal-approval` — Both the derive round (`_derive_one_round`) and manual `accept` (`cmd_accept`) call `validate_proposals`, so any validation rule added there applies to LLM-generated and hand-authored proposals alike.

- `validate-proposals-check-order-is-missing-then-duplicate-then-antecedent-count-then-similarity` — Within the loop, missing-node validation runs first, then the already-exists check, then the min-antecedents guard, then `find_similar_out`; the first failing check determines the skip reason reported to the user.

- `min-antecedent-check-applies-regardless-of-proposal-kind` — The guard is `len(p["antecedents"]) < 2` with no `kind` branch, so GATE proposals (one positive antecedent plus `unless` nodes) are also subject to the 2-antecedent minimum.

- `skipped-proposals-are-reported-with-reason-to-stderr` — Callers print each rejected proposal as `SKIP <id>: <reason>` to stderr, making the new rule visible in CLI output and testable via the `skipped` tuple list.

## Belief Maintenance Signals

No existing beliefs were retrievable (`No reasons.db found`), so nothing concrete can be cited. The kinds of beliefs that should be reviewed/retracted:

- Any belief asserting the form *"the ≥2-antecedents rule is enforced only by the LLM prompt"* — this is now false and should be superseded by `min-antecedent-rule-is-code-enforced-not-prompt-only`.
- Any belief describing `validate_proposals` as validating only (a) antecedent/unless existence and (b) ID uniqueness / retracted-similarity — a new structural-validity check is now part of its contract and the belief should be extended.
- Any belief about the `DERIVE_PROMPT` rule list being the authoritative specification of derivation constraints — it is now a soft prior, not the enforcement point.
