---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/check_stale.py (3d48d593)

## Relevance

The diff is still relevant. The current `reasons/check_stale.py` contains the new helpers `_split_lines`, `_text_lines`, `_range_hash`, `count_lines`; `hash_lines` and `locate_pinned_lines` both return `None` on binary/non‑UTF‑8/out‑of‑range input; `store_source_hashes` drops an invalid `pinned_lines_hash`; `git_pinned_lines_hash` exists and is used from `check_stale`; and `pin_lines` performs the past‑end validation and now calls `store_source_hashes` unconditionally when a path resolves.

## Beliefs

- `pinned-lines-range-past-end-is-rejected` — `pin_lines` raises `ValueError` when `line_end` exceeds the file's line count, but only when the source path resolves; unresolvable paths skip the check. This prevents pinning a range whose hash would be the constant hash of an empty slice (which never changes, so such a pin always looked fresh after edits).

- `hash-lines-returns-none-for-unhashable-content` — `hash_lines` (and `_range_hash`) returns `None` when the range runs past the end, the data contains a NUL byte, or the data is not valid UTF‑8. A `None` lines hash means the whole file decides staleness rather than line text.

- `store-source-hashes-drops-invalid-lines-hash` — `store_source_hashes` removes any existing `pinned_lines_hash` when `hash_lines` yields `None`, so a previously stored hash cannot keep judging a binary/non‑UTF‑8/out‑of‑range pin by its lines.

- `git-pinned-lines-hash-uses-git-show` — For older pins lacking a lines hash under `git_aware`, `git_pinned_lines_hash` reads the file as it stood at `pinned_sha` via `git show {sha}:./{name}` and hashes the range; the resulting hash is only stored when the text still stands at the pinned numbers now (fresh verdict). This replaces mapping diff hunks as the fallback.

- `binary-diff-returns-none-and-whole-file-decides` — `git_locate_pinned_lines` decodes `git diff` output with `errors="replace"` and returns `None` when the diff contains a "Binary files" line, causing callers (`file_lines_changed_since`, `check_stale`) to fall back to whole‑file content hashing instead of hunk mapping.

## Maintenance signals

No existing `pinned_lines_hash` beliefs were found via search, so no direct invalidation. Potentially affected kinds of beliefs (if present elsewhere):
- Any belief stating `pin-lines` accepts arbitrary/out‑of‑range line ranges — now invalid: it raises `ValueError` when the file is readable and the range exceeds its length.
- Any belief stating the `--git` path for older pins judges via diff-hunk mapping — now invalid: it reads pinned text with `git show` and judges by the stored lines hash, storing it only when the text stands at the pinned numbers.
- Any belief that `pinned_lines_hash` is always a 64‑hex string — now invalid: it may be absent (binary/non‑UTF‑8/past‑end), and `hash_lines` returns `str | None`.
