---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Locate the command/API that consumes `propose_update` proposals and determine whether it re-runs contradiction detection after updates/retractions.

# Locating the Consumer of `propose_update` Proposals (and Whether It Re-runs Contradiction Detection)

## Short answer

The observations **do not contain** enough information to definitively identify the "consume" command, nor to conclude whether contradiction detection is re-run. What we *can* establish:

- `propose_update` is a **producer** of proposals, not a consumer. The `propose_update.py` docstring and the `api.py` comment at line 5362 both describe *storing* proposals as *pending* (see `PROPOSALS_SCHEMA` import in `reasons/api.py:21`).
- No explicit "apply/accept proposal" command or API appears in the usage list. The `grep_update_retract_apply` hit for `apply_proposals` points at `reasons/derive.py:647`, which belongs to the **`derive`** flow (proposals generated from text), not necessarily to `propose_update`.
- Contradiction detection lives in `reasons/contradictions.py` (`detect_contradictions` at line 122, `detect_contradictions_semantic` at line 183). It is a **standalone function**; there is no evidence in the observations that any proposal-apply path calls it after updates or retractions.

## What the code does show (producers)

There are three entry points that all converge on `reasons/api.py:5274 propose_update(...)`:

1. **CLI** — `reasons/cli.py:3113 cmd_propose_update` calls `api.propose_update(...)` at line 3142. It's registered at line 4460 as `"propose-update"`.
2. **MCP server** — `reasons/mcp_server.py:268 propose_update` calls `api.propose_update(...)` at line 287.
3. **Library users** — `api.propose_update` in `reasons/api.py:5274`.

`api.propose_update` then imports `propose_updates` from `reasons/propose_update.py:291` (import at line 5291) and, per the docstring at `reasons/api.py:5360–5362`, converts the LLM output into *stored pending* proposals. The prompt (`reasons/propose_update.py`, `PROPOSE_UPDATE_PROMPT`) asks the LLM to output `action: "update" | "retract"`, `failure_mode`, `basis`, etc. So the *output* of this step is a set of rows in a proposals table — not applied mutations.

## What the code does *not* show (consumers)

The observations do not include any of the following, which is what would be needed to answer "who consumes the proposals":

- The full body of `api.propose_update` past line 5360 (whether it also exposes an `accept`/`apply` sibling, e.g. `api.apply_proposals`, `api.accept_proposal`, `api.consume_proposals`).
- The body of `reasons/derive.py:647 apply_proposals` — its docstring and whether it imports from `reasons.propose_update` (it appears associated with `derive`, not `propose_update`).
- The `PROPOSALS_SCHEMA` definition in `reasons/storage.py` — whether it has a `status` column implying a separate consumer that flips `pending → applied`.
- Any CLI subcommand such as `accept-proposal`, `apply-proposal`, `proposals apply`, or `resolve-proposal`.
- Any call sites of `detect_contradictions` / `detect_contradictions_semantic` from proposal-apply code.

The `grep_contradiction_usage` results show contradiction detection is invoked from `contradictions.py` itself and is exposed as a tool in `mcp_server.py` (line 424, "Propose a contradiction (nogood) between beliefs"). There is **no** visible call from the `propose_update` producer path or from an `apply` path into `detect_contradictions`.

## Preliminary read on "does it re-run contradiction detection?"

Based on the information gathered, **no** evidence suggests any consumer re-runs contradiction detection after applying a `propose_update`-derived update or retraction. The two subsystems look orthogonal:

- `propose_update` produces `basis: "prior-knowledge" | "source-divergence" | "detected-contradiction"` proposals (see `BASES` in `reasons/propose_update.py`). Note that `"detected-contradiction"` is a *label* the LLM may assign — it is **not** the same as running the `detect_contradictions` pipeline. Only the LLM-authored `basis` string crosses over; the mechanical detector in `contradictions.py` is not called by `propose_update`.
- `contradictions.py` is standalone, batched (`CONTRADICTION_BATCH_SIZE = 50`), specifically over **IN** beliefs (`detect_contradictions` filters `truth_value == "IN"`).

However, this conclusion is **provisional** because we haven't seen the actual apply/accept code. A consumer could exist that, after flipping a belief's truth value, calls `detect_contradictions(...)` in a loop — the observations just don't include enough lines to confirm or refute that.

## Topics to Explore

- [file] `reasons/api.py` — Read past line 5360 to see the full `propose_update` body and any sibling like `apply_proposals`/`accept_proposal`; check whether it calls into `reasons.contradictions`.
- [file] `reasons/derive.py` — Inspect `apply_proposals` (line 647) to confirm whether it's the consumer of `propose_update` proposals or only of `derive` proposals; check for `detect_contradictions` calls.
- [file] `reasons/storage.py` — Look at `PROPOSALS_SCHEMA` to see how proposals are persisted (status column, foreign keys) and infer the pending → applied workflow.
- [function] `reasons/cli.py:cmd_propose_update` — Confirm the CLI exposes only produce, or also an accept/apply subcommand nearby.
- [general] `contradiction-trigger-points` — Grep for all callers of `detect_contradictions`/`detect_contradictions_semantic` to see which write paths (retract, supersede, mark-duplicate, assert, proposal-apply) actually invoke contradiction detection.

## Beliefs

- `propose-update-stores-pending-proposals` — `api.propose_update` (`reasons/api.py:5274`) is documented to convert `propose_updates` output into *stored pending* proposals rather than applying them.
- `propose-update-requires-propose-updates` — `api.propose_update` lazily imports `propose_updates` from `reasons.propose_update` at `reasons/api.py:5291`.
- `propose-update-has-three-entry-points` — `propose_update` is invoked from the CLI (`cmd_propose_update` at `reasons/cli.py:3113`), the MCP server (`reasons/mcp_server.py:268`), and the Python API directly.
- `contradiction-detection-is-standalone` — Contradiction detection is implemented in `reasons/contradictions.py` (`detect_contradictions` at line 122), not inside `propose_update.py`; the `basis: "detected-contradiction"` value in proposals is only an LLM-assigned label, not a call to the detector.
- `propose-update-output-uses-failure-mode-taxonomy` — `propose_update.py` defines a fixed `FAILURE_MODES` set (`smuggled-premise`, `unsupported-superlative`, `false-causal-link`, `domain-conflation`, `contradicted-by-source`, `stale`) that `parse_update_proposals` enforces when persisting proposals.
