---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Re-run the `review_result|last_.*_reviewed|reviewed_at` grep across all 134 matches (tests, CLI, docs) to catalog every key variant not visible here.

# Re-running the review-key grep — what we can and can't catalog

## The short answer

The observations do **not** contain the data needed to catalog every key variant across all 134 matches. All four grep sub-queries returned `matches: []` and `total_count: 0`, which directly contradicts the "134 matches" premise in the task. Whatever produced those echo calls either targeted paths that don't contain the strings, used an inverted pattern, or the output was truncated to empty. So any list I give you of "every key variant not visible here" would be invented.

What I *can* do is (a) enumerate the review-related keys that are visible in the four provided modules, (b) describe the shape of the persisted-review columns this grep is likely hunting for, and (c) tell you exactly what evidence is missing so you can re-run with confidence.

## Key variants that ARE visible in the observed modules

These are the JSON dict keys defined by the parse functions and consumed by the CLI — i.e., the concrete "key vocabulary" of a review result today.

### `reasons/review.py` — belief review results
From `parse_review_response` (lines ~194–217), each result dict has:
- `id`
- `valid`
- `sufficient`
- `necessary`
- `unnecessary_antecedents` (list)
- `comment`
- `scope_findings` (list of `{antecedent, establishes, does_not_establish}`)
- `missing_property` (string)
- `defeat_reason_type` (one of the seven `DEFEAT_REASON_TYPES` defined ~line 116: `unsupported-conjunct`, `over-generalizes`, `false-causal-claim`, `internal-contradiction`, `circular-reasoning`, `missing-bridge`, `scope-mismatch`)

### `reasons/review_justifications.py` — ALL/ANY/MIXED classification
From `parse_justification_review` (lines ~65–95):
- `id`
- `classification` (`ALL` | `ANY` | `MIXED`)
- `required_antecedents`
- `independent_antecedents`
- `comment`

### `reasons/review_premises.py` — premise accuracy
From `parse_premise_review_response` (lines ~110–132):
- `id`
- `accurate`
- `well_scoped`
- `error_type` (`misread_source` | `overgeneralized` | `fabricated` | `unsupported` | `null`)
- `comment`

### `reasons/cli.py` — where those keys surface
- `cmd_defeat_justification` (~line 200): reads `result['defeat_reason_type']` and formats `"{dtype}, {rtype}"`.
- `cmd_defeat_with_scope` (~line 225): parses a JSON file for `scope_findings` and `missing_property`, then forwards `defeat_reason_type` to `api.defeat_with_scope`.
- `cmd_classify_defeaters` (~line 300): filters and reports on `defeat_reason_type` via `api.classify_defeat_reason_types`.
- `cmd_migrate_defeaters` (~line 275): calls `api.migrate_retract_to_defeaters` — this is the one CLI path likely to write metadata columns like a `review_result` blob at the DB layer.

Notably, **the literal substrings `review_result`, `reviewed_at`, and any `last_*_reviewed` do not appear anywhere in the four files provided.** That's why the grep is interesting: those keys live *below* the modules shown — in the DB schema, migrations, status/reporting CLI commands, and tests.

## What the grep is presumably hunting for

Given the pattern `review_result|last_.*_reviewed|reviewed_at`, the 134 matches are almost certainly persisted-column names and their readers/writers. Typical shapes in a system like this:

- **`review_result`** — a JSON/JSONB column storing the raw list returned by `review_beliefs`, `review_justifications`, or `review_premises`. Would be written where `api.review_*` persists, not in `review.py` itself (which only returns in-memory dicts).
- **`reviewed_at`** — a timestamp column per row, e.g., `premises.reviewed_at`, `justifications.reviewed_at`.
- **`last_.*_reviewed`** — per-axis freshness columns, e.g. `last_validity_reviewed`, `last_sufficiency_reviewed`, `last_necessity_reviewed`, or per-entity `last_belief_reviewed`, `last_premise_reviewed`, `last_justification_reviewed`.

The reason these don't show up in `reasons/review*.py` is architectural: those modules are pure prompt+parse+dispatch. **Persistence is delegated to `reasons/api.py` and the DB/migration layer**, neither of which is in the observations.

## What's missing to actually answer the question

To catalog every key variant, we need real output from:

1. **The actual grep run** — the four `matches` arrays are empty. Either the paths (`tests/`, `reasons/`, `reasons/lib/`, `docs/`) were wrong, or the pattern was escaped differently, or the tool that emitted these observations dropped the matches. Re-run with `grep -rn 'review_result\|last_.*_reviewed\|reviewed_at' --include='*.py' --include='*.md' --include='*.sql' .` and capture `-n` + file paths.
2. **The DB schema / migrations** — `reasons/db.py`, `migrations/*.sql`, or wherever `CREATE TABLE ... review_result` lives. This is where `reviewed_at` and `last_*_reviewed` column definitions actually are.
3. **`reasons/api.py`** — the wrapper functions (`migrate_retract_to_defeaters`, `classify_defeat_reason_types`, `defeat_with_scope`, and presumably a `review`/`persist_review` entry point) that read/write those columns.
4. **The remaining 3,792 lines of `reasons/cli.py`** — the observed slice stops at line 400 (`cmd_assert` / `_print_what_if_results`). A `status`, `report`, or `review` command almost certainly renders `last_*_reviewed` freshness fields later in the file.
5. **The tests directory** — the premise says tests contain matches; none are visible.

Without these, the honest statement is: the codebase exposes three distinct result vocabularies (`valid/sufficient/necessary/...`, `classification/...`, `accurate/well_scoped/...`) but their persistence keys are out of view.

## Topics to Explore

- [file] `reasons/api.py` — The persistence boundary; every CLI command shown delegates to `api.*`, so `review_result` / `reviewed_at` writes almost certainly happen here rather than in the review modules.
- [file] `migrations/` — SQL schema where `review_result`, `reviewed_at`, and `last_*_reviewed` columns are defined; the grep pattern is written for column names.
- [file] `reasons/cli.py` — Only lines 1–400 were observed; the remaining ~3,792 lines likely include `status`/`report` commands that read freshness columns.
- [general] `review-persistence-flow` — Trace how `review_beliefs` → `api.*` → DB → CLI status display works end-to-end; this is where the three result vocabularies become columns.
- [general] `defeat-reason-enum-propagation` — How `DEFEAT_REASON_TYPES` (in `review.py`) is mirrored in CLI args, API signatures, and DB columns.

## Beliefs

- `parse-review-response-produces-defeat-reason-type` — `reasons/review.py:parse_review_response` always yields a `defeat_reason_type` key, defaulting to `""` when the LLM omits it.
- `defeat-reason-types-is-a-closed-enum` — `DEFEAT_REASON_TYPES` in `reasons/review.py` defines exactly seven allowlisted failure modes, and `classify_defeat_reason` falls back to substring matching against that list.
- `review-modules-do-not-persist` — `review.py`, `review_justifications.py`, and `review_premises.py` only return list-of-dict results; none of them contain literal `review_result`, `reviewed_at`, or `last_*_reviewed` strings.
- `cli-defeat-with-scope-requires-scope-findings-and-missing-property` — `reasons/cli.py:cmd_defeat_with_scope` exits with an error if either `scope_findings` is empty or `missing_property` is blank in the supplied JSON file.
- `review-justifications-filters-single-antecedent-sl` — `reasons/review_justifications.py:_has_multi_antecedent_sl` gates reviews on `type == "SL"` and `len(antecedents) >= min_antecedents` (default 2).
- `cli-lgpd-unsupported-commands` — `mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters`, and `classify-defeaters` all hard-exit when `--pg` or `REASONS_PG_CONNINFO` is set, indicating no `PgApi` parity for the review/defeater subsystem.
