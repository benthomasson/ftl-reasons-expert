---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: These two config flags directly determine whether `100755` and `120000` survive a checkout; understanding them explains most cross-platform symlink bugs.

## Explanation

Short version: the statement is true for Git itself, but the observations do **not** contain the code or config that implements it. The two flags are:

| Flag | What it controls | Index mode affected |
|---|---|---|
| `core.fileMode` | Whether Git trusts/honors the executable bit in the working tree | `100755` vs `100644` |
| `core.symlinks` | Whether Git creates real symlinks or writes symlink targets as regular files | `120000` |

Git’s index records modes such as `100644` (regular non-executable), `100755` (regular executable), and `120000` (symlink). On checkout, `core.fileMode=false` means Git will not reliably preserve or recognize the executable bit; on filesystems that do not support executable bits, `100755` effectively becomes `100644`. `core.symlinks=false` means a `120000` entry is checked out as a plain text file containing the link target, not as a real symlink. These flags are local repository config and are not committed, which is a major reason the same commit can behave differently on Windows, Linux, macOS, WSL, ZIP downloads, or mounted filesystems.

### What the observations show

The observations are insufficient to point to an implementation in this codebase:

- `grep_filemode` found **0** matches for `fileMode|file_mode`.
- `grep_symlinks` found **0** matches for `symlink|symlinks`.
- `grep_mode_bits` found **0** matches for `100755|120000|100644`.
- `grep_executable` found **0** matches for `executable|is_exec|st_mode|chmod`.

The only `core.*` hit is unrelated: `.git/hooks/fsmonitor-watchman.sample:17` mentions `core.fsmonitor`, not `core.fileMode` or `core.symlinks`.

The other `git config` hits are also unrelated sample-hook config:

- `.git/hooks/pre-commit.sample:19` and `:43` use `hooks.allownonascii`.
- `.git/hooks/update.sample:46-50` use `hooks.allowunannotated`, `hooks.allowdeletebranch`, etc.

The application/test `config` matches are not Git checkout config:

- `reasons/llm.py:233-239` builds an LLM invoke config.
- `reasons/mind_service.py:9-27` defines `_resolve_config` for service configuration.
- `reasons/api.py:2487-2524` calls `_resolve_config` for export/push service calls.
- `tests/conftest.py:9-10` configures pytest markers.
- `tests/test_llm.py:196` asserts an LLM call config.

So: the repo does not appear to implement Git checkout mode handling, and the observations do not include `.git/config`, Git source, or index-mode data. To verify the actual behavior of this repository, we would need the local `.git/config`, `git ls-files -s` output, or files/tests that exercise executable/symlink checkouts.

## Topics to Explore

- [file] `.git/config` — Check the local repository’s actual `core.fileMode` and `core.symlinks` values; the observations do not include this file.
- [general] `git-ls-files-staged` — Run `git ls-files -s` to see whether this repository’s index actually contains `100755` or `120000` entries.
- [general] `core-filemode-semantics` — Study how Git honors or ignores executable bits across Windows, WSL, mounted volumes, and ZIP checkouts.
- [general] `core-symlinks-semantics` — Study how Git emulates symlinks when `core.symlinks=false` and why `120000` becomes a plain file.
- [file] `reasons/mind_service.py` — Inspect `_resolve_config` at line 9 to confirm that the observed `config` code is service configuration, not Git config.

## Beliefs

- `filemode-terms-are-absent` — The observed codebase has zero matches for `fileMode` or `file_mode`.
- `symlink-terms-are-absent` — The observed codebase has zero matches for `symlink` or `symlinks`.
- `mode-bit-strings-are-absent` — The observed codebase has zero matches for `100755`, `120000`, or `100644`.
- `core-config-hits-do-not-include-checkout-flags` — The observed `core.*`/`git config` matches are sample-hook or unrelated config, not `core.fileMode` or `core.symlinks`.
- `checkout-mode-behavior-requires-unobserved-git-config-and-index-data` — The observations cannot confirm whether executable or symlink modes exist or survive checkout without `.git/config` and `git ls-files -s` output.
