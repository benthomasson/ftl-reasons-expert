---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Whether git tags exist per changelog version and whether a tag was cut for the `rms` → `reasons` rename; the only way to recover a historical compat window.

## Do git tags exist per changelog version?

**No.** Every piece of git metadata in the observations points the same way:

- `.git/refs/tags/` is present but is listed only as a directory. Compare against `.git/refs/heads/` and `.git/refs/remotes/…` which both contain concrete *file* entries (`heads/main`, `remotes/origin/main`, etc.). No tag file is enumerated under `.git/refs/tags/`.
- `.git/packed-refs` is 109 lines (108 returned) and **every** line is a `refs/remotes/origin/*` ref. There is not a single `refs/tags/*` entry.

So there are neither loose tags nor packed tags. None of the 0.1.0 … 0.18.0 versions documented in `CHANGELOG.md` (lines 7–139) were tagged.

## Was a tag cut for `rms` → `reasons`?

**No.** The rename is documented at `CHANGELOG.md` line 109:

> `- Renamed from \`rms\` to \`reasons\` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study`

That is the 0.3.0 entry (the `## [0.3.0] - 2026-03-23` header is at line 107, directly above it). Since no tags exist anywhere, this rename was never tagged either.

The only git ref that mentions a rename is the remote branch:

- `.git/packed-refs` line 100: `8a2b15362b483f3ae420085ad2fac92e2b64d1cf refs/remotes/origin/rename-reasons-lib-to-reasons`

But that branch is about the *library namespace* (`reasons_lib` → `reasons`), not the original CLI/package `rms` → `reasons` rename. `CLAUDE.md` line 35 describes the current state as `reasons_lib/ # backwards-compat shim — re-exports from reasons/`, and `reasons_lib/__init__.py` is literally `from reasons import *`. That shim keeps the `reasons_lib` import path alive but has nothing to do with recovering an `rms`-named surface, and it is not a tagged snapshot of the 0.2.x era.

## Recovering the historical compat window

Because there is no tag at `0.2.0` (last `rms` version) or `0.3.0` (first `reasons` version), you cannot recover the compat window by checking out a tag. The observations suggest three alternate source-of-truth avenues, none of which is a git tag:

1. **PyPI artifacts.** `CHANGELOG.md` line 108 records that 0.3.0 was "Published to PyPI as `ftl-reasons`". The 0.2.0 sdist/wheel for the pre-rename `rms`-named package and the 0.3.0 sdist/wheel are the only durable installed artifacts of the compat boundary. This is the closest thing to a "historical compat window" that survived.
2. **Git commit history.** `git log -S "Renamed from" -- CHANGELOG.md` will locate the commit that wrote line 109; the parent of that commit is the pre-rename source. This is not in the observations, so it needs to be run.
3. **Remote branches.** `refs/remotes/origin/rename-reasons-lib-to-reasons` (`8a2b153…`) at least names an in-repo rename effort, but it is a *different* rename than the 0.3.0 `rms` → `reasons` one, so it should not be treated as a substitute.

Also worth flagging: the current version in `pyproject.toml` line 5 is `0.58.0`, while `CHANGELOG.md` stops at `0.18.0`. That gap (and the missing `0.11.0`, `0.9.0`, `0.8.0` entries in the changelog) reinforces that releases are published without being tagged or fully changelogged — tag-based recovery was never the project's practice.

### What is still missing to answer "the only way" definitively

- Actual output of `git tag -l` / `git show-ref --tags` (to be sure `packed-refs` and `refs/tags/` are exhaustive — a `.git/packed-refs` could be truncated in the observation, though 108/109 lines returned makes that unlikely).
- PyPI release history for `ftl-reasons` (and any pre-rename `rms`-named distribution), to confirm which versions are actually retrievable.
- `git log --all --oneline` to locate the rename commit, because commit history — not tags — is the only in-repo reconstruction path.

Given the current evidence, the honest statement is: **no tags exist, no tag was ever cut for the rename, and therefore the historical compat window can only be reconstructed from PyPI artifacts and git commit history, not from `.git/refs/tags`.**

## Topics to Explore

- [general] `git tag inventory` — Run `git tag -l` and `git show-ref --tags` to confirm the `.git/refs/tags/` directory is truly empty and `packed-refs` has no hidden tag lines beyond the 108 returned.
- [general] `pypi-ftl-reasons-release-history` — Enumerate published versions on PyPI; this is the only artifact trail that preserves the pre- and post-`rms`→`reasons` compat surfaces.
- [general] `git-log-rename-commit` — `git log -S "Renamed from" -- CHANGELOG.md` to pinpoint the commit that introduced line 109, then diff its parent/child to recover the actual rename.
- [file] `reasons_lib/__init__.py` — The only surviving shim; confirm it re-exports `reasons` and that no equivalent `rms` shim exists.
- [file] `pyproject.toml` — The 0.58.0 version vs. 0.18.0 changelog ceiling shows why per-version tags would be needed and why they aren't there.

## Beliefs

- `no-git-tags-exist` — Neither `.git/refs/tags/` nor `.git/packed-refs` contains any `refs/tags/*` entry, so no changelog version is tagged.
- `rms-to-reasons-rename-is-untagged` — The 0.3.0 `rms`→`reasons` rename recorded at `CHANGELOG.md` line 109 has no corresponding tag or branch; the only rename branch (`packed-refs` line 100) refers to `reasons_lib`→`reasons`, not `rms`→`reasons`.
- `reasons-lib-is-a-compat-shim` — `reasons_lib/__init__.py` exists solely to `from reasons import *` (per `CLAUDE.md` line 35), preserving the `reasons_lib` import path but not the pre-0.3.0 `rms` path.
- `rename-recoverable-via-pypi-not-git` — `CHANGELOG.md` line 108 records 0.3.0 being "Published to PyPI as `ftl-reasons`", making PyPI artifacts the durable record of the rename boundary in the absence of tags.
- `changelog-lags-declared-version` — `CHANGELOG.md`'s newest entry is 0.18.0 while `pyproject.toml` line 5 declares `0.58.0`, confirming releases are not tagged nor consistently changelogged.
