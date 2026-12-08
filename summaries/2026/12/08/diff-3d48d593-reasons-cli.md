---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (3d48d593)

## Step 1: Relevance Check

The diff is still relevant. The observations confirm the changed code is present in the current codebase:

- `reasons/cli.py:1346` still contains `if not result.get("lines_hash"):` — the exact addition in `cmd_pin_lines`.
- `reasons/check_stale.py` still uses `pinned_lines_hash` throughout (lines 89–294, 763), including the `--git` path backfilling a hash from `pinned_sha` (lines 252–266), dropping a stored hash on re-hash (lines 128–132), and re-hashing the file in `pin_lines` (line 718 docstring).
- The `--git` and `--upgrade-hashes` arguments still drive `check-stale`, matching the CLI messaging change.

The diff's effects (messaging, invariant around line ranges, git-path behavior) are still visible.

## Step 2: Beliefs

The change addresses a subtle correctness bug in the pinned-lines staleness system: an empty slice hash is a constant, so a past-end pin was silently "fresh" forever after any edit. It also unifies the two staleness paths (hash-based vs. git-diff-based) so they agree, by having `--git` reconstruct pinned text from the pinned commit rather than infer it from diff hunks. For binary/non-UTF-8 content, the design deliberately refuses a lines hash so the whole-file hash governs.

The CLI changes are user-facing extensions of those invariants: surfacing when no lines hash was stored (`cmd_pin_lines`), and pointing users at `--git` as an alternate way to backfill one.

## Beliefs

- `pin-lines-rejects-out-of-range-slices` — pin-lines now errors on a line range past the end of a readable file instead of storing a hash of an empty slice, which would otherwise never change and make the node perpetually appear fresh.
- `binary-or-non-utf8-files-have-no-lines-hash` — Files that are binary or not UTF-8 (and pinned versions likewise) get no `pinned_lines_hash`, and a previously stored one is dropped on re-hash, so such nodes are always judged against the whole-file hash.
- `git-check-stale-backfills-lines-hash-from-pinned-sha` — When a pin has no lines hash, `check-stale --git` reads the pinned text via `git show <pinned_sha>` and stores its hash, then judges lines exactly like the non-git path (rather than mapping diff hunks), so both paths agree.
- `pin-lines-hashes-file-and-lines-from-one-read` — pin-lines re-hashes the source file so the file hash and the lines hash are derived from a single content read, keeping the two hashes mutually consistent.
- `git-diff-decoded-with-replacement-binary-counts-stale` — `git diff` output is decoded with replacement rather than strict UTF-8, and a binary diff is treated as a staleness change.

## Belief Maintenance Signals

No existing beliefs were found via `reasons_search` for "pin-lines lines hash check-stale --git stale". However, this change may invalidate beliefs in these categories if they exist:

- `pin-lines-accepts-arbitrary-line-ranges` — Invalidated: pin-lines now refuses ranges past the end of a readable file.
- `git-check-stale-uses-diff-hunks-for-pinned-lines` — Invalidated/refined: when no lines hash exists, `--git` now reads pinned text from the pinned commit rather than relying on diff hunk mapping.
- `pinned-lines-hash-always-stored-for-pins` — Invalidated/refined: binary and non-UTF-8 sources intentionally store no lines hash; `pin-lines` now reports this via `result["lines_hash"] is False`.
