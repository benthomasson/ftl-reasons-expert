---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The precise difference between `-S` (count change) and `-G` (regex in diff) and why they are alternative modes.

# `-S` vs `-G`: These flags don't exist in this codebase — the question describes Git's "pickaxe"

## What the observations actually show

All four targeted searches came back empty:

- `-S` → **0 matches** repo-wide (`locate_S_flag_definition_and_usages`, `find_flag_documentation_in_markdown`)
- `-G` → **0 matches** (`locate_G_flag_definition_and_usages`)
- `pickaxe` → **0 matches** (`find_pickaxe_terminology_in_code`)

This repo is **Reasons**, a Doyle-style truth-maintenance system (CLAUDE.md, "What This Is"). Nothing in `reasons/cli.py` (4,468 lines), `reasons/check_stale.py` (765 lines), the tests, or CLAUDE.md defines, wraps, or documents these flags. CLAUDE.md's command list shows `reasons search "query"` searches node text/IDs, and `check-stale` takes staleness flags (`--git`-style options, per the `git_aware` parameter), not pickaxe options. The phrasing "count change" and "regex in diff" is verbatim Git documentation for `git log -S` / `git log -G`, so the question is either about Git itself or aimed at the wrong repo. I'll give the precise conceptual answer (general Git knowledge — flagged as such, since it can't come from these observations), then the closest analog this repo does contain, then what's missing.

## The concept: one pickaxe slot, two predicates

Both flags do commit archaeology by inspecting each commit's diff. The precise difference is the **unit of matching** and the **predicate**:

**`-S<string>` — count change.** For each commit, for each *file pair*, Git counts occurrences of the literal string in the whole pre-image and post-image of the file (full blob contents, not just changed lines). The commit matches iff any file's count changed. Unit: the file pair. Question: *when was this token introduced or removed?*

**`-G<regex>` — regex in the diff.** For each commit's diff, Git runs the regex over every *added or removed line* (context lines don't count). The commit matches iff any changed line matches. Unit: the changed line. Question: *when was any text matching this pattern touched?*

| Commit does this to matching text | `-S` | `-G` |
|---|---|---|
| Adds an occurrence (new line) | ✅ count up | ✅ |
| Removes the last occurrence | ✅ count down | ✅ |
| Edits an occurrence in place, count preserved (`foo(a);` → `foo(b);`, pattern `foo`) | ❌ | ✅ both ± lines match |
| Moves a matching line within one file | ❌ | ✅ |
| Moves a matching line from file A to file B | ✅ per-file counts change | ✅ |
| Re-indents matching lines (e.g. `-G '^\s*foo'`) | ❌ | ✅ |
| Pure rename, no content change | ❌ | ❌ |

Git's own `gitdiffcore` docs give the canonical divergence — a diff where a call argument changes inside an otherwise identical line:

```diff
+    return !regexec(regexp, two->ptr, 1, &regmatch, 0);
-    return !regexec(regexp, one->ptr, 1, &regmatch, 0);
```

`git log -G"regexec\(regexp"` finds this commit; `git log -S"regexec\(regexp" --pickaxe-regex` does not, because the occurrence count is unchanged (one before, one after).

Two relationships worth memorizing:

1. For a regex-safe literal string, `-S`'s hits are a **proper subset** of `-G`'s with the same string — every count change shows up as a matching ± line, but `-G` additionally catches count-preserving touches. `-S` is the tighter filter when you want introduction/removal events only.
2. `--pickaxe-regex` is **orthogonal** to the predicate: it changes *what* `-S` counts (regex instead of literal), not *how* it decides (count delta). "-G is just -S with regex" is the common misconception; regex-ness and the count/grep predicate are independent knobs.

## Why they are alternative modes

1. **One filter slot.** "Pickaxe" is a single optional filter in Git's diffcore pipeline (`diffcore-pickaxe.c` implements the two predicates separately — an occurrence counter for `-S`, a diff-line grepper for `-G`). A traversal installs at most one; the two flags compete for that slot, and Git rejects using both in one invocation because no combined predicate is defined.
2. **The semantics genuinely diverge.** "Did the count change?" and "Was a matching line touched?" produce different answer sets (table above), so neither mode subsumes the other.
3. **Different cost profiles.** `-S` with a fixed string can reject a file pair by scanning the two blobs alone — no diff generation needed. `-G` must materialize the hunks and regex every changed line. Exposing both lets you pick the cheap one when it answers your question.

## The closest thing in *this* repo — and why the contrast is instructive

`reasons/check_stale.py` has its own pair of alternative modes, and the design difference is illuminating:

- **Hash mode (default):** pure content hashing — `hash_file` (~line 22), `hash_lines` (~line 61), and `locate_pinned_lines` (~line 87), which re-finds pinned text anywhere in the file to distinguish `fresh` / `moved` / `changed`.
- **Git-aware mode:** pass `git_aware=True` to `check_stale()` (~line 184). The branch at ~lines 253–271 calls `file_changed_since(path, pinned_sha)` to skip files no commit touched, and `git_pinned_lines_hash` (~line 260) to read the pinned text "as it stood at pinned_sha (`git show`)" (docstring, ~line 208). Helpers `file_lines_changed_since` and `map_lines_through_hunks` (imported in `tests/test_check_stale_pinned_lines.py`) do hunk-level analysis; their definitions are past line 350 and weren't read.

The contrast in "alternativeness":

- `check_stale`'s two modes share one **question** ("did the pinned text change?") and differ in **mechanism** (hashing vs. git history). That's why its docstring can promise convergence: "the two paths give the same verdict once a lines hash exists" (~lines 213–215).
- `-S`/`-G` share one **mechanism** (scan each commit's diff) and differ in **question** (count change vs. line touch). Their results legitimately diverge, so no convergence is possible.

Also note: this repo never does pickaxe-style history search. Its git queries are *point queries* — "did this file / this line range change since this SHA?" (`TestGitLineMapping::test_insertion_inside_range_counts_as_change` exercises exactly that via `file_lines_changed_since`) — the inverse of pickaxe's "which commits changed text matching X?"

## What's missing

To answer this question *from the codebase*, you would need code that doesn't appear to exist:

- **No module defines these flags.** The zero-match searches cover the whole repo; CLAUDE.md's project structure lists no git-search module.
- **`reasons/cli.py` lines 400–4468** (the argparse builders, where any real flags would be defined) were not read — though the zero-match searches strongly suggest nothing there defines `-S`/`-G`.
- **`reasons/check_stale.py` lines 350–765** (the git subprocess helpers: `git_pinned_lines_hash`, `get_file_commit_sha`, `file_changed_since`, `file_lines_changed_since`, `map_lines_through_hunks`, `pin_lines`, `pin_update`, `hash_sources`) were not read — the only code that might have prompted the question.
- If the question is literally about Git, the primary sources (`gitdiffcore` docs, `diffcore-pickaxe.c`) are outside these observations.

## Topics to Explore

- [file] `reasons/check_stale.py` — Lines 350–765 were never read; they hold the git subprocess helpers (`git_pinned_lines_hash`, `get_file_commit_sha`, `file_changed_since`, `file_lines_changed_since`, `map_lines_through_hunks`, `pin_lines`) — the only diff/history-driven code in the repo, and where pickaxe-style search would live if it existed.
- [function] `reasons/check_stale.py:check_stale` — The `git_aware` branch (~lines 253–296) is a worked example of two alternative modes with a documented convergence guarantee — a useful foil for pickaxe's deliberately divergent predicates.
- [file] `reasons/cli.py` — The argparse subcommand builders start past line 400 of 4,468; reading them inventories the flags that actually exist and confirms there is no `-S`/`-G`.
- [diff] `reasons/check_stale.py` — Run `git log -S git_aware -- reasons/check_stale.py` vs `git log -G git_aware -- reasons/check_stale.py` on this repo's own history: the `-G` list will include refactors that `-S` misses, making the count-vs-grep difference concrete.
- [general] `git-diffcore-pickaxe-internals` — Git's `diffcore-pickaxe.c` implements `-S` (count) and `-G` (regex) as two predicates filling a single filter slot; reading it makes "alternative modes" literal.

## Beliefs

- `pickaxe-flags-absent-from-repo` — Repo-wide searches for the literal strings `-S`, `-G`, and `pickaxe` return zero matches; no CLI flag or API parameter in this codebase implements git's pickaxe semantics.
- `check-stale-has-two-alternative-modes` — `check_stale()` in reasons/check_stale.py selects between hash-based and git-aware staleness detection via a single boolean `git_aware` parameter, making them alternative modes of one function.
- `git-aware-mode-converges-with-hash-mode` — check_stale's docstring states the hash path and the git path "give the same verdict once a lines hash exists," diverging only for older pins lacking `pinned_lines_hash`.
- `pin-lines-produces-lines-hash` — `pin_lines()` stores `pinned_lines_hash` equal to `hash_lines(path, start, end)`, the SHA-256 of the pinned lines' text with line terminators excluded (asserted in tests/test_check_stale_pinned_lines.py::TestHashesStored).
- `locate-pinned-lines-detects-moves` — `locate_pinned_lines()` returns status "moved" with the nearest new position and a match count when pinned text survives elsewhere in the file, and "changed" when it appears nowhere.
