---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Distinguishes `propose_update.py`’s `failure_mode`/`FAILURE_MODES` from `review.py`’s `DEFEAT_REASON_TYPES`.

# `failure_mode` vs `defeat_reason_type`: Two Taxonomies for Two Different Kinds of Failure

The short version: **`FAILURE_MODES` classifies what's wrong with a belief's *content*; `DEFEAT_REASON_TYPES` classifies what's wrong with a belief's *argument*.** They live in different pipelines, are validated differently, and persist in different places — despite a couple of deceptively similar labels.

## `FAILURE_MODES` — the proposal pipeline (`propose_update.py`)

Defined at `reasons/propose_update.py:15` as a **set** of six values:

```python
FAILURE_MODES = {
    "smuggled-premise", "unsupported-superlative", "false-causal-link",
    "domain-conflation", "contradicted-by-source", "stale",
}
```

This module audits beliefs (premises and derived alike) *alongside their source material and dependents*, and emits update/retract **proposals**. The `failure_mode` field answers: *how does this belief fail against its evidence or on its own merits?* Note that several values are inherently **external/claim-level**: `stale` and `contradicted-by-source` are about the belief vs. its source; `smuggled-premise` and `unsupported-superlative` are flaws baked into the claim text itself.

The prompt anchors the taxonomy ("Use the failure_mode and basis taxonomies exactly as defined above", line 85), and `parse_update_proposals` enforces it strictly at lines 187–189: any value not in `FAILURE_MODES` is **silently coerced to `""`**. Downstream display falls back to `"unknown"` (lines 222, 259).

From there it flows into the wider system as a **column on the proposals table** (`reasons/api.py:6077`, `6162` — the INSERT column lists include `failure_mode`) and is accepted as a parameter by MCP tools (`reasons/mcp_server.py:318–410`). Incidentally, the MCP docstring examples (`"outdated"`, `"incorrect"`, line 328) aren't in the taxonomy at all — a hint that the whitelist is only enforced on the LLM-parse path, not on direct API/MCP calls (worth verifying in `api.py`).

## `DEFEAT_REASON_TYPES` — the review/defeater pipeline (`review.py`)

Defined at `reasons/review.py:85` as a **list** of seven values:

```python
DEFEAT_REASON_TYPES = [
    "unsupported-conjunct", "over-generalizes", "false-causal-claim",
    "internal-contradiction", "circular-reasoning", "missing-bridge",
    "scope-mismatch",
]
```

This module audits **derived** beliefs — ones with justifications — and asks whether the *inference* from antecedents to conclusion is sound. When the verdict is `valid: false`, `defeat_reason_type` explains the **logical** defect: every value is inherently relational between conclusion and antecedents (e.g., `scope-mismatch` = antecedents cover narrower ground than the conclusion claims; `circular-reasoning` = antecedent presupposes the conclusion). You literally cannot apply these to a premise with no justification.

There are **two production paths** for this field:

1. **Inline during review** — the `REVIEW_PROMPT` asks the model to set it when `valid` is false. Notably, `parse_review_response` passes it through *unvalidated* (`review.py:209` — `item.get("defeat_reason_type", "")`). Grep confirms `DEFEAT_REASON_TYPES` is only referenced at lines 85, 118, 130, 132 — i.e., the definition, docstring, and `classify_defeat_reason`. There's no membership check in the parse path.
2. **Retroactively via `classify_defeat_reason`** (`review.py:115`) — a dedicated second-pass classifier with its own prompt, driven by `api.py:1724`'s `classify_defeat_reason_types` for defeaters missing the metadata (skip-if-present at `api.py:1757`, written back via `set_metadata` at `api.py:1787`). Matching here is **fuzzy**: exact match (line 130), then a substring sweep in list order (line 132), then `""` — leniency that makes sense because it parses free-form text, not JSON.

It persists as **node metadata** under the key `"defeat_reason_type"` (`api.py:1456`, `1583`, `1787`), consumed by `export_markdown.py:88`, `build_wiki.py:204`, and the CLI (`cli.py:210–271`). The test suite pins its shape: `assert len(DEFEAT_REASON_TYPES) == 7` (`tests/test_classify_defeaters.py:160`).

## Side by side

| Dimension | `FAILURE_MODES` / `failure_mode` | `DEFEAT_REASON_TYPES` / `defeat_reason_type` |
|---|---|---|
| Defined | `propose_update.py:15` | `review.py:85` |
| Structure / size | set, 6 values | list, 7 values (count test-asserted) |
| Subject of failure | belief **content** vs. sources/world | **inference** from antecedents to conclusion |
| Pipeline role | annotates an update/retract **proposal** | annotates a **defeat verdict** / defeater |
| Produced by | LLM in the propose-update pass | review pass (unvalidated) *or* `classify_defeat_reason` (validated, fuzzy) |
| Invalid handling | silently blanked at parse (188–189) | `""` only from the classifier; review-pass values pass through as-is |
| Persistence | proposals table **column** (`api.py:6077`, `6162`) | node **metadata** key (`api.py:1456`, `1583`, `1787`) |
| Consumers | MCP tools, proposal markdown (222, 259) | markdown export, wiki build, CLI |

## The naming trap

Two near-collisions make cross-contamination easy:

- **`false-causal-link`** (FAILURE_MODES) vs. **`false-causal-claim`** (DEFEAT_REASON_TYPES) — nearly the same idea, different registries. If the review taxonomy leaks into a proposal, `parse_update_proposals` blanks it with no error — silent data loss.
- **`contradicted-by-source`** (external: belief vs. source) vs. **`internal-contradiction`** (internal: conclusion vs. its own antecedents) — the external/internal distinction *is* the taxonomy boundary.

A useful litmus test: if the failure is about the claim versus its evidence, it's a `failure_mode`; if it only makes sense as a relationship between antecedents and conclusion, it's a `defeat_reason_type`. Also note `propose_update.py` has a third, orthogonal taxonomy — `BASES` (`source-divergence`, `detected-contradiction`, `prior-knowledge`) — which describes *why the proposal was made*, not what's wrong.

## Gaps in the observations

- `api.py` bodies weren't read (grep only) — so the proposal approval/application flow and defeater-node creation are inferred from signatures and column lists.
- `propose_update.py` past line 200 (`propose_updates`, `format_proposals_file`) and `review.py` past line 200 (`review_beliefs`) are unseen; the claim that `parse_review_response` doesn't validate is an inference from grep coverage, not a full read.
- `tests/test_classify_defeaters.py` content beyond two lines is unknown.

## Topics to Explore

- [function] `reasons/api.py:classify_defeat_reason_types` — The retroactive classification loop: which defeaters qualify, the skip-if-present guard at line 1757, and the `set_metadata` write-back at line 1787.
- [file] `reasons/api.py` — Where both taxonomies land in the data model: `failure_mode` as a proposals-table column (lines ~6036–6197) vs. `defeat_reason_type` as defeater/node metadata (lines ~1400–1615); also confirms whether direct API calls validate the taxonomy.
- [file] `tests/test_classify_defeaters.py` — Test cases for `classify_defeat_reason`'s exact-then-substring matching and the `len == 7` invariant; the best spec of what LLM output formats are accepted.
- [file] `reasons/export_markdown.py` — How `defeat_reason_type` is rendered for defeater nodes (line 88), to compare against how proposals display `failure_mode` (`propose_update.py:222`).
- [general] `proposal-vs-defeater-lifecycle` — How update/retract proposals (with `proposer`/`status` columns at `api.py:6162`) flow through approval, versus how defeaters directly affect truth values in the TMS.

## Beliefs

- `failure-mode-classifies-content-defects` — The six `FAILURE_MODES` values (`propose_update.py:15`) classify defects in a belief's content relative to its sources, while the seven `DEFEAT_REASON_TYPES` values (`review.py:85`) classify logical defects in the inference from antecedents to conclusion.
- `parse-update-proposals-blanks-unknown-failure-modes` — `parse_update_proposals` silently replaces any `failure_mode` not in `FAILURE_MODES` with the empty string (`propose_update.py:187–189`), so cross-taxonomy values like `false-causal-claim` are dropped without error.
- `classify-defeat-reason-fuzzy-matches` — `classify_defeat_reason` (`review.py:115`) returns an exact `DEFEAT_REASON_TYPES` match, else the first entry in list order found as a substring of the response, else `""`.
- `failure-mode-maps-to-proposal-column` — `failure_mode` persists as a column in the proposals table (`api.py:6077`, `6162`), whereas `defeat_reason_type` persists as node metadata under the key `"defeat_reason_type"` (`api.py:1456`, `1583`, `1787`).
- `parse-review-response-skips-defeat-reason-validation` — `parse_review_response` passes `defeat_reason_type` through with only a default of `""` (`review.py:209`); membership checking against `DEFEAT_REASON_TYPES` exists only inside `classify_defeat_reason` (`review.py:130–132`).
