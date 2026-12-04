---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Practice distinguishing mode `160000` from `100644` in `git ls-files -s` output so you can spot an accidental submodule in one glance

# Distinguishing `160000` from `100644` in `git ls-files -s`

## First, what the observations actually prove (and don't)

All four greps came back empty:

| Observation | Result | What it means |
|---|---|---|
| `grep_git_mode_160000` | 0 matches | The literal string `160000` appears in no working-tree file |
| `grep_git_mode_100644` | 0 matches | Same for `100644` |
| `grep_submodule_references` | 0 matches | No file mentions "submodule" |
| `grep_ls_files_usage` | 0 matches | No scripts call `ls-files` |

This is **expected and not evidence of good hygiene**. Git modes are not stored in file contents — they live in the binary index at `.git/index` (and in tree objects in the object database). Grepping `CLAUDE.md` (98 lines returned), `reasons/network.py`, `.claude/skills/reasons/SKILL.md`, or any other tracked file will *never* reveal a `160000` entry. The only way to observe modes is through plumbing commands such as `git ls-files -s` or `git ls-tree -r HEAD`.

So the observations are **insufficient** for the specific goal: they tell us nobody documented submodules, but they cannot tell us whether the repo contains one. What's missing is the output of `git ls-files -s` itself, plus `.gitmodules` contents and `git submodule status`.

## The format of `git ls-files -s`

Each line has three space-delimited fields, a tab, then the path:

```
<mode> <object> <stage>\t<path>
```

Concretely:

```
100644 3b18e512dba79e4c8300dd08aeb37f8e728b8dad 0\tCLAUDE.md
100644 8f2a1c0e9d4b7a6f3c2e1d0b9a8f7e6d5c4b3a21 0\t.claude/skills/reasons/SKILL.md
160000 4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e 0\tvendor/some-lib
```

Two things jump out on the gitlink line: the mode is `160000` (not a file mode), and the "object" is a **commit** SHA, not a blob SHA.

## The mode table you should memorize

| Mode | Meaning | Object type |
|---|---|---|
| `100644` | Regular file, non-executable | blob |
| `100755` | Regular file, executable | blob |
| `120000` | Symbolic link | blob (link target) |
| `160000` | Gitlink — a commit in another repo (what a submodule pins) | **commit** |
| `040000` | Tree (only in `ls-tree`, not listed by `ls-files -s`) | tree |

`100644` and `160000` are the two you'll see most, and they are visually similar at a glance. The distinguishing cues are:

1. **First column.** `160000` starts with `16`; file modes start with `10` (or `12` for symlinks). Scan column 1, not the hash.
2. **Object type.** Run `git cat-file -t <object>` — `blob` means a real file, `commit` means a gitlink. This is the definitive confirmation.
3. **`git status` symptom.** A modified gitlink shows as `modified: path (new commits)`, which is the fingerprint of a submodule, whereas a modified file shows `modified: path`.

## One-glance filtering commands

```bash
# Show only gitlink entries
git ls-files -s | awk '$1 == 160000'

# Tally modes in the index
git ls-files -s | cut -d' ' -f1 | sort | uniq -c

# Confirm object types for every non-100644 entry
git ls-files -s | awk '$1 != 100644 {print $2}' | xargs -n1 git cat-file -t

# Tree view also exposes the mode
git ls-tree -r HEAD | awk '$1 == 160000'
```

The `uniq -c` tally is the cheapest audit: on a healthy repo of this project you'd expect only `100644` (plus a handful of `100755` if any scripts are executable) and no `160000`.

## Why accidental submodules happen in a project like this

`CLAUDE.md` documents a layout with both a real package (`reasons/`) and a compatibility shim (`reasons_lib/`), plus directories such as `.claude/skills/reasons/`. If any of those directories were ever copied in from another checkout — or if someone ran `git init` inside one of them — then a later `git add .claude/skills/reasons` or `git add reasons` would stage the **directory as a gitlink** rather than its files:

```
160000 4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e 0\t.claude/skills/reasons
```

The damage is silent: the inner files are not stored in the parent repo at all — only a commit SHA that points into a repo nobody else has. Clones will show an empty directory. The fix is:

```bash
git rm --cached .claude/skills/reasons    # unstage the gitlink
rm -rf .claude/skills/reasons/.git        # remove the nested repo metadata
git add .claude/skills/reasons            # now stages real blobs as 100644
```

Never `rm -rf` before `git rm --cached`, or you lose the working files.

## What the observations cannot answer

- Whether the index contains any `160000` entries — no `git ls-files -s` output was captured.
- Whether `.gitmodules` exists — it wasn't listed or grepped by path.
- Whether `.claude/skills/reasons/` is a gitlink — the listing only shows its type as `dir`, which is consistent with *both* a real directory of files and a submodule working directory.
- Exact line numbers in `CLAUDE.md` for the `cli.py`/`storage.py` references used below — the content was returned without per-line offsets.

The practice to adopt: **before trusting a "no submodules" grep, run `git ls-files -s | awk '$1==160000'`. An empty grep means nothing here; an empty awk means everything.**

## Topics to Explore

- [general] `git-index-mode-audit` — Build a pre-commit or CI check that fails if `git ls-files -s | awk '$1==160000'` produces output, so accidental gitlinks can't land unnoticed.
- [file] `CLAUDE.md` — Its Project Structure section enumerates `reasons/` and `reasons_lib/`; verify those directories are tracked as blobs (many `100644` lines) rather than a single `160000` entry.
- [file] `.claude/skills/reasons/SKILL.md` — A tracked file that should appear as `100644`; if it ever appears as `160000` at the parent directory path, the skills tree has become a submodule.
- [general] `accidental-submodule-recovery` — Practice the `git rm --cached` → remove nested `.git` → re-add sequence in a scratch branch to see the index transition from `160000` back to `100644`.
- [general] `nested-git-repo-detection` — Compare `git ls-files -s` against `find . -name .git -type d` to catch repos nested inside the working tree before they are ever staged.

## Beliefs

- `git-modes-are-index-metadata-not-file-content` — A `160000` or `100644` entry can only be observed via `git ls-files -s` or `git ls-tree`; grepping working-tree files returns zero matches regardless of whether a submodule exists.
- `empty-mode-greps-do-not-imply-no-submodules` — The zero counts for `grep_git_mode_160000` and `grep_submodule_references` are consistent with both a clean repo and one containing accidental gitlinks.
- `reasons-package-exports-node-justification-nogood` — `reasons/__init__.py` is documented as defining the `Node`, `Justification`, and `Nogood` dataclasses.
- `reasons-lib-reexports-reasons` — `reasons_lib/` is a backwards-compatibility shim that re-exports symbols from `reasons/`.
- `reasons-persists-to-sqlite` — `reasons/storage.py` provides SQLite persistence, chosen per `CLAUDE.md` for ACID transactions during propagation cascades.
