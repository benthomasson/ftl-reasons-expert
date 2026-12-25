---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Track how `scope_findings` (plural, per-antecedent) and `defeat_reason_type` (singular) interact across multiple beliefs — that is the most likely candidate for the "multi-failure → one label" behavior the title describes.

# How `scope_findings` (plural) collapses into `defeat_reason_type` (singular)

## The two data shapes

**`scope_findings`** is a list of dicts — one entry *per antecedent* of the justification being defeated. Its schema is documented in two places: the review prompt schema (`reasons/review.py:62`, with the field initialized at `review.py:45`) and the `defeat_with_scope` docstring (`reasons/api.py:1506`): keys `antecedent`, `establishes`, `does_not_establish`. The canonical example is `tests/test_defeat_with_scope.py:22`:

```python
scope_findings=[
    {"antecedent": "premise-a", "establishes": "safety",
     "does_not_establish": "traceability"},
    {"antecedent": "premise-b", "establishes": "correctness",
     "does_not_establish": "traceability"},
]
```

**`defeat_reason_type`** is a single string — one of seven `DEFEAT_REASON_TYPES` (per `TestDefeatReasonTypes.test_all_types_valid`; three observed in tests: `unsupported-conjunct`, `over-generalizes`, `scope-mismatch`). It lives on the *defeater node's metadata* (`reasons/api.py:1582–1583`).

> Note: the initial lookup for `classify_defeaters` found zero definitions. The actual symbols are `classify_defeat_reason` (in `reasons/review.py`, one defeater at a time) and `classify_defeat_reason_types` (`reasons/api.py:1724`, the batch driver).

## The fan-in point: `defeat_with_scope` (`reasons/api.py:1489`)

Both shapes are parameters of the *same function*, and their plural/singular asymmetry is the entire mechanism:

- `scope_findings: list[dict]` (line 1489) — validated non-empty (1544–1545), then iterated `for sf in scope_findings:` (1550). Each iteration creates one IN premise (a "scope belief") carrying `scope_of` and `for_defeater` metadata (`test_scope_beliefs_are_premises`).
- `defeat_reason_type: str = ""` (line 1493) — consumed exactly **once**, after the loop, written to the single defeater node (1582–1583), and only if truthy.

So N findings → N scope belief nodes → **1 defeater node → 1 label**. `test_defeat_with_scope_basic` confirms the counts (two findings → `len(result["scope_belief_ids"]) == 2`), and `test_defeater_is_derived` shows the defeater's single SL justification conjoins all of them: `j["antecedents"] == result["scope_belief_ids"]`. The `scope_findings` schema has **no per-finding reason field** — only `antecedent`/`establishes`/`does_not_establish` — so per-antecedent failure modes are structurally unrepresentable.

## Two paths produce the single label

**Path A — author/reviewer-supplied.** The review schema (`reasons/review.py:60–70`) instructs the LLM reviewer that when a belief is invalid it must populate `scope_findings` (per-antecedent detail) *and also* set `defeat_reason_type` (one classification per reviewed item). The CLI reads a JSON file holding both (`reasons/cli.py:242`, help text at 3482: "JSON file with scope_findings and missing_property"), resolves the label as `reason_type = args.reason_type or data.get("defeat_reason_type", "")` (`cli.py:252`), and passes list + scalar together into the API (`cli.py:258–262`). The review-apply loop does the same per item: `r["id"], 0, scope_findings, missing_property` positionally, `defeat_reason_type=reason_type` as kwarg (`cli.py:2824–2839` — note there appear to be **two** call sites, 2832 and 2839, whose distinction isn't visible in the grep output).

**Path B — post-hoc LLM classification.** `classify_defeat_reason_types` (`reasons/api.py:1724`) walks defeater nodes lacking a label (line 1757 skips any with a truthy `defeat_reason_type` — confirmed by `test_skips_already_classified`) and sends each to `classify_defeat_reason(defeater_text, defeated_text, model, timeout)`. Critically, the classifier's inputs are **just two node texts** (`tests/test_classify_defeaters.py:12–19`). The per-antecedent findings live on separate scope-belief nodes and are never passed in — so even the automated path can only emit an aggregate-level label.

## Why this is the "multi-failure → one label" behavior

Walk the basic test: a belief with `sl="premise-a,premise-b"` where *both* antecedents fail to establish `traceability`. Two distinct per-antecedent failures collapse into 1 `missing_property`, 1 defeater, 1 label. The vocabulary itself is aggregate-level — `unsupported-conjunct` describes a failure of the *conjunction*, not of any individual antecedent. If p1's failure were a scope mismatch and p2's an over-generalization, the schema has nowhere to say so; the author or LLM must pick one of seven labels for the whole defeater.

Two properties make the collapse sticky and visible downstream:

1. **First label wins.** `classify_defeat_reason_types` skips truthy labels (`api.py:1757`), so a coarse initial label is never refined without manually clearing metadata.
2. **Consumers render one label per defeater.** `reasons/export_markdown.py:88` and `reasons/build_wiki.py:204` read `metadata.get("defeat_reason_type", "")` off the defeater node; the CLI prints `{c['id']}: {c['defeat_reason_type']}` (`cli.py:343`). Every export inherits the collapsed taxonomy.

## The granularity mismatch with challenge semantics

The system's *defeasibility* is per-antecedent, but its *explanation taxonomy* is per-defeater — and they don't line up:

- The defeater's SL justification conjoins all scope beliefs (`test_defeater_is_derived`).
- Retracting **any one** scope belief makes the defeater OUT and restores the target to IN (`test_challenge_scope_restores_target`: two findings; retract `scope_belief_ids[0]`; target returns to IN even though premise-b's failure claim still stands).

So each per-antecedent finding is independently challengeable and independently fatal to the defeat, yet the single `defeat_reason_type` cannot tell you *which* conjunct was weak, or that conjuncts failed for different reasons. After a challenge, the now-OUT defeater still carries a label describing the former aggregate.

Two related conventions worth knowing: the older `defeat_justification` (`reasons/api.py:1400`) has the identical singular pattern (`meta["defeat_reason_type"]` written only if truthy, 1455–1456), so one-label-per-defeater predates scope beliefs — `defeat_with_scope` added per-antecedent *premises* but not per-antecedent *labels*. And `defeater_type` (mechanism/provenance, e.g. `migrated-retraction` in `tests/test_migrate_defeaters.py`) is a **separate** metadata key from `defeat_reason_type`; the batch classifier filters on the former and writes the latter.

## What the observations don't show

- The full body of `defeat_with_scope` (only grep fragments of api.py:1489–1615) — e.g., defeater text construction, and whether any per-finding data is copied onto scope beliefs beyond the three documented keys.
- The full seven-member `DEFEAT_REASON_TYPES` list.
- The body of `classify_defeat_reason` in `reasons/review.py` (its prompt and extraction logic; tests show it prefers exact matches, extracts from prose, and returns `""` on unrecognized output or subprocess error).
- Which API functions `cli.py:2832` and `cli.py:2839` actually call in the review-apply loop.

## Topics to Explore

- [function] `reasons/api.py:defeat_with_scope` — Read the full body (lines 1489–1615) to confirm the scope-belief creation loop, defeater metadata assembly, and whether any per-finding detail beyond the three documented keys is preserved.
- [function] `reasons/api.py:classify_defeat_reason_types` — See how defeater candidates are selected (lines 1724–1757) and exactly which texts are sent to the LLM, confirming that scope findings are excluded from classification input.
- [file] `reasons/review.py` — Contains the review prompt schema (lines 45–70), item normalization (lines 207–209), `classify_defeat_reason`, and the full `DEFEAT_REASON_TYPES` list.
- [file] `reasons/cli.py` — The review-apply loop around lines 2820–2845, to disambiguate the two `defeat_reason_type=reason_type` call sites and trace the end-to-end review → defeat pipeline.
- [general] `per-antecedent-failure-labels` — Whether the schema could/should support a per-finding failure classification, given that challenge semantics are per-antecedent but labeling is per-defeater.

## Beliefs

- `defeat-with-scope-produces-n-scope-beliefs-and-one-defeater` — For N entries in `scope_findings`, `defeat_with_scope` creates N scope belief premises and exactly one defeater node whose SL justification lists all N scope belief IDs as antecedents.
- `defeat-reason-type-is-per-defeater-and-optional` — `defeat_reason_type` is a single string stored on the defeater node's metadata, written only when non-empty (`reasons/api.py:1582–1583`), and is absent from the per-finding `scope_findings` schema.
- `classify-defeat-reason-receives-only-two-texts` — `classify_defeat_reason` takes only defeater text and defeated text as classification input, so per-antecedent scope findings never reach the LLM classifier.
- `classify-defeat-reason-types-skips-labeled-defeaters` — `classify_defeat_reason_types` skips any defeater whose metadata already has a truthy `defeat_reason_type` (`reasons/api.py:1757`), making the first assigned label sticky.
- `retracting-one-scope-belief-defeats-the-defeater` — Because the defeater conjoins all scope beliefs, retracting any single scope belief makes the defeater OUT and restores the original target belief to IN, while the stale aggregate label remains on the defeater.
