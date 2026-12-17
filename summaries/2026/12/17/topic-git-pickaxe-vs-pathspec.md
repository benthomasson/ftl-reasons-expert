---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Compare `git log -Sreasons_lib`, `git log -Greasons_lib`, and `git log -- reasons_lib` on this repository.

The three commands look at three different things: **content occurrence changes**, **diff lines matching a regex**, and **path history**. They are not interchangeable.

## What each command asks Git

| Command | Git feature | What it matches | What it ignores |
|---|---|---|---|
| `git log -Sreasons_lib` | Pickaxe / occurrence count | Commits where the **number of occurrences** of the literal string `reasons_lib` changes in tracked file content | Commits that touch only a path named `reasons_lib` if the file content does not contain the string; edits that keep the same occurrence count |
| `git log -Greasons_lib` | Diff grep / regex | Commits whose added or removed diff lines match the regex `reasons_lib` | Commit path names alone, unless a matching line is added/removed |
| `git log -- reasons_lib` | Path-limited log | Commits that modify paths under the `reasons_lib/` path | Any content mention of `reasons_lib` outside that path, e.g. in `pyproject.toml` or Markdown docs |

A useful mental model:

- `-S` asks: “when did the **count** of this string change?”
- `-G` asks: “when did a **diff line** containing this regex change?”
- `-- reasons_lib` asks: “when did this **path** change?”

## Applying this to this repository

The key observation is that `reasons_lib` appears as a **path** and as a **string in configuration/docs**, but not in Python content:

- `pyproject.toml:31` has `packages = ["reasons", "reasons_lib"]`
- `CHANGELOG.md:136` mentions ``reasons_lib.api``
- `CLAUDE.md:24` mentions `reasons_lib` as a backwards-compat alias
- `CLAUDE.md:35` describes `reasons_lib/` as the backwards-compat shim
- `reasons_lib/__init__.py` exists and re-exports `reasons`, but its content does **not** contain the literal string `reasons_lib`:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```

That last point matters a lot. The current grep for `reasons_lib` in Python files returns zero matches, because the string appears only in the **filename/path**, not in the file content.

So, on this repo:

- `git log -Sreasons_lib` would likely show commits that added/removed/changed the `reasons_lib` mention in `pyproject.toml`, `CHANGELOG.md`, or `CLAUDE.md`. It would **not** show a commit that only added or edited `reasons_lib/__init__.py`, because that file content contains no `reasons_lib` string.
- `git log -Greasons_lib` would also catch commits that add/remove diff lines containing `reasons_lib`, including count-neutral edits. For example, changing a line from `reasons_lib` to `reasons_lib.api` would match `-G` but might not match `-S` if the number of occurrences remains one.
- `git log -- reasons_lib` would show commits that touch the `reasons_lib/` directory, including the commit that added or modified `reasons_lib/__init__.py`. It would **not** show commits that only changed `pyproject.toml`, `CHANGELOG.md`, or `CLAUDE.md`, unless those commits also touched `reasons_lib/`.

The observations do not include actual `git log` output, so I cannot list specific commit hashes or counts. To verify, run:

```bash
git log --oneline -Sreasons_lib
git log --oneline -Greasons_lib
git log --oneline -- reasons_lib
```

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The backwards-compat shim whose content does not contain the literal `reasons_lib` string, explaining why content search misses it.
- [file] `pyproject.toml` — Line 31 is the only TOML match and is a likely hit for `-S` / `-G` history.
- [file] `CLAUDE.md` — Lines 24 and 35 document the alias/shim relationship and are likely `-S` / `-G` matches.
- [general] `git-pickaxe-vs-grep-diff` — Explore `-S` vs `-G` behavior on count-neutral edits and moved lines.
- [general] `git-path-limited-log-and-renames` — Explore how `git log -- <path>` behaves with directory history and rename detection.

## Beliefs

- `reasons-lib-shim-content-lacks-literal` — `reasons_lib/__init__.py` re-exports `reasons` but does not contain the literal string `reasons_lib` in its content.
- `pyproject-declares-reasons-lib-package` — `pyproject.toml:31` includes `reasons_lib` in `[tool.setuptools] packages`.
- `current-grep-finds-reasons-lib-only-in-toml-and-markdown` — Current grep finds `reasons_lib` in `pyproject.toml` and Markdown docs, with zero Python or workflow matches.
- `path-log-does-not-search-content` — `git log -- reasons_lib` is path-limited and would not by itself show commits that only edit `pyproject.toml`, `CHANGELOG.md`, or `CLAUDE.md`.
- `pickaxe-misses-shim-only-commits` — A commit that only edits `reasons_lib/__init__.py` is not detected by `git log -Sreasons_lib` because the file content contains no `reasons_lib` string.
