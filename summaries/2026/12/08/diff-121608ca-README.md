---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (121608ca)

## Step 1: Relevance Check

The diff is still relevant. The current `README.md` content shown above contains the updated `reasons search` line ("OUT nodes are left out unless `--show-out`, and stderr says how many matched") and the updated `reasons lookup` line ("OUT nodes as for `search`"). The underlying implementation also matches the commit's description: `api.search`/`api.lookup` have the new `out_hidden` parameter, `_note_out_hidden` exists (api.py:3107–3109), the CLI `cmd_search`/`cmd_lookup` collect `out_hidden` and call `_print_out_hidden` (cli.py around 1414–1427 and 1520–1526), and tests exist in `tests/test_lookup_id_and_hidden_out.py`. The change's effects are visible in the current code.

## Beliefs

- `api-search-and-lookup-accept-out-hidden-list` — Both `api.search` and `api.lookup` take an optional `out_hidden: list[str]` parameter that is extended with the IDs of OUT nodes matching the query when `include_out=False`; `_note_out_hidden` centralizes the append so a sentinel `None` simply disables reporting.
- `cli-reports-out-hidden-count-on-stderr` — The `search` and `lookup` CLI commands print "N matching nodes are OUT; add --show-out" to stderr via `_print_out_hidden` after calling the API, leaving stdout formatting unchanged for every `--format` value.
- `out-hidden-respects-visible-to` — Nodes counted in `out_hidden` must pass the same `visible_to`, namespace, and tag filters as visible results, so access-tagged nodes hidden by `--visible-to` are never disclosed through the OUT-hidden count.
- `out-hidden-counts-before-pagination` — `out_hidden` reflects matched OUT nodes before `limit`/`offset` are applied (`search`) and before the 20-row display cut (`lookup`), so the reported count is stable regardless of pagination/formats.
- `out-hidden-is-sqlite-backend-only` — `out_hidden` is populated only on the SQLite path; when `pg_conninfo` is given, `search`/`lookup` dispatch to PG and ignore `out_hidden`, and `search` additionally suppresses counting for queries with no word characters unless `--regex` is set (to avoid counting every OUT node).

## Belief Maintenance Signals

- `search-lookup-silently-exclude-out-nodes` — Any belief stating that `search`/`lookup` omit OUT nodes with no diagnostic is now wrong: the commands emit an OUT-hidden count on stderr, so beliefs about their "silent" behavior should be updated to reflect `--show-out` reporting.
- `api-search-lookup-return-only-formatted-string` — Beliefs describing `api.search`/`api.lookup` as returning only a formatted string and exposing no way to learn which OUT nodes were filtered out are outdated; the `out_hidden` list parameter is a new out-parameter contract.
- `no existing beliefs found via reasons_search` — The observation query ("search lookup OUT nodes --show-out stderr out_hidden") returned "No results found," indicating no prior belief recorded this feature; consider adding `cli-reports-out-hidden-count-on-stderr` as the canonical belief for it.
