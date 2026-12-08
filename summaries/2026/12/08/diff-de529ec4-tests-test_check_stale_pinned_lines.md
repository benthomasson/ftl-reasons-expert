---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_check_stale_pinned_lines.py (de529ec4)

The diff is still relevant. The renamed/added tests appear in the current test file, and the observed `check_stale` implementation contains the corresponding behavior: for a git-aware pin with `pinned_lines` but no `pinned_lines_hash`, it reads the old text from `pinned_sha`, verifies it with `locate_pinned_lines`, and stores `pinned_lines_hash` only when the verdict is fresh.

## Beliefs

- `legacy-git-pin-backfill-requires-fresh-placement` — For a git-aware node with `pinned_lines` but no `pinned_lines_hash`, `check_stale` stores the hash read from `pinned_sha` only when those lines are currently fresh at the pinned numbers.
- `legacy-git-pin-falls-back-to-whole-file` — When the legacy git path is not fresh at the pinned numbers, it discards the lines-based verdict, so whole-file hash comparison decides and may report `content_changed` instead of `lines_moved`.
- `pinned-sha-and-pinned-lines-can-be-inconsistent` — The code assumes `pinned_sha` may predate the stored line numbers for older pins, so text from `pinned_sha` is not trusted unless it still occupies the pinned range today.
- `stale-legacy-git-pin-does-not-bump-pinned-sha` — A legacy git pin that is not fresh at its pinned numbers leaves `pinned_sha` unchanged and stores no `pinned_lines_hash`.
- `git-pinned-lines-hash-returns-none-on-unreadable-ranges` — `git_pinned_lines_hash` returns `None` for git errors, binary/non-UTF-8 content, or a range past the file end, which triggers the whole-file fallback.

## Maintenance Signals

No existing beliefs were found via `reasons_search` for `pinned_lines_hash`, so no maintenance signals detected.
