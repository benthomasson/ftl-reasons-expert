---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Compare `reasons/check_stale.py:244` with nearby returncode checks to see whether nonzero statuses are intentionally collapsed.

# Line 244 Is Not a Returncode Check — Here's What It Actually Is

## Short answer

The question's premise doesn't match the code. `reasons/check_stale.py:244` is the `"reason": "source_deleted"` field of the staleness result dict appended when `resolve_source_path` returns `None` (lines 237–246). There are **no returncode checks anywhere in the observed window (lines 190–319)**, and this file performs no direct subprocess calls at all — git is invoked only through helper functions. What *is* visible is a deliberate pattern of collapsing failure conditions — including git errors — into falsy helper returns that fall back to whole-file hashing, and the file's own comments mark that collapse as intentional. The raw returncode checks you'd want to compare live one layer down, in helpers whose definitions were never observed.

## What line 244 actually is

The enclosing function (its `def` line sits above line 190 and wasn't captured; the docstring at lines 191–221 describes "Check all IN nodes for source staleness," returning `(stale_results, upgraded_count, sha_bumped_count)`):

```python
236   path = resolve_source_path(node.source, repos, db_dir, agent=agent)
237   if path is None:
238       results.append({
239           "node_id": nid,
240           "old_hash": node.source_hash,
241           "new_hash": None,
242           "source": node.source,
243           "source_path": None,
244           "reason": "source_deleted",
245       })
246       continue
```

So line 244's own "collapse" is this: **every way `resolve_source_path` can fail** (file actually deleted, repo not configured, agent source unmapped) is flattened into a single `source_deleted` verdict with `new_hash: None`. Whether that flattening is intentional depends on that helper's contract, which the observations don't include.

## "Nearby returncode checks" don't exist — and the greps proving it are suspect

All four greps returned zero: `returncode` in `reasons/check_stale.py`, `returncode` in an apparent lib copy (`reasons/lib/check_stale.py`, per the observation name), `returncode` in a test file, and `subprocess|check_output|check=True`.

However, **treat these zeros as unverified.** The `grep_function_boundaries_in_check_stale` observation (`^def |^class `) also returned zero matches, which is provably wrong: the read window opens at line 190 with the tail of a top-level function signature (`) -> tuple[list[dict], int, int]:` at column 0), so a module-level `def` must exist above line 190. Either the greps hit the wrong path, or the patterns were matched literally (`subprocess|check_output|check=True` as a literal string can never match any source code).

What we *can* say firmly from the read: lines 190–319 contain no subprocess usage. Git is touched only through three helpers — `git_pinned_lines_hash` (line 261), `get_file_commit_sha` (line 269), and `file_changed_since` (line 282) — plus the pure-Python `locate_pinned_lines` (lines 256, 262, 293). Any `.returncode` inspection happens inside those helpers.

## Where failure statuses *are* collapsed — and whether it's intentional

The closest "nearby checks" to line 244 are the `verdict["status"]` checks, and comparing them shows the collapse is selective and deliberate:

1. **Git error → whole-file fallback (fail-safe, documented).** Lines 261–263: a falsy `old_hash` from `git_pinned_lines_hash` forces `verdict = None`, and the node falls through to `current_hash = hash_file(path)` at line 285. The comment at lines 279–281 states this explicitly: *"An older pin not read fresh, or no lines hash to be had (**git error**, binary or non-UTF-8 text, range past the end): the whole file decides below, as before."* The docstring (lines 216–217) repeats it. So whatever nonzero git exit codes occur, they are intentionally merged with benign cases (binary content, short range) into "no lines hash."

2. **Non-fresh verdicts for old pins are discarded.** Lines 264–267: in the old-pin path, any non-`fresh` verdict is overwritten with `None` — only a fresh reading is trusted. Compare the nearby checks: when a `pinned_lines_hash` exists, `lines_moved`/`content_changed` verdicts *are* surfaced via `_pinned_result(...)` (lines 276–278 and 292–298). So verdict statuses are **not uniformly collapsed** — they're collapsed only for old pins, and the comment at 258–260 explains why (an older pin's line numbers may refer to a file newer than `pinned_sha`).

3. **`get_file_commit_sha` failure → silent skip of bookkeeping.** Lines 269–275: a falsy `new_sha` merely skips the `pinned_sha` bump and `verified_at` update; the node is still counted fresh. A git failure here costs metadata, not correctness.

4. **`file_changed_since` — the one potentially fail-open site.** Line 282: `elif not file_changed_since(path, pinned_sha): continue`. If that helper collapses git failure to falsy ("not changed"), a broken repo silently marks the node fresh **without ever hashing the file**. If it fails truthy, the node falls through to the whole-file check (fail-safe). The direction is decided entirely inside the unobserved helper — this is the single most important thing to verify to answer "intentional collapse" definitively.

Consistent with this philosophy, the file also collapses 16-character truncated hash prefixes into full-hash equality (`unchanged`, lines 286–287; upgrade at 302–304; explicit `truncated_hash` reason at 312 when not upgrading) — ambiguity is steered toward either a conservative whole-file check or an explicit reason string, never toward an unexamined error.

## What the observations can't tell us

- The definitions of `git_pinned_lines_hash`, `file_changed_since`, `get_file_commit_sha`, `locate_pinned_lines`, and `resolve_source_path` — the layer where `returncode` would actually be read and where distinct nonzero exits (e.g., 128 "not a repository" vs. a `git show` content error) may or may not be merged.
- The enclosing function's name and signature (above line 190).
- A trustworthy repo-wide grep — the provided ones are demonstrably unreliable.

## Topics to Explore

- [function] `reasons/check_stale.py:file_changed_since` — Locate its definition (called at line 282) and determine whether git failures return truthy ("changed", fail-safe) or falsy ("unchanged", fail-open); this single convention decides whether a broken repo silently marks pinned nodes fresh.
- [function] `reasons/check_stale.py:git_pinned_lines_hash` — Find where `git show` is executed (called at line 261) and how nonzero exit codes are merged with binary/short-range cases into a falsy return.
- [function] `reasons/check_stale.py:resolve_source_path` — Its contract determines whether line 244's `source_deleted` correctly collapses distinct failure causes (missing file vs. unconfigured repo vs. agent path) or misreports them.
- [general] `git-exit-status-conventions` — Re-run a reliable repo-wide search for `returncode`/`subprocess`/`CalledProcessError` (the provided greps are untrustworthy) to find the single layer that converts git exit codes into `None`/`False`.
- [diff] `reasons/check_stale.py` — Use `git log`/`blame` on the comment at lines 279–281 ("git error ... the whole file decides") to confirm the collapse was a deliberate design decision and see what behavior it replaced.

## Beliefs

- `line-244-is-source-deleted-reason` — `reasons/check_stale.py:244` is the `"reason": "source_deleted"` field of the dict appended when `resolve_source_path` returns `None` (lines 237–246), not a subprocess returncode check.
- `check-stale-delegates-git-to-helpers` — The observed function (lines 190–319) invokes git only through `git_pinned_lines_hash` (line 261), `get_file_commit_sha` (line 269), and `file_changed_since` (line 282), so any returncode handling must live in those helpers' definitions.
- `git-error-causes-whole-file-fallback` — A falsy `git_pinned_lines_hash` result (git error, binary/non-UTF-8 content, or range past EOF) sets `verdict = None` (lines 261–263), and the node is then judged by whole-file hashing at line 285 — a collapse the comment at lines 279–281 declares intentional.
- `old-pin-nonfresh-verdict-collapses-to-none` — For a pinned node without `pinned_lines_hash`, any non-`fresh` verdict is overwritten with `None` (lines 266–267), so `lines_moved`/`content_changed` results are surfaced only when a lines hash exists (lines 276–278 and 292–298).
- `file-changed-since-falsy-skips-as-fresh` — At line 282, a falsy `file_changed_since(path, pinned_sha)` result executes `continue`, marking the node fresh with no content hash computed, so git failures there are fail-open if the helper returns falsy on error.
