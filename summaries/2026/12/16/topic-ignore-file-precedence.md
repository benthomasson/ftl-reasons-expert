---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Compare how `.gitignore`, `.ignore`, `.rgignore`, and `.git/info/exclude` are applied by ripgrep.

# How ripgrep applies `.gitignore`, `.ignore`, `.rgignore`, and `.git/info/exclude`

## Important caveat about the observations

The observations do **not** contain ripgrep's source code. Searches for `ripgrep` and `rgignore` both returned `total_count: 0`, and the only hit for `git/info/exclude` is the default git comment line inside `.git/info/exclude` itself. So the codebase we're looking at is an ordinary project (Python, based on `.gitignore`), not the ripgrep repository.

That means I can't point at a file/function/line number in **this** codebase that implements ripgrep's ignore logic. What I *can* do is:

1. Describe what the observations tell us about the configuration in **this** repo.
2. Explain how ripgrep applies these files as documented behavior (from the `ignore` crate that ripgrep uses), separating "observed" from "known behavior."

---

## What the observations show about *this* repo

From `read_top_level_gitignore`:
- `.gitignore` exists at the repo root with **21 patterns** (`__pycache__/`, `*.pyc`, `*.egg-info/`, `.venv/`, `*.db`, `dist/`, `build/`, `logs/`, `*.log`, etc.).
- This is a Python project, not ripgrep.

From `search_git_info_exclude_mentions`:
- `.git/info/exclude` exists and its only match is line 1:
  `# git ls-files --others --exclude-from=.git/info/exclude`
- That is the **default comment** git writes into a fresh `.git/info/exclude`. It is not an active rule — the file appears to hold no user-defined excludes.

From `search_rgignore_mentions` and `search_ignore_file_mentions`:
- **No `.rgignore` files** exist.
- **No `.ignore` files** exist (the regex `\.ignore` returned zero matches against tracked/hit files).

So in *this* repository, if you ran `rg` today, ripgrep would be reading **only** the 21 patterns in `.gitignore` (plus, if `git core.excludesFile` is configured globally, that too — we can't tell from these observations).

---

## How ripgrep applies them (documented behavior)

ripgrep delegates all of this to its `ignore` crate. The rules are applied per-directory, hierarchically, with this precedence within a single directory:

1. **`.rgignore`** — highest precedence. ripgrep-specific. Useful when you want to override a committed `.gitignore` without touching it.
2. **`.ignore`** — next. Generic, tool-agnostic (also honored by other tools like `fd`, `ag`, etc.).
3. **`.gitignore`** — lower precedence than the two above, but still respected when git-repository detection succeeds (i.e., a `.git/` directory is found up the tree).
4. **`.git/info/exclude`** — applied at the git-repo root, treated exactly like a `.gitignore` living at that root (local-only exclusions).
5. **Global git excludes** (`core.excludesFile`) — applied unless disabled with `--no-ignore-global`.

Key behaviors worth noting:

- **Hierarchy**: deeper directories' ignore files override shallower ones, so `sub/.gitignore` can re-include something a top-level `.gitignore` excluded via `!pattern`.
- **Precedence within a directory**: `.rgignore` > `.ignore` > `.gitignore`. Later-read files win.
- **Whitelisting** works with `!pattern`, same as git.
- **Disabling**: `--no-ignore` turns all of them off; `--no-ignore-vcs` turns off `.gitignore` / `.git/info/exclude` only; `--no-ignore-dot` turns off `.ignore` / `.rgignore`.
- **`.git/info/exclude` is only consulted when a git repo is detected** — if there's no `.git/` directory, it's ignored entirely.
- **Arbitrary additions**: `--ignore-file <path>` adds extra files with `.gitignore` syntax.

---

## What's missing

To fully answer "Compare how ... are applied by **ripgrep**" at the code level, we would need:

- The `ignore` crate source (typically `crates/ignore/src/dir.rs` — the `Ignore` builder — and `crates/ignore/src/gitignore.rs` — the matcher).
- ripgrep's argument-parsing layer that maps `--no-ignore*` flags to the builder.

The observations supplied are only a snapshot of *a project being searched*, not of *ripgrep's implementation*. Everything above about precedence is documented ripgrep behavior, not something derivable from the JSON provided.

---

## Topics to Explore

- [general] `ignore-crate-precedence` — Verify the `.rgignore` > `.ignore` > `.gitignore` ordering in the `ignore` crate's `IgnoreBuilder::add` docs, since precedence bugs here are subtle.
- [general] `git-info-exclude-detection` — Understand how ripgrep decides a directory "is a git repo" (presence of a `.git/` directory vs. executing `git rev-parse`); this determines whether `.git/info/exclude` is read at all.
- [file] `.gitignore` — The 21 top-level patterns here are the only active ignore rules in this repo; check whether entries like `logs/` and `*.log` are meant to be committed or generated.
- [file] `.git/info/exclude` — Currently only contains the default git comment on line 1; if you want local-only ignores in this repo without touching `.gitignore`, this is the place.
- [general] `gitignore-whitelist-semantics` — Explore how `!pattern` re-inclusion interacts with parent-directory exclusion, a common source of "why isn't my file ignored/matched" confusion.

## Beliefs

- `gitignore-has-21-active-patterns` — The repository's `.gitignore` at the root declares exactly 21 patterns, the first being `__pycache__/` and the last being `proposed-dedup.md`.
- `git-info-exclude-is-default-only` — `.git/info/exclude` contains only the default git comment on line 1 (`# git ls-files --others --exclude-from=.git/info/exclude`), so no local excludes are currently in effect.
- `no-rgignore-or-ignore-files-present` — Searches for `rgignore` and for the literal string `.ignore` both returned zero matches, so neither `.rgignore` nor `.ignore` files exist in this repo's tracked content.
- `git-dir-presence-enables-gitignore-in-ripgrep` — Because a `.git/info/exclude` file exists on disk, ripgrep's git-repository detection would treat this as a git repo and honor both `.gitignore` and `.git/info/exclude`.
- `gitignore-targets-python-tooling` — The patterns in `.gitignore` (`__pycache__/`, `*.pyc`, `*.egg-info/`, `.venv/`, `dist/`, `build/`, `.pytest_cache/`) identify the project as Python-based, which is consistent with ripgrep being **not** this codebase.
