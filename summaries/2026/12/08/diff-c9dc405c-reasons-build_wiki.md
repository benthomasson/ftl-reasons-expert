---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/build_wiki.py (c9dc405c)

## Step 1: Relevance Check

The diff is still relevant. The current `reasons/build_wiki.py` still:

- imports `hashlib` and `json` (added by this diff),
- contains the `write_pages` function (referenced by `reasons/api.py` at line 4022/4029 and by the docstring of `build_wiki`, with a context snippet ending in a returned cleanup dict),
- keeps `build_wiki` delegating to `write_pages` (its docstring explicitly points at that path).

Some details have evolved (the cleanup dict in the current code ends with `"overwritten": ..., "left": ...` rather than the diff's `"removed": ..., "kept": ...`, and the imports gained `tempfile`), but the core mechanism introduced by this commit — manifest-based tracking and safe removal of stale pages — is still present. So the change's design and invariants are still meaningful.

## Beliefs

- `build-wiki-records-written-files-in-manifest` — Every `build_wiki` run writes a JSON manifest named `.build-wiki-manifest` mapping each written file name to the SHA-256 of its bytes, so the next build can distinguish files it owns from files it doesn't.

- `stale-page-removal-requires-unchanged-hash` — A file named in the previous manifest is deleted only when the current build did not write it and its SHA-256 still matches the recorded hash; a page edited by hand is therefore kept rather than removed.

- `stale-page-removal-is-limited-to-owned-top-level-markdown` — Only regular `.md` files directly inside `output_dir` that appear in the previous manifest are eligible for deletion; absolute paths, subdirectories, `..`, symlinks, non-`.md` names, and the manifest itself are never removed.

- `manifest-write-is-atomic` — The manifest is written to `.build-wiki-manifest.tmp` and installed with `os.replace`, so an interrupted build cannot leave a partial manifest that would corrupt the next build's cleanup decisions.

- `build-wiki-cleanup-reports-removed-and-kept` — `write_pages` surfaces the cleanup outcome to callers (the diff returns `removed`/`kept`; the current code reports analogous `overwritten`/`left` sets) so the CLI can list what was deleted from the output directory and what was left in place.

## Maintenance Signals

- `build-wiki-cleanup-reports-removed-and-kept` — The current `write_pages` returns `{"overwritten": ..., "left": ...}` instead of the diff's `{"removed": ..., "kept": ...}`. Any existing belief or caller relying on the exact keys `removed`/`kept` from `build_wiki`/`write_pages` is now outdated; the reporting vocabulary was renamed/expanded in a later commit.

- Beliefs describing the manifest's internal shape (an `about` string plus a sorted `files` dict) should be treated as soft: the manifest format is an implementation detail the code may revise, and the current file’s structure around `write_pages` has visibly changed since this commit.
