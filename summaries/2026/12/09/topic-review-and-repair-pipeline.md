---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: `review*.py`, `repair*.py`, `propose_update.py`, `report_*.py` form a secondary layer above the core; understand how belief revision/curation is orchestrated.

# Secondary Layer: Belief Revision & Curation

The modules you listed sit **above** the TMS core and add *semantic* curation on top of *structural* maintenance. The core (via `api`, `export_network`, justifications with IN/OUT propagation) guarantees that justifications are well-formed and truth values propagate. These modules ask an LLM *whether the content of a belief is actually supported* — then either report, propose, or apply a fix.

They also encode a clean separation of concerns: **detect → repair/propose → report**. Most steps take the `nodes` dict from `export_network()` as input and hand off plain dicts of verdicts to the next step.

## The two-layer split

| Layer | Concern | Examples |
|---|---|---|
| Core | Justifications, antecedents/outlist, IN/OUT propagation, retraction, supersession | `api.add_justification`, `api.retract_node`, `api.supersede_with_text` |
| Secondary (these files) | Is a premise true to its source? Does a derivation *semantically* follow? Which repair pattern fits? Which updates to surface for review? | `review_*`, `repair_*`, `propose_update`, `report_*` |

The secondary modules never implement TMS propagation themselves — they **call into `api`** when they need to mutate (`repair.py`) or they return plain dicts for a caller/CLI to act on (`review_*`, `repair_premises`, `propose_update`).

## Review layer — detection (read-only)

Three sibling detectors, each with a different scope and cost profile:

- **`review_premises.py:review_premises`** — audits premises against source text. Input is `(nodes, premise_ids, source_contents)`. Batches by source file (via `by_source` reordering at `review_premises.py:~120`) so each LLM call has the right document context. Uses small `REVIEW_BATCH_SIZE = 5` (source text is large). Returns `{accurate, well_scoped, error_type ∈ {misread_source, overgeneralized, fabricated, unsupported}}`. Supports `parallel > 0` via `ThreadPoolExecutor`.
- **`review.py:review_beliefs`** — audits *derived* beliefs for `valid` / `sufficient` / `necessary`. Only touches `IN` beliefs with justifications (filter at `review_beliefs:~215`). On `valid=False` it demands `scope_findings` and `missing_property` so defeats can be **assigned a type** (`DEFEAT_REASON_TYPES`). `classify_defeat_reason()` is a second LLM call that back-classifies a free-text defeater into one of the seven types. Batch size `20`.
- **`review_justifications.py:review_justifications`** — audits *justification mode* (ALL vs ANY vs MIXED) for `SL` justifications with ≥2 antecedents. Filter is `_has_multi_antecedent_sl(node, min_antecedents=2)`. Explicitly documented as **report-only**: "Reports candidates for conversion but does not modify the database" (module docstring). Batch size `15`, supports `parallel`.

**Invariants across the review layer**
- All three use `json.JSONDecoder.raw_decode` in a scan loop over `[`, identical defensive parser pattern (e.g., `parse_review_response`, `parse_premise_review_response`, `parse_justification_review`).
- Each emits one result object **per belief reviewed**, essentially a typed verdict record consumed by the repair layer.
- None mutate the DB.

## Repair layer — action

Two repairers with very different levels of automation:

### `repair_premises.py` — proposal-only repair for premises
`repair_premises(nodes, premise_ids, source_contents, review_results, ...)` takes the premise review results and, per premise, calls `_repair_one`, which returns `{id, action ∈ {rewrite, retract}, corrected_text, rationale}`. **It never calls `api.*`** — the caller decides whether to apply. Supports `parallel > 0` and an `on_result` callback for streaming (used by whatever CLI wraps this).

### `repair.py` — orchestrator that *does* mutate derived beliefs
`repair_beliefs(review_results, nodes, model, timeout, db_path, dry_run, search_fn)` is the interesting orchestrator:

1. Filters `review_results` to `valid=False` (line `invalid = [r for r in review_results if not r.get("valid", True)]`).
2. For each invalid belief computes `depth` (`_compute_depth`, memoized) and `flagged_ancestors` (how many antecedents are also invalid — biases away from repair toward abandon).
3. Calls `triage_belief(...)` → `parse_triage_response` → one of four patterns: `search_and_link | soften | abandon | research`.
4. Dispatches to the pattern executor:
   - **`_do_search_and_link`** — LLM call 1 (`extract_smuggled_claim`) identifies the missing fact, LLM call 2 (`find_matching_premises`) matches it to existing premises. Filters candidate IDs to non-derived, IN nodes (`if sr_node and sr_node.get("justifications"): continue`), then calls `api.add_justification(...)` with a `repair: linked …` label. Hydrates with `api.set_metadata(belief_id, "repair_action", "search_and_link")`.
   - **`soften`** — `soften_belief` rewrites text; applies via `api.supersede_with_text(...)`; tags the new node `repair_action="softened"`.
   - **`abandon`** — `api.retract_node(... reason="repair: abandoned — …")`.
   - **`research`** — no data mutation *except* metadata flags `repair_research` and `repair_action="research"`, deferring to a human/async process.

**Critical safety property:** every mutation is gated on `if not dry_run:`. Running with `dry_run=True` yields the same triage/rationale outputs without touching the DB — that's how the CLI presumably offers a preview flow.

The module exposes backwards-compatible aliases: `research_beliefs = repair_beliefs` and (cut off in the observation) `repair_smuggled_beliefs`, suggesting historical names. `repair_beliefs` is therefore the single canonical entry point.

## Proposal layer — human-in-the-loop

`propose_update.py:propose_updates(nodes, belief_ids=None, …)` is the "should we change this at all?" path. Defaults to *all* IN beliefs, batches at `PROPOSE_UPDATE_BATCH_SIZE = 10`, and asks the LLM for `action ∈ {update, retract}` plus a `failure_mode` (six types) and a `basis ∈ {source-divergence, detected-contradiction, prior-knowledge}`.

The `basis` taxonomy is load-bearing for review ergonomics: `source-divergence` is "cheap to accept" (mechanically verifiable), whereas `prior-knowledge` is "needs scrutiny — reviewer may share your blind spot" (documented in `PROPOSE_UPDATE_PROMPT`). This nudges the human to trust certain proposals more than others.

Output is **never applied**. It's rendered by `format_proposal_markdown` → `format_proposals_file`, embedding a concrete CLI command per proposal:

```
**Command:** `reasons update {nid} "{escaped}"`
**Command:** `reasons retract {nid} --reason "{failure_mode}: {comment}"`
```

`format_proposal_markdown` also accepts an optional `cascade` dict computed elsewhere, so the proposal file can show *downstream impact* (`retracted`/`restored` sets, `total_affected`) before the human accepts. This is the same information `repair.py` uses to triage, exposed for decisions.

## Reporting layer

Two read-only renderers with an identical two-path design:

- **`report_belief.py:report_belief(node_id, node_detail, explain_steps, premises_data, source_chunks, model="")`** — traces one belief to its root premises with source chunks. Structured path (`_build_structured_report`) is deterministic markdown with `<details>` blocks for each source chunk; LLM path is used only when `model` is truthy (`if model: … invoke_model`). The structured path is the default and doesn't invoke an LLM.
- **`report_gated.py:report_gated(gated_data, retracted_premises, blocker_details, in_count, out_count, model="")`** — renders "Fixed Defects" (retracted premises + their `retract_reason`) and "Active Blockers" (IN nodes gating OUT dependents). Same `model=` switch.

These take **pre-assembled data** (`gated_data`, `retracted_premises`, `explain_steps`) — they don't walk `nodes` themselves; that traversal lives in whichever CLI/command builds the inputs. That keeps report rendering pure.

## Orchestration patterns the reader should internalize

1. **Data contract is `nodes` (from `export_network`) plus assorted dicts.** Every module signs its signature around it (`nodes`, `review_results`, `source_contents`, `gated_data`). No module writes to the DB except `repair.py`.
2. **Batching is per-module and tuned to input size**: premises `5` (large source docs), review justifications `15`, derived review `20`, propose `10`. Batching is the *only* LLM cost control.
3. **Parallelism is inconsistent.** `review_premises`, `review_justifications`, and `repair_premises` accept `parallel > 0` and use `ThreadPoolExecutor`; `review.py` and `propose_update.py` are strictly sequential. If you extend any of these, be aware the parallel modules reassemble in *completion order* (`as_completed`), so consumer code must not assume the returned list is in input order.
4. **Parsing is uniform and defensive.** All `parse_*` helpers scan for the first parseable JSON fragment with `raw_decode`; malformed batches are logged to `stderr` and *skipped* rather than aborting the run — so partial results are normal.
5. **Failure is non-fatal by design.** `invoke_model` exceptions are caught in the batch loops (`print(f"  WARN: batch {num} failed: {e}")`), so a single bad batch degrades to missing candidates, not a run failure.
6. **Detection and mutation are decoupled.** `review_*` never mutates. `repair_premises` proposes but doesn't apply. `repair_beliefs` applies but only to review-flagged IDs. `propose_update` neither applies nor triages repairs. This layering is what lets the CLI expose `--dry-run`, `--preview`, and proposal files.

### Missing from these observations

- The **CLI dispatcher** (`reasons review-beliefs`, `reasons repair-beliefs`, `reasons propose-updates`, `reasons report …`) is not shown — that's where orchestration of *when* to run which layer actually lives.
- `export_network`, `api.search`, `api.add_justification`, `api.supersede_with_text`, `api.retract_node`, `api.set_metadata` — the exact input/output shapes of the `nodes` dict and the API surface are only inferred.
- The **cascade-impact computation** that `format_proposal_markdown` accepts is not shown — it's built by the caller, likely a `reasons cascade`-style helper.
- Whether a **persisted history of proposals/repairs** exists (e.g., a `proposals/*.md` file being written and later consumed) is implied but not shown.

## Topics to Explore

- [file] `reasons/cli.py` — Where `review_*`, `repair_*`, `propose_updates`, `report_*` are wired into subcommands; the actual end-to-end orchestration lives here
- [function] `reasons/api.py:supersede_with_text` — The mutation used by `soften`; understanding its supersession semantics clarifies what "update" really does to the graph
- [function] `reasons/api.py:search` — Backs `_do_search_and_link`; its ranking and filtering drive whether smuggled claims can be re-linked
- [general] `cascade-impact-computation` — How `format_proposals_file`/`format_proposal_markdown` receives `retracted`/`restored`/`total_affected`, and whether it reuses TMS propagation
- [file] `reasons/llm.py` — The single gateway (`invoke_model`) every module calls; governs retry, timeout, and prompt-format behavior across all revision layers

## Beliefs

- `propose_updates-is-read-only` — `propose_updates` in `reasons/propose_update.py` only returns proposal dicts and calls `invoke_model`; it never invokes `api.*` mutations.
- `repair-beliefs-requires-review-results` — `repair_beliefs` only processes entries with `valid=False` from a prior `review_beliefs` run (`invalid = [r for r in review_results if not r.get("valid", True)]`), so running repair without review produces no work.
- `repair-respects-dry-run` — Every `api.*` mutation in `reasons/repair.py` is guarded by `if not dry_run:`, so `dry_run=True` yields identical triage/rationale output without DB writes.
- `review-justifications-is-report-only` — `review_justifications` filters to `SL` justifications with ≥2 antecedents and explicitly does not modify the database (module docstring).
- `all-llm-parsers-use-raw-decode` — Every `parse_*` helper across `review*`, `repair*`, `propose_update`, and `report_*` uses `json.JSONDecoder.raw_decode` in a scan loop over `[` or `{`, and returns `[]`/defaults on failure rather than raising.
- `batch-size-tuned-per-detector` — LLM batch sizes are set per module (`REVIEW_BATCH_SIZE = 5` in `review_premises`, `= 20` in `review`, `= 15` in `review_justifications`, `PROPOSE_UPDATE_BATCH_SIZE = 10`), reflecting differing per-item prompt costs.
