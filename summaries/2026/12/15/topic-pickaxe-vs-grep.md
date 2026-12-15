---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Compare `git log -S`, `git log -G`, and `git log --grep` to understand when each returns the "introducing" commit vs any touched commit

## Short answer

These three flags answer different questions:

| Command | Searches | Returns | Good for |
|---|---|---|---|
| `git log -S<string>` | Changes in the **number of occurrences** of a string, by default literal | Commits where the string count changes: introduction, deletion, or count change | Finding where an exact string first appears/disappears |
| `git log -G<regex>` | **Diff text** for added/removed lines matching a regex | Any commit whose patch adds, removes, or modifies a matching line | Finding every commit that touched a matching line |
| `git log --grep=<pattern>` | **Commit messages only** | Commits whose message matches the pattern | Finding commits by subject/message text, not by code content |

So:

- `-S` is the closest to “the introducing commit” when you mean “the commit that first added this exact string.”
- `-G` is broader: it returns the introduction plus later edits, moves, and deletions of matching lines.
- `--grep` is not a content-history tool at all. It only tells you that a commit message matched.

## What each flag really does

### `git log -S<string>`

`-S` is the “pickaxe” search. By default it treats `<string>` literally. It reports a commit when the number of occurrences of that string changes.

Example:

```bash
git log -S'pinned_lines_hash' --reverse --format='%h %s' -- reasons/check_stale.py
```

This is the best of the three for “when was this exact identifier first introduced?” because a 0-to-1 occurrence change is normally the introduction commit. With `--reverse`, the first result is usually the earliest introduction in reachable history.

Important caveats:

- It can also return deletion commits: count goes from 1 to 0.
- It can return reintroduction commits if the string was removed and later added again.
- It does **not** report a commit that modifies a line but keeps the same number of occurrences of the string. For example, changing a line around `pinned_lines_hash` while still keeping exactly one occurrence may not show under `-S`.
- Use `--pickaxe-regex` if you want a regex instead of a literal string.

So `-S` answers: **“Which commits changed how many times this string occurs?”** That usually means introduction/removal, not every touch.

### `git log -G<regex>`

`-G` searches the generated diff for added or removed lines matching the regex.

Example:

```bash
git log -G'pinned_lines_hash' --format='%h %s' -- reasons/check_stale.py
```

This returns any commit whose patch contains a matching line on the `+` or `-` side. That means it includes:

- the introduction of a matching line,
- later edits to matching lines,
- deletions of matching lines,
- many moves/reindentations where the line is removed and re-added.

So `-G` is the broader “any touched matching line” search. It is not a precise “introducing commit” search unless you inspect the patch and look for an addition, or sort with `--reverse` and verify the first match.

Key difference from `-S`: `-G` does not care whether the total occurrence count changed. A line can be modified while still matching the regex, and `-G` will report that commit; `-S` may not.

### `git log --grep=<pattern>`

`--grep` searches **commit messages**, not file contents and not diffs.

Example:

```bash
git log --grep='pinned_lines_hash' --format='%h %s'
```

This returns commits whose message contains that text. It may be the introducing commit if the author wrote “introduce pinned_lines_hash” in the message, but that is incidental. It may also return unrelated commits, or miss the introduction entirely if the introduction commit message did not mention the term.

So `--grep` answers: **“Which commits have a message matching this pattern?”** It does not answer “which commit introduced this code?” unless the message happens to say so.

## Introducing vs touched, precisely

For a specific code string:

- Want the commit that first added it: use `git log -S'<string>' --reverse -- path/to/file` and inspect the earliest patch.
- Want every commit that touched lines matching a regex: use `git log -G'<regex>' -- path/to/file`.
- Want commits whose messages mention a phrase: use `git log --grep='<phrase>'`.

Path limiting matters:

```bash
git log -S'foo' -- src/file.py
git log -G'foo' -- src/file.py
git log --grep='foo' -- src/file.py
```

For `-S` and `-G`, the path limiter restricts the content search to that path. For `--grep`, the path limiter restricts to commits touching that path, but the matching is still on the commit message.

## Relation to this codebase

The gathered observations do **not** show any existing use of `git log -S`, `git log -G`, or `git log --grep`.

- `find_git_log_usage` returned `total_count: 0`.
- `find_pickaxe_and_grep_flags` returned `total_count: 0`.
- The only `introduc` text match is `reasons/repair.py:21`: “The belief's conclusion introduces a factual claim…”, which is unrelated to Git history.

The closest relevant code is the staleness logic in `reasons/check_stale.py`. Its `check_stale()` docstring describes a `git_aware` mode where nodes with `pinned_sha` skip content hashing when no commits touched the file since that SHA. The same docstring also describes reading the pinned file version with `git show`. That is file-level Git-aware staleness checking, not pickaxe or commit-message search.

`locate_pinned_lines()` in `reasons/check_stale.py` detects whether pinned text still exists in the current file by hashing line slices and scanning for matches; it returns `status: "moved"` with the nearest new line range and match count. That is line-content tracking, not `git log -S`/`-G`.

The tests in `tests/test_check_stale_pinned_lines.py` parametrize `git_aware` as `False` and `True` and use helpers `_git`, `_commit`, and `_head`, so that file would be the natural place to add coverage if introducing-commit logic were added.

What is missing from the observations: the rest of `reasons/check_stale.py` beyond the first 250 lines, the implementations of `file_lines_changed_since`, `map_lines_through_hunks`, `pin_lines`, and `pin_update`, and any Git helper that might invoke history commands. So I cannot point to an existing call site using these three flags; based on the observations, there is none.

## Topics to Explore

- [file] `reasons/check_stale.py` — Read the full file, especially beyond the first 250 lines, to see how `git_aware` staleness actually invokes Git history.
- [function] `reasons/check_stale.py:check_stale` — Trace how `pinned_sha` and `git_aware` decide whether content hashing is skipped.
- [function] `reasons/check_stale.py:locate_pinned_lines` — Understand the current line-move detection algorithm and how it differs from Git pickaxe history.
- [file] `tests/test_check_stale_pinned_lines.py` — Inspect the parametrized hash-vs-git tests and `_git`/`_commit`/`_head` helpers.
- [general] `git pickaxe semantics` — Experiment in a scratch repo with `-S`, `-G`, and `--grep` to see introduction, modification, and message-only matches side by side.

## Beliefs

- `no-git-log-usage-in-observed-code` — The observed codebase has zero matches for `git log`, `log -S`, `log -G`, or `--grep`.
- `check-stale-git-aware-uses-pinned-sha` — `check_stale()` documents that `git_aware=True` with `pinned_sha` skips content hashing when no commits touched the file since that SHA.
- `check-stale-stores-pinned-lines-hash` — `store_source_hashes()` stores `pinned_lines_hash` for pinned nodes and removes it when a lines hash cannot be taken.
- `check-stale-locate-pinned-lines-reports-moves` — `locate_pinned_lines()` scans the current file and returns `status: "moved"` with nearest new line numbers and match count when pinned text appears elsewhere.
- `check-stale-tests-parametrize-git-aware` — `tests/test_check_stale_pinned_lines.py` parametrizes `TestPinnedStaleness` over `git_aware` values `False` and `True`.
