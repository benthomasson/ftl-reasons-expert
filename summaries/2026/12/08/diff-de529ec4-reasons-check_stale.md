---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/check_stale.py (de529ec4)

The diff is still relevant: the current `reasons/check_stale.py` contains the exact rewritten block (`if lines_hash: ... else: old_hash = git_pinned_lines_hash(...) ... verdict = None`), and the updated docstring. The change has not been superseded.

The change addresses a subtle correctness bug in the git-aware path for "older pins" (pins with `pinned_lines`/`pinned_sha` but no `pinned_lines_hash`). Previously the code unconditionally read the file text at `pinned_sha` via `git show`, hashed those lines, and stored the hash as `pinned_lines_hash`, then judged the node from it. But a pin's line numbers can refer to a *newer* version of the file than `pinned_sha` (e.g. `pin-lines` run against an already-pinned node). In that case `git show pinned_sha` exposes the wrong text at those line numbers, producing a bogus hash that would then be trusted forever and lead to bad re-pin advice. The fix makes the git-derived hash provisional: it is only stored (and its verdict only acted upon) when that text still stands at the pinned numbers in the current file (verdict == "fresh"). Otherwise the verdict is discarded (`verdict = None`) and the whole-file comparison decides, as it did before lines hashes existed.

## Beliefs

- `pinned-lines-hash-stored-only-on-fresh-git-verdict` — When `git_aware` computes an older pin's lines hash from `git show pinned_sha`, `check_stale` writes it to `node.metadata["pinned_lines_hash"]` only if `locate_pinned_lines` returns status `"fresh"` at the current pinned numbers; a `moved`/`changed` verdict stores nothing.
- `older-pin-git-mismatch-falls-back-to-whole-file` — For a pin lacking `pinned_lines_hash`, if the git-derived text no longer occupies the pinned line range in the working file, the line verdict is discarded and the whole-file hash comparison decides freshness.
- `git-pinned-lines-hash-requires-current-line-match` — A lines hash read from `pinned_sha` is only considered trustworthy when the same text stands at the pinned numbers today, because pinned line numbers may refer to a file newer than the pinned commit.
- `older-pin-git-does-not-produce-lines-moved-results` — The git-aware path only reports `lines_moved`/`content_changed` results for pins that already have a `pinned_lines_hash`; older pins that are not read fresh never emit those results and instead fall through to whole-file staleness.
- `older-pin-git-treated-as-fresh-only-when-lines-unchanged` — Per the updated docstring, for an older pin under `--git`, the only divergence from the lines-hash path is that unchanged lines at the pinned numbers are treated as fresh; otherwise both paths agree.

## Belief Maintenance Signals

No existing beliefs were found for `pinned_lines_hash` / older-pin / git behavior (the search returned no results). Any belief of the following kinds would be invalidated by this change and should be checked:

- A belief asserting that the git-aware path always stores a `pinned_lines_hash` derived from `pinned_sha` — now storage is conditional on a `fresh` verdict, so the hash is frequently *not* stored for older pins.
- A belief that `--git` upgrades older pins to line-hash-level verdicts (yielding `lines_moved`/`content_changed`) — the new code suppresses those verdicts for older pins and defers to whole-file comparison.
- A belief that a stored `pinned_lines_hash` can be safely derived purely from `git show pinned_sha` — this change establishes the opposite invariant (must also match current pinned lines).
