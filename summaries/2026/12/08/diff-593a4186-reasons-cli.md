---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (593a4186)

Relevant — the current `cmd_check_stale` body still contains the moved-lines reporting, `lines_unhashed`/`lines_backfilled` handling, MOVED output, conditional summary count, and stale-only exit behavior. The observed `api.check_stale` body also still separates `lines_moved` into `moved` and excludes it from `stale`/`stale_count`.

## Beliefs

- `api-check-stale-separates-moved-from-stale` — `api.check_stale` classifies `lines_moved` results into a separate `moved` list, excluding them from `stale` and `stale_count`.
- `moved-pinned-lines-do-not-trigger-stale-exit` — `cmd_check_stale` exits with status 1 only when true stale nodes remain, not when the only findings are moved pinned lines.
- `check-stale-output-reports-lines-hash-health` — `api.check_stale` returns `lines_unhashed` and `lines_backfilled` to expose pinned nodes without a lines hash and the number of lines hashes stored during the call.
- `moved-output-provides-repin-command` — The CLI prints each moved node's old/new line ranges and a `reasons pin-lines <node_id> <start> <end>` command for re-pinning.
- `moved-summary-is-conditional` — The CLI summary includes a moved count only when `moved` is non-empty and computes fresh nodes as `checked - stale - moved`.

No maintenance signals detected.
