---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (3d48d593)

## Step 1: Relevance Check

The diff is to `README.md` and simply updates two rows of the Commands table (`check-stale` and `pin-lines`). The current file content shows the post-change text is still present verbatim ("refused past the file's end", "`--git` takes it from the pinned commit…", "Binary or non-UTF-8 files are checked whole"). The observations also confirm the underlying code (`pin_lines` raising `ValueError` for out-of-range pins, `hash_lines` returning `None`, `git_pinned_lines_hash`, the `git_aware` branch in `check_stale`) matches the commit message. So the diff is **relevant**.

## Step 2: Explanation

The change fixes a correctness hole in line pinning. Previously `pin-lines` accepted a range past the end of the file; `hash_lines` would then hash an empty slice, whose SHA-256 never changes — so the node would read "fresh" after any edit. The fix has three parts:

1. **Bounds enforcement at pin time**: `pin_lines` counts lines when the source resolves and raises `ValueError` for `line_end > total`. Where the file can't be read, no lines hash is stored and the whole file decides — the old fallback.
2. **No lines hash for unusable text**: `hash_lines` / `_text_lines` return `None` for binary or non-UTF-8 files (and for short ranges), so those pins never get a `pinned_lines_hash`; `store_source_hashes` also pops a stale one on re-hash. Such nodes are always judged by the whole-file hash, avoiding line-by-line false freshness.
3. **Legacy pins under `--git`**: a pin with `pinned_sha` but no lines hash now reads the pinned text via `git show <sha>:./<file>` (`git_pinned_lines_hash`) and runs `locate_pinned_lines`, rather than mapping diff hunks. It only trusts that text where it still stands at the pinned numbers; otherwise nothing is stored and the whole file decides, since an older pin's numbers may refer to a newer file. Once a lines hash exists, the hash path and `--git` path agree.

The README changes document these guarantees: pins are refused past EOF, `--git` sources legacy pins from the commit, `--upgrade-hashes` only from an unchanged file, and binary/non-UTF-8 files are checked whole.

## Beliefs

- `pin-lines-refuses-past-end` — `pin_lines` raises `ValueError` when the resolved source file can be read and `line_end` exceeds its line count, preventing pins whose empty-slice hash would make the node permanently "fresh".
- `lines-hash-absent-for-binary-or-non-utf8` — `hash_lines` returns `None` for binary, non-UTF-8, or past-end ranges, so such pins have no `pinned_lines_hash` and `check_stale` falls back to whole-file hashing.
- `check-stale-git-path-reads-pinned-text-from-pinned-sha` — For a pin with `pinned_sha` but no lines hash, `--git` obtains the text via `git show <pinned_sha>:./<file>` (`git_pinned_lines_hash`) and stores that hash only when `locate_pinned_lines` reports `fresh` at the pinned numbers.
- `stale-rehash-drops-invalid-lines-hash` — `store_source_hashes` removes a stored `pinned_lines_hash` when re-hashing a file that is binary or non-UTF-8, so a file that turns binary is never judged line by line.
- `check-stale-hash-and-git-paths-converge` — Once a `pinned_lines_hash` exists, the whole-file hash path and the `--git` path return the same staleness verdict; they differ only for legacy pins, where `--git` may read unchanged lines as fresh.

## Belief Maintenance Signals

- `pin-lines-accepts-arbitrary-ranges` — Invalidated: `pin-lines` now rejects ranges past the file's end when the file is readable; any belief implying unbounded line ranges was true of the old behavior only.
- `check-stale-git-uses-diff-hunks` — Outdated: `--git` no longer maps diff hunks for pins without a lines hash; it reads the pinned text from `pinned_sha` and locates it, so beliefs about hunk-based judgment for pinned nodes should be revised.
- `pinned-lines-hash-always-stored` — Outdated: binary/non-UTF-8 files and past-end (unreadable-file) pins deliberately store no `pinned_lines_hash`; the returned dict's `lines_hash` boolean can be `False`.
