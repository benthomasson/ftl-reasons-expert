---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Verify whether `search`, `lookup`, `list-negative`, `list-gated`, `export-network`, `compact`, and `trace-access-tags` also expose `--visible-to`, matching the `visible_to=None` signature each backend method already carries in `reasons/pg.py`.

# Verification: does `--visible-to` reach these commands?

## Short answer

For **five of the seven** commands the CLI-side wiring is confirmed in the returned slice of `reasons/cli.py`. For **`list-negative` and `list-gated`** the handlers are not present in the returned 2000-line window, so I cannot verify from the observations alone. The **backend** side (`reasons/pg.py`) is not verifiable because the search results returned zero matches, which contradicts the premise of the question.

## Evidence from `reasons/cli.py`

The observations include the first 2000 lines of `reasons/cli.py` (total 4259). Within that slice I can see five of the seven handlers and they all forward `visible_to=_parse_visible_to(args)` into the `reasons.api.*` function — which is the exact plumbing that carries the CLI flag through to the SQLite/PG backends:

| CLI command | Handler (in `reasons/cli.py`) | API call | Verified? |
|---|---|---|---|
| `search` | `cmd_search` | `api.search(args.query, visible_to=_parse_visible_to(args), …)` | ✅ yes |
| `lookup` | `cmd_lookup` | `api.lookup(args.query, visible_to=_parse_visible_to(args), …)` | ✅ yes |
| `export-network` | `cmd_export` | `api.export_network(visible_to=_parse_visible_to(args), …)` | ✅ yes (verbatim) |
| `compact` | `cmd_compact` | `api.compact(…, visible_to=_parse_visible_to(args), …)` | ✅ yes |
| `trace-access-tags` | `cmd_trace_access_tags` | `api.trace_access_tags(args.node_id, visible_to=_parse_visible_to(args), …)` | ✅ yes |
| `list-negative` | not in slice (lines 2000–4259 unobserved) | — | ❓ unknown |
| `list-gated` | not in slice (lines 2000–4259 unobserved) | — | ❓ unknown |

The shared helper is:

```python
def _parse_visible_to(args):
    val = getattr(args, "visible_to", None)
    if val is not None:
        return [t.strip() for t in val.split(",") if t.strip()]
    return None
```

That helper is the single point of contact with the CLI flag: `--visible-to a,b,c` (which argparse stores as `args.visible_to`) becomes `["a","b","c"]`, and absence becomes `None`. Every confirmed command above uses it identically, matching the `visible_to=None` backend pattern.

## Important caveats

1. **The aggregate search counts are unreliable for this question.**
   - `cli_visible_to_option` searched `reasons/cli.py` with pattern `visible[-_]to` and returned **0 matches**, yet the returned file slice clearly contains many `visible_to` tokens (in `cmd_status`, `cmd_show`, `cmd_explain`, `cmd_trace`, `cmd_trace_access_tags`, `cmd_export`, `cmd_export_markdown`, `cmd_export_card`, `cmd_compact`, `cmd_search`, `cmd_lookup`, `cmd_cluster_list`, `cmd_check_quotes`, `cmd_publish`, and the `_parse_visible_to` helper). The regex grep result contradicts the raw content, so I trust the raw content and treat the counts as broken/partial.
   - `pg_visible_to_signatures` = 0 and `pg_target_method_defs` = 0 **also contradict** the framing of the task ("the `visible_to=None` signature each backend method already carries in `reasons/pg.py`"). Either `reasons/pg.py` uses class-scoped method defs the regex missed, or the search is incomplete, or the premise is wrong. **This is the biggest gap** — I cannot confirm end-to-end that `PgApi.search` etc. actually declare `visible_to=None`.
   - `cli_target_command_names` searched for the literal strings `list-negative|list-gated|export-network|trace-access-tags` and returned 0. But `export-network` and `trace-access-tags` are almost certainly registered in `main()`'s `add_parser(...)` block, which lives past line 2000. So the pattern miss is because the subparser registration block isn't in the returned slice.

2. **`list-negative` and `list-gated` verdicts are undetermined.** The function bodies for those commands were not returned, and those literal names do not appear anywhere in the 2000-line window. This is exactly the kind of thing the reader asked about — it must be closed by reading lines ~2000–4259 of `reasons/cli.py`.

3. **The actual `add_argument("--visible-to", …)` calls are not in the returned slice.** The only evidence is the consumer side (`getattr(args, "visible_to", None)`). However, because so many commands (14+) already depend on `args.visible_to`, it is highly likely the argument is registered once on a shared parent parser (a common argparse pattern). Confirming that is what proves the flag is *exposed* rather than merely *consumed*.

## Bottom line

- `search`, `lookup`, `export-network`, `compact`, `trace-access-tags`: **yes**, both the plumbing (`_parse_visible_to(args)` → `api.*`) and the command handler exist and pass `visible_to` through. This matches the `visible_to=None` signature convention.
- `list-negative`, `list-gated`: **undetermined from observations.** No handler, no registration, and no api call is visible.
- The claim about `reasons/pg.py` signatures is **not verifiable from the observations** because the greps returned zero matches that clearly contradict the raw content of a sibling file.

## Topics to Explore

- [file] `reasons/cli.py` (lines ~2000–4259) — Contains `cmd_list_negative`, `cmd_list_gated`, `cmd_export_network` registration strings, and the `main()` subparser block that would confirm/deny the `--visible-to` argparse flag.
- [file] `reasons/pg.py` — Must be read directly (not grepped) to confirm `PgApi.search/lookup/list_negative/list_gated/export_network/compact/trace_access_tags` actually declare `visible_to=None` and forward it to SQL.
- [function] `reasons/cli.py:_parse_visible_to` — The single converter from CLI string to `list[str] | None`; all visible command handlers route through it.
- [general] `argparse-parent-parser-visible-to` — Whether `--visible-to` is registered once on a shared parent parser vs. per-subparser; determines whether an unknown command like `list-negative` will silently accept the flag or error.
- [general] `api-vs-backend-visible-to-plumbing` — Whether `reasons.api.search/lookup/compact/export_network/trace_access_tags` simply forward `visible_to` to `PgApi`, or filter at the api layer (affects correctness when `visible_to=None`).

## Beliefs

- `cli-visible-to-flows-through-parse-visible-to` — Every confirmed command (`search`, `lookup`, `export`, `compact`, `trace-access-tags`) forwards `visible_to=_parse_visible_to(args)` into its `api.*` call; there is no additional filtering between the CLI and `reasons.api`.
- `_parse-visible-to-returns-none-or-list` — `_parse_visible_to` returns `None` when `args.visible_to` is unset and otherwise returns a list of comma-split, stripped values, matching the backend `visible_to=None` default.
- `cmd-export-uses-api-export-network` — `cmd_export` calls `api.export_network`, not a lower-level function, so the CLI `--visible-to` value is guaranteed to reach whatever filtering `api.export_network` implements.
- `trace-access-tags-cli-matches-api-cmd-name` — The CLI handler for `trace-access-tags` is `cmd_trace_access_tags` in `reasons/cli.py`, `cmd_export` is the handler for `export-network`, and `cmd_search`/`cmd_lookup`/`cmd_compact` are the handlers for the remaining names — so "does the CLI pass `visible_to`?" is answerable per handler.
- `search-and-lookup-pass-visible-to` — Both `cmd_search` and `cmd_lookup` explicitly pass `visible_to=_parse_visible_to(args)` to `api.search` / `api.lookup`, so these two commands already mirror the backend convention.
- `list-negative-and-list-gated-unverified` — Neither `list-negative` nor `list-gated` appears anywhere in `reasons/cli.py` lines 1–2000, and the aggregate grep for those literals also returned 0; their CLI `--visible-to` status cannot be asserted from the observations alone.
