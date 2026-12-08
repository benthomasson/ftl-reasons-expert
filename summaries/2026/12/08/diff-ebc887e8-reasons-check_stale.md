---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/check_stale.py (ebc887e8)

The diff is still relevant. The current file retains the central design: nodes pinned to lines store `pinned_lines_hash`, `check_stale` can report `lines_moved`, and `store_source_hashes`, `locate_pinned_lines`, `count_unhashed_pins`, and `pin_lines` behavior remain visible. Later refactors add binary/non-UTF-8 handling and change parts of the `--git` path, but they do not supersede the core line-hash mechanism introduced here.

## Beliefs

- `pinned-lines-hash-is-authoritative-for-staleness` — When a node has both `pinned_lines` and `pinned_lines_hash`, `check_stale` judges staleness from the text of those lines instead of from the whole-file `source_hash`, so unrelated edits elsewhere in the file do not mark the node stale.
- `lines-moved-results-are-not-stale` — A `lines_moved` result carries the old and new line ranges plus a match count, but it is not treated as stale; only a missing/changed pinned-text verdict such as `content_changed` indicates stale content.
- `pinned-lines-hash-excludes-line-terminators` — `hash_lines` hashes the selected lines joined with `\n` while leaving their original terminators out, so final-newline changes that do not alter the last line’s text do not change the pinned-lines hash.
- `git-aware-staleness-does-not-bump-moved-pins` — In `check_stale`, a git-aware pinned node with a lines hash is located by text; only a `fresh` verdict may advance `pinned_sha`, while `moved` or `changed` verdicts produce results instead of silently updating the pin.
- `store-source-hashes-maintains-pinned-line-pins` — `store_source_hashes` is the shared helper used by source hashing and pinning paths to keep `source_hash` and, for line-pinned nodes, `pinned_lines_hash` synchronized; current behavior also drops a stored lines hash when no valid line hash can be computed.

## Belief Maintenance Signals

No maintenance signals detected.
