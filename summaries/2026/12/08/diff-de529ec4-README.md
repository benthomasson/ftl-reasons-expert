---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (de529ec4)

## Step 1: Relevance Check

The diff to `README.md` (the `check-stale` command description) is still present verbatim in the current `README.md` — the changed line reads "…`--git` takes it from the pinned commit where that text still stands at the pinned lines, `--upgrade-hashes` from an unchanged file…". The code it documents still exists in `reasons/check_stale.py` (`check_stale` lines 254-266, `git_pinned_lines_hash` at 536, the `test_git_path_without_lines_hash_agrees_on_fresh_only` test at 379). The diff **IS** still relevant.

## Beliefs

- `check-stale-git-stores-legacy-hash-only-on-fresh` — In the `--git` path for a pin lacking `pinned_lines_hash`, the lines hash read from `pinned_sha` via `git show` is stored in node metadata only when `locate_pinned_lines` reports `status == "fresh"` (the text still stands at the pinned numbers today); otherwise `verdict` is set to `None` and nothing is stored.

- `legacy-pin-numbers-may-postdate-pinned-sha` — A pin set before lines hashes existed can number lines in a file newer than `pinned_sha` (e.g., `pin-lines` applied to an already-pinned node), so the text read at `pinned_sha` is not necessarily the text the pin was meant to reference.

- `unstored-legacy-lines-hash-falls-back-to-whole-file` — When no lines hash is available for a legacy pin, `check_stale` falls through to `hash_file(path)` comparison against `node.source_hash`, so the whole file decides staleness (pre-existing behavior preserved).

- `git-and-hash-paths-agree-on-freshness` — The invariant established/made testable is that once a `pinned_lines_hash` exists, the `--git` path and the hash-only path reach the same freshness verdict; for an older pin they differ only by `--git` reading unchanged-at-pinned-lines text as fresh. Enforced by `test_git_path_without_lines_hash_agrees_on_fresh_only`.

- `pinned-lines-hash-presence-selects-verdict-path` — The presence of `pinned_lines_hash` in node metadata is the switch that decides whether `check_stale` uses `locate_pinned_lines` directly (with the stored hash) or must first derive/validate a hash via `git_pinned_lines_hash` and only then consult `locate_pinned_lines`.

## Maintenance signals

- `check-stale-takes-lines-hash-from-git-pinned-sha` — Any belief asserting the old behavior ("`--git` takes the lines hash from the pinned commit and stores it") must be narrowed: the hash is now stored only on a fresh verdict, never unconditionally.
- `stale-check-fully-trusts-git-show-pinned-sha` — Beliefs claiming the `--git` path always trusts `git show pinned_sha` as the pinned text are outdated; trust is now conditional on that text matching the current file at the pinned lines.
- No existing beliefs were surfaced by `reasons_search` for `check-stale --git pinned_sha lines hash re-pinning` or `pin-lines lines hash upgrade-hashes pinned_sha`; only the generic kinds above need reconciling.
