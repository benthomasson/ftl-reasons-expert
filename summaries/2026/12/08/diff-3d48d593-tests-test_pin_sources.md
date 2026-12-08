---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_pin_sources.py (3d48d593)

The diff is still relevant: the current `pin_lines` implementation contains the past-the-end validation (`count_lines` + `ValueError`), and the observed test contexts show the added setup content in `tests/test_pin_sources.py`.

## Beliefs

- `pin-lines-rejects-line-ranges-past-eof` — When the source file can be read, `pin_lines` raises `ValueError` if `line_end` exceeds the file’s line count instead of accepting the range and storing an empty-slice lines hash.
- `pin-lines-rehashes-file-with-line-hash` — `pin_lines` refreshes the source file hash and pinned-lines hash together from the same file content, so the two hashes are derived consistently.
- `missing-lines-hash-falls-back-to-pinned-text` — In git-aware checks, a pin without `pinned_lines_hash` is judged by reading the pinned text from `pinned_sha` via `git show`, hashing those lines, and using the same line-hash decision path as ordinary pins rather than mapping diff hunks.
- `binary-or-non-utf8-pins-get-no-lines-hash` — Binary or non-UTF-8 source files/versions do not retain a `pinned_lines_hash`, and any stored one is dropped on re-hash so such pins are never decided line-by-line.
- `git-diff-binary-counts-as-change` — Git diff output is decoded with replacement, and a binary diff is treated as a change rather than a parse error or no-change result.

## Maintenance Signals

No maintenance signals detected.
