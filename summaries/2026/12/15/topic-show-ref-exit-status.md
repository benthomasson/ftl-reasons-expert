---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Understand why `git show-ref --tags` can exit with status `1` when there are no matching refs.

## Why `git show-ref --tags` exits `1` with no matching refs

`git show-ref` is not a “list and always succeed” command. In non-`--verify` mode it exits with status `1` when **no refs match the requested scope**. `--tags` narrows that scope to `refs/tags`, so an empty tag namespace produces:

- no stdout
- usually no stderr
- exit code `1`

That exit code is Git’s normal “nothing matched” signal, not necessarily a repository corruption or command failure. It becomes a problem only when the caller treats every nonzero return code as an error.

### What the observations show

The observations do **not** contain the actual `git show-ref --tags` call site:

- `find_show_ref_usage` found zero matches for `show-ref`
- `find_git_tags_flag_usage` found zero matches for `--tags`

So we cannot point to the exact function or line that invokes it from the provided data.

The observations do show related return-code handling patterns elsewhere:

- `reasons/llm.py:310` uses `if result.returncode != 0:`, i.e. any nonzero code is treated as an error.
- `reasons/check_stale.py:411` only accepts a command result when `returncode == 0` and `stdout.strip()` is non-empty.
- `reasons/check_stale.py` also checks `returncode != 0` at lines `430`, `441`, `521`, and `553`.

Those patterns are consistent with a codebase that often treats nonzero subprocess status as failure. If the missing `show-ref --tags` invocation is handled the same way, then “no tags exist” will be misclassified as a command failure.

Also note that `tests/test_access_tags.py` is about domain-level access metadata (`access_tags`), not Git tag refs. It is not evidence about `git show-ref --tags` behavior.

### What is missing

To trace this precisely, we would need:

- the actual subprocess invocation containing `git show-ref --tags`
- whether it uses `check=True` or `check=False`
- how stdout/stderr are inspected
- whether stderr is empty when exit code `1` is observed
- whether the repository genuinely has no tags

In practice, if `git show-ref --tags` returns `1` with empty stdout and empty stderr, the correct interpretation is usually “no matching tag refs.” A robust caller can either:

- accept exit code `1` as an empty-result case, or
- use a command whose empty result is still exit `0`, such as `git tag --list` or `git for-each-ref refs/tags`.

## Topics to Explore

- [file] `reasons/check_stale.py` — Contains multiple return-code checks and is the closest observed place to inspect how subprocess exit statuses are classified.
- [file] `reasons/llm.py` — Line 310 treats any nonzero return code as an error, which is the failure mode that would mis-handle `show-ref --tags` exit `1`.
- [general] `git-show-ref-exit-status` — Confirm in Git documentation that non-`--verify` `show-ref` returns `1` when no refs match.
- [general] `subprocess-check-parameter` — Understand whether `subprocess.run(..., check=True)` raises on exit `1` versus returning a result with `returncode=1`.
- [general] `git-for-each-ref-tags` — Explore an alternative command that lists tags without using “no matches” as a failure exit code.

## Beliefs

- `observations-contain-no-show-ref-call` — The captured search reports zero matches for `show-ref` and zero matches for `--tags`.
- `llm-nonzero-returncode-is-error` — `reasons/llm.py:310` branches to error handling when `result.returncode != 0`.
- `check-stale-line-411-requires-success-and-output` — `reasons/check_stale.py:411` only accepts a result when return code is `0` and stdout is non-empty.
- `check-stale-has-multiple-returncode-guards` — `reasons/check_stale.py` checks nonzero return codes at lines `430`, `441`, `521`, and `553`.
- `access-tags-tests-are-not-git-tag-tests` — `tests/test_access_tags.py` tests application `access_tags` metadata, not Git `--tags` refs.
