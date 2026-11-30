---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The `classify_defeat_reason_types` flow in `reasons/api.py` (`tests/test_classify_defeaters.py`) adds `defeat_reason_type` metadata to existing defeaters; worth understanding as a post-hoc enrichment layer that is independent of the outlist mechanism.

## `classify_defeat_reason_types` — a post-hoc enrichment pass for defeaters

### Where it lives

- Defined at `reasons/api.py:1724` (single definition per `locate_classify_function`).
- Invoked from the CLI at `reasons/cli.py:328`.
- Exercised by `tests/test_classify_defeaters.py` (six tests, lines 68–146).
- Delegates the actual classification to `reasons/review.py:classify_defeat_reason` and validates against `DEFEAT_REASON_TYPES` (7 hyphenated categories — see `TestDefeatReasonTypes::test_all_types_valid`).

### The flow

1. **Iterate nodes, keep only defeaters.** Non-defeater nodes are ignored; see `test_skips_non_defeater_nodes` (`tests/test_classify_defeaters.py:130`), which seeds two plain premises and asserts `len(result["classified"]) == 0` and no `errors`.

2. **Apply skip guards.** Two guards fire before anything expensive happens:
   - `if meta.get("defeat_reason_type"):` at `reasons/api.py:1757` → skipped with reason `"already classified"`. Confirmed by `test_skips_already_classified` (line 108): a second call returns `result["classified"] == []` and one skip with `"already classified"`.
   - An optional `defeater_type_filter` argument restricts which defeaters get classified; non-matching ones are recorded in `skipped` with a reason that names their actual `defeater_type`. See `test_filters_by_defeater_type` (line 122): filtering on `"invalid-inference"` yields a skip mentioning `"migrated-retraction"`; filtering on `"migrated-retraction"` classifies one.

3. **Call the LLM via `classify_defeat_reason`.** This helper (from `reasons/review.py`) shells out through `reasons.llm.shutil.which` / `reasons.llm.subprocess.run`, returns one of the `DEFEAT_REASON_TYPES` values, tolerates prose (extracts type from surrounding text — `test_extracts_type_from_prose`), prefers exact matches (`test_exact_match_preferred`), and returns `""` on unrecognized output or exceptions (`test_returns_empty_on_unrecognized`, `test_returns_empty_on_error`).

4. **Bucket each result.**
   - Success → `classified.append({"id": nid, "defeat_reason_type": reason_type})` at `reasons/api.py:1784`.
   - Empty classification → append to `result["errors"]` (`test_errors_on_classification_failure`, line 137).

5. **Persist only when not dry-running.** At `reasons/api.py:1787`, `set_metadata(nid, "defeat_reason_type", reason_type, db_path=db_path)`. With `dry_run=True`, the same `result["classified"]` list is returned but the DB is untouched — proven by `test_dry_run_classifies_without_writing` (line 68), which checks that `show_node(...)["metadata"]` has no `defeat_reason_type` afterward.

### Return contract

The function returns a dict with three buckets, visible throughout the tests:

- `result["classified"]` — `list[{"id", "defeat_reason_type"}]`
- `result["skipped"]` — `list[{"reason": ...}]` (already classified, filtered out, or non-defeater)
- `result["errors"]` — classification failures (LLM returned unrecognized text)

`reasons/cli.py:343` then prints `c['id']: {c['defeat_reason_type']}` per classified row.

### Why it lives outside the outlist mechanism

The `outlist` mechanism is entirely separate — a truth-maintenance concern:

- Data model: `Justification(type="SL", antecedents=[...], outlist=[...])`, as exercised in `tests/test_outlist.py`.
- Semantics: an SL justification is satisfied only when all `outlist` nodes are OUT (`TestOutlistBasic::test_outlist_valid_when_out` / `test_outlist_invalid_when_in`); asserting an outlist node causes cascades (`TestOutlistCascading`).
- `outlist` appears **zero times** in `reasons/api.py` (`find_outlist_in_reasons_api` → 0 matches), so the classifier cannot be reading or mutating it.

`classify_defeat_reason_types` is orthogonal: the outlist decides *whether* a node is IN or OUT; the classifier records *why* a defeater is defeat-related by attaching a `defeat_reason_type` string to its `metadata`. It never touches `Justification`, never re-runs the truth-maintenance solver, and never changes physical truth values.

### Why "post-hoc" is the right framing

Defeaters can already carry a `defeat_reason_type` at creation time: `defeat_justification` (api.py:1400) and its sibling (api.py:1493) both accept the argument and fold it into metadata at `api.py:1456` and `api.py:1583`. The classifier is a **backfill path** for defeaters inserted without one — e.g. the test setup inserts with `defeater_type="migrated-retraction"` and no reason type, then calls the classifier. It also lets you re-prompt with a different model, or run in dry-run first and only commit if the labels look right.

### Downstream consumers

`defeat_reason_type` is read by rendering/reporting code, not the solver:

- `reasons/build_wiki.py:95` — `d_meta.get("defeat_reason_type", "")`
- `reasons/export_markdown.py:88` — `o_node.metadata.get("defeat_reason_type", "")`
- `reasons/cli.py:2635` — for report rendering

So the enrichment primarily benefits documentation and export.

### What the observations don't show

The literal bodies between `api.py:1757` and `api.py:1784` (the exact `defeater_type_filter` comparison, exact skip-reason strings) are not in the snippet. `reasons/review.py:classify_defeat_reason`'s prompt and the seven actual `DEFEAT_REASON_TYPES` strings are also absent — we only know there are 7 and each contains `-`.

---

## Topics to Explore

- [function] `reasons/api.py:classify_defeat_reason_types` — The full body would confirm the exact skip-reason strings, filter comparison, and how errors are populated
- [function] `reasons/review.py:classify_defeat_reason` — The LLM prompt, timeout handling, and prose-extraction logic that guard against malformed model output
- [file] `reasons/review.py` — Defines `DEFEAT_REASON_TYPES` (7 hyphenated categories); understanding the taxonomy clarifies what values survive the classifier
- [file] `reasons/export_markdown.py` — Concrete consumer of `defeat_reason_type`; shows where enrichment pays off
- [file] `tests/test_outlist.py` — Confirms outlist is a `Network`/`Justification` concern, entirely separate from metadata enrichment

## Beliefs

- `classify-defeat-reason-types-is-post-hoc-enrichment` — It only writes `defeat_reason_type` into `metadata`; it never modifies `Justification`, outlists, or truth values.
- `classify-defeat-reason-types-requires-llm` — It depends on `reasons.llm.shutil.which`/`subprocess.run`; classification failures land in `result["errors"]` and produce no metadata write.
- `dry-run-prevents-metadata-write` — With `dry_run=True` the returned `classified` list is identical but `set_metadata` at `api.py:1787` is not called (verified by `test_dry_run_classifies_without_writing`).
- `defeater-type-filter-restricts-scope` — Non-matching defeaters go to `skipped` with a reason naming their actual `defeater_type`, not to `errors`.
- `outlist-is-independent-of-defeat-reason-type` — `outlist` has zero occurrences in `reasons/api.py`, so the enrichment layer cannot influence or be influenced by outlist state.
