---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Practice distinguishing `-S` (occurrence count) from `-G` (regex in diff) and from path filtering, since the `reasons_lib` story hinges on a content-preserving rename.

## What the three Git queries actually ask

The key practice is to decide **what kind of history evidence you need** before choosing a flag:

1. **`-S` = pickaxe / occurrence count**
   - `git log -S'reasons_lib'` asks: “In which commits did the **number of occurrences** of `reasons_lib` in file contents change?”
   - It is not path-aware, and by default the search string is literal.
   - A pure rename/move that preserves file contents does **not** change the occurrence count, so `-S` can miss it entirely.

2. **`-G` = regex against diff lines**
   - `git log -G'reasons_lib'` asks: “In which commits does any added/removed diff line match this regex?”
   - It is line-diff matching, not occurrence counting.
   - A pure content-preserving rename has no added/removed content lines, so `-G` can also miss it.

3. **Path filtering = `-- <path>`**
   - `git log -- reasons_lib` asks: “Which commits touched this path?”
   - It does not search file contents.
   - This is the query that can reveal a path-only change, especially if `reasons_lib` is a directory/file name.
   - For a single file whose history crosses a rename, add `--follow` and `--name-status` / `--find-renames`.

The distinction matters because a **content-preserving rename** changes the path but not the content. `-S` and `-G` look at content diffs; path filtering and rename detection look at paths/status.

Useful command pattern:

```bash
# content occurrence count
git log --oneline -S'reasons_lib' --all

# regex in added/removed diff lines
git log --oneline -G'reasons_lib' --all

# path filtering
git log --oneline --all -- reasons_lib

# path history with rename detection for a file
git log --follow --name-status --oneline -- reasons_lib/__init__.py
git log --diff-filter=R --summary --find-renames -- reasons_lib
```

## Why this matters for the `reasons_lib` story

The documented story is that the project was renamed from `rms` to `reasons`, with `reasons_lib` retained for compatibility:

- `CLAUDE.md:5` says the project was previously called `rms` and was renamed.
- `CLAUDE.md:24` says `reasons/` is importable as `reasons` and “also aliased as `reasons_lib` for backwards compat.”
- `CLAUDE.md:35` says `reasons_lib/` is a “backwards-compat shim — re-exports from `reasons/`.”
- `CHANGELOG.md:136` mentions the Python API layer as `reasons_lib.api`.
- The `CHANGELOG.md` 0.3.0 `Changed` entry says: “Renamed from `rms` to `reasons`.”

So if someone tries to find “when did `reasons_lib` appear?” with only:

```bash
git log -S'reasons_lib'
```

they may get nothing if the shim was introduced by moving/renaming a file or directory while preserving contents. Likewise:

```bash
git log -G'reasons_lib'
```

may miss a pure rename because there is no added/removed content line. The better query is path/rename oriented:

```bash
git log --name-status --find-renames -- reasons_lib
git log --follow -- reasons_lib/__init__.py
```

Also note that if `reasons_lib` appears only as a directory name and the file contents import from `reasons`, then `-S'reasons_lib'` is especially likely to miss it because `-S` searches file contents, not filenames.

## What is missing from the observations

The observations do **not** include the actual `reasons_lib/` implementation or Git history:

- `find_reasons_lib_mentions_in_code` returned `total_count: 0`.
- `find_git_pickaxe_and_regex_mentions` returned `total_count: 0`.
- No actual `reasons_lib/__init__.py`, `reasons_lib/api.py`, or rename commit is shown.

That is a gap: the docs claim a `reasons_lib/` shim at `CLAUDE.md:35`, but the observed code search found no `reasons_lib` code mentions. So the shim may exist outside the search scope, or the observed tree is incomplete.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Verify the documented backwards-compat shim actually exists and re-exports from `reasons/`.
- [file] `reasons_lib/api.py` — Inspect the API surface named in `CHANGELOG.md:136` and confirm compatibility behavior.
- [general] `git-rename-history-for-reasons-lib` — Run `git log --follow --name-status --find-renames -- reasons_lib/...` to find content-preserving renames that `-S`/`-G` miss.
- [general] `git-pickaxe-vs-pathspec` — Compare `git log -Sreasons_lib`, `git log -Greasons_lib`, and `git log -- reasons_lib` on this repository.
- [file] `CLAUDE.md` — Re-read lines 5, 24, and 35 for the rename/alias/shim story and confirm against the actual tree.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `CLAUDE.md:35` describes `reasons_lib/` as a backwards-compat shim that re-exports from `reasons/`.
- `reasons-package-aliases-reasons-lib` — `CLAUDE.md:24` states `reasons/` is aliased as `reasons_lib` for backwards compatibility.
- `changelog-records-reasons-lib-api` — `CHANGELOG.md:136` documents the Python API layer as `reasons_lib.api` returning dicts for CLI and tool-call consumers.
- `git-pickaxe-mentions-not-observed` — The observed codebase contains no matches for `git log`, `git diff`, `--follow`, pickaxe, `-S`, or `-G`, so Git-history usage is unverified.
- `reasons-lib-code-mentions-not-observed` — The observed code search found zero `reasons_lib` mentions in code, contradicting the documented shim and indicating the implementation was not included or the search scope missed it.
