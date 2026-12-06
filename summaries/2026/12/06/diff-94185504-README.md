---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: README.md (94185504)

## Step 1: Relevance Check

The diff IS still relevant. The current `README.md` contains both changed lines: the Tests section now reads "2,149 tests covering ... check-stale, check-quotes, hash-sources, ..." and the Commands table still carries the `reasons check-quotes` row exactly as added. Nothing in the diff was rewritten away.

## Step 2: Analysis

The commit is a documentation-catch-up change with two distinct motivations:

1. **Correcting stale documentation.** The README claimed 211 tests while the suite had grown to 2,149 — an order-of-magnitude drift. This establishes an implicit invariant: the Tests section states an *exact* count, so the number must be re-synced whenever the suite grows. If the count were approximate ("over 2,000 tests"), no maintenance burden would exist; because it is exact, it is a documentation liability.

2. **Documenting an already-shipped feature.** `check-quotes` already existed in the CLI (`reasons/cli.py` lines 1173, 3728, 4214) and was already tested (`tests/test_check_quotes.py`, 17 CLI invocations). The commit did not add the command — it closed the gap between implementation and README. This tells us the README Commands table is treated as the canonical CLI surface reference: a command is not "done" until it has a table row **and** a mention in the Tests coverage sentence.

The check-quotes contract visible here is meaningful: it scans quoted spans in belief text using three quote styles (`«…»`, `“…”`, `"…"`) and verifies each stands in the source files, exiting 1 on a miss — i.e., it is a CI-gateable integrity check, not a report. The `--strict`, `--visible-to`, and `--format json` flags (plus `--min-length`, seen only in tests) indicate it supports both machine consumption and visibility-scoped auditing.

## Beliefs

- `readme-tests-section-requires-exact-count-sync` — The README Tests section states an exact test count (2,149), so any change to the test suite must update that literal number; the prior value (211) had drifted ~10x before being corrected in this commit.
- `check-quotes-exits-nonzero-on-missing-quotation` — `reasons check-quotes` exits with code 1 when a quotation found in belief text (`«…»`, `“…”`, or `"…"`) does not appear in the referenced source files, making it usable as a failing CI gate.
- `check-quotes-supports-json-and-scoped-auditing` — `check-quotes` accepts `--all`, `--node ID`, `--format json`, `--strict`, and `--visible-to`, allowing output to be scoped to a single node, filtered by visibility, or consumed programmatically.
- `readme-commands-table-is-canonical-cli-surface` — The README Commands table enumerates every CLI subcommand, and a command is documented as complete only once it has both a table row and a mention in the Tests coverage sentence.
- `check-quotes-covered-by-cli-level-tests` — `check-quotes` behavior is verified in `tests/test_check_quotes.py` by invoking the CLI through `run_cli(...)` rather than calling command internals directly.

## Belief Maintenance Signals

No existing beliefs were retrievable — both `reasons_search` queries returned `No reasons.db found at /home/forge/repo/reasons.db`, so there is no stored belief graph to invalidate. The following beliefs would be affected if they exist:

- `readme-test-count-is-211` — Directly invalidated; the count is now 2,149. Any belief asserting the suite size, or derived from it (e.g., "test suite is small enough to run in one job"), must be re-evaluated.
- Any belief asserting `check-quotes` is undocumented/undiscoverable — Invalidated; the command now has a Commands table row with its full flag set and is listed in the Tests coverage sentence.
- Any belief that the README Tests section lists a partial feature set — Weakened; the coverage sentence is intended to be exhaustive over major feature areas, so omissions of new features should be treated as defects.
