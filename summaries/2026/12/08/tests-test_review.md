---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_review.py

# `tests/test_review.py` — Data-Belief Review Test Suite

## Purpose

This is the test suite for `reasons/review.py` (derived belief validation) and the surrounding surfaces that exercise it: the public API wrapper `api.review_beliefs`, the CLI command `review-beliefs`, per-node metadata written after review, and the `list_nodes` review-related filters.

The review subsystem takes nodes that were *derived* via `SL` justifications (i.e., conclusions with antecedents) and asks an LLM (the Claude CLI, invoked through `reasons.llm`) whether each result is **valid** (does the conclusion follow?), **sufficient** (are the antecedents enough?), and **necessary** (are all antecedents needed?), plus optional scope/defeat findings. These tests verify the pure formatting/parsing logic, the batch orchestration, the filter semantics, and the side effects (retraction, metadata, JSON/Markdown reports).

The file owns **behavioral contracts**, not implementation details — the review module is treated as a black box whose only I/O boundary (the LLM subprocess) is mocked.

---

## Key Components

### Helpers

- **`run_cli(*args, db_path=None)`** — Constructs `argv = ["reasons", "--db", db_path, ...args]`, patches `sys.argv`/`sys.stdout`/`sys.stderr`, and calls `reasons.cli.main()`. Catches `SystemExit` and returns `(stdout, stderr, exit_code)`. This lets CLI tests assert on rendered output and exit codes without spawning a process.
- **`_make_nodes()`** — Returns a canonical 6-node dict used by formatting/review tests:
  - `premise-a`, `premise-b`, `premise-c` — no justifications
  - `derived-ab` — `SL` over `premise-a, premise-b`, no outlist, label `"combined observation"`
  - `gated-abc` — `SL` over `premise-a, premise-b` with `outlist=["premise-c"]`, `truth_value="OUT"`
  - `derived-deep` — `SL` over `derived-ab, premise-c`

### Test classes

| Class | Focus |
|---|---|
| `TestFormatBeliefForReview` | `format_belief_for_review(node_id, nodes)` — renders a Markdown-shaped prompt block for one belief |
| `TestParseReviewResponse` | `parse_review_response(text)` — extracts the LLM's JSON verdict array from its stdout |
| `TestReviewBeliefs` | `review_beliefs(nodes, belief_ids=..., batch_size=..., timeout=...)` — batch orchestration against mocked subprocess |
| `TestReviewBeliefsApi` | `api.review_beliefs(...)` — filter semantics (`min_depth`, `sample`, `depends_on`, `namespace`, `visible_to`) and summary counts |
| `TestCmdReviewBeliefs` | CLI flags `--auto-retract`, `--dry-run`, `-o`, `--report-dir`, `--no-report` and their side effects |
| `TestReviewBeliefsMetadata` | `reviewed_at` + `metadata["review_result"]` persisted after a non-dry run |
| `TestListNodesReviewFilters` | `api.list_nodes(never_reviewed=..., not_reviewed_since=..., by_impact=...)` |

### Constants referenced

- **`REVIEW_BATCH_SIZE`** — default batch size used when `review_beliefs` isn't given `batch_size`.

---

## Patterns

1. **Single subprocess boundary, always mocked.** Every LLM-touching test patches:
   ```python
   patch("reasons.llm.shutil.which", return_value="/usr/bin/claude")
   patch("reasons.llm.subprocess.run", return_value=mock_result)
   ```
   `review_beliefs` internally shells out via `reasons.llm`, so the tests never touch the network. The `mock_result` is a hand-built stub:
   ```python
   type("R", (), {"returncode": 0, "stdout": mock_response, "stderr": ""})()
   ```
   (a `SimpleNamespace`-like anonymous class, cosmetically equivalent to `subprocess.CompletedProcess`).

2. **Real SQLite, temp DB per fixture.** `db_path` fixtures build a DB under `tmp_path` via `api.add_node(...)`, then `api.review_beliefs(db_path=...)` runs against real storage. This exercises the interaction between the reviewer, the storage layer, and metadata writes — not just the pure functions.

3. **Filesystem side-effect isolation.** `TestCmdReviewBeliefs` has an `autouse` fixture that `monkeypatch.chdir(tmp_path)` because `review-beliefs` **by default writes a JSON report to `./reviews/`**. Test `test_no_report_flag` confirms `--no-report` suppresses even directory creation.

4. **Response-shape testing via `parse_review_response`.** Numerous tests probe how robust the parser is to LLM noise: prose around the JSON, `[see antecedents]` brackets that are *not* the payload, single-object (non-list) payloads, missing fields, and missing `id`s.

5. **Filter dimensions as a taxonomy.** Filters are tested orthogonally: `min_depth` (graph depth), `sample` (count cap), `depends_on` (reverse-reachability), `namespace` (`eng:` prefix vs. local), `visible_to` (access-tag intersection), `never_reviewed`, `not_reviewed_since`.

6. **Two-phase report lifecycle.** JSON reports are written twice: a *partial* report via the `on_batch` callback (tested in `test_partial_report_on_batch`) and a *final* `status=="complete"` report after CLI completion (`test_report_status_complete_after_cli_run`).

---

## Dependencies

**Imports (test reads these symbols):**
- `reasons.review`: `format_belief_for_review`, `parse_review_response`, `review_beliefs`, `REVIEW_BATCH_SIZE`
- `reasons.api`: `add_node`, `show_node`, `review_beliefs`, `list_nodes`
- `reasons.cli`: `main` (dispatches to `review-beliefs`)
- `reasons.llm`: reached indirectly, only patched at these attribute paths:
  - `reasons.llm.shutil.which` (dependency probe)
  - `reasons.llm.subprocess.run` (actual LLM invocation)

**Who depends on this file:** nothing (it's a leaf test module — pytest discovers it). `pytest.ini`/`pyproject.toml` supplies config; `tests/conftest.py` may provide shared fixtures (not referenced here directly).

**Notable unused imports** (`call` from `unittest.mock`, repeated `import os` inside methods) — harmless but a maintenance smell.

---

## Flow

For a typical `review_beliefs` unit test:

```
test_reviews_batch
  ├─ _make_nodes()                               # build in-memory network
  ├─ patch reasons.llm.shutil.which  → "/usr/bin/claude"
  ├─ patch reasons.llm.subprocess.run → CompletedProcess-like stub
  └─ review_beliefs(nodes, belief_ids=["derived-ab"], model="claude")
       ├─ select derived IN nodes
       ├─ format_belief_for_review(...)          # per belief block
       ├─ reasons.llm.invoke(...)                # → mocked subprocess.run
       │    └─ returns JSON array
       ├─ parse_review_response(stdout)          # → list of dicts
       └─ return list[verdict dict]
```

For a CLI test:

```
run_cli("review-beliefs", "--auto-retract", db_path=...)
  ├─ patched sys.argv / stdout / stderr
  ├─ main() → review-beliefs handler
  │    ├─ api.review_beliefs(db_path=...)  → mocked LLM
  │    ├─ if result valid=False and --auto-retract and not --dry-run:
  │    │     api.retract_node(id)  → truth_value becomes "OUT"
  │    ├─ write findings / report JSON (or skip with --no-report / --dry-run)
  │    └─ print "RETRACTED derived-ab" / "Wrote findings to ..."
  └─ SystemExit caught by run_cli, or normal return
```

`test_batch_size_respected` reveals the selection invariant: with `_make_nodes()`, exactly **two** nodes are eligible (`derived-ab`, `derived-deep`), because `gated-abc` has `truth_value=="OUT"`. With `batch_size=1` this produces **2** subprocess calls.

---

## Invariants

1. **`parse_review_response` is total.** It never raises; malformed input → `[]`. Non-list JSON (e.g., a single object) → `[]`. Items without `"id"` are silently dropped (`test_skips_items_without_id`).
2. **Default verdict is the "positive" one** when fields are absent: `valid=True`, `sufficient=True`, `necessary=True`, `unnecessary_antecedents=[]`, `comment=""`, `defeat_reason_type=""` (`test_missing_fields_get_defaults`). An LLM that omits fields is treated as *passing*.
3. **JSON extraction skips prose brackets.** `test_prose_brackets_before_json` proves the parser identifies the actual top-level JSON array even when earlier prose contains `[see antecedents]` and `[the outlist]` — it cannot simply take the first `[...]`.
4. **Review target selection = derived + IN by default.** Premises (no `SL`/no antecedents) are skipped. `OUT` nodes are skipped (see `test_batch_size_respected` vs `_make_nodes`).
5. **Filters are additive/ANDed.** `min_depth`, `depends_on`, `namespace`, `visible_to` each narrow the candidate set:
   - `namespace=""` selects only IDs *without* a colon (local); `namespace="eng"` selects `eng:*` (`test_empty_namespace_filters_local`).
   - `visible_to=["public"]` excludes nodes whose `access_tags` require a tag not in the caller's tag set (`test_visible_to_filter`).
6. **Classification priority: `invalid` > `insufficient` > (`unnecessary`) > `pass`.** `test_review_result_classification_priority` shows all-False → `"invalid"`; `test_insufficient_result_classification` shows valid-but-insufficient → `"insufficient"`.
7. **`--auto-retract` requires non-`--dry-run`.** In dry-run, neither DB truth value nor `reviewed_at` metadata is written (`test_dry_run_prevents_retraction`, `test_dry_run_skips_metadata`).
8. **`on_batch` fires once per completed batch** with the accumulator list so far (`test_partial_report_on_batch`: exactly one batch → one callback).
9. **Default side effect: JSON report lands in `reviews/`** relative to CWD unless `--report-dir` or `--no-report` is supplied.

---

## Error Handling

- **Malformed model output does not raise.** `parse_review_response` returns `[]`; the batch continues with whatever other batches returned.
- **Subprocess exceptions are swallowed.** `test_llm_error_continues` patches `subprocess.run` with `side_effect=RuntimeError("LLM failed")` and asserts `review_beliefs(...) == []` — no exception escapes.
- **Missing nodes/antecedents degrade gracefully.** `format_belief_for_review("nonexistent", nodes)` returns `""`; a referenced-but-absent antecedent renders as `"nonexistent: (not found in network)"` rather than `KeyError`.
- **`SystemExit` from `argparse`/CLI is normalized.** `run_cli` converts it into an `(stdout, stderr, code)` tuple so tests can assert exit codes as data.
- **Dry-run is a hard kill-switch** for all mutating side effects (DB retraction + metadata + `reviewed_at`).
- **Filesystem writes are conditional.** `--no-report` explicitly asserts the report dir was never created.

---

## Topics to Explore

- [file] `reasons/review.py` — The implementation under test: `format_belief_for_review`, `parse_review_response`, `review_beliefs`, `REVIEW_BATCH_SIZE`, and the per-batch `on_batch` hook contract.
- [function] `reasons/review.py:parse_review_response` — The JSON-extraction heuristic that must survive prose, pseudo-brackets, and non-list payloads; the defaults logic lives here.
- [function] `reasons/api.py:review_beliefs` — Where filter composition (`min_depth`, `sample`, `depends_on`, `namespace`, `visible_to`), `on_batch` wiring, and the JSON report shape actually live.
- [function] `reasons/llm.py` — The Claude-CLI invocation (`shutil.which`, `subprocess.run`) that every test mocks; explains `returncode`/`stdout`/`stderr`/`timeout` semantics.
- [file] `reasons/api.py` — `list_nodes` filters (`never_reviewed`, `not_reviewed_since`, `by_impact`) and metadata schema for `last_reviewed` / `review_result`.
- [general] `retraction-semantics` — How `--auto-retract` transitions a node to `truth_value="OUT"` and whether dependents are cascaded; the tests here only cover the single-node case.

## Beliefs

- `parse-review-response-is-total` — Malformed input, non-list JSON, or items missing `"id"` always yield `[]` from `parse_review_response`; it never raises.
- `parse-review-response-defaults-to-pass` — Absent fields default to `valid=True`, `sufficient=True`, `necessary=True`, empty comment, and empty `defeat_reason_type`.
- `review-beliefs-filters-to-derived-in` — By default `review_beliefs` only evaluates nodes with `SL` justifications and `truth_value=="IN"` (premises and `OUT` nodes are excluded).
- `review-result-priority-is-invalid-first` — `metadata["review_result"]` resolves to `invalid` before `insufficient` before `unnecessary` before `pass`.
- `review-llm-errors-produce-empty-results` — A `RuntimeError` from the mocked `subprocess.run` is swallowed and `review_beliefs` returns `[]`.
- `review-cli-writes-reviews-json-by-default` — Without `--report-dir` or `--no-report`, `review-beliefs` creates `reviews/<timestamp>.json` under the current working directory.
