---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Explains how `git diff --quiet` reports differences through exit status

In this codebase, the only observed use of `git diff --quiet` is tokenized in `reasons/check_stale.py:239`:

```python
["git", "diff", "--quiet", "HEAD", "--", str(filepath.name)]
```

It is run through `subprocess.run` at `reasons/check_stale.py:238`, and the result is checked at `reasons/check_stale.py:244`:

```python
if result.returncode != 0:
```

## How `--quiet` communicates differences

Normally, `git diff` writes the actual patch to stdout. With `--quiet`, Git suppresses that output and uses the process exit status as the machine-readable result. For this command, the important contract is:

| Exit status | Meaning |
| --- | --- |
| `0` | No differences between `HEAD` and the working tree path |
| `1` | Differences exist |
| `> 1` | Git encountered an error, such as a bad revision, bad path, or repository problem |

So the code is not parsing diff text. It is relying on `subprocess.CompletedProcess.returncode` from `subprocess.run`, which reflects the child Git process exit status.

At `reasons/check_stale.py:244`, the check is `result.returncode != 0`. That means the code treats both “differences exist” (`1`) and “Git failed” (`> 1`) as the same nonzero condition at that point. Whether that is intentional depends on what happens inside the branch, which is not visible in the observations. If the branch marks the file as stale, a real Git error could be misclassified as a difference; if the branch raises an error, then a real difference would also be treated as an error. Distinguishing those cases would require checking `returncode == 1` separately from `returncode > 1`.

The observation search for the literal string `"git diff --quiet"` returned no matches because this code constructs the command as separate argv tokens: `"git"`, `"diff"`, `"--quiet"`. The meaningful match is the `quiet` mention at `reasons/check_stale.py:239`, not a single shell-style string.

Other `returncode` checks exist elsewhere in `reasons/check_stale.py` at lines `214`, `233`, `244`, and `282`, but only line `239` contains the `--quiet` diff invocation.

## Topics to Explore

- [file] `reasons/check_stale.py` — Inspect the surrounding function around lines 238–244 to see exactly how exit status is translated into stale-vs-error behavior.
- [general] `git-diff-exit-codes` — Verify Git’s documented exit status semantics for `--quiet` and `--exit-code`, especially the difference between `1` and `> 1`.
- [general] `subprocess-returncode-handling` — Compare `reasons/check_stale.py:244` with nearby returncode checks to see whether nonzero statuses are intentionally collapsed.
- [general] `tokenized-argv-vs-shell-strings` — Understand why the search for `"git diff --quiet"` missed the actual usage at `reasons/check_stale.py:239`.

## Beliefs

- `git-diff-quiet-usage-is-list-argv` — `reasons/check_stale.py:239` invokes `git diff --quiet` as a tokenized argv list, not as a single shell string.
- `git-diff-quiet-suppresses-output` — The `--quiet` flag at `reasons/check_stale.py:239` causes differences to be reported through exit status rather than diff stdout.
- `git-diff-quiet-usage-checks-nonzero-returncode` — `reasons/check_stale.py:244` branches on `result.returncode != 0`.
- `git-diff-quiet-collapses-difference-and-error` — The check at `reasons/check_stale.py:244` does not distinguish exit status `1` from exit statuses greater than `1`.
- `git-diff-quiet-search-missed-tokenized-argv` — The zero-match search results are explained by the command being stored as separate list elements rather than a contiguous string.
