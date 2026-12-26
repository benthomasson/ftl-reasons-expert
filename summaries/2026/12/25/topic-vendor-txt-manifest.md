---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: The `src/pip/_vendor/vendor.txt` file that records every pinned upstream version — the definitive answer for the "pinned" half of the question.

# `src/pip/_vendor/vendor.txt` — What the Observations Can (and Cannot) Tell You

## First, an honest caveat: the file isn't in the gathered evidence

Both greps aimed at your question came back completely empty:

- `grep_vendor_references_in_code` (pattern `vendor`): **0 matches**
- `grep_vendor_txt_across_all_files` (pattern `vendor.txt`): **0 matches**

And the repository that *was* searched is not pip. `CLAUDE.md` identifies it as **reasons** — a Doyle-style truth-maintenance belief tracker (`reasons/network.py`, `reasons/check_stale.py`, 211 tests). All 281 `pinned` hits live in `reasons/` and `tests/` (e.g. `reasons/check_quotes.py`, `reasons/build_wiki.py`, `reasons/check_stale.py`); nothing under a `src/pip/` path appears in any observation. So I cannot quote vendor.txt's contents or cite the code that consumes it. **What's missing is the pip source tree itself** — `src/pip/_vendor/vendor.txt`, pip's vendoring tooling (`tasks/vendoring.py` and friends), and pip's packaging config. That's where the definitive answer lives.

## What vendor.txt is (general pip knowledge — explicitly *not* from these observations)

In the real pip repo, `src/pip/_vendor/vendor.txt` is a plain-text manifest in pip's own requirements format:

- One line per vendored library with an **exact pin** — `name==version` (e.g. `requests==x.y.z`, `resolvelib==x.y.z`, …). No ranges, no minimums — exact versions only.
- Comment blocks documenting pip's **local patches** per package (the "patched" half of the question lives here too).
- It is the **single source of truth** for "which upstream version ships inside this pip": pip's vendoring script reads it to download, patch, prune (tests/docs removed), and drop each package into `src/pip/_vendor/<name>/`.
- Rationale: pip must run in environments where nothing is installed yet, so it vendors everything — and exact pins make the bundle reproducible and upgrades a deliberate, reviewable act.

## The closest thing in *this* codebase: reasons' own pin system

The observations do contain a fully-built pinning system — for **evidence files rather than upstream packages** — and it's worth understanding because it implements the same invariant: *a pin is a recorded snapshot reference that is never auto-updated; drift is reported, and only an explicit re-pin re-snapshots.*

**Three kinds of pin, all stored as node metadata:**

1. **Line-range pins** — `pinned_lines` holds a `"start-end"` string (e.g. `"3-4"`). `parse_pinned_lines()` (`reasons/check_stale.py:74`) parses it, rejecting malformed values, `start < 1`, or `end < start`.
2. **Content pins** — `store_source_hashes()` (`reasons/check_stale.py:120`) writes two hashes per node: `source_hash` (whole-file SHA-256 via `hash_file()`) and, for pinned nodes, `pinned_lines_hash` — the SHA-256 of just those lines via `hash_lines()`, with terminators stripped so appending to a newline-less file doesn't invalidate the last line. When the range runs past EOF or the file is binary/non-UTF-8, the lines hash is *dropped* and the whole file decides.
3. **Git-commit pins** — `pinned_sha`, a 40-character commit SHA (asserted in `tests/test_pin_sources.py::TestGetFileCommitSha`). This is the tightest analog to vendor.txt's `==` pins: an immutable upstream ref instead of a moving branch. `pin_source_url()` even rewrites GitHub URLs from `blob/main/...` to `blob/<sha>/...` (`TestPinSourceUrl::test_rewrites_branch_url`).

**Verdicts derived from pins.** `check_stale()` distinguishes `content_changed` (pinned text altered), `lines_moved` (text intact but relocated — `locate_pinned_lines()` at `reasons/check_stale.py:88` scans the whole file for the range hash, preferring the match nearest the old position and reporting a `matches` count, per `tests/test_check_stale_pinned_lines.py::TestMovedDuplicates`), and `source_deleted` (`tests/test_check_stale_issue25.py`). `TestPinnedStaleness` is parametrized over `git_aware=False/True` explicitly to prove the content-hash path and the git path (`file_changed_since`, `file_lines_changed_since`, `map_lines_through_hunks`) give identical verdicts.

**Pins persist until re-pinned.** A moved node keeps its old `pinned_lines` until the user runs `pin_update()` (`test_moved_after_insertion_above` asserts the pin stays `"3-4"`; `TestPinUpdate::test_updates_pinned_sha` swaps the old SHA for the new one). Downstream tools render the pins: `reasons/build_wiki.py:71-74` appends `"(lines 3-4)"` to citations, and `reasons/check_quotes.py:250` collapses file text "whole, and per pinned line range" to verify quoted text stands inside its pinned lines.

## The mapping

| pip vendoring | reasons pinning |
|---|---|
| `vendor.txt` line: `pkg==1.2.3` | Node metadata: `pinned_sha` (commit), `source_hash` (SHA-256), `pinned_lines` (`"start-end"`) |
| Consumed by the vendoring script | Consumed by `check_stale()`, `check_quotes.py`, `build_wiki.py` |
| Answers: "which upstream version is bundled?" | Answers: "has my evidence drifted since I believed it?" |
| Drift → deliberate re-vendor | Drift → deliberate `pin_update()` |

## Topics to Explore

- [repo] `pypa/pip` — The observations were gathered from the reasons repo; vendor.txt and its consumer (`tasks/vendoring.py`) live in pip's own repository, which must be checked out to answer this question from source.
- [file] `src/pip/_vendor/vendor.txt` — The definitive pinned-version manifest itself; read it to see the exact `name==version` lines and the per-package patch notes that make up the "patched" half of the question.
- [function] `reasons/check_stale.py:store_source_hashes` — The local analog: how reasons records both a whole-file hash and a pinned-range hash in one pass, and when it deliberately drops the range hash.
- [function] `reasons/check_stale.py:locate_pinned_lines` — How a pin resolves to fresh/moved/changed verdicts, including nearest-match selection when the pinned text appears in multiple places.
- [general] `vendoring-vs-pinning` — The conceptual distinction between pinning upstream package versions for reproducible bundling (pip) and pinning evidence-file snapshots for staleness detection (reasons).

## Beliefs

- `vendor-txt-absent-from-observed-repo` — Greps for `vendor` and `vendor.txt` across the observed codebase returned zero matches, so `src/pip/_vendor/vendor.txt` cannot be cited from these observations.
- `pinned-lines-uses-start-end-format` — `pinned_lines` node metadata is a `"start-end"` string parsed by `parse_pinned_lines` at `reasons/check_stale.py:74`, which returns None for malformed values, `start < 1`, or `end < start`.
- `store-source-hashes-produces-two-hashes` — `store_source_hashes` at `reasons/check_stale.py:120` writes both `source_hash` (whole file) and `pinned_lines_hash` (pinned range only), dropping the latter when the range cannot be hashed.
- `pinned-sha-is-40-char-commit` — `pinned_sha` metadata holds a 40-character git commit SHA, asserted by `TestGetFileCommitSha` in `tests/test_pin_sources.py`.
- `moved-pin-requires-manual-repin` — A node whose pinned text has moved keeps its old `pinned_lines` value until an explicit `pin_update()` re-pins it, asserted in `tests/test_check_stale_pinned_lines.py::test_moved_after_insertion_above`.
