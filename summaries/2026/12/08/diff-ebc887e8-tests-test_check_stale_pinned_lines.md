---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_check_stale_pinned_lines.py (ebc887e8)

Relevant: the current test file still contains and exercises the core pinned-lines hashing, movement, backfill, and git-mapping behavior added by this diff, though later tests have been added and one no-hash `--git` expectation has evolved.

## Beliefs

- `pinned-line-staleness-is-content-range-based` — For nodes with `pinned_lines`, `check_stale` decides freshness from the hash of the pinned lines' text rather than the whole source file, so edits outside the range do not mark them stale.
- `pinned-lines-hash-is-maintained-by-pin-mutations` — `pin_lines`, `hash_sources`, and `pin_update` persist a `pinned_lines_hash` in node metadata whenever they establish or refresh a `pinned_lines` range.
- `upgrade-hashes-backfills-only-when-pinned-text-is-unchanged` — `--upgrade-hashes` adds a missing `pinned_lines_hash` only if the source file is unchanged or git confirms the pinned lines are intact; otherwise old nodes retain whole-file staleness.
- `lines-moved-preserves-pins-and-selects-nearest-match` — When pinned text is found at different line numbers, `check_stale` reports `lines_moved` with `old_lines`, `new_lines`, and `matches`, choosing the nearest occurrence when multiple exist and leaving `pinned_lines` unchanged for user re-pinning.
- `git-line-mapping-detects-insertions-inside-pinned-range` — `file_lines_changed_since` treats an insertion between pinned lines as a change but an insertion above them as a shift, enabling the `--git` path to distinguish content changes from movement.

## Belief Maintenance Signals

No maintenance signals detected.
