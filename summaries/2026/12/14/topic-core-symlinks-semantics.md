---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Study how Git emulates symlinks when `core.symlinks=false` and why `120000` becomes a plain file.

# How Git Emulates Symlinks (`core.symlinks=false`) and Why `120000` Becomes a Plain File

## Short answer

**The observations do not contain the code you are asking about.** The searches for `core.symlinks`, `120000`, `symbolic link`, and `\bGit\b` all returned **zero matches**. This repository (`reasons/`, `reasons_lib/`, `tests/`) is a Python beliefs/wiki tool; it does not ship a Git object/checkout layer. So the specific mechanism you asked to "study" is not implemented in the code under analysis.

What *is* present is unrelated symlink handling inside the wiki builder:

- `reasons/build_wiki.py:396` — a comment about `O_EXCL` temp-file creation being safe against a "file or symlink".
- `reasons/build_wiki.py:437` — a comment requiring output to be "a regular file and not a symlink".
- `tests/test_build_wiki.py:955, 959, 990, 995, 1126, 1132` — tests that create symlinks (`os.symlink("notes.md", ...)`, `os.symlink(target, ...)`) and assert the builder refuses to follow them.

That is **hardlink/symlink safety for atomic writes**, not Git's `core.symlinks=false` emulation. No code in this tree resolves a Git index/tree mode.

## What is missing from the observations

To explain the behavior from code, we would need to inspect the actual Git source, e.g.:

- `config.c` / `config.mak` handling for `core.symlinks` (the boolean is parsed and cached).
- `builtin/checkout.c` / `entry.c` / `cache.h` — where `create_symlink`, `checkout_entry`, and mode bit handling live.
- `symlink.c` / `unpack-trees.c` where `S_IFLNK` (mode `120000`) is dispatched.
- `git-config` docs for `core.symlinks`.

None of those files are present here.

## The conceptual answer (external to the observations)

Git stores a symlink as a **tree entry with mode `120000`** whose blob body is *just the link target string* (no header, no escaping). A normal file is `100644`/`100755`. These mode bits live only in the index/tree — they are metadata Git controls.

On checkout, `create_symlink()` runs when:

1. the tree entry's mode is `120000`, **and**
2. the working tree supports it (`core.symlinks=true`, or auto-detection succeeded).

If `core.symlinks=false` (or Git auto-disabled it because the filesystem can't represent symlinks — FAT/SMB/Windows without privilege), Git **skips `symlink(2)`** and instead writes the blob contents as an ordinary file. That is the whole emulation:

- **Input:** a tree entry `mode=120000, name=foo, blob="bar/baz"`.
- **Output when symlinks enabled:** `foo -> bar/baz` (an actual symlink).
- **Output when disabled:** `foo` is a regular file whose bytes are `bar/baz`.

So `120000` "becomes a plain file" because the mode is a hint about *what to materialize*, not an enforced filesystem property. With symlink creation disabled, the only representable artifact is the blob — a regular file containing the target path. Git usually emits a warning (`... is a symlink, but symlinks are not supported`), and `git status` / `git diff` may then disagree about the mode unless `core.fileMode` / filters are configured to compensate. The emulation is lossy: `readlink(2)` fails, tools that stat the file see `S_IFREG`, and round-tripping only works if you treat the file body as the target.

## Bottom line for this codebase

The observations are **insufficient** to "study how Git emulates symlinks." The only in-repo symlink code is defensive atomic-write logic in `reasons/build_wiki.py` (lines 396, 437) exercised by `tests/test_build_wiki.py` (lines 955–1132), which prevents writing *through* a symlink rather than recreating Git's `120000` demotion.

## Topics to Explore

- [repo] `git/git` — Upstream source where `core.symlinks`, mode `120000`, and `create_symlink()` are actually implemented
- [file] `git/git:builtin/checkout.c` — Entry point that decides how each tree mode is materialized into the working tree
- [file] `git/git:entry.c` — Contains `create_symlink()` and the blob-write fallback used when symlinks are disabled
- [general] `git-core-symlinks-config` — `git-config` documentation describing auto-detection and the lossy behavior of `core.symlinks=false`
- [function] `reasons/build_wiki.py:build_wiki` — The actual symlink-safe writer in this repo, useful as a contrast with Git's checkout semantics

## Beliefs

- `no-core-symlinks-config-references` — A repo-wide search for `core.symlinks` returned zero matches, so this codebase does not configure or emulate Git's symlink checkout behavior.
- `no-120000-mode-references` — A repo-wide search for `120000` returned zero matches, so Git's symlink file mode is not parsed or produced anywhere in this tree.
- `build-wiki-treats-symlinks-as-a-write-hazard` — `reasons/build_wiki.py` (comments at lines 396 and 437) deliberately refuses to follow or write through symlinks during atomic manifest output.
- `tests-cover-symlink-manifest-paths` — `tests/test_build_wiki.py:955`, `:990`, and `:1126` exercise symlinks at manifest-named, temporary-manifest, and page-name paths respectively.
- `symlink-mentions-are-unrelated-to-git` — All eight `symlink` matches live in `reasons/build_wiki.py` or `tests/test_build_wiki.py` and concern file-output safety, not Git object models.
