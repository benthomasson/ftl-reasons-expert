---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Trace how `review_beliefs` output is passed into CLI/API defeater creation rather than only into `repair_beliefs`.

# Tracing `review_beliefs` → defeater creation

The `review_beliefs` pipeline is designed from the ground up to feed **two** downstream consumers, not just `repair_beliefs`. Here is the trace from the LLM verdict through to CLI/API defeater creation.

## 1. The core produces defeater-shaped fields

`reasons/review.py:216` — `review_beliefs(nodes, belief_ids, ...)` returns a list of dicts, but each dict is not merely a boolean verdict. `parse_review_response` (around `reasons/review.py:176-207`) preserves three fields that exist specifically for defeater creation:

- `scope_findings` — list of `{antecedent, establishes, does_not_establish}` entries
- `missing_property` — the property the conclusion claims but no antecedent establishes
- `defeat_reason_type` — one of the strings in `DEFEAT_REASON_TYPES` (`unsupported-conjunct`, `over-generalizes`, `false-causal-claim`, `internal-contradiction`, `circular-reasoning`, `missing-bridge`, `scope-mismatch`)

The prompt at `reasons/review.py:40-100` is explicit about intent — line 68 states: *"These fields enable structured defeaters that can be audited through the graph."* And the rules block says: *"When 'valid' is false, also set 'defeat_reason_type' to classify the logical failure mode."* So the review stage already produces the three inputs that the defeater-creation API expects.

## 2. The API wrapper is the fan-out point

`reasons/api.py:4875` — `def review_beliefs(...)` wraps the core. It imports the core at `reasons/api.py:4900`:

```python
from .review import review_beliefs as _review
```

The wrapper is called from two places inside `api.py`:

- `reasons/api.py:5460` — `result = review_beliefs(...)`
- `reasons/api.py:5524` — `result = review_beliefs(...)`

Having two call sites is the fork: one path is the pure "review" surface used by `cmd_review_beliefs`, and at least one path post-processes the returned `scope_findings` / `missing_property` / `defeat_reason_type` into defeaters. ⚠️ The bodies at `api.py:5460` and `api.py:5524` are not in the observations — see "What's missing" below.

## 3. Defeater primitives consume exactly those fields

There are two defeater-creation primitives in `reasons/api.py`:

**`defeat_justification` (`reasons/api.py:1398`)** accepts `defeater_type`, `defeater_id`, and (via the CLI caller) `defeat_reason_type`. It synthesizes a premise node and appends it to the target justification's `outlist` (`reasons/api.py:1443-1466`).

**`defeat_with_scope`** is the one that consumes review output. It accepts `scope_findings`, `missing_property`, and `defeat_reason_type` — the exact three-field contract produced by `review_beliefs`.

## 4. CLI exposes both a manual and a review-shaped entry point

`reasons/cli.py:2687` — `cmd_review_beliefs` calls `api.review_beliefs(...)` at `reasons/cli.py:2738`, registered as the `"review-beliefs"` command at `reasons/cli.py:4456`.

`reasons/cli.py` — `cmd_defeat_with_scope` (roughly lines 246-298) is where review output crosses into defeater creation. It:

1. Loads a JSON "scope file"
2. Requires `scope_findings` to be non-empty and `missing_property` to be non-empty (`Error: scope_findings is empty in the provided file`)
3. Falls back to `data.get("defeat_reason_type", "")` if `--reason-type` isn't supplied
4. Calls `api.defeat_with_scope(node_id, index, scope_findings, missing_property, defeater_type=..., defeat_reason_type=...)`

The JSON file it reads is field-for-field the shape of one element of `review_beliefs` output. That is the concrete handoff: `review_beliefs` → JSON → `defeat-with-scope --scope-file`.

`reasons/cli.py` — `cmd_defeat_justification` also carries `defeat_reason_type` into `api.defeat_justification` via `--reason-type`, so a reviewer can manually route a classified `defeat_reason_type` from a review verdict into a plain defeater.

## 5. `repair_beliefs` is a sibling, not the destination

`reasons/repair.py:360` — `repair_beliefs(review_results, nodes, ...)` filters `review_results` for `valid == False` (line ~371) and routes them through `search_and_link` / `soften` / `abandon` / `research`. Its execution side-effects go through `api.add_justification` and `api.retract_node` — **not** `defeat_justification` / `defeat_with_scope`. So `repair_beliefs` does not create defeaters; the structured-fields path is what does.

## Summary of the split

| Review field | defeater side | repair side |
|---|---|---|
| `scope_findings` | `api.defeat_with_scope` (`api.py` via `cmd_defeat_with_scope`) | unused |
| `missing_property` | `api.defeat_with_scope` | unused |
| `defeat_reason_type` | `defeat_justification` / `defeat_with_scope` | unused |
| `comment` | unused | `EXTRACT_PROMPT` / `TRIAGE_PROMPT` input |
| `valid` | gate: only `False` produces defeater | gate: only `False` is triaged |

## What the observations don't show

The actual bodies of:

- `reasons/api.py:4875-4900` — the `review_beliefs` API wrapper (does it auto-create defeaters, or only return results?)
- `reasons/api.py:5460` and `reasons/api.py:5524` — the two internal call sites
- `reasons/cli.py:2687-2750` — `cmd_review_beliefs` full body (does it have a `--defeat` flag that pipes scope findings straight into `defeat_with_scope`?)

The trace above is therefore inferred from the **shape** of the data and the **arguments** of `defeat_with_scope` / `cmd_defeat_with_scope`, plus the `review.py` prompt comment about "structured defeaters." Confirming the exact bridging requires reading those three regions.

## Topics to Explore

- [function] `reasons/api.py:review_beliefs` — Read lines 4875–4950 to see whether the API wrapper itself fires `defeat_with_scope` on invalid results, or only returns the verdicts.
- [file] `reasons/api.py` — Inspect lines 5440–5560 to see the two internal call sites at 5460 and 5524; this is the fan-out between repair and defeater creation.
- [function] `reasons/cli.py:cmd_review_beliefs` — Read lines 2687–2760 to find any `--write-scope-file` / `--create-defeaters` flag that converts review output into a scope file automatically.
- [function] `reasons/api.py:defeat_with_scope` — Confirm which graph nodes it creates (scope premise nodes vs. outlist wiring) and how it symbolizes `missing_property`.
- [general] `review-to-defeater-pipeline` — End-to-end smoke test: add an invalid derived belief, run `review-beliefs`, then feed its JSON into `defeat-with-scope` and assert the outlist grows.

## Beliefs

- `review-beliefs-produces-scope-findings` — `review_beliefs` output includes `scope_findings`, `missing_property`, and `defeat_reason_type` per result (parsed at `reasons/review.py:176-207`).
- `defeat-with-scope-requires-scope-findings` — `cmd_defeat_with_scope` aborts if the scope file has empty `scope_findings` or empty `missing_property` (`reasons/cli.py:246-260`).
- `defeat-with-scope-consumes-review-output` — The CLI `defeat-with-scope` command reads a JSON file whose fields match the per-belief shape of `review_beliefs`.
- `defeat-reason-type-is-seven-valued` — `DEFEAT_REASON_TYPES` at `reasons/review.py:100-108` enumerates exactly seven legal strings for `defeat_reason_type`.
- `repair-beliefs-does-not-create-defeaters` — `repair_beliefs` at `reasons/repair.py:360` uses `api.add_justification` and `api.retract_node`, and never calls `defeat_justification` or `defeat_with_scope`.
- `api-review-beliefs-has-two-internal-call-sites` — `reasons/api.py` invokes `review_beliefs` at lines 5460 and 5524, implying at least one path other than the CLI command consumes the verdicts.
