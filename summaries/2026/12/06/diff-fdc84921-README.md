---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: README.md (fdc84921)

## Step 1: Relevance Check

The diff is still relevant. The `reasons check-quotes` row it added to the README Commands table is present in the current file content, and the feature it documents (`api.check_quotes`, `reasons/check_quotes.py`, `cmd_check_quotes`) exists in the codebase. Note that the current README row has since been *extended* (it now also lists `--visible-to`), so the doc line evolved but was not superseded or removed.

## Step 2: Analysis

The commit is a pure documentation change — it adds one row to the Commands table describing `check-quotes`. What it reveals beyond the literal text:

- It establishes that `check-quotes` is a first-class, shipped CLI command (documented alongside `check-stale`, `compact`, etc.), not an internal helper — consistent with `cmd_check_quotes` being registered in the CLI dispatch table (`"check-quotes": cmd_check_quotes`).
- The documented contract includes the accepted quote delimiters (`«…»`, `“…”`, `"…"`), the exit-code semantics ("exits 1 on a missing one"), and the flag surface (`--all`, `--node`, `--format json`, `--strict`). Cross-checking with `cmd_check_quotes` confirms: `--all` maps to `include_out`, `--node` to `node_id`, and the final `sys.exit(1)` fires when `counts["MISSING"]` is non-zero **or** when `--strict` is set and `UNRESOLVED` is non-zero — so "exits 1 on a missing one" understates the `--strict` behavior.
- The command is read-only (the api docstring states this) and, per `api.check_quotes`, raises `NotImplementedError` under PostgreSQL — a constraint not mentioned in the README row.
- `--format json` prints the full result dict (`nodes`, `counts`, `nodes_checked`, `min_length`), so the JSON shape is part of the documented/observable CLI surface.

## Beliefs

- `readme-commands-table-documents-check-quotes` — The README Commands table includes a `reasons check-quotes` row, making the quotation-verification command part of the officially documented CLI surface alongside `check-stale`, `compact`, and `trace`.
- `check-quotes-exits-nonzero-on-missing-quotation` — `cmd_check_quotes` calls `sys.exit(1)` whenever any quotation has status `MISSING`; with `--strict` it also exits 1 when any quotation is `UNRESOLVED`.
- `check-quotes-supports-json-output` — `reasons check-quotes --format json` emits the entire result dict (`nodes`, `counts`, `nodes_checked`, `min_length`) as JSON rather than the human-readable per-node report.
- `check-quotes-extracts-bracketed-quotations` — The command checks text enclosed in `«…»`, `“…”`, and straight double quotes (`"…"`) against the node's source files, collapsing whitespace on both sides before comparison.
- `check-quotes-is-sqlite-only` — `api.check_quotes` raises `NotImplementedError("check_quotes is not supported with PostgreSQL")` when `pg_conninfo` is supplied; the feature has no PostgreSQL backend.

## Belief Maintenance Signals

- `readme-command-table-is-current` (or any belief asserting the README's documented flag set for `check-quotes`) — The current README row now also lists `--visible-to`, which was not part of this commit's diff, so a belief pinned to the exact flag list in this diff is partially outdated; the flag surface has grown.
- `check-quotes-exits-1-only-on-missing` — The README wording ("exits 1 on a missing one") omits the `--strict` path that also fails on `UNRESOLVED`; any belief derived solely from the README prose should be reconciled with `cmd_check_quotes`, which is the authoritative exit-code logic.
- No `reasons_search`-backed existing beliefs were retrieved (both queries returned "No reasons.db found"), so only generic doc-consistency beliefs are potentially affected.
