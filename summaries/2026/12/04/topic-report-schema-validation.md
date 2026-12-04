---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Add or locate validation that recomputes `summary` from `steps[].counts` and fails on drift.

## Locating the Requested Validation

**Short answer: it does not exist in the observed code, and the observations are insufficient to locate it.** The `reasons` package as inspected has no `summary` field, no `steps` collection, and no `steps[].counts` relationship anywhere.

### What the searches actually show

- `locate_summary_in_reasons` searched `\bsummary\b` in `reasons/` and returned **0 matches**.
- `locate_steps_in_reasons` searched `\bsteps\b` in `reasons/` and returned **0 matches**.
- `locate_steps_counts_relationship` searched `steps.*counts|counts.*steps` and returned **0 matches**.

So there is no code path in the observed `reasons/` package that produces a `summary` derived from `steps[].counts`, and therefore no place where that relationship could be recomputed or drift-checked.

### What *does* exist for `summary` / `summarize`

The only `summarize` definition found is:

- `reasons/api.py:1213` — `def summarize(` (the sole match from `find_summarize_symbol`).

The behavior of that function is exercised in `tests/test_summarize.py`, particularly `TestSummarizeBasic`:

- `test_summary_depends_on_covered_nodes` shows the summary's truth value is driven by an `SL` (strict-logic) justification over the nodes listed in `over` — not by a `steps[].counts` aggregate.
- `test_summary_out_when_covered_node_out` and `test_summary_restored_when_covered_restored` show the summary truth value cascades through that SL justification.
- `TestSummarizePersistence.test_round_trip` confirms the `summarizes` metadata and cascade survive a `Storage.save`/`load` cycle.

None of these tests recompute a `summary` from `steps[].counts`; they verify cascade behavior through `Network`'s justification propagation.

### What *does* exist for drift

All `drift` matches are related to **proposal acceptance / truth value changes**, not to summary aggregation:

- `reasons/mcp_server.py:485–488` — `accept_proposal` re-validates a pending proposal against the live network and marks it stale on drift.
- `reasons/api.py:6061–6063` — the same pattern at the API layer: "Re-validates against the live network to detect drift. On success, ... On drift, marks it stale without applying."
- `reasons/api.py:6149` and `6170` — the actual drift error messages ("Truth value drifted: was …").
- Tests: `tests/test_api.py:1542–1565`, `tests/test_mcp_server.py:555`, `tests/test_cli.py:1632` cover drift cases like target already OUT, target deleted, node already exists, supersede ID collision, and stale proposal.

So the only drift validation in the codebase re-checks a **proposal against the live network** — it does not recompute a `summary` from `steps[].counts`.

### Why this is probably the wrong codebase for the task

The observed modules — `reasons/api.py`, `reasons/verify.py`, `reasons/storage.py`, `reasons/compact.py` — implement a Doyle-style network of beliefs with `IN`/`OUT` truth values, SL/GF justifications, summarization, and LLM-based source verification. There is no `steps` concept; the only "counts"-like thing in the tests is `covers N nodes` in `TestSummarizeInCompact.test_covers_count_shown`, which counts covered nodes for compact rendering — not a `steps[].counts` structure.

### What would need to exist to satisfy the request

To add such validation, you would need:

1. A producer that emits `{summary, steps: [{counts}, ...]}` — none was found under `reasons/`.
2. A recompute helper — nothing like `recompute_summary(steps)` exists.
3. A drift assertion — the closest pattern to copy is `reasons/api.py:6061` (`accept_proposal`), which re-validates and raises/marks stale on mismatch.
4. A test — none of the drift tests (`test_drift_target_already_out`, `test_drift_target_deleted`, etc.) exercise a summary-vs-steps equality.

**What's missing from the observations that would let me point to the actual code:** the file(s) that define `steps`, the function that writes the `summary` field, and any test asserting `summary == sum(step.counts)`. If such code exists, it is outside the `reasons/` package as scanned, or it uses different names (e.g., `summarize` with `over=` instead of `summary`/`steps`).

## Topics to Explore

- [function] `reasons/api.py:summarize` — The only definition of `summarize` in the package; the place any summary-recompute validation would most naturally attach.
- [file] `tests/test_summarize.py` — Shows the actual summary contract (SL over `over=[]`, cascade behavior, persistence), which differs from the `steps[].counts` model in the prompt.
- [function] `reasons/api.py:accept_proposal` — Around line 6061; the canonical existing drift re-validation pattern to mirror if a new drift check is added.
- [file] `reasons/verify.py` — A separate verification pipeline (LLM-based source checking). Useful to disambiguate "verification" from "drift detection."
- [general] `summary-vs-steps-schema` — The missing data model. Without it, the requested validation cannot be located or added.

## Beliefs

- `summarize-is-implemented` — `reasons/api.py:1213` is the only `def summarize` symbol found by the repository search.
- `summary-absent-from-reasons-package` — grepping `\bsummary\b` under `reasons/` returned zero matches, so there is no `summary` field to validate.
- `steps-absent-from-reasons-package` — grepping `\bsteps\b` under `reasons/` returned zero matches, so there is no `steps[].counts` structure to recompute from.
- `drift-validation-targets-proposals-not-summaries` — existing drift checks at `reasons/api.py:6061` and `reasons/mcp_server.py:485` compare a pending proposal against the live network, not summary totals against step counts.
- `summary-truth-value-derived-from-covered-nodes` — `tests/test_summarize.py` (`TestSummarizeBasic.test_summary_depends_on_covered_nodes`) asserts the summary's truth value comes from an SL justification over the `over=[...]` node list.
