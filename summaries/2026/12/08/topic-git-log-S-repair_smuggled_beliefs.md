---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: `git log -S` / `-G` across both files will enumerate every commit that added, removed, or renamed the symbol.

## What the claim says

> `git log -S` / `-G` across both files will enumerate every commit that added, removed, or renamed the symbol.

Taken at face value, this is a claim about a workflow (running `git log` with pickaxe flags against `reasons/check_stale.py` and `reasons_lib/check_stale.py`) and about what that workflow guarantees ("every commit that added, removed, or renamed the symbol"). The observations give us enough to evaluate both parts — and the claim does not hold up.

## What the observations actually contain

The pattern searches returned **zero matches** for every git-history-related category:

| Pattern | Matches |
|---|---|
| `git log` | 0 |
| `pickaxe\|symbol history\|commit history\|history of` | 0 |
| `rename\|renamed\|renames` | 0 |
| `reasons_lib\|reasons/` | 0 |
| `def .*history\|git_history\|symbol_history\|commits_for\|log -S\|log -G` | 0 |

So there is **no code in this repo that runs `git log -S` / `-G`**, no symbol-history function, and no function named `commits_for`, `git_history`, or similar. The claim is therefore not describing existing code — it is a proposed *investigation technique*. That means we can only evaluate it against (a) the two files it names and (b) the semantics of git.

## Why the claim fails on the two named files

**`reasons/check_stale.py`** (765 lines; only lines 0–299 are shown) does use git, but not `git log`. Inside `check_stale(...)` it calls three helpers — `git_pinned_lines_hash`, `get_file_commit_sha`, and `file_changed_since` — whose definitions fall **beyond line 300** and are therefore not visible in the observations. The docstring confirms the mechanism used is `git show` to read a file *as it stood at `pinned_sha`*:

> "With git_aware=True and a pinned_sha, the pinned text is read from the file as it stood at pinned_sha (`git show`)"

That is a **single-blob lookup**, not history enumeration. So even if `-S` were run manually, the code path it is supposedly describing does not exist.

**`reasons_lib/check_stale.py`** is 3 lines total:

```python
"""Backwards-compatibility shim — use ``from reasons.check_stale`` instead."""
from reasons.check_stale import *  # noqa: F401,F403
```

This file **never mentions any symbol by name.** Running `git log -S <symbol> -- reasons_lib/check_stale.py` will therefore always return zero commits, because the number of occurrences of `<symbol>` in that path was never nonzero. The only commit that "adds" anything here is the commit that created the shim, and it added the wildcard import — not the symbol. The claim "across both files" is thus misleading: only one of the two files carries the symbol.

## Why `-S` / `-G` do not guarantee "every commit that added, removed, or renamed"

Even ignoring the shim, the claim overstates what git can do:

- **`git log -S<string>`** (pickaxe) reports commits where the **count** of `<string>` changed. This catches a symbol being introduced or deleted, and it *will* catch a rename of the identifier itself (old name removed + new name added), but it is blind to a **file rename** unless paired with `--follow`.
- **`--follow` only accepts a single path.** You cannot run `git log --follow -S symbol -- reasons/check_stale.py reasons_lib/check_stale.py`; git rejects or ignores the renames. So "across both files" and "renamed" are mutually exclusive in one command.
- **`git log -G<regex>`** reports commits whose **diff contains a line matching the regex**, not commits where the symbol's count changed. This means `-G` can false-positive on comments, imports, or unrelated lines that merely mention the name, and it can miss a symbol whose occurrence count changed without a matching line in the simplified diff (e.g. a merge that drops a line through conflict resolution).
- **`-S` and `-G` are alternative modes** of the same pickaxe machinery, not complementary filters. Running both gives you the union, not "every commit" in any strict sense.
- **Path-limited history with renames is lossy.** `git log -S -- <path>` uses history simplification; when the file crosses a rename or a copy, the traversal stops at that commit unless `--follow` (single path) or `-M --find-renames` in an appropriate mode is used.

The repo itself has a relevant rename in its past: `CLAUDE.md` states *"Previously called \"rms\" — renamed because tool name ablation showed \"rms\" confused LLMs"*. That rename is exactly the kind of event `-S` will *not* follow across both paths without a single-path `--follow`, so "every commit that renamed the symbol" is not delivered by the described command.

## Verdict

The claim is **not corroborated by the codebase and is technically inaccurate as a description of `git log` behavior**:

1. No code implements or invokes `git log -S`/`-G` (0 matches in every related pattern).
2. `reasons/check_stale.py`'s git integration is `git show`-based single-blob resolution via `git_pinned_lines_hash` / `file_changed_since` / `get_file_commit_sha`, whose bodies aren't even in the returned 300 lines.
3. `reasons_lib/check_stale.py` is a 3-line wildcard re-export and contains no symbol names, so `-S` against it can never match.
4. `--follow` is single-path, so "across both files" and "renamed" cannot both be satisfied in one invocation.

**What's missing to fully verify:** the remaining 465 lines of `reasons/check_stale.py`, specifically the definitions of `get_file_commit_sha`, `file_changed_since`, `git_pinned_lines_hash`, and `_pinned_result`, plus the actual `subprocess` calls they contain. Those are the only places a `git log` could conceivably hide, and the pattern search already says it isn't there.

## Topics to Explore

- [file] `reasons/check_stale.py` — Lines 300–765 hold `get_file_commit_sha`, `file_changed_since`, `git_pinned_lines_hash`, and `_pinned_result`; these are the only git-touching code in the repo and determine whether any history traversal happens at all.
- [function] `reasons/check_stale.py:check_stale` — The `git_aware` + `pinned_sha` branch is where `git show` vs. content hashing is decided; read it to see the actual staleness contract.
- [general] `git-follow-single-path-limitation` — Why `--follow` cannot be combined with multiple pathspecs, and how that breaks the "across both files + renames" claim.
- [general] `pickaxe-semantics` — The precise difference between `-S` (count change) and `-G` (regex in diff) and why they are alternative modes.
- [file] `reasons_lib/check_stale.py` — A 3-line wildcard shim; useful as a concrete example of a file that path-limited pickaxe searches can never attribute a symbol to.

## Beliefs

- `no-git-log-usage-in-codebase` — No file in the repo contains `git log`, `log -S`, `log -G`, or a `def *history`/`commits_for` function (all pattern searches returned 0).
- `reasons-lib-check-stale-is-a-wildcard-shim` — `reasons_lib/check_stale.py` is 3 lines containing only a docstring and `from reasons.check_stale import *`, so it names no symbol that `-S` can match.
- `check-stale-git-path-uses-git-show-not-log` — The `git_aware` branch of `check_stale` reads the pinned version via `git show` (`git_pinned_lines_hash`) rather than enumerating commits.
- `git-follow-requires-single-path` — `--follow` accepts exactly one pathspec, so "renames across both files" cannot be resolved by a single `git log` invocation.
- `check-stale-upgrades-pinned-sha-on-fresh-verdict` — When `locate_pinned_lines` returns `fresh`, `check_stale` advances `metadata["pinned_sha"]` to the current file SHA and bumps its `sha_bumped` counter.
