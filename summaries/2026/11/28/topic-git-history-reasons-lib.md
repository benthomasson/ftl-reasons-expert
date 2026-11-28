---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Run `git log -S'reasons_lib' --all` and `git log --all -- reasons_lib` to find actual add/deprecate/remove commits.

# Finding the `reasons_lib` Lifecycle in Git History

## What the two commands actually do

They answer two *different* questions, which is why you run both.

### 1. `git log -S'reasons_lib' --all` — the "pickaxe" (content search)

`-S<string>` shows only commits where the **number of occurrences** of `reasons_lib` changed between the parent and the commit. It is not a path filter — it greps the diff for added or removed occurrences. (By default the argument is a literal string; `--pickaxe-regex` turns it into a regex. `reasons_lib` has no regex metacharacters that matter here, so both behave the same.)

Use it to find:
- the commit that first introduces `reasons_lib` (imports, docs, packaging),
- commits that rename/remove it wholesale,
- incidental mentions in files that never live under the `reasons_lib/` path — e.g. a CHANGELOG bullet or a `pyproject.toml` entry.

`--all` matters here: `.git/logs/HEAD` shows a run of `pull: Fast-forward` entries landing on `main`, and `.git/refs/remotes/` plus `.git/packed-refs` exist, so the interesting history may live on remote-tracking refs, not just the checked-out branch.

### 2. `git log --all -- reasons_lib` — the path filter (file lifecycle)

This restricts history to commits whose diff touched the pathspec `reasons_lib`. Because `reasons_lib` is a leading directory, this expands to everything under `reasons_lib/` (currently just `reasons_lib/__init__.py`). Rename detection is on for diffs, but **`git log -- <path>` does not follow renames** — so this lists every commit that added, modified, or deleted a file at that path, which is exactly the add/deprecate/remove trail you want.

Use it to find:
- the commit that creates `reasons_lib/__init__.py`,
- the commits that change its contents (`from reasons import *` today, per `reasons_lib/__init__.py:1`),
- the commit that deletes the directory, if one exists.

### Why both, and how to tighten them

`-S` is content-blind to paths; `-- reasons_lib` is content-blind (a whitespace-only edit still shows). Running both lets you distinguish *"the string appeared somewhere"* from *"the package changed shape"*. For sharper answers, filter by change type:

- `git log --all --diff-filter=A -- reasons_lib/__init__.py` → the add commit
- `git log --all --diff-filter=R --find-renames -- reasons_lib` → any rename into/out of the directory
- `git log --all --diff-filter=D -- reasons_lib/__init__.py` → the removal commit (if it exists)
- `git log -S'reasons_lib' --all -p -- pyproject.toml` → when the package was added to / dropped from `[tool.setuptools].packages`

## What the observations already tell us

The evidence points to a **shim, not a clean removal**:

| Signal | Location | Reading |
|---|---|---|
| `from reasons import *` (2 lines) | `reasons_lib/__init__.py` | `reasons_lib` holds no implementation — it re-exports `reasons` (the `Node`, `Justification`, `Nogood` dataclasses at `reasons/__init__.py`). Classic backward-compatibility alias. |
| `packages = ["reasons", "reasons_lib"]` | `pyproject.toml`, `[tool.setuptools]` | The alias is still shipped in the wheel. It is **not removed**. |
| "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers" | `CHANGELOG.md`, `## [0.1.0]` | Origin: `reasons_lib` was the *original* library package name, created before `reasons` existed. |
| "Renamed from `rms` to `reasons` (CLI, library, package)" | `CHANGELOG.md`, `## [0.3.0]` | The rename commit is the pivot point — likely where `reasons_lib` stopped being canonical and became a shim. |

So the likely history the two commands will surface is: **add around 0.1.0 → demote to alias at the 0.3.0 rename → never removed.** That last step is the "deprecate" you're hunting, and it may be a *soft* deprecation (package kept, code gutted) rather than a hard removal.

## What's missing (and why it matters here)

- **No `git log` output is in the observations.** The metadata dump lists `.git/objects/**`, `.git/logs/HEAD`, and `.git/packed-refs` but contains no commit messages or SHAs, so I cannot name the actual add/rename/remove commits. Run the two commands (add `--oneline --date=short --format='%h %ad %s'`) to get concrete anchors.
- **The reference scan is inconsistent.** `find_all_reasons_lib_references` reports `total_count: 0`, yet `pyproject.toml` literally contains `packages = ["reasons", "reasons_lib"]`. The scan must have excluded config/TOML files or run against a narrow file set — which is precisely the argument for using git history instead of a working-tree grep.
- **`CHANGELOG.md` is stale.** It stops at `## [0.18.0] - 2026-04-25` while `pyproject.toml` declares `version = "0.58.0"`. Any deprecation of `reasons_lib` after 0.18.0 is undocumented in that file, so git log is the only reliable record.

## Topics to Explore

- [repo] `git log --all --diff-filter=ARD --name-status -- reasons_lib` — Narrows the path-filtered log to only Add/Rename/Delete events, giving a clean lifecycle table without the noise of content edits.
- [file] `reasons_lib/__init__.py` — Confirms the shim is a pure re-export and checks whether any deprecation warning (`warnings.warn(..., DeprecationWarning)`) is emitted on import.
- [file] `CHANGELOG.md` — The only in-repo narrative of the `rms` → `reasons` rename, but stale past 0.18.0; worth diffing against the tag list.
- [file] `pyproject.toml` — `[tool.setuptools]` and `[project.scripts]` show that `reasons_lib` is still a shipped package while both entry points target `reasons.*`.
- [general] `pickaxe-vs-path-filter` — Practice distinguishing `-S` (occurrence count) from `-G` (regex in diff) and from path filtering, since the `reasons_lib` story hinges on a content-preserving rename.

## Beliefs

- `reasons-lib-is-a-compatibility-shim` — `reasons_lib/__init__.py` contains only `from reasons import *`, so it exposes no symbols that `reasons` does not.
- `reasons-lib-is-still-packaged` — `pyproject.toml` lists `packages = ["reasons", "reasons_lib"]`, so the alias is distributed despite the 0.3.0 rename to `reasons`.
- `reasons-lib-originated-as-the-python-api-layer` — The `## [0.1.0]` CHANGELOG entry names `reasons_lib.api` as the dict-returning API for CLI and tool-call consumers.
- `reasons-rename-pivots-at-0.3.0` — `CHANGELOG.md` records "Renamed from `rms` to `reasons` (CLI, library, package)" under 0.3.0, which is where `reasons_lib`'s demotion should appear in history.
- `changelog-lags-package-version` — `CHANGELOG.md`'s newest entry is 0.18.0 while `pyproject.toml` sets version 0.58.0, so post-0.18.0 `reasons_lib` changes are not documented in-repo.
- `reasons-lib-reference-scan-is-incomplete` — The repository-wide `reasons_lib` pattern search returned 0 matches while `pyproject.toml` contains the literal, indicating the scan excluded config files.
