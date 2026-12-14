---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# File: .git/info/exclude

# `.git/info/exclude` — Explanation

## Purpose

`gitinfo/exclude` is a **Git-internal, per-clone ignore file**. It is *not* part of the project source, it is *not* version-controlled, and it is *not* shared with collaborators. Git automatically creates it (with the contents shown here) when you run `git init`, and then consults it as an additional source of "untracked files to hide" alongside `.gitignore` and `core.excludesFile`.

Its responsibility is narrow: **let a single developer hide local, machine-specific files (editor droppings, scratch notes, local DBs, build artifacts) without polluting the shared `.gitignore` and without opening a PR.** Think of it as the developer-private sibling of `.gitignore`.

In this repository as committed, the file is the **stock template with every line commented out**. It therefore excludes *nothing* right now. Any behavior you observe about untracked files in this repo is governed by `.gitignore` (root) and Git's built-in/global excludes, not by this file.

## Key Components

There are no classes, functions, or constants — it is a plain-text pattern list in `.gitignore` syntax. Line-by-line:

| Line | Content | Meaning |
|---|---|---|
| 1 | `# git ls-files --others --exclude-from=.git/info/exclude` | A hint in a comment: the canonical way to see what this file would hide is to run that command. It documents the intended usage rather than performing it. |
| 2 | `# Lines that start with '#' are comments.` | Syntax reminder: `#` introduces a comment; a literal `#` at the start of a pattern must be escaped as `\#`. |
| 3–4 | `# For a project mostly in C, ...` | Boilerplate adapted from Git's default template, explaining that the upcoming patterns are examples. |
| 5 | `# *.[oa]` | Commented-out sample pattern to ignore C object files (`.o`, `.a`). |
| 6 | `# *~` | Commented-out sample pattern to ignore editor backup files (e.g., `foo~`). |
| 7 | (blank) | Ignored by Git. |

Because **every line is a comment or blank**, the effective rule set is the empty set.

## Patterns

- **`.gitignore` syntax**: shell-style globs, `!` negation, `**` for arbitrary depth, trailing `/` for directories-only, leading `/` for repo-root anchoring. Same grammar as `.gitignore`; the only difference from `.gitignore` is *location and commit status*, not pattern semantics.
- **Layered exclusion model**: Git merges patterns from (in order of *increasing* precedence) `core.excludesFile` (typically `~/.config/git/ignore`), then `$GIT_DIR/info/exclude`, then `.gitignore` files from the worktree root downward, then command-line `--exclude` options. Practically: a `.gitignore` pattern for the same path wins over a pattern here, so this file is for things nobody else should have to know about.
- **Template idiom**: The comments are literally the boilerplate Git writes on `git init`; they exist to teach the syntax. Editing this file is intentionally a manual, developer-local action (`git config core.excludesFile` is the alternative for cross-repo personal ignores).

## Dependencies

- **Depends on**: nothing in the `reasons` / `reasons_lib` / `tests` Python packages. It is read exclusively by the `git` binary. It sits inside `.git/`, which Git treats as its own metadata directory and which is never itself tracked.
- **Consumed by (imported_by is not applicable — it's a data file)**:
  - `git status`, `git add`, `git ls-files --others`, `git clean -n`, `git stash -u` (with `--include-untracked`), etc., when collecting untracked paths.
  - The commented sample command on line 1 references `git ls-files --others --exclude-from=.git/info/exclude` — note that `--exclude-from` here *reads* the file, it does not rebuild it.
- **Sibling files it interoperates with**: root `.gitignore` (tracked, shared) and `core.excludesFile` (machine-wide). It has **no relationship** to the Python source or tests — no module imports it and it cannot import anything.

## Flow

There is no runtime control flow in the file itself. The relevant Git-side flow when, e.g., `git status` runs:

1. Git enumerates paths under the worktree that are not in the index.
2. For each path it evaluates exclusion sources in precedence order (`core.excludesFile` → `$GIT_DIR/info/exclude` → `.gitignore` hierarchy → CLI `--exclude`).
3. For *this* file, Git parses line-by-line, discards comments/blank lines, and matches the surviving patterns.
4. Matching paths are omitted from the "untracked files" section.

Since step 3 filters out all six lines here as comments/blank, step 4 removes nothing because of this file. If you uncomment `*~`, step 4 would then hide every `*~` backup file from `git status` / `git add .`, **but not from `git add <path>` explicitly** (explicit paths override ignore rules in most commands).

## Invariants

- **Never committed**: `.git/info/exclude` lives inside the `.git` directory, so it can never appear in `git status`, `git diff`, or a commit. Conflicts with a collaborator are impossible by construction.
- **Additive existence, overriding patterns**: Git creates the file on `git init`, and it is always considered when collecting untracked files. Its patterns do not override `.gitignore` for the same path.
- **Comment/blank lines are inert**: A line is only a rule if it is non-blank and does not start with an unescaped `#`. Given the current contents, the effective exclusion set is empty.
- **Matches are path-pattern matches, not prefix-string matches**: a rule like `*.log` matches only *basename* glob matches, whereas `logs/` matches a directory anywhere; `/logs/` matches only at the repo root. This is identical to `.gitignore` semantics.
- **Explicitly-added files bypass ignore**: even a matching pattern here will not block `git add <exact-path>`. Excludes are a *discovery* filter, not an authorization gate.

## Error Handling

- **No errors are raised by this file** — there is no code execution. Malformed patterns are silently ignored by Git (they simply never match), so a typo produces a silent no-op rather than a failure.
- **A missing file is not an error** — Git treats an absent `info/exclude` as an empty exclude list, so deleting or truncating this file is safe. Git will not recreate it after `git init`.
- **Consequence for maintainers**: silent no-ops mean the *absence of an expected ignore* is the failure mode you'll actually see. If `git status` shows something you expected hidden, check (a) the pattern against `.gitignore` syntax, (b) that a `.gitignore` in a subdirectory doesn't outrank this file, and (c) that the file isn't being bypassed by an explicit `git add <path>`. None of those produce an error message.

## Practical guidance for a maintainer of *this* repo

Because the file is the empty template, do **not** treat it as a source of project ignore policy. The policy that applies to collaborators and CI is the root `.gitignore`. Use `.git/info/exclude` only for things you personally don't want to commit — e.g., an editor-specific `*.swp`, a personal `scratch/` directory, or a locally regenerated `reasons.db` if you keep a different one per machine. Anything that should be true for all contributors (generated artifacts from `reasons/`, virtualenvs, `__pycache__`) belongs in `.gitignore`, never here.

## Topics to Explore

- [file] `.gitignore` — The *shared, tracked* ignore policy for this repo; compare its patterns against `.git/info/exclude` to see what is intentionally team-wide versus developer-private.
- [general] `git-exclude-precedence` — How `core.excludesFile` → `.git/info/exclude` → `.gitignore` are layered and overridden; important because a `.gitignore` in a subdirectory will beat a rule here.
- [general] `git-ls-files-others` — Run `git ls-files --others --exclude-from=.git/info/exclude` (the command in the file's first commented line) to see exactly which untracked paths this file would hide if it had rules.
- [file] `.git/config` — Holds `core.excludesFile` and other local config; relevant to know whether a machine-wide ignore file is also in play alongside this one.
- [general] `git-add-pathspec-overrides` — Why explicit `git add <path>` bypasses ignore files; useful when a "hidden" file still gets accidentally staged.

## Beliefs

- `git-info-exclude-is-local-only` — `.git/info/exclude` applies only to the current clone and is never tracked or committed, unlike `.gitignore`.
- `git-info-exclude-currently-empty` — Every line in this file is a comment or blank, so it currently excludes zero paths.
- `git-info-exclude-is-created-by-git-init` — The file's contents are the default template written by `git init`, not project-authored configuration.
- `gitignore-outranks-info-exclude` — For the same path, a rule in a `.gitignore` takes precedence over a rule in `.git/info/exclude`, so this file cannot override shared ignore policy.
- `git-info-exclude-enables-private-ignores` — Adding patterns here hides local files from `git status`/`git add .` without modifying `.gitignore` or creating a commit, but explicit `git add <path>` still bypasses it.
