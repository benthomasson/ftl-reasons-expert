---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: README.md (ef34ec54)

## Step 1: Relevance Check

The diff is a README update to the `reasons check-quotes` row in the Commands table, adding `--visible-to` to the list of supported flags. The **current file content** shows the exact same line already containing `--visible-to` — the diff is fully applied and unimplemented elsewhere. The feature it documents is also visible in the codebase (tests in `tests/test_check_quotes.py` call `api.check_quotes(visible_to=...)`and `run_cli("check-quotes", "--visible-to", ...)`). The diff is **relevant**.

## Step 2: Extraction

The commit itself only touches docs, but it reveals that a previously-implemented access-tag visibility mechanism (`visible_to` on `reasons/pg.py` methods) was extended to `check-quotes`. From the surrounding codebase evidence (`api.check_quotes` signature, the `_require_sqlite` guard, and the new tests at lines 300–310 and 504–509 of `tests/test_check_quotes.py`), we can infer the behavior the docs now describe.

## Beliefs

- `check-quotes-supports-visible-to-filter` — `reasons check-quotes` accepts `--visible-to`, and `api.check_quotes` accepts a `visible_to` list, restricting which nodes are quote-checked based on their access tags.
- `check-quotes-is-sqlite-only` — `api.check_quotes` raises `NotImplementedError` when called with `pg_conninfo`, and the CLI guards the command with `_require_sqlite`, so `--visible-to` for check-quotes is available only in SQLite mode.
- `visible-to-none-disables-filtering-empty-list-is-public-only` — In the `visible_to` contract used across the API (`pg.py` `_is_visible` pattern and check_quotes tests), `None` means "no tag filtering" (all nodes), while an empty list restricts results to untagged/public nodes.
- `check-quotes-exit-code-signals-missing-quotes` — `check-quotes` exits 1 when a quotation in belief text cannot be found in its source file (or the named `--node` is missing/inaccessible), enabling CI enforcement of quotation fidelity.
- `check-quotes-node-must-satisfy-visible-to` — Requesting a specific node via `--node ID` also honors `--visible-to`: an access-tagged node that doesn't match the supplied tags is treated as absent (test at line 509 exercises `--node tagged --visible-to public`).

## Belief Maintenance Signals

- Any existing belief asserting that `check-quotes` options are limited to `--all/--node/--format/--strict` is now outdated — `--visible-to` was added and is documented in the README commands table.
- Any existing belief that "access-tag filtering (`visible_to`) applies to read-only queries like `status`, `show`, `search`, `explain`, `trace`, `export`, and `compact`" should be broadened to include the verification command `check-quotes`.
- A belief like "README's check-quotes documentation does not mention access-tag visibility" would be invalidated by this diff.
