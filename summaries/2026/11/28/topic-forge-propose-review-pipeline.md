---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: How `.forge/proposed-entries.json` is produced by `propose_update.py` and consumed by `review*.py`; this is the seam for agent-driven belief mutation.

# How `.forge/proposed-entries.json` and `propose_update.py` Actually Interact (Spoiler: They Don't)

## The premise is contradicted by the observations

The question asks how `.forge/proposed-entries.json` is produced by `propose_update.py` and consumed by `review*.py`. Based on the observations, **this seam does not exist in the current codebase**:

1. **Grep is empty.** The observation `grep_proposed_entries_refs` searched for `proposed-entries|proposed_entries` and returned **`total_count: 0`** — no file in the repo references that path.
2. **Shapes don't match.** `.forge/proposed-entries.json` (lines 1–20) is a flat map of *markdown entry paths* → *16-char hex hashes*:
   ```json
   { "entries/2026/04/23/reasons_lib-api.md": "be57ef94e9958794", ... }
   ```
   That is a **content-hash manifest**, not a list of belief-update proposals.
3. **`propose_update.py` produces a different shape entirely.** Its `parse_update_proposals` (lines ~135–200) emits records like:
   ```python
   {"id", "action", "proposed_text", "failure_mode", "basis", "evidence", "comment"}
   ```
   Validated against `FAILURE_MODES` and `BASES`. Nothing in that module writes a path→hash map, and nothing writes to `.forge/`.

So the honest answer is: **`proposed-entries.json` is not the seam for `propose_update.py`.** It is almost certainly a `.forge`-managed cache of entry file hashes (for staleness / incremental processing), separate from the TMS belief-mutation path.

---

## What `propose_update.py` actually does (the real belief-mutation seam)

`reasons/propose_update.py` is the seam for **agent-driven belief mutation**. The flow is:

1. **Input selection** — the main `propose_updates(...)` entrypoint (lines beyond 200, truncated in the observation) selects `belief_ids` and batches them at `PROPOSE_UPDATE_BATCH_SIZE = 10` (line 13).
2. **Formatting** — `format_belief_for_update(node_id, nodes)` (lines ~83–168) renders for each belief:
   - `Text`, `Status` (`truth_value`), `Source`, `Source URL`
   - `metadata.stale_reason` if present (`Stale reason: ...`)
   - `Justifications` with `Antecedents` (inlined belief text), `Unless (must be OUT)` outlist entries, and `Label`
   - `Dependents (N)` — so the LLM can see cascade impact
   - If `justifications` is empty → `"Type: premise (no justifications)"`
3. **LLM call** — `PROPOSE_UPDATE_PROMPT` (lines ~25–81) enforces the two taxonomies:
   - `FAILURE_MODES` (line 15): `smuggled-premise`, `unsupported-superlative`, `false-causal-link`, `domain-conflation`, `contradicted-by-source`, `stale`
   - `BASES` (line 23): `source-divergence`, `detected-contradiction`, `prior-knowledge`
   - Action vocabulary: `"update"` or `"retract"` (null `proposed_text` for retract).
4. **Parsing** — `parse_update_proposals(response)` (lines ~172–200+) wraps `json.JSONDecoder.raw_decode` at each `'['` index so that prose/fences around the array don't break parsing (this mirrors `parse_review_response` and `parse_justification_review`).
5. **Validation invariant** — every returned item is filtered:
   - Unknown `action` → coerced to `"update"`
   - Unknown `failure_mode` → coerced to `""`
   - Unknown `basis` → coerced to `"prior-knowledge"`
6. **Output emission** — `format_proposal_markdown` and `format_proposals_file` are imported by the tests (`tests/test_propose_update.py`, lines 1–14), so the proposals are rendered to a file — but the observation does not show the file path, and the grep confirms it is not `.forge/proposed-entries.json`.

The seam is **LLM → validated structured proposal → proposal file → (downstream reviewer / apply step)**. That downstream apply step is where actual mutation of the TMS would happen, and it lives outside the observed code.

---

## What `review*.py` actually does (three independent reviewers, not consumers of that file)

Each `review*` module has its own input contract and output shape — none of them read a proposals file:

| Module | Input | Output shape |
|---|---|---|
| `reasons/review.py` — `review_beliefs(...)` (truncated past line 200) | derived beliefs + antecedent texts (via `format_belief_for_review`, lines 128–164) | `{id, valid, sufficient, necessary, unnecessary_antecedents, comment, scope_findings, missing_property, defeat_reason_type}` |
| `reasons/review_justifications.py` — `review_justifications(...)` (lines 108–165) | IN-nodes with SL justifications having ≥ `min_antecedents` (default 2) | `{id, classification, required_antecedents, independent_antecedents, comment}` — classification ∈ `{ALL, ANY, MIXED}` |
| `reasons/review_premises.py` — `review_premises(...)` (lines 121–185) | premises + `source_contents` keyed by node `source` | `{id, accurate, well_scoped, error_type, comment}` — `error_type` ∈ `{misread_source, overgeneralized, fabricated, unsupported, null}` |

These are **downstream audits of already-IN beliefs** (or of the derivations that put them IN), not consumers of the proposal file. `review_justifications.py` even imports `format_belief_for_review` from `review.py` (line 9), showing that the shared helper — not the proposals file — is the actual coupling between review modules.

Note in particular:
- `review.py` produces `defeat_reason_type` in `DEFEAT_REASON_TYPES` (lines 32–40) — a *defeater* classification suite. That vocab does **not** overlap with `propose_update.FAILURE_MODES`; the two taxonomies are deliberately disjoint (mutation reasons vs. logical-failure reasons).
- `review_premises.py` batches by **source** (lines 125–132) so all premises from the same document go to the same batch. There is no equivalent grouping logic in `propose_update.py`.

---

## What `.forge/proposed-entries.json` appears to be

Given the shape (path → 16-hex-char digest), the most likely role is a **`forge`-managed manifest of entry markdown files keyed by content hash**, used to detect which `entries/YYYY/MM/DD/*.md` files are new or changed since the last forge run (incremental build / staleness detection). Nothing in the observed `reasons/` package writes or reads it.

The naming `proposed-entries.json` suggests it lists "entries staged for inclusion in the next forge run" — which would explain the hash payload (a cheap way to compare against on-disk entries without reading every file). But this is inference, not confirmed by the observations.

---

## What is missing to fully answer the intended question

To actually trace the mutation seam end-to-end, we would need observations of:

1. **`reasons/propose_update.py:propose_updates`** (main function, past line 200) — to see the output path and any `format_proposals_file` implementation.
2. **`reasons/propose_update.py:format_proposals_file` and `format_proposal_markdown`** — to see the actual on-disk format (JSON? Markdown? Where?).
3. **The forge side**: any code under `.forge/` or a `forge` CLI that writes/reads `proposed-entries.json`.
4. **`reasons/cli.py:propose-update`** and `reasons/cli.py:review*` — to confirm the CLI doesn't wire proposals → `.forge/proposed-entries.json`.
5. **`reasons/review.py:review_beliefs`** (main function, past line 200) — to confirm what the defeated-belief output looks like and whether it's ever written to a manifest.

**Verdict:** there is no observable code path in `reasons/propose_update.py` or any `review*.py` that touches `.forge/proposed-entries.json`. If such a path exists, it lives in an unobserved forge module. The `grep` returning zero should be treated as the strongest single piece of evidence here.

---

## Topics to Explore

- [function] `reasons/propose_update.py:propose_updates` — Main entrypoint past line 200; determines where proposals are actually written, and whether `.forge/` is involved
- [function] `reasons/propose_update.py:format_proposals_file` — Called by tests alongside `format_proposal_markdown`; defines the on-disk proposal format
- [general] `forge-manifest-writer` — Search the repo (not just `reasons/`) for code that writes `.forge/proposed-entries.json`; the true producer lives there, not in `propose_update.py`
- [function] `reasons/review.py:review_beliefs` — Truncated past line 200; see how defeater verdicts are routed back into the TMS (the likely mutation-apply step)
- [file] `reasons/cli.py` — CLI wiring for `propose-update` / `review-*`; the missing link between proposal emission and any forge-side consumption

## Beliefs

- `parse-update-proposals-defaults-unknown-failure-mode-to-empty-string` — `parse_update_proposals` coerces any `failure_mode` not in `FAILURE_MODES` to `""`, so a malformed proposal silently loses its classification rather than being rejected.
- `parse-update-proposals-defaults-unknown-basis-to-prior-knowledge` — `parse_update_proposals` coerces any `basis` not in `BASES` to `"prior-knowledge"`, meaning unparsed basis values become the lowest-scrutiny (prior-knowledge) category.
- `proposed-entries-json-has-path-to-hash-shape` — `.forge/proposed-entries.json` is a flat `{markdown_entry_path: 16-hex-hash}` map, structurally incompatible with the `{id, action, proposed_text, ...}` records emitted by `propose_update.py`.
- `propose-update-output-not-referenced-by-grep` — A repository-wide grep for `proposed-entries` and `proposed_entries` returns zero matches, confirming that no module in `reasons/` reads or writes `.forge/proposed-entries.json`.
- `review-justifications-imports-format-belief-for-review-from-review-module` — `review_justifications.py` imports `format_belief_for_review` from `review.py`, making the review modules structurally coupled through that helper rather than through any shared proposals file.
- `failure-modes-and-defeat-reason-types-are-disjoint-taxonomies` — `FAILURE_MODES` in `propose_update.py` (`smuggled-premise`, `stale`, etc.) and `DEFEAT_REASON_TYPES` in `review.py` (`unsupported-conjunct`, `scope-mismatch`, etc.) share no entries, so a proposal's reason and a defeater's reason are never the same identifier.
- `parse-functions-use-raw-decode-at-each-bracket-index` — All three review parsers and `parse_update_proposals` share the same recovery strategy: iterate over `'['` indices calling `json.JSONDecoder.raw_decode`, so surrounding prose or fences cannot swallow the array.
