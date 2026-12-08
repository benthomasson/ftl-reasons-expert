---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (de529ec4)

## Step 1: Relevance Check

The diff modifies the `description` string of the `check-stale` subparser in `reasons/cli.py`. The current file still contains a `main()` function with `argparse` subparser construction (`sub.add_parser(...)`) and the file is structurally consistent with the diff context. The changed help text documents behavior that the commit message says was deliberately changed. This diff is therefore **still relevant** — the documentation change remains in the current code (or at minimum is not contradicted), and it reveals a substantive behavioral decision.

## Step 2: Analysis

The visible diff only rewrites the `check-stale` help string, but the commit message describes the real change it documents: how `--git` treats pins made *before* lines hashes existed. The key insight is a subtle conflation bug: a node pinned to lines on an already-pinned node may reference a file version *newer* than its `pinned_sha`. Reading text at `pinned_sha` therefore returns text that doesn't correspond to the pinned line numbers, and storing that hash causes a spurious "re-pin to wrong lines" recommendation. The fix is conditional: only store the hash from `pinned_sha` when that text actually still stands at the pinned line numbers today; otherwise store nothing and fall back to whole-file checking (the pre-existing behavior).

## Beliefs

- `check-stale-git-hash-storage-requires-pinned-lines-match` — The `check-stale --git` option stores a lines hash derived from `pinned_sha` only when that text still stands at the node's pinned line numbers in the current file; otherwise it stores no hash.
- `check-stale-missing-lines-hash-falls-back-to-whole-file` — A pin with no lines hash (including one where `--git` declines to store it) is judged stale against the whole file rather than by line range.
- `check-stale-distinguishes-moved-from-stale` — Text found at different line numbers than pinned is reported as MOVED and does not count as stale; only changed text at the pinned lines counts as stale.
- `pin-lines-file-may-be-newer-than-pinned-sha` — A pin-lines node on an already-pinned node can reference a file version newer than its `pinned_sha`, so reading text at `pinned_sha` may return the wrong lines.
- `check-stale-binary-and-non-utf8-checked-whole` — Binary or non-UTF-8 files are always checked whole, bypassing line-hash comparison.

## Maintenance signals

No existing beliefs were found via `reasons_search` for `check-stale`, `pin-lines`, `pinned_sha`, `lines hash`, or `--git`. Any existing belief asserting that "`check-stale --git` always stores the hash read from `pinned_sha`" would now be outdated — the hash is stored only on a *fresh verdict* (text matches the pinned lines today). A belief that "a missing lines hash is filled by `--git`" should be narrowed to "only filled when the pinned text still occupies the pinned lines."
