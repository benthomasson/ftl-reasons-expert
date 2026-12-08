---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (593a4186)

## Step 1: Relevance Check

The diff is still relevant. The current `README.md` retains both edits introduced by this commit: the expanded `check-stale` row that documents MOVED behavior for pinned lines, and the added `reasons pin-lines ID START END` command row. The behavior described by the commit is also still live in the codebase (`api_check_stale_body` returns `moved`, `lines_unhashed`, and `lines_backfilled`; `cli_cmd_check_stale_body` prints `MOVED` and only exits 1 on stale; `check_stale` core emits `lines_moved` results). The README has since grown a longer `check-stale` description, but the substance of this change remains.

## Step 2: Extraction Notes

The commit solves a false-positive problem: a node pinned to lines was flagged stale whenever the file hash changed, even if the pinned text merely shifted. The change makes line-pinned staleness depend on the *text* of the pinned lines, not the whole-file hash. Nodes whose text moved are surfaced separately as `moved`, excluded from `stale`/`stale_count`, and the CLI presents them with old/new line numbers plus a ready-to-run re-pin command. Crucially, the exit status stays reserved for actual staleness, and new counters expose pin coverage (`lines_unhashed`) and backfill activity (`lines_backfilled`).

## Beliefs

- `check-stale-moved-excludes-stale` — `api.check_stale` classifies pinned nodes whose text is unchanged but now at different lines as `lines_moved`, listing them under the `"moved"` key and keeping them out of `"stale"` and `stale_count`.

- `check-stale-exit-status-reflects-stale-only` — The `check-stale` CLI command exits with status 1 only when there are stale nodes; the presence of moved nodes alone does not produce a non-zero exit.

- `check-stale-returns-lines-backfill-counters` — `api.check_stale` returns `lines_unhashed` (pinned nodes still checked against the whole file for lack of a lines hash) and `lines_backfilled` (count of lines hashes stored during the call), computed from `count_unhashed_pins` before and after the check.

- `moved-result-enables-repin-guidance` — Each `lines_moved` result carries `old_lines`, `new_lines`, and `matches`, and the CLI prints a `reasons pin-lines ID START END` re-pin command derived from the new line numbers.

- `pinned-node-stale-definition` — A node pinned to lines is stale only when the text of those lines changed; if its text is found elsewhere in the file it is reported as MOVED rather than stale.

## Belief Maintenance Signals

- Any existing belief describing `check-stale` as a whole-file hash comparison for all nodes is now outdated — line-pinned nodes are judged by the text of their pinned lines, and whole-file hashing only applies to unpinned nodes or pins lacking a lines hash.
- Any belief asserting `check-stale` exits non-zero whenever any result is reported is now wrong — the exit status depends on stale nodes only, not moved ones.
