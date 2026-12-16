---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Reflog shows a `reset:` entry before the pull sequence; confirm blamed SHAs are ancestors of `main` before citing them

# Reflog shows a `reset:` entry before the pull sequence — why that matters before citing blamed SHAs

## 1. What the reflog actually records

Both `.git/logs/HEAD` and `.git/logs/refs/heads/main` contain the **same 16 records** in the same order (the reports show `total_lines: 17`, which is 16 newline-terminated records plus the trailing empty split). Because the two files are identical, HEAD never left `main` — no checkouts, no detached-HEAD work, no other branch touched the tip.

The sequence is:

| # | old → new | message |
|---|---|---|
| 1 | `0000…` → `0cc147af` | `clone: from github.com:benthomasson/ftl-reasons.git` |
| 2 | `0cc147af` → `007e4a05` | **`reset: moving to b66c371329ae24e24e837f0473f905836e05e1fd~1`** |
| 3–16 | chained FF updates | `pull: Fast-forward` × 14 |
| 16 | `9e0c2835` → `4a7b744a` | `pull: Fast-forward` |

Record 2 is the anomaly: it is the **only** entry that is not a clone or a fast-forward pull, and it fires ~81 minutes after the clone (`1795028608` → `1795033489`). It moves `main` **backwards**, from the clone tip `0cc147af` to `b66c3713…~1`, i.e. to the *parent* of `b66c3713`. Everything at or after `b66c3713` in the pre-reset history was, at that instant, unreachable from `main`.

The final reflog `new` SHA, `4a7b744a2e69f75c4826ed3a29bee3f10e1232ba`, matches `.git/refs/heads/main` exactly — so the reflog and the ref agree on the current tip, which is the sanity check you want before trusting the log at all.

## 2. The general rule: reflog ≠ ancestry

`git blame` output, `git log` output, commit messages, and reflog "new" SHAs are all just **object names**. Reachability is a separate property of the commit graph. Three ways a SHA can appear legitimate yet not be an ancestor of `main`:

1. **Abandoned tips.** `0cc147af` was `main`'s tip at clone time, but after the reset to `b66c3713~1` it is only reachable via the reflog (and loose objects under `.git/objects/0c/`). Anything blamed against the pre-reset tree would cite commits in `007e4a05..0cc147af` that vanish from `main`'s history at that moment.
2. **Restoration is not automatic.** The subsequent `pull: Fast-forward` record (`007e4a05` → `88ce8062`) only proves that `007e4a05` is an ancestor of `88ce8062`. It does **not** by itself prove that `b66c3713` (or `0cc147af`) came back into `main`'s history. They might be ancestors of the new tip, or they might not — you have to check.
3. **Local-only evidence.** Reflogs live in `.git/logs/` and are never cloned or pushed, so a colleague's clone shows a different, shorter history. A SHA cited from *your* reflog may be meaningless in theirs.

The rule that follows: **before writing a SHA into a review comment, issue, or report, verify reachability from the branch you are talking about.**

```bash
git merge-base --is-ancestor "$sha" main && echo "on main" || echo "NOT on main"
git rev-list main | grep -q "^$sha"          # equivalent, slower
git for-each-ref --contains "$sha" --format='%(refname)' refs/heads/
```

If the check fails, the SHA is either (a) a dangling commit recoverable only via reflog/`git fsck`, (b) a commit on another branch, or (c) a commit from the remote that has not been pulled yet.

## 3. Where this bites in this codebase

The project's own staleness tooling produces SHAs and then compares against them later, so the ancestry question is concrete rather than theoretical:

- `reasons/check_stale.py:406` runs `["git", "log", "-1", "--format=%H", "--", str(filepath.name)]` — last commit touching the file.
- `reasons/check_stale.py:424` runs `["git", "log", "--format=%H", f"{since_sha}..HEAD", ...]` — commits since a pinned SHA.

Both are **HEAD-relative and deliberately omit `--all`**, so the SHAs they return are reachable from the current `HEAD` by construction. That is the good case.

The risk is the *input*, `since_sha` / `pinned_sha`. Per the docstring at `reasons/check_stale.py:210–215`, the tool does `git show` against `pinned_sha` to see "the file as it stood at" the pin. Pins are created by the API — see `reasons/api.py:2957` ("Pin IN nodes to their current git commit SHA"). Those pins are persisted in `reasons.db`, meaning a pin can outlive the history it came from. After a `reset:` like the one in record 2, `git show <pinned_sha>` **still succeeds** (loose objects in `.git/objects/` survive until `git gc`), so `check_stale` can silently diff against content from an abandoned lineage instead of `main`. This is precisely the "confirm before citing" failure mode: `git show` succeeds, so nothing looks wrong.

## 4. What these observations do *not* establish

- **No commit graph was read.** There is no `git log`, no `git merge-base`, no `git cat-file -p` output. So we cannot confirm whether `b66c3713`, `0cc147af`, or any other non-tip SHA is an ancestor of `4a7b744a`. We can only say the reset *created* candidates for non-ancestry.
- **The reset's target commit is unknown.** `b66c3713` appears solely inside record 2's text (`…~1`); its author, date, subject, and whether it is on `main` today are not in the observations.
- **The reflog of the remote is invisible.** `pull: Fast-forward` entries do not tell us what was on `origin/main`, only that local `main` was an ancestor of what arrived.
- **`/refs/remotes/` was not inspected.** `.git/logs/refs/` was listed as a directory, but only `HEAD` under `.git/logs/` and `refs/heads/main` were read; remote-tracking reflogs would show the fetch side of the story.

To close the loop, the missing commands are `git merge-base --is-ancestor b66c371329ae24e24e837f0473f905836e05e1fd main`, `git log --graph --oneline --all -20`, and `git fsck --lost-found` (to enumerate what the reset orphaned).

## Topics to Explore

- [general] `git-merge-base-ancestor-checks` — How `--is-ancestor` returns exit codes and why `git rev-list --count` alone is not a safe substitute
- [file] `reasons/check_stale.py` — Lines 400–440 hold the HEAD-relative `git log` calls (406, 424); inspect how `since_sha` is validated before comparison
- [file] `reasons/api.py` — Line 2957 is where IN nodes get pinned to commit SHAs; trace whether a pin is ever re-validated against `HEAD`
- [general] `dangling-commit-recovery` — `git fsck --lost-found` / `git reflog expire` / `git gc` and the window during which post-reset objects remain citable
- [repo] `github.com:benthomasson/ftl-reasons` — The origin named in reflog record 1; its `main` is the authority for what should be reachable

## Beliefs

- `main-and-head-reflogs-are-identical` — `.git/logs/HEAD` and `.git/logs/refs/heads/main` contain the same 16 records, so HEAD never left `main` during the logged period.
- `reset-precedes-all-pull-entries` — The only non-clone, non-pull reflog record is line 2, `0cc147af… → 007e4a05…`, message `reset: moving to b66c3713…~1`, timestamped ~81 minutes after the clone.
- `main-tip-matches-final-reflog-new-sha` — `.git/refs/heads/main` is `4a7b744a2e69f75c4826ed3a29bee3f10e1232ba`, identical to the `new` field of the last reflog record.
- `reflog-sha-requires-ancestry-check` — A SHA appearing in a reflog does not imply it is an ancestor of `main`; `git merge-base --is-ancestor` is required before citing it.
- `check-stale-log-queries-are-head-relative` — `check_stale.py:406` and `check_stale.py:424` invoke `git log` without `--all`, so their outputs are reachable from `HEAD`; only the persisted `pinned_sha` input can escape that guarantee.
