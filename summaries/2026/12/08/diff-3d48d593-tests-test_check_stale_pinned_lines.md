---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_check_stale_pinned_lines.py (3d48d593)

## Step 1: Relevance Check

The diff is still relevant. The current file imports `map_lines_through_hunks`, `hash_sources`, etc., and the new test classes (`TestMapLinesThroughHunks`, `TestPinOutsideFile`, `TestBinaryAndUndecodable`, `TestPinLinesRehashesFile`, `TestUnhashableAfterTheFact`) appear in the current file, showing the change's effects remain in place.

## Step 2: Beliefs

The commit fixes a subtle correctness bug: an empty-or-out-of-range line slice always hashes to the same value (`sha256(b"")`), so a node pinned past the end of a file looked "fresh" forever once the pinned lines were gone. The change makes `pin_lines` refuse out-of-range pins where it can read the file, and removes the line hash entirely for ranges/files that cannot be reliably hashed (past-end, binary, non-UTF-8). It also unifies the `--git` and hash staleness paths: instead of translating diff hunks, the git-aware path now reconstructs the pinned text via `git show <pinned_sha>:<path>`, hashes it, and applies the same line comparison the hash path uses — so both paths produce identical verdicts. `pin_lines` also re-hashes the source so `source_hash` and `pinned_lines_hash` derive from the same file content.

## Beliefs

- `pin-lines-refuses-out-of-range-ranges` — `pin_lines` raises `ValueError` and leaves `pinned_lines` unset when the requested end line exceeds the file's line count (when the file can be read).
- `unhashable-line-slices-have-no-lines-hash` — Binary files, non-UTF-8 content, and past-end slices produce no `pinned_lines_hash`, and an existing one is dropped on re-hash so the whole file decides staleness.
- `git-aware-staleness-reads-pinned-text-via-git-show` — For pins without a lines hash, the `--git` path reads the pinned content from `pinned_sha` with `git show`, stores its hash, and judges lines exactly as the hash path does rather than mapping diff hunks.
- `git-diff-decodes-with-replacement-and-binary-means-changed` — `git diff` output is decoded with `errors="replace"`, and a binary diff is treated as a line change.
- `pin-lines-rehashes-from-single-content` — `pin_lines` refreshes `source_hash` from the same file read used for the lines hash, so both hashes reflect one content version.
- `lines-moved-maps-hunks-boundary-sensitively` — `map_lines_through_hunks` returns `None` (changed) for insertions or edits at the exact boundary between pinned lines, while pure shifts above/below preserve the moved range.

## Maintenance Signals

- `git-aware-check-uses-diff-hunk-mapping` — This belief, if it exists, is invalidated for pins without a lines hash: the `--git` path no longer maps diff hunks in that case, instead reading the pinned text via `git show` and using the line-hash comparison. Any belief asserting that the git path always uses hunk mapping should be revised to note the `git show` fallback.
- `empty-line-slice-hash-is-stable-freshness-signal` — Any belief treating an empty/missing line slice as a legitimate freshness signal must be retired; out-of-range pins now intentionally carry no lines hash so the whole file decides.

No existing beliefs were found via search to reference directly.
