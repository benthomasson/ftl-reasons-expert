---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Reproduce with `ln -s target link && git add link`, then inspect `git ls-files -s` and `git cat-file -p :link`.

# Reproducing and reading `ln -s target link && git add link`

The three commands are a minimal probe for a fact about Git that trips people up: **Git never dereferences a symlink when staging it. It stores the link itself as a blob, with the target path as the blob's bytes.** The two inspection commands read that back out.

## What each command tells you

1. `ln -s target link` — creates a symlink named `link` whose contents (as the OS sees it via `readlink`) are the string `target`. Nothing is copied.
2. `git add link` — stages the *symlink entry*, not the file `target` names. This succeeds even if `target` does not exist, because Git never follows the link.
3. `git ls-files -s` — prints one line per staged entry: `<mode> <blob-sha> <stage>\t<path>`. For a symlink you see mode **`120000`**, distinct from `100644` (regular), `100755` (executable), `160000` (submodule/gitlink) and `040000` (tree). The mode is the authoritative signal that this blob's bytes are a link target, not file content.
4. `git cat-file -p :link` — `:link` addresses the blob for path `link` **in the index**. Because that blob is the link target string, the output is exactly `target` (no trailing newline, no file contents). If `target` were a 10 MB binary, the staged blob would still be ~6 bytes.

So the reproduction is really a demonstration that "symlink" is a distinct object kind in the index, and that the blob content is the link **target path**, not the target file.

## Why this repo cares about the same distinction

The observations contain no matches for `git ls-files`, `git cat-file`, or `:link` anywhere under `reasons/` or `tests/` (`search_git_link_inspection_terms.total_count == 0`). So the `ln -s … && git add … && git ls-files -s && git cat-file -p :link` sequence is **not** part of this codebase — it's a manual sanity check you'd run to build intuition for why `build_wiki.py` treats symlinks as a separate class instead of following them. The codebase's own behavior mirrors Git's stance:

- `reasons/build_wiki.py:429` — `return not os.path.islink(path) and os.path.isfile(path)` — this predicate deliberately says "not a regular file" for a symlink even though `os.path.isfile` would follow the link and return `True`. Same philosophy as Git: the link and the thing it points to are different objects.
- `reasons/build_wiki.py:396` — comment noting the temporary manifest is created with `O_EXCL`, so "a file or symlink at that path" cannot redirect the write.
- `reasons/build_wiki.py:437` — docstring fragment requiring "a regular file and not a symlink" for a valid source.
- `tests/test_build_wiki.py:955` — `test_symlink_named_by_the_manifest_survives`, which does `os.symlink("notes.md", out / "link.md")` (line 959) and asserts `os.path.islink(...)` at line 962 — the build must not clobber a listed symlink by writing through it.
- `tests/test_build_wiki.py:990` — `test_temporary_manifest_symlink_is_not_written_through` plants a symlink at `.build-wiki-manifest.tmp` (line 995) and proves the writer refuses it.
- `tests/test_build_wiki.py:1126` — `test_symlink_at_a_page_name_is_reported_and_not_recorded` puts a symlink where a page would be (line 1132) and asserts it is still a symlink afterward (line 1136), i.e. reported, not recorded in the manifest.

What is missing from the observations: an actual implementation of the `git cat-file` / `git ls-files` inspection (there is none in the repo), and a test that stages a symlink with Git and checks for mode `120000`. If you want to close that loop, you'd add a hermetic test that runs `git init`, `git add link`, and asserts `git ls-files -s` reports `120000` and `git cat-file -p :link` reports `target`.

## Topics to Explore

- [file] `tests/test_build_wiki.py` — Lines 955, 990, and 1126 encode the exact invariants (preserve, don't write through, report-and-exclude) the wiki build must maintain for symlinks
- [function] `reasons/build_wiki.py:_is_regular_file` — The `not os.path.islink(path) and os.path.isfile(path)` check at line 429 that excludes symlinks from page discovery
- [file] `reasons/build_wiki.py` — Read lines ~390–440 to see the `O_EXCL`-based temp-file creation and manifest-validation logic referenced at lines 396 and 437
- [general] git-index-modes — How `120000`, `100644`, `100755`, and `160000` partition object kinds; the mode is the only reliable signal that a blob is a link target
- [general] symlink-toctou-defenses — Why `O_EXCL` plus an upfront `os.path.islink` check closes the time-of-check/time-of-use gap that plain opens leave open

## Beliefs

- `git-stores-symlink-target-as-blob-content` — `git cat-file -p :link` on a staged symlink prints the link target path (`target`), never the target file's contents
- `git-ls-files-s-reports-mode-120000-for-symlinks` — A staged symlink appears in `git ls-files -s` with mode `120000`, distinguishing it from `100644`/`100755` regular files and `160000` submodules
- `build-wiki-requires-not-islink-for-regular-file` — `reasons/build_wiki.py:429` returns `True` only when the path is not a symlink **and** is a regular file
- `build-wiki-preserves-manifest-listed-symlinks` — `tests/test_build_wiki.py:955` asserts a symlink named by the manifest is still a symlink after the build runs
- `build-wiki-rejects-symlinked-temp-manifest` — `tests/test_build_wiki.py:990` asserts a symlink planted at `.build-wiki-manifest.tmp` is not written through
- `build-wiki-reports-excludes-page-name-symlinks` — `tests/test_build_wiki.py:1126` asserts a symlink at a page name is reported and not recorded in the manifest
- `repo-has-no-git-link-inspection-code` — searches for `git ls-files|git cat-file|:link` return zero matches, so the reproduction is a manual technique, not a code path in `reasons/`
