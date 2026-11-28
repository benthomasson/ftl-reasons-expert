---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: `git log --follow reasons_lib/__init__.py` to establish when the alias was introduced and whether any commit references a removal milestone

# `git log --follow reasons_lib/__init__.py` — what it establishes, and what we can already see

## TL;DR

The observations do **not** contain any `git log` output, so I can't state a commit hash or introduction date. What the observations *do* establish is the shape and current status of the alias, plus enough context to know exactly what to look for in the log: a `rms_lib → reasons_lib` rename (tied to the 0.3.0 package rename), and **no** documented removal milestone anywhere in the tree.

## What the command is for

`git log --follow reasons_lib/__init__.py` answers two questions:

1. **When was the alias introduced?** `--follow` is essential here because `CHANGELOG.md` records that the project was *"Renamed from `rms` to `reasons` (CLI, library, package)"* at **0.3.0** (roughly `CHANGELOG.md` lines 78–82). A directory rename `rms_lib/ → reasons_lib/` would cause plain `git log` to stop at the rename boundary; `--follow` follows the content of the file backward through the rename.

2. **Is there a removal milestone?** i.e. does any commit message or code comment say "remove the `reasons_lib` shim at 1.0" or similar.

## What we can confirm without git history

**The shim is a one-liner.** `reasons_lib/__init__.py` is 3 lines total, and its only content is `from reasons import *  # noqa: F401,F403` (line 1). Everything the shim provides comes from `reasons/__init__.py`, which defines the three core dataclasses (`Justification`, `Node`, `Nogood`).

**It ships as a real package.** `pyproject.toml:31` sets `packages = ["reasons", "reasons_lib"]`, so the shim is published on PyPI at the current version (`0.58.0`, `pyproject.toml:5`). This is not a leftover file — it is a packaged, installable module.

**No internal consumers.** Grepping for `from reasons_lib|import reasons_lib` returns **0 matches** across the repo. The shim exists purely for external consumers; nothing in `reasons/`, `tests/`, or the tooling depends on it. That makes it easy to remove *and* easy to forget about.

**The alias predates the current changelog formatting.** `CHANGELOG.md:136` (the 0.1.0 entry) already says *"Python API layer (`reasons_lib.api`) returning dicts…"*, even though the rename to `reasons` is recorded under 0.3.0. Either the changelog was rewritten in place after the rename, or `reasons_lib` existed before `reasons` did. Either way, **the changelog does not record the introduction of the shim itself** — it only records the earlier `reasons_lib.api` name.

**No deprecation anywhere.** Grepping `alias|deprecat|removal|backward compat|migration` finds:
- `CLAUDE.md:24` — describes `reasons_lib` as the "backwards compat" alias
- `CLAUDE.md:35` — calls `reasons_lib/` a "backwards-compat shim"
- `reasons/cli.py:3211` and `reasons/cli.py:4027` — these are CLI aliases (`--domain-id`, `research → repair`), **not** the package alias
- `reasons/storage.py:136` — database schema migration, unrelated
- Test names in `tests/test_research.py:656`, `tests/test_sync_agent.py:433`, `tests/test_cli.py:1386` — unrelated to the package alias

So: **no removal milestone is documented in the changelog, in `CLAUDE.md`, or in the source.** The closest thing to source-of-intent is `CLAUDE.md:24` and `:35`.

## What the log itself would need to show

When you actually run the command, look for these three signatures in the output:

- A commit whose diff adds `reasons_lib/__init__.py` with `from reasons import *` — likely dated alongside the `rms → reasons` rename (0.3.0, `2026-03-23`).
- A **rename detection** entry (`R` in `--name-status`, or a commit following `rms_lib/__init__.py → reasons_lib/__init__.py`) — this is the "when the alias first appeared" answer.
- Any commit whose message or diff body contains `deprecat`, `remove`, `1.0`, `milestone`, or `sunset` adjacent to `reasons_lib`. Given nothing in-tree mentions this, expect **zero such commits** — confirming there is no scheduled removal.

If you want to speed that up:
```bash
git log --follow --name-status -- reasons_lib/__init__.py    # catches renames
git log --follow -S 'from reasons import *' -- reasons_lib/__init__.py  # first commit with the shim line
git log --all --grep='rms.*reasons'                          # the rename commit
```

## Caveat: the shim's surface area

`from reasons import *` only re-exports names bound in `reasons/__init__.py`. `CHANGELOG.md:136` advertises `reasons_lib.api`, `reasons_lib.cli`, etc. — submodule paths that a `reasons_lib/__init__.py` re-export cannot satisfy unless there are separate shim files (`reasons_lib/api.py`) or `sys.modules` registration. The observations only show `reasons_lib/__init__.py`. If no other files exist under `reasons_lib/`, then external `from reasons_lib.api import ...` would raise `ModuleNotFoundError`, and the "backwards compat" claim in `CLAUDE.md:24` is only partially true. That is worth verifying before you declare the alias safe or unsafe.

## What's missing from the observations

- The actual `git log` / `git blame` output — no commit SHAs, dates, authors, or messages.
- Directory listing of `reasons_lib/` to see whether submodule shims exist.
- The full `CHANGELOG.md` line 140 (139 of 140 returned), which might contain a trailing removal note.
- Any tag-to-commit mapping linking `v0.3.0` to the rename commit.

## Topics to Explore

- [repo] `git log --follow --name-status -- reasons_lib/__init__.py` — The authoritative answer to "when was the alias introduced"; `--name-status` reveals the `rms_lib → reasons_lib` rename.
- [file] `CLAUDE.md` — Lines 24 and 35 are the only in-tree statements of intent for the shim ("backwards compat"), and they don't specify an end date.
- [general] `rms-to-reasons-rename` — The 0.3.0 rename in `CHANGELOG.md` is the event the shim most plausibly tracks; confirming it isolates the introduction commit.
- [general] `reasons-lib-submodule-coverage` — Whether `reasons_lib/api.py`, `cli.py`, etc. exist determines if `from reasons_lib.api import ...` (advertised in `CHANGELOG.md:136`) still works.
- [file] `pyproject.toml` — Line 31 (`packages = ["reasons", "reasons_lib"]`) is the release gate: the shim keeps shipping at 0.58.0 as long as it's listed there.

## Beliefs

- `reasons-lib-shim-is-reexport-only` — `reasons_lib/__init__.py` consists solely of `from reasons import *  # noqa: F401,F403` (line 1 of a 3-line file), re-exporting only names bound in `reasons/__init__.py`.
- `reasons-lib-has-no-internal-consumers` — Grep for `from reasons_lib|import reasons_lib` returns 0 matches, so no in-repo code depends on the shim.
- `reasons-lib-ships-at-current-version` — `pyproject.toml:31` lists both `"reasons"` and `"reasons_lib"` in `tool.setuptools.packages`, so the shim is published at the project's current version (0.58.0 per `pyproject.toml:5`).
- `alias-has-no-documented-removal-milestone` — Neither `CHANGELOG.md` nor `CLAUDE.md` nor source comments mention deprecating or removing `reasons_lib`; the only `deprecated` strings are for unrelated CLI aliases (`reasons/cli.py:3211`, `reasons/cli.py:4027`).
- `changelog-does-not-record-shim-introduction` — `CHANGELOG.md:136` attributes `reasons_lib.api` to 0.1.0 while the 0.3.0 entry records the `rms → reasons` rename, so the changelog cannot pin the commit that introduced the alias — only `git log --follow` can.
