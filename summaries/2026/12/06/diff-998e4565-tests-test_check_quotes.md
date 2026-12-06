---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: tests/test_check_quotes.py (998e4565)

The added test file is still present and expanded in the current tree, and the commit’s tests still exercise the current `check-quotes` implementation. The diff is relevant: it codifies the command’s matching semantics, source resolution behavior, pinned-line handling, and CLI/API contracts.

## Beliefs

- `quotations-are-matched-as-outermost-spans` — Nested quotation marks remain literal content of the outer quotation; only outermost spans in «…», “…”, or straight double quotes are extracted and checked.
- `ellipsis-quotations-require-ordered-piece-matches` — Quoted text split at an ellipsis is checked as pieces, and the quotation is `FOUND` only if every surviving piece appears in the source in order.
- `pinned-lines-mismatch-yields-found-elsewhere` — If a quotation is absent from its pinned line range but exists elsewhere in the source, it is reported as `FOUND ELSEWHERE` with the actual line while preserving the original `pinned_lines`.
- `check-quotes-cli-exit-code-1-on-missing-or-strict-unresolved` — The CLI exits with code 1 when any quotation is `MISSING`, or when `--strict` is set and any quotation is `UNRESOLVED`; `UNRESOLVED` alone otherwise exits 0.
- `api-check-quotes-is-read-only-and-sqlite-only` — `api.check_quotes` does not write to the database and raises `NotImplementedError` when PostgreSQL connection info is supplied.

No maintenance signals detected.
