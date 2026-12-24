---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Re-check tests for retraction/supersede coverage; the provided grep found no matches in tests.

# Re-check: Retraction/Supersede Test Coverage

## Short answer

The re-check splits the original concern in two, and the grep results turn out to be **half wrong, half right for the wrong reason**:

1. **Retraction IS covered by tests.** `tests/test_propose_update.py` exercises the retract action in at least five tests within its first 300 lines. The greps reporting zero matches are contradicted by the file reads *in the same observation batch* — they are stale, mis-scoped, or broken, and should not be trusted.
2. **Supersede has no tests because it has no implementation.** The proposal schema is a closed two-value taxonomy (`"update"` | `"retract"`), hard-normalized in `parse_update_proposals`. No alternate naming exists anywhere in the codebase. This is a feature gap, not a test gap.

(Line references below are approximate — the reads start at line 0 and I'm counting from the returned content.)

## 1. The greps contradict the reads in the same batch

The batch contains its own falsification:

- `grep_retraction_in_source` claims **0 matches** for `[Rr]etract`, yet `reasons/propose_update.py` — read in the same batch — contains "retracting" in the prompt (~line 32), `"retract" (remove the belief)` (~line 41), `- For "retract" actions, set proposed_text to null.` (~line 84), and `if action not in ("update", "retract")` (~line 185).
- `verify_no_retract_supersede_matches_in_tests` claims **0 matches** for `[Rr]etract|[Ss]upersed` in tests, yet `tests/test_propose_update.py` contains lowercase `retract` in test names (`test_retract_proposal`), payloads (`"action": "retract"`), and assertions (`assert "reasons retract premise-a" in result`). Even the case-limited pattern `[Rr]etract` — which would miss all-caps `RETRACT` — must match these.

Two greps, two provably false zero-count results against files read in the same payload. Since the grep results carry **no file paths or scope metadata** (`matches: []`), we can't diagnose whether they hit a stale worktree, the wrong directory, or a failing tool. Either way: trust the reads, not the greps.

## 2. Actual retraction coverage in `tests/test_propose_update.py`

Within the visible 300 of 460 lines:

| Test | Location (approx.) | What it verifies |
|---|---|---|
| `TestParseUpdateProposals.test_retract_proposal` | ~lines 160–173 | A retract proposal with `proposed_text: None` parses to `action == "retract"` and `proposed_text is None` |
| `TestParseUpdateProposals.test_multiple_proposals` | ~lines 175–191 | Mixed batch: update for belief "a", retract for belief "b" |
| `TestParseUpdateProposals.test_invalid_action_defaults` | ~lines 217–224 | Unrecognized action `"invalid"` falls back to `"update"` — the normalization guarding the retract branch |
| `TestParseUpdateProposals.test_prose_around_json` | ~lines 226–237 | A retract proposal survives prose-wrapped LLM output |
| `TestFormatProposalMarkdown.test_retract_proposal` | ~lines 273–287 | Renders `## RETRACT: premise-a`, includes the `reasons retract premise-a` apply-command hint, and **omits** the "Proposed text" section |
| `TestFormatProposalMarkdown.test_with_cascade` | starts ~line 289, truncated at line 300 | Retract proposal with cascade dict (`{"retracted": [...], "restored": [...]}`) |

## 3. What the visible tests do *not* cover

Even granting the existing coverage, two gaps remain:

- **Everything tested is proposal-stage** (parsing LLM output, rendering markdown). Nothing shown *executes* a retraction — `format_proposal_markdown` only *predicts* cascade impact ("will go OUT" / "will go IN", ~lines 234–241). The emitted `reasons retract premise-a` hint implies a separate apply command whose tests, if any, are outside these observations entirely.
- **`propose_updates` and `format_proposals_file` are imported by the test file (~lines 7–13) but unverified here.** Their bodies live in the unread tail of the source (lines 250–332 of 332), and their tests, if any, live in the unread tail of the test file (lines 300–460). The test file imports `unittest.mock.patch`, suggesting mocked `invoke_model` tests exist below line 300.

## 4. Supersede: feature gap, not test gap

- The prompt defines exactly two actions (~line 41): `"update" (amend the text) or "retract" (remove the belief)`.
- `parse_update_proposals` hard-normalizes: any other action value becomes `"update"` (~lines 184–186). The LLM literally cannot express "supersede" through this path.
- `grep_alternate_naming_for_supersede` (`replaced_by|replaces|deprecat|obsolet|invalidat`) returned 0 — and unlike the retract greps, this result is *consistent* with the reads, so it's credible. Supersede semantics don't exist under any alias.
- `grep_defeat_coverage_in_tests` also returned 0: the project uses classic JTMS vocabulary (IN/OUT truth values, antecedents/outlists, nogoods) with "retract" as the removal term, not "defeat."

If supersede semantics are a requirement (e.g., a belief replaced by a corrected version with lineage preserved), that's a design gap in `reasons/propose_update.py` — there's no versioning and no `replaced_by` edge; an "update" proposal just renders current vs. proposed text side by side.

## 5. What the observations cannot answer

- Lines 250–332 of `reasons/propose_update.py`: the `else:` branch of the cascade rendering, `format_proposals_file`, `propose_updates`, and whatever produces the `{"retracted", "restored", "total_affected"}` cascade shape.
- Lines 300–460 of `tests/test_propose_update.py`: rest of `test_with_cascade` and any tests for the two unread functions.
- Grep scope metadata — without paths, the zero-match results can't be diagnosed.
- Whether an apply-stage module (the `reasons retract` command) exists and is tested.

---

## Topics to Explore

- [file] `tests/test_propose_update.py` — The unread tail (lines 300–460) holds the rest of `test_with_cascade` and likely the tests for `format_proposals_file` and `propose_updates`; confirm whether retraction coverage extends beyond proposal parsing/rendering.
- [function] `reasons/propose_update.py:propose_updates` — The batched LLM entry point (`PROPOSE_UPDATE_BATCH_SIZE = 10`) whose body sits in the unread lines 250–332; it's where proposals are generated and where the cascade-prediction dict originates.
- [general] `retraction-apply-pipeline` — `format_proposal_markdown` emits a `reasons retract premise-a` command hint, implying a separate apply stage that actually cascades nodes OUT/IN; locate it and check whether it has any test coverage at all.
- [general] `grep-tooling-discrepancy` — Two greps returned zero matches for terms provably present in files read in the same batch; re-run with explicit paths to determine whether the cause is stale results, wrong scope, or a tooling bug.
- [function] `reasons/propose_update.py:parse_update_proposals` — The `raw_decode` scanner plus normalization rules (unknown action → `"update"`, unknown failure_mode → `""`, unknown basis → `"prior-knowledge"`) that define the system's closed proposal taxonomy.

## Beliefs

- `retraction-tests-exist-despite-grep` — `tests/test_propose_update.py` exercises the retract action in at least five tests within its first 300 lines, so the grep reporting zero matches for `[Rr]etract` in tests is factually wrong.
- `action-taxonomy-closed-to-update-and-retract` — `parse_update_proposals` coerces any action not equal to `"update"` or `"retract"` to `"update"` (`reasons/propose_update.py`, ~line 185), making the proposal schema incapable of expressing supersede or any third action.
- `supersede-absent-under-all-aliases` — No source or test contains `replaced_by`, `replaces`, `deprecat`, `obsolet`, or `invalidat`, so supersede semantics do not exist under any naming; they are untested because they are unimplemented.
- `retract-markdown-renders-cascade-out-and-in` — For RETRACT proposals where `total_affected > 0`, `format_proposal_markdown` lists each dependent as "will go OUT" or "will go IN"; for UPDATE proposals the same cascade is labeled "need re-review".
- `retract-null-text-enforced-only-by-prompt` — The rule that retract proposals must have `proposed_text: null` exists only in the LLM prompt (~line 84); `parse_update_proposals` passes `proposed_text` through unvalidated, so a retract proposal carrying non-null text would parse successfully.
