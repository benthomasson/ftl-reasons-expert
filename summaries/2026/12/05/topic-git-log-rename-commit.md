---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: `git log -S "Renamed from" -- CHANGELOG.md` to pinpoint the commit that introduced line 109, then diff its parent/child to recover the actual rename.

## What `git log -S "Renamed from" -- CHANGELOG.md` actually asks Git

The `-S` flag (the "pickaxe") tells `git log` to return commits where the **count** of a given string changed between parent and child. It is *not* a grep over diffs — that would be `-G`. Concretely:

- A commit is reported if the string `"Renamed from"` was added, removed, or its multiplicity changed.
- A commit that merely moves the string around (same count) is **not** reported.
- `-- CHANGELOG.md` is a *pathspec* limiter, so only commits touching `CHANGELOG.md` at that path are considered.

So the question this command answers is: *"At which commit did the phrase `Renamed from` first appear in `CHANGELOG.md`?"*

## Why this pins line 109 exactly

From the observations:

- `find_renamed_from_in_changelog` reports `total_count: 1`, matching exactly **line 109** of `CHANGELOG.md`.
- `find_all_rename_mentions_in_changelog` confirms `"Renamed"` also appears once (same line).
- The line sits inside the `## [0.3.0] - 2026-03-23` section, under `### Changed`.

Because the string exists only once and the changelog is organized by release (0.1.0 → 0.18.0 in `read_changelog_header_and_format`), the commit that *incremented* the count from 0 → 1 is the same commit that created (or completed) the `[0.3.0]` release block. That is the "introducing commit." There is no risk of ambiguity here — you do not need `--all` or a grep filter.

## Reading the pickaxe output

```bash
git log -S "Renamed from" -- CHANGELOG.md
# or, to see the patch inline:
git log -S "Renamed from" -p -- CHANGELOG.md
# or minimal machine-readable form:
git log -S "Renamed from" --format="%H %s" -- CHANGELOG.md
```

Expect a **single** SHA in this repo. If you saw more than one, that would mean the line was removed and re-added later (changelog rewrites), which the observations rule out.

## Recovering the actual rename from the parent/child diff

Once you have the SHA (call it `$C`):

```bash
# Full diff including rename detection (-M is default on; -C catches copies)
git show -M --stat "$C"
git diff -M -C "$C^" "$C"

# If the pickaxe hit a merge commit, prefer:
git show -M --first-parent "$C"
```

What to look for in that diff, given that line 109 says the rename covered **CLI, library, and package**:

| Layer | Where to look in the diff |
|---|---|
| Package name | `pyproject.toml` / `setup.py` — `[project] name = "ftl-reasons"` or `name="ftl-reasons"` |
| Library module | `git diff -M` rename entries like `rms/ => reasons/` (or `src/rms => src/reasons`) |
| CLI entry point | `[project.scripts]`, `console_scripts`, or the `main` shim referencing `rms` → `reasons` |
| Imports | `from rms import …` → `from reasons import …` |
| Documentation | `README.md` and the `[0.3.0]` block itself |
| Tests | `tests/test_rms_*.py` → `tests/test_reasons_*.py` |

Key flags:

- `-M` (`--find-renames`) makes Git print `{old => new}` instead of a delete + add, which is exactly the "actual rename" you want.
- `--stat` gives the `fileX => fileY` summary quickly before you dive into the full patch.
- `git log --follow -- reasons/__init__.py` walks history *past* the rename so future searches (e.g. `-S "def main"`) find pre-rename commits.

The pickaxe by itself only tells you *where the sentence was written*; the parent/child diff is what surfaces the code-level rename (directory, entry point, PyPI package `ftl-reasons` per line 110).

## Pitfalls to keep in mind

- **`-S` is count-based, not text-based.** If a refactor had moved the string without changing the count, `-S` would *not* have flagged it; you would need `-G "Renamed from"` (matches any touched line containing the pattern) or `git log -p -- CHANGELOG.md | grep`.
- **Merges can hide the hit.** If `[0.3.0]` was merged in, `git log -S` may report the merge commit *and* the branch commit. Use `--first-parent` when diffing the release branch, or accept the underlying branch commit as the true introduction.
- **Pathspec is literal.** `-- CHANGELOG.md` matches the path at every commit; if the file was ever at `docs/CHANGELOG.md`, add `--follow`.
- **`--follow` only works with a single file, no `-S`.**

## What the observations don't cover

- No SHA, repo name, or `git log -S` output — you must run the commands.
- No `pyproject.toml`, `setup.py`, or directory listing — so we can only *infer* the module-level rename (`rms` → `reasons`) and the package rename (`→ ftl-reasons`). Line 110 literally states "Published to PyPI as `ftl-reasons`," which constrains the eventual distribution name but not file paths.

## Topics to Explore

- [general] `pickaxe-vs-grep` — Compare `git log -S`, `git log -G`, and `git log --grep` to understand when each returns the "introducing" commit vs any touched commit
- [file] `pyproject.toml` — Verify the project name, module path (`rms` vs `reasons`), and `[project.scripts]` entry pointing at the CLI
- [diff] `git show -M --stat <C>` — The parent/child diff for the 0.3.0 commit; the `{rms => reasons}` rename summary is exactly the "actual rename"
- [general] `git-log-follow-across-renames` — Using `--follow` to keep `-S`/`-G` searches working after a directory rename
- [file] `CHANGELOG.md` — Lines 90–134 (the 0.1.0–0.5.0 window) show that the rename line is the only "Renamed from" entry and lives in `[0.3.0]`

## Beliefs

- `renamed-from-string-is-unique` — `"Renamed from"` occurs exactly once in `CHANGELOG.md`, at line 109.
- `changelog-line-109-records-rms-to-reasons-rename` — Line 109 states the `rms` → `reasons` rename covered CLI, library, and package.
- `pypi-distribution-name-is-ftl-reasons` — Line 110 of `CHANGELOG.md` (immediately after 109) records the PyPI package name `ftl-reasons`.
- `git-log-S-counts-occurrence-changes` — `-S` reports commits whose parent/child change the number of occurrences of a string, not any diff that merely contains it.
- `changelog-is-ordered-by-release-descending` — Sections run `[0.18.0]` → `[0.1.0]` top-to-bottom, so the introducing commit for any line is the one that added that release block.
