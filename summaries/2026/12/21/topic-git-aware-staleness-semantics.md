---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How pinned SHAs, content hashes, line ranges, and auto-bumps interact to decide freshness

# How pinned SHAs, content hashes, line ranges, and auto-bumps decide freshness

*(Line numbers below are 0-based, matching the read outputs.)*

## Where the logic lives

`reasons_lib/check_stale.py` is a 3-line backwards-compatibility shim — its entire content is a docstring plus `from reasons.check_stale import *`. All real logic is in **`reasons/check_stale.py`** (765 lines), whose module docstring (lines 0–11) states the contract: a node is stale when its whole source file changed (`source_hash` mismatch), *unless* it's pinned to lines — then only the pinned lines' text decides, and intact-but-relocated text is reported as `lines_moved` rather than stale.

Note on the greps: the searches for `pinned`, `auto_bump`, and `content_hash` returned **zero matches**, which contradicts the file contents shown below (those tokens appear throughout). The searches were evidently run against the wrong target (likely the shim). Also, "auto-bump" is not a code term — in code the concept is the third element of `check_stale`'s return tuple, `bumped` (see `_check` helper, `tests/test_check_stale_pinned_lines.py:59`).

## The four artifacts stored on a node

| Metadata | What it is | Written by | Narrows the check? |
|---|---|---|---|
| `source_hash` | SHA-256 of the **whole file** (`hash_file`, `reasons/check_stale.py:22`) | `hash_sources` / node creation | Default check (coarsest) |
| `pinned_lines` | `"start-end"` range, parsed by `parse_pinned_lines` (`:73`) — malformed, `start < 1`, or `end < start` → treated as absent | `pin_lines` | Only together with a hash |
| `pinned_lines_hash` | SHA-256 of the **range's text** (`hash_lines`, `:61` → `_hash_slice`, `:46` — lines joined with `\n`, terminators excluded) | `pin_lines`, `hash_sources(force=True)`, `pin_update` | Yes — range overrides file |
| `pinned_sha` | A **git commit SHA** (not a content hash) — the commit the pin was made against | Set manually in tests via `git rev-parse HEAD` | Only in `git_aware` mode, and only with `pinned_lines` |

Key degradation rule: `hash_lines` returns `None` when the range end exceeds the file, the file is binary (contains NUL), or it's not UTF-8 (`_text_lines`, `:35`; `_range_hash`, `:50`). A `None` lines hash makes the pin inert — the whole file decides.

## The decision cascade

1. **Skip** retracted ("out") nodes and nodes with no `source_hash` (`tests/test_check_stale.py`, `TestCheckStale`).
2. **Resolve the path** (`resolve_source_path`, repos/`db_dir`/agent repos); missing → `source_deleted` with `new_hash: None`.
3. **Truncated hashes** (legacy 16-char prefixes): without `upgrade_hashes` → warning result `truncated_hash`; with the flag, if the current full hash extends the prefix → silently upgraded in place (`upgraded += 1`); if the content genuinely changed → `content_changed` with no upgrade. The upgrade never masks a real change.
4. **Range check — requires BOTH `pinned_lines` and `pinned_lines_hash`:**
   - Current `hash_lines(path, s, e)` matches stored → **fresh**, even if the rest of the file changed (edit elsewhere, append — `TestPinnedStaleness`).
   - Mismatch → `locate_pinned_lines` (`:87`) searches the file: found at the pinned numbers → fresh; found elsewhere → **`lines_moved`** (carries `old_lines`, `new_lines` = nearest occurrence, `matches` = occurrence count; the node keeps its old pin until the user runs `pin_update`); nowhere → **`content_changed`**. An insertion *inside* the range changes the range's text → `content_changed`.
5. **Git-aware mode** (`git_aware=True`, "--git path" per the test docstring): `file_lines_changed_since` + `map_lines_through_hunks` judge a range against `pinned_sha` — an insertion *above* the range is not a change; an insertion *inside* is (`TestGitLineMapping`). `TestPinnedStaleness` is parametrized over hash/git modes with identical assertions: both paths agree whenever a lines hash exists.
6. **Whole-file fallback** for anything the pin doesn't narrow (no `pinned_lines`, malformed range, `None` lines hash, legacy pin without a hash): `source_hash` vs `hash_file` → `content_changed`.

## The auto-bump (git-only repair)

`check_stale` returns `(results, upgraded, bumped)`, and it **mutates the network**. Two contrasting tests in `TestGitLineMapping` pin down the bump condition:

- **`test_git_path_bumps_sha_and_backfills_lines_hash`**: node has `pinned_sha` + `pinned_lines` "3-4" but *no* lines hash; a commit edits line 8 (outside the range). Git-aware check → `results == []`, **`bumped == 1`**, and metadata now has `pinned_sha == HEAD` (the new commit) and `pinned_lines_hash == hash_lines(source.md, 3, 4)`. When git proves the pinned text still stands **at its pinned line numbers**, the checker advances the commit anchor to HEAD *and* backfills the lines hash — so future checks don't need git at all. Note the precedence: the whole file changed (`source_hash` no longer matches) yet the node is fresh, because the git-verified pin overrides the whole-file check.
- **`test_git_path_without_lines_hash_moved_is_stale_as_before`**: same setup, but two lines inserted *above*, shifting the pinned text from 3-4 to 5-6. Result: `content_changed`, `bumped == 0`, no hash stored. The test comment is the rule: *"Not fresh at the pinned numbers: nothing stored, the whole file decides."* Without a stored lines hash there is nothing for `locate_pinned_lines` to search with, so a moved pin degrades to whole-file staleness — and the bump gate (fresh *at the pinned numbers*) fails.
- **`test_unpinned_node_stale_on_any_edit`** (git param): `pinned_sha` *without* `pinned_lines` narrows nothing — any edit anywhere is `content_changed`. The SHA anchor only matters in combination with a range.

## Backfill and upgrades (opt-in repairs)

`upgrade_hashes=True` handles legacy pins (`TestBackfill._old_pin`: `pinned_lines` but no hash):

- Whole file unchanged → `pinned_lines_hash` backfilled (safe: current text at those lines is provably the original); the API surfaces `lines_unhashed` / `lines_backfilled` counts.
- Whole file changed → **no backfill** (the original range text is unknowable) → `content_changed`.

Both repair paths share one safety invariant: a lines hash is only written when the original text is *provable* — via an unchanged whole file (hash mode) or git evidence at the pinned numbers (bump).

## Interaction cheat-sheet

| Node state | Mode | Edit outside range | Lines shifted (insert above) | Edit inside range |
|---|---|---|---|---|
| `source_hash` only | any | `content_changed` | `content_changed` | `content_changed` |
| + `pinned_lines`, no hash (legacy) | any | `content_changed` (whole file) | `content_changed` | `content_changed` |
| + `pinned_lines_hash` | hash or git | **fresh** | `lines_moved` (nearest, `matches`; pin kept) | `content_changed` |
| + `pinned_sha`, no hash | git | **fresh + bump** (sha→HEAD, hash backfilled) | `content_changed`, no bump | `content_changed` |

## What the observations don't establish

- **The body of `check_stale` itself** (`reasons/check_stale.py` lines ~100–765 were not read). The cascade above is reconstructed from tests; the real ordering, where `bumped`/`upgraded` increment, and *how* git mode verifies "fresh at the pinned numbers" (direct text comparison against the `pinned_sha` blob vs. hunk-mapping via `map_lines_through_hunks`) live there.
- Whether `pin_lines` records `pinned_sha` (all shown tests set it manually), and whether a bump also refreshes `source_hash` (not asserted).
- Whether `bumped` can be non-zero without `git_aware` — all bump assertions shown are git-mode.
- The CLI surface (`TestCli` begins around line 292 of 571 in the pinned-lines test file but is cut off) and lines 300+ of `tests/test_check_stale.py`.

## Topics to Explore

- [function] `reasons/check_stale.py:check_stale` — The actual decision cascade: precedence of truncated-hash handling, pinned-lines narrowing, the git path, and where `upgraded`/`bumped` are incremented (lines ~100–765 are unobserved).
- [function] `reasons/check_stale.py:file_lines_changed_since` — How a pinned range is judged against a commit SHA, and how `map_lines_through_hunks` remaps line numbers through diff hunks (insertion-above = not a change).
- [function] `reasons/check_stale.py:pin_lines` — Whether it records `pinned_sha` alongside `pinned_lines_hash`, and how `pin_update` re-pins a node after `lines_moved`.
- [file] `tests/test_check_stale_pinned_lines.py` — The unread remainder (~lines 300–571), especially `TestCli`, which reveals the CLI flags driving `git_aware` and `upgrade_hashes`.
- [general] `cli-flags-for-staleness` — The test docstring references "the --git path"; confirm the CLI flag names and how the API's `lines_unhashed`/`lines_backfilled` counts surface to users.

## Beliefs

- `pinned-lines-hash-overrides-source-hash` — A node storing both `source_hash` and `pinned_lines_hash` stays fresh after edits outside its pinned range (including appends), even though the whole-file hash no longer matches.
- `lines-moved-requires-stored-lines-hash` — The `lines_moved` verdict (with `old_lines`/`new_lines`/`matches`) is emitted only when `pinned_lines_hash` exists; a node with only `pinned_lines` + `pinned_sha` reports `content_changed` when its text shifts.
- `auto-bump-requires-fresh-at-pinned-numbers` — In git-aware mode, `pinned_sha` is advanced to HEAD and `pinned_lines_hash` backfilled (with `bumped` incremented) only when the pinned text still stands at its pinned line numbers; a shifted pin yields `bumped == 0`.
- `backfill-requires-provably-original-text` — `pinned_lines_hash` is written only when the original range text is provable: an unchanged whole file under `upgrade_hashes=True`, or git-verified freshness under a bump; a changed file blocks both.
- `hash-lines-none-degrades-to-whole-file` — `hash_lines` returns None when the range end exceeds the file's length or the file is binary/non-UTF-8, and such a pin is decided by whole-file comparison instead.
