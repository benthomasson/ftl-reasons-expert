---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/cli.py (ef34ec54)

Relevant — the current code still wires `check-quotes` into `api.check_quotes` with `visible_to=_parse_visible_to(args)`, and `_parse_visible_to` remains a shared CLI helper. The added `PermissionError` handling also matches the API tests showing that hidden tagged nodes raise when explicitly requested.

The change extends the existing access-tag visibility convention to `check-quotes`. Instead of parsing the new flag locally, the command reuses `_parse_visible_to(args)` and forwards the result to `api.check_quotes`. It also treats `PermissionError` as a normal CLI input/visibility failure, printing an error and exiting 1 rather than allowing an uncaught traceback. The API-level tests confirm the intended semantics: list mode filters out nodes not visible under `visible_to`, while explicitly requesting a hidden `node_id` raises `PermissionError`.

## Beliefs

- `check-quotes-implements-visible-to-access-tag-filter` — The `check-quotes` CLI passes `--visible-to` through to `api.check_quotes`, filtering checked nodes by access-tag visibility.
- `check-quotes-reuses-shared-visible-to-parser` — `cmd_check_quotes` parses the flag via the shared `_parse_visible_to(args)` helper, keeping visibility-flag behavior consistent across CLI commands.
- `check-quotes-converts-permission-error-to-cli-failure` — `cmd_check_quotes` catches `PermissionError` alongside `KeyError`/`ValueError`, prints `Error: ...`, and exits with status 1.
- `check-quotes-raises-permission-error-on-hidden-node` — `api.check_quotes` raises `PermissionError` when `node_id` targets a node not visible under the supplied `visible_to` tags; list mode instead filters hidden nodes out.
- `check-quotes-visible-to-is-subset-filter` — `--visible-to` uses access-tag subset semantics: untagged nodes are visible even with an empty tag set, while a node tagged `restricted` requires `restricted` in `visible_to`.

### Maintenance Signals

- `cmd-check-quotes-catches-only-keyerror-valueerror` — Outdated: the command now also catches `PermissionError`.
- `check-quotes-has-no-visibility-filtering` — Outdated: the CLI now supports `--visible-to` and forwards it to the API.
- `check-quotes-cli-does-not-use-shared-visible-to-parser` — Outdated: `cmd_check_quotes` now uses the shared `_parse_visible_to(args)` helper.
