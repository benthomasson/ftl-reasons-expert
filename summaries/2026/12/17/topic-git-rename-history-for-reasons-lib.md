---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Run `git log --follow --name-status --find-renames -- reasons_lib/...` to find content-preserving renames that `-S`/`-G` miss.

# `git log --follow --name-status --find-renames` — Detecting renames that pickaxe can't see

## What the command actually does

Break it apart:

| Flag | Effect |
|------|--------|
| `git log` | Walk commit history |
| `--follow` | Follow a **single file** across renames — i.e., keep tracing it when its path changed |
| `--name-status` | Print `A`/`M`/`D`/`R<score>`/`C<score>` per file instead of a diff body |
| `--find-renames` (= `-M`) | Enable similarity detection between deleted and added *paths* in each commit |
| `-- reasons_lib/...` | Pathspec terminator + target. **Only one pathspec is allowed with `--follow`.** |

Example output you'd be looking for:

```
0a1b2c3 Rename rms → reasons
R100    rms/__init__.py    reasons_lib/__init__.py
```

`R100` means "100% similarity — this is a pure rename, no content change."

## Why `-S` / `-G` miss this

`-S<string>` and `-G<regex>` are **pickaxe** filters. They show commits where the *count of a string occurrence* changed, or where a line matching a regex was added/removed **in the diff over a specific path**.

They fail on renames for three concrete reasons:

1. **You must already know the string.** To find out "where did `reasons_lib/` come from," you'd have to already type the exact identifier (`reasons`, `rms`, etc.). `--find-renames` *discovers* the pair by comparing whole trees.
2. **A 100% content-preserving rename has an empty patch** on the logical file. Once git collapses `D old + A new` into `R100 old new`, the string counts before/after are identical → `-S`/`-G` produce nothing.
3. **Pickaxe is path-scoped.** `git log -S foo -- reasons_lib/api.py` only inspects commits whose diff touched `reasons_lib/api.py`. If the file lived at `rms/api.py` in the earlier era, that pathspec never matches.

`--name-status --find-renames` sidesteps all three: it compares added vs. deleted blobs across the whole tree in each commit and labels the pair `R<score>`.

## Why `--follow` matters here specifically

`--follow` is the thing that keeps the pathspec anchored to *this file's identity* as it moves. Without it, after a rename, `git log -- reasons_lib/api.py` simply stops at the rename commit and you never see the `rms/` era.

**Caveat baked into the prompt's `...`:** bash does **not** expand `reasons_lib/...` — `...` is a literal filename, not a wildcard. And `--follow` rejects multiple pathspecs. So the real workflow is:

```bash
ls reasons_lib/
# __init__.py  api.py  (or whatever the shim contains)

git log --follow --name-status --find-renames -- reasons_lib/__init__.py
git log --follow --name-status --find-renames -- reasons_lib/api.py
```

Per the project's own docs (`CLAUDE.md` lines 24 and 35), `reasons_lib/` is a **backwards-compat shim — re-exports from `reasons/`**, and `CHANGELOG.md` 0.3.0 documents that the tool was renamed from `rms` to `reasons`. So this exercise is directly aimed at validating that claim: did `reasons_lib/*` actually *move* from an earlier path, or was it created fresh as a re-export stub? If it was created fresh, `--follow` will show the file starting at its creation commit with `A` status, and there's no rename to find — which is itself a useful negative result.

`--name-status` is essential: `git log --oneline -- Cheatsheet` won't tell you the file used to be `rms/cli.py`. You need the `R<score>` column to see the old path printed next to the new one.

## What the observations tell us (and what they don't)

Grounded facts:

- `search_find_renames` and `search_git_log` both return **0 matches** — nothing in this repo currently runs this command. You'd be introducing the pattern.
- `search_pickaxe` only hits `.git/hooks/prepare-commit-msg.sample` lines 15 and 32, which are **stock sample-hook comments** about `git diff --name-status -r`, not project code. Not a signal.
- `search_reasons_lib_refs` finds only four references — `CHANGELOG.md:136`, `CLAUDE.md:24`, `CLAUDE.md:35`, `pyproject.toml:31` — which means the shim is documented and packaged but not used elsewhere in the tree, consistent with its "backwards-compat only" role.
- `CHANGELOG.md` 0.3.0: *"Renamed from `rms` to `reasons` (CLI, library, package)"* — this is the exact historical rename `--find-renames`/`--follow` is meant to surface.

**Missing, and required to actually execute the plan:**

- No list of files inside `reasons_lib/` (the `search_reasons_lib_refs` search returned only docs, not the directory contents).
- No output from `git log` at all — so we cannot yet confirm whether any `R<score>` entries exist, or which old paths they came from.
- No `.gitattributes` / `-M<n>%` threshold settings, so we don't know if the default 50% similarity cut is appropriate for these files.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Run `git log --follow --name-status --find-renames --` on this to see whether the shim was created new or renamed from `rms/__init__.py` / `reasons/__init__.py`.
- [general] `pickaxe-vs-rename-detection` — Compare `git log -S` / `-G` output with `--find-renames --name-status` on the same commit to see concretely why renames need the tree-comparison pass.
- [file] `CHANGELOG.md` — Line 130 (0.3.0) documents the `rms → reasons` rename; use that commit as the target when validating rename detection.
- [file] `pyproject.toml` — Line 31 lists `["reasons", "reasons_lib"]`, confirming both names ship — useful when checking whether any import boundary moved during the rename.
- [general] `--follow-single-pathspec` — Git rejects `--follow` with multiple paths (and with globs); confirm the constraint directly by experimenting with `reasons_lib/...` vs. per-file invocations.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/` re-exports from `reasons/` and exists solely for backwards compatibility (`CLAUDE.md` lines 24 and 35).
- `reasons-package-was-renamed-from-rms` — `CHANGELOG.md` 0.3.0 records the rename from `rms` to `reasons` across CLI, library, and package.
- `reasons-lib-ships-in-package-config` — `pyproject.toml` line 31 declares `packages = ["reasons", "reasons_lib"]`, so both import paths are shipped.
- `reasons-lib-api-is-python-api-layer` — `CHANGELOG.md` line 136 identifies `reasons_lib.api` as the dict-returning Python API layer used by the CLI and tool-call consumers.
- `find-renames-not-yet-used-in-repo` — `find-renames` and `git log` each have zero occurrences in tracked source files; the command in question is not currently part of the project's tooling.
