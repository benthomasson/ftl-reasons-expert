---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Practice the `git rm --cached` → remove nested `.git` → re-add sequence in a scratch branch to see the index transition from `160000` back to `100644`.

# Practicing the `160000` → `100644` recovery on a scratch branch

## First, what the observations do (and don't) show

The gathered evidence is almost entirely about the Python package layout, **not** about git plumbing:

- `inspect_repo_hidden_git_state` lists 151 visible entries under `.` — `reasons/`, `reasons_lib/`, `tests/`, plus `CLAUDE.md`, `CONTRIBUTING.md`, `README.md`, `pyproject.toml`. It reports **no hidden entries**, so we cannot see `.git`, `.gitmodules`, or a nested `reasons_lib/.git` from this snapshot.
- `search_git_index_and_submodule_terms` for `160000|100644|git rm --cached|git ls-files|submodule|nested \.git|scratch branch` returned **`total_count: 0`**. Nothing in the repo scripts, tests, or docs automates or even mentions this procedure.
- `search_reasons_lib_references` also returned **0**, despite `reasons_lib/` containing 33 files.

**Missing:** no `git ls-files -s` / `git ls-tree HEAD` / `git status` output, no `.gitmodules`, no CI workflow files, and no line-numbered excerpts of any git-facing file. So the sequence below is the canonical git procedure, anchored to this repo's structure, with the expected index output spelled out — *not* a trace of an actual recorded transition in this checkout.

## Why this repo is a plausible candidate for the 160000 bug

`pyproject.toml` ends with:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

Both packages are *declared* installable. `CLAUDE.md` (Project Structure block) explains the second one:

> `reasons_lib/  # backwards-compat shim — re-exports from reasons/`

That `reasons/`-and-`reasons_lib/` duplication is exactly the shape that produces a gitlink: if someone ever ran `git clone` *inside* `reasons_lib/` (or `reasons/`), the directory acquires its own `.git`, and from then on git **refuses to recurse** — it records the directory as a single submodule pointer.

Also note the two directories are *not* identical: `reasons/` lists `check_quotes.py` and `merkle.py`, which `reasons_lib/` does not. So a "the shim is a verbatim copy" assumption is wrong, and any recovery should be verified file-by-file.

A real-world consequence: with `reasons_lib` staged as `160000`, a fresh clone produces an **empty** `reasons_lib/` directory, and `pip install -e .` / `uv run reasons ...` fails because setuptools is told to package a directory that has no sources.

## What the modes mean

| Index mode | Meaning in `git ls-files -s` |
|---|---|
| `100644` | A regular file blob (what every `.py` file should be) |
| `040000` | A tree (a directory; appears in `git ls-tree`, not in `ls-files`) |
| `160000` | A **gitlink** — a *commit SHA*, i.e. "this path is a separate repository" |

The gitlink is what makes the transition look odd: `160000` is replaced not by one `100644` line but by a `040000` tree entry whose leaves are the `100644` blobs. `git ls-files -s` therefore stops printing a single `160000 ... reasons_lib` line and starts printing one `100644` line per file, e.g. `100644 <sha> 0 reasons_lib/__init__.py`.

## The sequence, step by step

### 0. Make it disposable

```bash
git switch -c scratch/gitlink-160000
```

A throwaway branch means the destructive step (deleting a nested object store) is cheap to abandon: `git switch main && git branch -D scratch/gitlink-160000`.

### 1. Record the "before" state

```bash
git ls-files -s | grep '^160000'          # expect: 160000 <sha> 0 reasons_lib (or reasons)
git ls-tree HEAD reasons_lib               # expect: 160000 commit <sha>\treasons_lib
git status --short                         # expect: " M reasons_lib  (new commits)" or untracked content
git submodule status                       # empty unless a .gitmodules entry also exists
```

Write the SHA down — it is the nested repo's `HEAD` commit, and it is the only thing git kept.

### 2. `git rm --cached`

```bash
git rm --cached reasons_lib
# for a non-recursive gitlink this is enough; if git objects, try:
#   git rm --cached -r reasons_lib
#   git rm --cached reasons_lib/__init__.py   (files inside a broken tree)
```

`--cached` is the important flag: it removes **only the index entry**, leaving every file on disk untouched. After this, `git ls-files -s reasons_lib` prints nothing and `git output` shows a staged `deleted: reasons_lib`.

Doing this *before* deleting the nested `.git` is deliberate: you get a clean, unambiguous "delete the gitlink" half of the diff, which is what makes the mode change legible in step 5.

### 3. Remove the nested `.git` — the destructive step

```bash
ls -la reasons_lib/.git                  # is it a directory? or a file containing "gitdir: ..."?
cat reasons_lib/.git/config              # confirm it's a stray clone, not the outer repo
git -C reasons_lib log --oneline -5      # anything worth keeping?
git -C reasons_lib bundle create /tmp/reasons_lib.bundle --all   # back it up first
rm -rf reasons_lib/.git
```

Two hazards:

- **`.git` can be a *file*** (`gitdir: ../../elsewhere`), produced by `git worktree add` or a submodule checkout. Deleting that file instead of the directory it points at leaves the real object store behind.
- Removing it destroys the nested repo's history permanently. `git bundle` (or `mv reasons_lib/.git /tmp/`) preserves it, and the bundle is also useful for proving later that no unique commits were lost.

Also check for a `.gitmodules` at the root — if one exists, the directory was a *registered* submodule rather than an accidental embedded repo, and the fix is different (`git submodule deinit` + edit `.gitmodules`, or `git rm --cached .gitmodules` if you're converting to plain files).

### 4. Re-add

```bash
git add reasons_lib
```

Before step 3, this same command emits:

> `warning: adding embedded git repository: reasons_lib`
> `hint: You've added another git repository inside your current repository. ... use 'git add -f' ... or remove the .git directory`

`-f` only silences the warning — it still stages `160000`. Actually removing the directory is what changes the mode.

One subtlety worth noticing while you practice: once the nested repo boundary is gone, `.gitignore` rules from the *outer* repo (`.gitignore`, 21 lines: `__pycache__/`, `*.pyc`, `*.db`, `.venv/`, `uv.lock`, …) now apply to `reasons_lib/`'s contents, and any `.gitignore` *file inside* `reasons_lib/` becomes an ordinary tracked file. `git status` will likely show `__pycache__` or `*.egg-info` entries disappearing from consideration — compare `git add -n reasons_lib` (dry run) before and after.

### 5. Verify the transition

```bash
git ls-files -s reasons_lib | head -3
# 100644 <blob-sha> 0 reasons_lib/__init__.py
# 100644 <blob-sha> 0 reasons_lib/api.py
# 100644 <blob-sha> 0 reasons_lib/ask.py

git ls-files -s reasons_lib | awk '{print $1}' | sort -u
# 100644            <- nothing but this

git ls-files -s | grep -c '^160000'      # 0

git diff --cached --summary | head
#  delete mode 160000 reasons_lib
#  create mode 100644 reasons_lib/__init__.py
#  create mode 100644 reasons_lib/api.py
#  ...
```

That `--summary` output is the payoff: a single `delete mode 160000` line followed by 33 `create mode 100644` lines (the count comes from the `reasons_lib/` listing in the observations). Commit it, then confirm the other direction:

```bash
git commit -m "practice: un-gitlink reasons_lib"
git ls-tree HEAD reasons_lib
# 040000 tree <tree-sha>\treasons_lib
```

`160000 commit` → `040000 tree` at the tree level; `160000` → `100644` at the file level.

### 6. Verify the tree is complete before trusting it

Because the shim is *supposed* to mirror `reasons/`, diff the two listings rather than eyeballing:

```bash
diff <(git ls-tree --name-only HEAD reasons/     | xargs -n1 basename | sort) \
     <(git ls-tree --name-only HEAD reasons_lib/ | xargs -n1 basename | sort)
```

Expect `check_quotes.py` and `merkle.py` on the `reasons/` side only, per the observed listings.

### 7. Discard

```bash
git switch main
git branch -D scratch/gitlink-160000      # practice branch, no value in keeping
```

## Failure modes this practice should inoculate you against

- **`git add -f` "fixes" the warning but keeps `160000`.** The only thing that flips the mode is removing the `.git` boundary.
- **`git update-index --chmod` cannot convert `160000`.** Chmod only toggles the executable bit on `100644`/`100755`.
- **`git rm --cached` without `--cached`** deletes the working files too, and on a gitlink it can refuse with "has staged content different from both the file and the HEAD".
- **Deleting the nested `.git` first**, then running `git add`, leaves you reconciling an existing gitlink entry instead of cleanly re-adding — you lose the readable `delete mode 160000` / `create mode 100644` pair in `git diff --cached --summary`.
- **Assuming the case is `reasons/` vs `reasons_lib/` is symmetric.** Only one of them can be the gitlink; confirm with `git ls-files -s` before touching anything.

## Topics to Explore

- [general] `gitls-files-stage-modes` — Drill into `git ls-files -s` vs `-t` vs `--debug` and `git ls-tree -t` to see how `040000`, `100644`, `100755`, `120000`, and `160000` are reported at each layer; this is the diagnostic vocabulary the practice depends on.
- [file] `pyproject.toml` — The trailing `[tool.setuptools] packages = ["reasons", "reasons_lib"]` is the reason a `160000` gitlink is not cosmetic: it makes the built package silently empty. Worth checking whether packaging should tolerate a missing shim.
- [file] `CLAUDE.md` — The Project Structure block documents `reasons_lib/` as a backwards-compat shim; that contractual role is what makes "did the re-add capture every file?" verifiable rather than arbitrary.
- [file] `.gitignore` — After the nested `.git` disappears, these 21 patterns start governing `reasons_lib/`'s contents for the first time; confirm nothing you *want* tracked (`*.db`, `network.json`, `beliefs.md`) gets swallowed.
- [general] `nested-git-prevention-guard` — Since `search_git_index_and_submodule_terms` found zero references anywhere in the repo, there is no test or hook asserting index modes; a one-line CI check (`! git ls-files -s | grep -q '^160000'`) would catch a regression before it compounds.

## Beliefs

- `index-mode-160000-marks-a-gitlink` — A path staged at mode `160000` records a commit SHA for a nested repository rather than file blobs, and appears as `160000 commit <sha>` in `git ls-tree`.
- `nested-git-directory-causes-gitlink-staging` — A directory containing its own `.git` is staged as `160000`, and `git add` emits `warning: adding embedded git repository`; `git add -f` suppresses the warning without changing the mode.
- `git-rm-cached-leaves-worktree-intact` — `git rm --cached <path>` removes only the index entry, which is why it is run before deleting the nested `.git`.
- `removing-nested-git-enables-100644-readd` — After the inner `.git` is deleted, `git add <dir>` stages each file as `100644` under a `040000` tree entry, and `git diff --cached --summary` reports one `delete mode 160000` plus one `create mode 100644` per file.
- `pyproject-packages-lists-both-reasons-and-reasons_lib` — `[tool.setuptools]` in `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]`, so a `160000` gitlink on either path yields an installable package with no source files.
- `repo-has-no-automated-gitlink-guard` — `search_git_index_and_submodule_terms` matched `160000`, `100644`, `git rm --cached`, `git ls-files`, and `submodule` zero times across the codebase, so nothing enforces or tests index modes.
