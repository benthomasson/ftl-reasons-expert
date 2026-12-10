---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Trace how `review_beliefs` → `api.*` → DB → CLI status display works end-to-end; this is where the three result vocabularies become columns.

# Tracing `review_beliefs` → `api.*` → DB → CLI status

## 1. CLI entry point

`reasons/cli.py:4456` registers the subcommand:

```python
"review-beliefs": cmd_review_beliefs,
```

`cmd_review_beliefs(args)` at `reasons/cli.py:2687` parses args (steering `--belief-ids`, `--namespace`, `--min-depth`, `--depends-on`, `--visible-to`, `--sample`, `--dry-run` — see the parameter list exercised in `tests/test_review.py:339–683`) and then calls into the API at `reasons/cli.py:2738`:

```python
result = api.review_beliefs(...)
```

The observed slice stops before `cmd_review_beliefs`'s rendering loop, so the exact status-display formatting isn't in the observations.

## 2. API wrapper — `reasons/api.py:4875`

`api.review_beliefs` is the orchestrator. Two crucial facts:

- It aliases the low-level implementation at `reasons/api.py:4900`:
  ```python
  from .review import review_beliefs as _review
  ```
- It calls that alias twice, at `reasons/api.py:5460` and `reasons/api.py:5524` — the "review twice" pattern typical of a two-pass/dry-run-or-persist split, matching the `dry_run=True` test at `tests/test_review.py:669`.

Everything else in the wrapper is DB selection + persistence. It uses `_with_network(db_path, write=True)` (`api.py` top of file) so that on a clean `__exit__` it calls `self.store.save(self.network)` before closing the `Storage`. That save is the moment review results get committed.

## 3. Low-level review — `reasons/review.py:216`

`review_beliefs(nodes, belief_ids=None, model="claude", timeout=300, ...)` does the actual LLM work:

1. `format_belief_for_review` (`review.py` after line 130) builds the prompt: claim + each justification's antecedents/outlist/label.
2. Batches in `REVIEW_BATCH_SIZE = 20` (top of `review.py`).
3. `invoke_model` from `.llm` runs the classifier.
4. `parse_review_response` (near end of `review.py`) uses `json.JSONDecoder.raw_decode` at each `[` to pull a JSON array out of prose.
5. Each item — per the `REVIEW_PROMPT` schema at `review.py:31–71` — has:
   - `id`, `comment`
   - **`valid`**, **`sufficient`**, **`necessary`** (three booleans — this is the *review vocabulary*)
   - `unnecessary_antecedents`, `scope_findings`, `missing_property`
   - `defeat_reason_type` ∈ one of `DEFEAT_REASON_TYPES` (`review.py:82–90`)

That tri-boolean + `defeat_reason_type` is the second result vocabulary in the pipeline.

## 4. DB — `reasons/storage.py`

The `nodes` table schema is the destination for all three vocabularies:

```sql
id TEXT PRIMARY KEY,
text TEXT NOT NULL,
truth_value TEXT NOT NULL DEFAULT 'IN',   -- vocabulary 1: IN / OUT
...
source_hash TEXT DEFAULT '',
text_hash  TEXT DEFAULT '',
date TEXT DEFAULT '',
metadata_json TEXT DEFAULT '{}',
created_at TEXT DEFAULT '',
updated_at TEXT DEFAULT '',
reviewed_at TEXT DEFAULT '',             -- vocabulary 2: review marker
verified_at TEXT DEFAULT '',             -- vocabulary 3: verify marker
retracted_at TEXT DEFAULT ''
```

The migration loop at the bottom of `Storage._init_schema` (`storage.py`, ~line 160) defensively adds `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` to older DBs — so those three timestamps are the durable columns the wrappers bump when they succeed.

Related tables:

- `node_sources` (`storage.py` `SCHEMA`) — carries `pinned_sha`, `pinned_lines`, `source_hash`; this is what `check_stale.py` consumes.
- `node_embeddings` (separate `EMBEDDINGS_SCHEMA`) — unrelated to review vocabularies.
- `proposals` (`PROPOSALS_SCHEMA`) — its `status` column is a *fifth* vocabulary (`pending`/`accepted`/`rejected`/`withdrawn`/`stale`), distinct from review/verify.

**Gap:** the observation dump does not show the body of `Storage.save` or the code in `api.review_beliefs`/`api.verify_beliefs` that assigns `reviewed_at` / `verified_at` / `metadata_json`. We can infer *where* the column lands but not exactly *which value* is written into `metadata_json` (the natural home for the `valid`/`sufficient`/`necessary`/`defeat_reason_type` payload). That's needed to be 100% precise.

## 5. The three (four) result vocabularies and where they land

| Vocabulary | Source | Destination column(s) |
|---|---|---|
| `IN` / `OUT` (+ implicit `UNKNOWN`) | TMS propagation, written by `Network` on `Storage.save` | `nodes.truth_value` |
| `valid` / `sufficient` / `necessary` + `defeat_reason_type` | `review.py:216` prompt output | stamps `nodes.reviewed_at`; **the boolean payload lives somewhere not fully shown** (most plausibly `nodes.metadata_json`) |
| `CONFIRMED` / `STALE` / `PARTIAL` / `INCONCLUSIVE` | `reasons/verify.py:4–112`, consumed by `api.verify_beliefs` at `api.py:4619–4716` (`verdict = verdicts.get(bid, {})`, `v = verdict.get("verdict", "INCONCLUSIVE")`) | stamps `nodes.verified_at`; write site is in the `api.verify_beliefs` body |
| `fresh` / `stale` (pinned line check) | `reasons/check_stale.py:257–297` (`verdict["status"] == "fresh"`) | feeds the verify verdict; not stored in its own column |

Notice `check_stale` is an *input* to the verify stage rather than a separate persistence column — this is why the prompt can say "three" vocabularies persist as columns even though four containers of result tokens exist in code.

## 6. CLI status display

At `reasons/cli.py:2738` the CLI obtains `result` from `api.review_beliefs`; the subcommand at `reasons/cli.py:2687` then renders a table. **The observation dump doesn't contain the rendering lines** (the "grep_result_vocabularies" pattern found no hits *inside `cli.py`* for `status|verdict|outcome|result_status|review_status`), which strongly suggests the display columns are built from the *keys* returned by `api.review_beliefs` (e.g. `valid`, `sufficient`, `necessary`, `defeat_reason_type`) rather than from a hardcoded status token.

That is the final conversion point: a JSON payload produced by `review.py`, wrapped by `api.py`, persisted via `Storage.save`, and re-emitted from `api.py` so the CLI can print one row per belief.

## 7. What's missing from the observations

To close the loop exactly you still need:

1. `api.review_beliefs` body from `api.py:4875` to ~`api.py:5550` — specifically the `Storage.save` trigger and the metadata assignment.
2. `Storage.save` in `reasons/storage.py` — the INSERT/UPDATE that writes `reviewed_at`, `verified_at`, `metadata_json`.
3. `cmd_review_beliefs` body from `reasons/cli.py:2687` to ~`reasons/cli.py:2760` — the actual column printf.
4. The tail of `review.py` (lines 216–272) — `parse_review_response`'s return shape and how `review_beliefs` aggregates batches.
5. Whether `api.verify_beliefs` (`api.py:4619–4716`) writes a parallel `verified_verdict` column or funnels everything into `metadata_json`.

## Topics to Explore

- [function] `reasons/api.py:review_beliefs` — Full body of the wrapper that bridges CLI → `_review` → `Storage.save`; look for the `reviewed_at` assignment and any `metadata_json` writes.
- [function] `reasons/storage.py:save` — The INSERT/UPDATE that turns `api.review_beliefs`'s in-memory dict into `nodes.reviewed_at` / `nodes.metadata_json`; this is the "vocabularies become columns" moment.
- [function] `reasons/cli.py:cmd_review_beliefs` — The final rendering loop that turns the API result dict into the status columns the user sees.
- [file] `reasons/verify.py` — Defines the `CONFIRMED/STALE/PARTIAL/INCONCLUSIVE` vocabulary; check `parse_verify_response` (line ~91) to confirm the exact key set the API re-exposes.
- [general] `three-vs-four-result-vocabularies` — Reconcile whether `check_stale.py`'s `fresh`/`stale` is a distinct persisted vocabulary or only an internal input to the verify verdict.

## Beliefs

- `cli-review-beliefs-calls-api-review-beliefs` — The `review-beliefs` subcommand (`cli.py:4456`) dispatches through `cmd_review_beliefs` (`cli.py:2687`), which calls `api.review_beliefs` at `cli.py:2738`.
- `api-review-beliefs-wraps-review-py` — `reasons/api.py:4875` imports `reasons.review.review_beliefs as _review` (`api.py:4900`) and calls it from two sites (`api.py:5460`, `api.py:5524`).
- `review-produces-valid-sufficient-necessary` — The review LLM schema at `review.py:31–71` mandates `valid`, `sufficient`, `necessary`, `unnecessary_antecedents`, `comment`, `scope_findings`, `missing_property`, and `defeat_reason_type` per belief.
- `nodes-table-carries-three-result-columns` — `nodes` schema in `storage.py` exposes `truth_value`, `reviewed_at`, and `verified_at` as the columns that encode the three result vocabularies.
- `verify-implements-four-verdicts` — `verify.py` requires one of `CONFIRMED` / `STALE` / `PARTIAL` / `INCONCLUSIVE` and normalizes via `raw_verdict.upper()` (line 112); `api.verify_beliefs` defaults missing verdicts to `INCONCLUSIVE` (`api.py:4690`).
