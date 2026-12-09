---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Search for `retract`, `retraction`, `superseded`, `revoked`, `invalid` across `reasons/` to find the current vocabulary; the grep results only cover the literal token `retracted`.

## What the evidence supports

The goal was to inventory the correction/removal vocabulary in `reasons/`, not just the literal token `retracted`. The provided grep JSON and the file contents disagree, so the grep results are **not a reliable complete inventory**:

- `grep_retract_variants_in_reasons` reports `0` matches for `retract`, but `reasons/storage.py` clearly contains `retracted_at` in the `nodes` schema and `retract` in the `PROPOSALS_SCHEMA.action` CHECK constraint.
- `grep_superseded_variants_in_reasons` reports `0`, but `reasons/storage.py` contains `supersede` in the same `PROPOSALS_SCHEMA.action` CHECK constraint.
- `grep_retract_supersede_revoked_in_tests` also reports `0`, so tests likely do not currently exercise this vocabulary, or the grep scope missed the relevant files.

So the earlier search that only found `retracted` was too narrow. The current observed vocabulary is split between node lifecycle fields and proposal actions.

| Term/stem | Evidence in observations | Interpretation |
|---|---|---|
| `retract` / `retracted` | `nodes.retracted_at TEXT DEFAULT ''` in `reasons/storage.py` `SCHEMA`; `_init_schema` migrates `retracted_at`; `proposals.action` allows `retract` | Node removal state is represented by `retracted_at`; proposal action is `retract` |
| `supersede` / `superseded` | `PROPOSALS_SCHEMA.action` allows `supersede`; proposals also have `new_id` | Replacement is modeled as a proposal action, not as an observed `nodes.superseded_at` column |
| `revoked` / `revok*` | No matches in the provided grep results and no schema evidence in the read snippet | Not current vocabulary in the observed scope |
| `invalid` | No matches in the provided grep results and no schema evidence in the read snippet | Not current vocabulary in the observed scope |
| `retraction` | No literal evidence in the observations; only `retract` / `retracted_at` | Do not assume `retraction` is used |

The concrete schema vocabulary in `reasons/storage.py` is:

- `nodes.retracted_at`
- `proposals.action IN ('retract','supersede','add','nogood')`
- `proposals.status IN ('pending','accepted','rejected','withdrawn','stale')`

`stale` is a proposal status; it is not evidence that the codebase uses `superseded` as a status. `supersede` is an action value.

The `reasons/api.py` observation only covers lines `1-200` of `6,702`, so it is insufficient to establish the API-level vocabulary. It shows that `api.py` imports `PROPOSALS_SCHEMA` and `Storage`, but the retraction/supersede handling logic is outside the observed snippet.

## Topics to Explore

- [file] `reasons/storage.py` — Inspect the full `SCHEMA` and `PROPOSALS_SCHEMA` definitions and `_init_schema` migrations to confirm all lifecycle columns and proposal action/status values.
- [file] `reasons/api.py` — Search beyond lines 1-200 for proposal creation, `retract`, `supersede`, and status handling to determine runtime vocabulary.
- [general] `proposal-action-vocabulary` — Trace where `retract` and `supersede` proposals are applied and how `new_id`, `status`, and `stale` behave.
- [general] `grep-scope-verification` — Re-run a case-insensitive stem search over `reasons/`, e.g. `rg -n -i 'retract|retraction|supersed|revok|invalid' reasons/`, and capture file:line results.
- [general] `tests-proposal-lifecycle` — Re-check tests for retraction/supersede coverage; the provided grep found no matches in tests.

## Beliefs

- `proposals-action-enum-contains-retract-and-supersede` — `PROPOSALS_SCHEMA` in `reasons/storage.py` constrains `proposals.action` to `retract`, `supersede`, `add`, and `nogood`.
- `nodes-schema-has-retracted-at` — The `nodes` table includes `retracted_at TEXT DEFAULT ''`; no `superseded_at`, `revoked_at`, or `invalid_at` column appears in the observed schema.
- `proposal-status-enum-contains-stale-not-superseded` — Proposal statuses are `pending`, `accepted`, `rejected`, `withdrawn`, and `stale`; `superseded` is not a status value in the observed schema.
- `storage-init-schema-migrates-retracted-at` — `Storage._init_schema` adds `retracted_at` to existing databases if the column is missing.
- `grep-observations-conflict-with-storage-schema` — The reported grep counts show zero matches for `retract` and `supersed`, while `reasons/storage.py` contains both literals.
