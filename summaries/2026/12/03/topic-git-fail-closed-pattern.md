---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: How this module consistently collapses ambiguous git failures into "assume stale" to preserve correctness.

## How ambiguous git failures become “assume stale”

The module’s git-aware shortcuts are deliberately conservative: **they only skip content hashing when git gives a definitive “no relevant changes” answer.** Any ambiguous or failed git operation is treated as “possibly changed,” which forces the caller back to SHA-256 content comparison. That comparison is the final authority on staleness.

This behavior is implemented mainly in `reasons/check_stale.py` by two helper functions:

- `file_changed_since`
- `file_lines_changed_since`

Both have the same contract: **return `True` on git errors so the caller falls back to content hashing.**

### Whole-file pinned SHA path

In `reasons/check_stale.py`, `check_stale()` has this shortcut for nodes with `pinned_sha` but no `pinned_lines`:

```python
elif not file_changed_since(path, pinned_sha):
    continue
```

So the content-hash check is skipped **only** if `file_changed_since` returns `False`, meaning git definitively showed no committed or uncommitted changes to the file since the pinned SHA.

`file_changed_since` returns `True` in several cases:

- `git log` returns non-zero: grep match at `reasons/check_stale.py:234`
- `git log` shows commits touching the file: `reasons/check_stale.py:236`
- `git diff --quiet HEAD` returns non-zero: `reasons/check_stale.py:245`
- `subprocess.TimeoutExpired`: `reasons/check_stale.py:248`

The non-zero return-code and timeout cases are ambiguous git failures. The function docstring explicitly says:

> Returns True on git errors to force fallback to content hashing.

Because `check_stale` only skips when `file_changed_since` is `False`, any `True` result causes execution to fall through to:

```python
current_hash = hash_file(path)
if current_hash != node.source_hash:
    ...
```

That final hash comparison is what actually reports `content_changed` or `truncated_hash`. So an ambiguous git failure does not silently mark a node fresh; it forces the conservative hash check.

### Line-pinned SHA path

For nodes with `pinned_sha` and `pinned_lines`, `check_stale()` calls:

```python
if not file_lines_changed_since(path, pinned_sha, ls, le):
    ...
    continue
```

Again, the node skips whole-file hashing only if git definitively proves the pinned line range was not changed.

`file_lines_changed_since` returns `True` when:

- `git diff -U0 since_sha -- file` returns non-zero: `reasons/check_stale.py:283`
- a parsed hunk overlaps the pinned line range: `reasons/check_stale.py:286`
- `subprocess.TimeoutExpired`: `reasons/check_stale.py:289`

The non-zero return-code and timeout cases are ambiguous git failures. Its docstring says:

> Returns True on git errors to force content hash fallback.

When that happens, `check_stale()` does not trust the line-level shortcut and falls through to `hash_file(path)`. This can be conservative to the point of a false positive: if unrelated lines changed, the whole-file hash differs and the node is reported stale. But it avoids a false negative: an ambiguous git failure can never be treated as “pinned lines are still valid” without hash verification.

### What is not covered by the provided tests

The provided tests in `tests/test_check_stale.py` and `tests/test_check_stale_issue25.py` cover basic hash-based staleness, missing sources, prefix hashes, and `source_deleted` results. They do **not** appear to exercise `git_aware=True` or simulate git failures/timeouts. The “assume stale” behavior is therefore inferred from the control flow and docstrings in `reasons/check_stale.py`, not from the provided tests.

One caveat: `get_file_commit_sha` returns `None` on non-zero `git log`, but does not catch `subprocess.TimeoutExpired`. It is used primarily to bump `pinned_sha` after a successful freshness decision, so it is not the main staleness guard. Still, that timeout-handling difference is worth noting.

## Topics to Explore

- [function] `reasons/check_stale.py:check_stale` — Orchestrates the git-aware shortcut and fallback-to-hash control flow.
- [function] `reasons/check_stale.py:file_changed_since` — Implements the whole-file “return True on git errors” conservative contract.
- [function] `reasons/check_stale.py:file_lines_changed_since` — Implements the line-range git check and falls back on errors/timeouts.
- [file] `tests/test_check_stale.py` — Covers hash-based staleness and prefix-hash behavior, but not git-aware failure simulation.
- [general] `git-aware-pinning` — Explore how `pinned_sha` / `pinned_lines` metadata is created and updated across the codebase.

## Beliefs

- `git-predicates-return-true-on-errors` — `file_changed_since` and `file_lines_changed_since` return `True` on git errors/timeouts to force content-hash fallback.
- `check-stale-falls-back-to-content-hash-on-ambiguous-git` — In `check_stale`, a `True` result from either git predicate prevents the pinned-node shortcut and allows `hash_file` comparison to run.
- `content-hash-is-final-staleness-arbiter` — Staleness is reported only when `current_hash != node.source_hash`, or when the source is missing/truncated, not merely because git failed.
- `line-level-git-errors-cause-whole-file-hash-check` — When `file_lines_changed_since` returns `True`, the line-pinned path falls through to whole-file hashing, which may over-report but avoids false freshness.
- `get-file-commit-sha-returns-none-on-nonzero` — `get_file_commit_sha` returns `None` on non-zero `git log`, but does not catch `subprocess.TimeoutExpired`.
