---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The flags that force `git grep` beyond the index and how `--cached` vs. working-tree search differ for staged changes.

## Codebase finding: the observations do not show any `git grep` usage

The gathered data contains **no matches** for `git grep`, `--cached`, `--no-index`, or `--untracked`:

- `find_git_grep_usage.total_count == 0`
- `find_cached_flag_usage.total_count == 0`
- `find_no_index_or_untracked_flags.total_count == 0`

So there is no code in the observed repository that demonstrates these flags or their staged-vs-working-tree behavior.

The only nearby references are conceptual, not `git grep` calls:

- `reasons/check_stale.py:434` — comment: `# Check uncommitted changes (staged + unstaged)`
- `reasons/check_stale.py:507` — docstring: `Diffs since_sha against the working tree (committed + uncommitted) in`
- `tests/test_search_sources.py` — tests `search_source_chunks` against an SQLite FTS5 database, not Git grep.

What is missing: the actual Git command builder, any `git grep` invocation, any CLI/search implementation using these flags, and tests exercising `--cached` / `--untracked` / `--no-index`.

## General `git grep` behavior relevant to the question

`git grep` does **not** default to searching the index. It defaults to searching tracked files in the working tree. The content source changes with flags:

| Invocation | Searches | Effect on staged changes |
|---|---|---|
| `git grep PATTERN` | Working-tree content of tracked paths | Sees the on-disk file. If a change is staged but the working tree has further edits, it sees the working-tree version, not the staged blob. |
| `git grep --cached PATTERN` | Blobs in the index | Sees the staged snapshot. Ignores unstaged working-tree edits. |
| `git grep --untracked PATTERN` | Tracked working-tree files plus untracked files | Extends working-tree search beyond tracked paths. |
| `git grep --no-index PATTERN` | Files in the current directory without using Git’s index | Grep-like mode for unmanaged files; bypasses the index/tracked-file model. |
| `git grep PATTERN HEAD` | The `HEAD` commit tree | Searches committed content, not staged content. |

Key distinction for staged changes:

- `git grep --cached` reads **index blobs**. It sees staged modifications and staged additions as they exist in the index.
- `git grep` reads **working-tree files**. It can see staged content if the working tree still matches the index, but if the file was edited again after staging, it sees the unstaged working-tree version.
- `git grep --cached` searches the whole index snapshot, not only the staged diff. To search only changed staged lines, use something like `git diff --cached -G<pattern>` instead.

The flags that extend search beyond ordinary tracked working-tree files are mainly `--untracked` and `--no-index`. `--cached` is the opposite: it narrows the search to the index.

## Topics to Explore

- [file] `reasons/check_stale.py` — Inspect the code around lines 434 and 507 to see how the project actually detects staged, unstaged, and working-tree differences.
- [function] `reasons/check_stale.py:check_stale` — Trace how `git_aware` and `pinned_sha` influence staleness checks and whether this function shells out to Git.
- [file] `tests/test_search_sources.py` — Confirms source search is tested through SQLite FTS5, so any `git grep` behavior would need separate tests.
- [function] `reasons/check_stale.py:resolve_source_path` — Shows how source paths are resolved for checks; relevant if adding index-vs-working-tree search behavior.
- [general] `git-grep-index-vs-worktree` — Create a temporary repo and compare default `git grep`, `git grep --cached`, `--untracked`, and `--no-index` with staged additions, staged edits, and unstaged edits.

## Beliefs

- `no-git-grep-usage-observed` — The observed codebase contains zero matches for `git grep`, `--cached`, and `--no-index|--untracked`.
- `check-stale-references-staged-uncommitted-changes` — `reasons/check_stale.py:434` states that it checks staged and unstaged uncommitted changes.
- `check-stale-diffs-against-working-tree` — `reasons/check_stale.py:507` documents diffing since a SHA against the working tree including committed and uncommitted changes.
- `search-source-tests-use-sqlite-fts` — `tests/test_search_sources.py` exercises `search_source_chunks` against an FTS5 SQLite database rather than `git grep`.
- `git-grep-flags-not-implemented-observed` — The observations do not include any implementation of `--cached`, `--untracked`, or `--no-index` for Git search.
