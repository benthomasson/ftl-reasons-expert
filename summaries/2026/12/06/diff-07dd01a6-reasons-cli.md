---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/cli.py (07dd01a6)

## Step 1: Relevance

Relevant. The current `reasons/cli.py` still contains `cmd_check_quotes` at line 1172, the `api.check_quotes(...)` call at line 1175, and the `"check-quotes": cmd_check_quotes` dispatch entry at line 4214. `reasons/api.py` still delegates to `reasons/check_quotes.py::check_quotes`, and `tests/test_check_quotes.py` exercises the behavior (statuses, pieces, pinned lines, `visible_to`, PG rejection). The diff's effects are intact.

## Step 2: Extraction

This change adds a no-LLM verification command. Key design decisions visible in the diff + observations:

- Verification is purely textual: extraction of quoted spans is done in `reasons/check_quotes.py`, and the API layer only resolves nodes/sources and delegates. The commit explicitly says "A literal check with no model."
- The command is gated behind `_require_sqlite`, and `api.check_quotes` raises `NotImplementedError` when PostgreSQL is requested — so the feature is deliberately SQLite-only.
- Result shape is a contract: `counts` keyed by `FOUND`/`FOUND ELSEWHERE`/`MISSING`/`UNRESOLVED`, plus `nodes`, `nodes_checked`, `min_length`; per-node `node_id`, `truth_value`, `unresolved_sources`, `quotations`; per-quotation `quote`, `status`, `source`, `line`, `pinned_lines`, and `pieces` (each with `text`, `status`, `line`). The CLI formats directly off these keys, so any producer must preserve them.
- Pinned line ranges are a search *preference*, not a hard constraint: they're searched first and then the whole file, which is exactly what produces the `FOUND` vs `FOUND ELSEWHERE` distinction (confirmed by `test_pieces_in_order_only_across_the_pin` expecting `FOUND ELSEWHERE`).
- Ellipsis-bearing quotations are decomposed into ordered pieces; order matters (`test_pieces_in_reverse_order_are_missing` → `MISSING`) and one missing piece poisons the whole quotation.
- Exit code policy: nonzero on any `MISSING`, and on `UNRESOLVED` only when `--strict` is passed — so unresolved sources (no file) are warnings by default, failures under strict.

## Beliefs

- `check-quotes-is-literal-source-substring-check` — `check-quotes` verifies quotations with no model by whitespace-collapsed, case-sensitive substring search of the quoted text in the node's source files (`node.source` plus `add-source` entries), and reports `MISSING` when the collapsed text is absent (even when only casing differs).
- `check-quotes-requires-sqlite-backend` — `api.check_quotes` raises `NotImplementedError` for PostgreSQL and the CLI calls `_require_sqlite(args, "check-quotes")`, so the command never runs against a PG backend.
- `check-quotes-result-contains-counts-and-per-node-quotations` — The API returns a dict with `counts` (keys `FOUND`, `FOUND ELSEWHERE`, `MISSING`, `UNRESOLVED`), `nodes_checked`, `min_length`, and `nodes`, each node carrying `node_id`, `truth_value`, `unresolved_sources`, and `quotations` whose entries expose `quote`, `status`, `source`, `line`, `pinned_lines`, and `pieces`; the CLI formatter reads these exact keys.
- `pinned-lines-cause-found-elsewhere-classification` — Sources pinned via `pinned_lines` or a `:N` / `:N-M` path suffix are searched within the pinned lines first and then the whole file, so a match outside the pin is reported as `FOUND ELSEWHERE` rather than `MISSING`.
- `check-quotes-exit-code-is-1-on-missing-or-strict-unresolved` — The command exits 1 when `counts["MISSING"] > 0`, or when `--strict` is set and `counts["UNRESOLVED"] > 0`; without `--strict`, unresolved sources do not fail the run.

## Belief Maintenance Signals

No maintenance signals detected — no existing beliefs were retrievable (the belief store at `/home/forge/repo/reasons.db` was absent in this environment), so no prior claims could be checked against this change.
