---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Confirm that `git add` of a symlink stores `readlink` output as a blob via `S_ISLNK` in `read-cache.c` / `entry.c`, so that the "target is file content" mental model is exact.

# Confirmation status: not confirmable from the supplied observations

The observations do **not** include Git’s source tree, so the proposed mechanism cannot be verified from them.

The repository listing shows a Python codebase with packages such as:

- `reasons/`
- `reasons_lib/`
- `tests/`

For example, the listing includes files like `reasons/api.py`, `reasons/storage.py`, and `tests/test_api.py`. It does **not** include Git C source files such as `read-cache.c` or `entry.c`.

All relevant searches returned zero matches:

- `S_ISLNK` — `total_count: 0`
- `readlink` — `total_count: 0`
- `read-cache.c` — `total_count: 0`
- `entry.c` — `total_count: 0`
- `symlink` — `total_count: 0`
- `120000` — `total_count: 0`

Therefore, there are **no observed functions, files, or line numbers** from Git’s index-entry or working-tree code that could confirm the claim. In particular, the observations do not show:

- where `S_ISLNK` is tested,
- where `readlink` is called,
- how a symlink target is written as a blob,
- how mode `120000` is assigned to the index entry,
- or any code in `read-cache.c` / `entry.c`.

So the statement that “`git add` of a symlink stores `readlink` output as a blob via `S_ISLNK` in `read-cache.c` / `entry.c`, making the target string the file content” is **plausible Git behavior, but it is not confirmed by these observations**. To confirm it exactly, the Git source files and line-level code paths for symlink stat handling, `readlink`, blob writing, and index mode assignment are needed.

## Topics to Explore

- [file] `read-cache.c` — Git source file needed to inspect index-entry creation and mode handling; it is absent from the observations.
- [file] `entry.c` — Git source file needed to inspect working-tree entry population and symlink handling; it is absent from the observations.
- [general] `git-symlink-blob-path` — Trace `git add` of a symlink from `lstat`/`S_ISLNK` through `readlink` to blob write and index mode `120000`.
- [general] `git-mode-120000` — Verify how symlink mode is represented in index/tree objects and how `git cat-file` displays the target string as blob content.
- [general] `git-add-symlink-repro` — Reproduce with `ln -s target link && git add link`, then inspect `git ls-files -s` and `git cat-file -p :link`.

## Beliefs

- `relevant-git-source-absent` — The observed repository tree contains Python packages under `reasons/`, `reasons_lib/`, and `tests/`, with no `read-cache.c` or `entry.c`.
- `search-terms-have-zero-matches` — Searches for `S_ISLNK`, `readlink`, `symlink`, and `120000` each returned `total_count: 0`.
- `symlink-blob-claim-is-unverified` — The observations do not contain the Git code path needed to confirm that symlink targets are stored as blobs via `S_ISLNK`.
- `line-level-evidence-missing` — No line numbers or function bodies from Git’s `read-cache.c` or `entry.c` are present in the observations.
