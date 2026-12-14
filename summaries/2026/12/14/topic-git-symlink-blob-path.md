---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Trace `git add` of a symlink from `lstat`/`S_ISLNK` through `readlink` to blob write and index mode `120000`.

The observed codebase does **not** contain a traceable implementation of `git add` symlink handling. The searches for the core primitives—`lstat`, `S_ISLNK`, `S_IFLNK`, `readlink`, `120000`, `create_object`, `write_object`, `hash_object`, and `index_fd`—all returned **zero matches**. Therefore, there is no code-grounded path from symlink detection through `readlink` to blob write and index mode `120000` in the observations.

The only add-related symbols found are in `reasons/cli.py`:

- `cmd_add` at `reasons/cli.py:42`
- `cmd_add_justification` at `reasons/cli.py:71`
- `cmd_add_source` at `reasons/cli.py:638`
- `cmd_add_repo` at `reasons/cli.py:892`
- command dispatch entries at `reasons/cli.py:4371` and following

These appear to be part of a `reasons` CLI, not Git’s index/staging implementation. The search for `add_to_index`, `index_path`, and `add_files` also returned no matches, so there is no observed function that writes an index entry.

What is missing to complete the requested trace:

1. A Git index implementation, including index entry construction and mode constants.
2. A filesystem layer calling `lstat` or equivalent.
3. Symlink detection via `S_ISLNK` / `S_IFLNK`.
4. `readlink` or equivalent to read the symlink target.
5. Blob hashing/writing code such as `index_fd`, `create_object`, or `hash_object`.
6. Code mapping symlinks to index mode `120000`.

For context only, upstream Git generally does something like: `lstat` the path, detect `S_ISLNK`, `readlink` the target into memory, hash/write that target string as a blob, then add an index entry whose mode is `120000`. But **none of that implementation is present in the observed codebase**, so it cannot be attributed to these files or line numbers.

## Topics to Explore

- [file] `reasons/cli.py` — Contains `cmd_add` at line 42 and its dispatch registration at line 4371; inspect to confirm it is a `reasons` command, not Git staging.
- [function] `reasons/cli.py:cmd_add` — The only observed `cmd_add`; determine what filesystem or repository behavior it actually implements.
- [general] `git-symlink-index-mode-120000` — Upstream Git’s symlink index-mode semantics and how it differs from regular file modes.
- [general] `git-add-symlink-pipeline` — Generic `lstat`/`S_ISLNK`/`readlink`/blob-write path in Git’s C implementation.
- [repo] `git/git` — Upstream Git source for comparing the missing symlink staging internals against this repository.

## Beliefs

- `codebase-lacks-git-symlink-primitives` — Searches for `S_ISLNK`, `S_IFLNK`, `120000`, `readlink`, and `lstat` return zero matches.
- `codebase-lacks-git-blob-write-primitives` — Searches for `create_object`, `write_object`, `hash_object`, and `index_fd` return zero matches.
- `cmd-add-is-defined-in-reasons-cli` — The only `cmd_add` symbol is defined at `reasons/cli.py:42` and registered at `reasons/cli.py:4371`.
- `no-index-path-implementation-observed` — Searches for `add_to_index`, `index_path`, and `add_files` return no matches.
- `symlink-blob-index-trace-unavailable` — The observed codebase does not contain the functions or constants needed to trace Git symlink staging.
