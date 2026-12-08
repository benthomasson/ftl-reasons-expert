---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_pin_sources.py

# `tests/test_pin_sources.py`

## Purpose

This file is an integration-style pytest suite for the **git-aware source pinning and staleness detection** behavior in `reasons.check_stale`. It verifies that source files referenced by beliefs can be:

- pinned to a git commit SHA (`pinned_sha`)
- assigned content hashes (`source_hash`)
- optionally line-range-pinned (`pinned_lines`)
- checked for staleness using git diffs rather than only file hashes
- automatically re-pinned when file content is unchanged but the repo HEAD has moved

The tests use real temporary git repositories rather than mocking git, so they validate the actual `subprocess`/git behavior and filesystem interactions.

---

## Key Components

### Fixtures and helpers

- `git_repo(tmp_path)`  
  Creates an isolated git repository under pytest’s `tmp_path`:
  - runs `git init`
  - configures `user.email` and `user.name`
  - creates `source.md` containing `initial content`
  - adds and commits it

  This fixture is the foundation for nearly every git-aware test.

- `_get_head_sha(repo_path)`  
  Runs `git rev-parse HEAD` and returns the stripped SHA.

- `_commit_change(repo_path, filename, content, message="change")`  
  Writes new file content, stages it with `git add`, and commits it. Used to simulate source changes over time.

- Several test classes use local helper methods such as `_multiline_file()` and `_setup_multiline()` to create multi-line committed files for line-range tests.

### Main tested functions

The file imports and exercises these symbols from `reasons.check_stale`:

- `get_file_commit_sha`
- `file_changed_since`
- `file_lines_changed_since`
- `hash_file`
- `parse_diff_hunks`
- `pin_lines`
- `pin_source_url`
- `pin_sources`
- `pin_update`
- `check_stale`

### Test groupings

- `TestGetFileCommitSha`  
  Verifies commit SHA lookup:
  - tracked file returns 40-character SHA
  - untracked file returns `None`
  - file outside a git repo returns `None`
  - SHA changes after a new commit

- `TestFileChangedSince`  
  Verifies whole-file change detection relative to a supplied SHA:
  - no change since HEAD => `False`
  - committed change to the file => `True`
  - change to another file => `False`

- `TestPinSourceUrl`  
  Verifies GitHub URL rewriting:
  - `/blob/<branch>/...` becomes `/blob/<sha>/...`
  - non-GitHub URLs are left unchanged
  - arbitrary branch names are rewritten
  - slashed branch names are handled when `source_path` is supplied

- `TestPinSources`  
  Verifies bulk pinning of `Network` nodes:
  - pins nodes with a source
  - writes `metadata["pinned_sha"]`
  - writes `verified_at`
  - backfills empty `source_hash`
  - skips already-pinned nodes unless `force=True`
  - skips `OUT` nodes
  - skips nodes without a source
  - skips nonexistent source files
  - optionally rewrites `source_url` when `pin_urls=True`

- `TestPinUpdate`  
  Verifies explicit re-pinning of selected node IDs:
  - updates `metadata["pinned_sha"]`
  - returns `old_sha` and `new_sha`
  - refreshes `source_hash`
  - returns structured errors for:
    - missing node: `"not found"`
    - missing source field: `"no source"`
    - missing source file: `"source not found"`

- `TestCheckStaleGitAware`  
  Verifies `check_stale(..., git_aware=True/False)`:
  - fresh when no commits since pinned SHA
  - stale with `reason == "content_changed"` when content changed
  - auto-bumps pinned SHA when content is unchanged but HEAD moved, returning `sha_bumped == 1`
  - falls back to hash-only comparison when no pinned SHA exists
  - `git_aware=False` ignores pinned SHA

- `TestParseDiffHunks`  
  Verifies parsing of unified-diff hunk headers:
  - `@@ -89,5 +89,7 @@` => `[(89, 93)]`
  - multiple hunks => multiple old-file ranges
  - single-line hunk defaults count to 1
  - zero-count old hunk is excluded
  - empty or headerless diff returns `[]`

  Importantly, these ranges are based on the **old-file side** of the diff.

- `TestFileLinesChangedSince`  
  Verifies line-range-aware diff detection:
  - no change => `False`
  - committed change inside pinned range => `True`
  - committed change outside pinned range => `False`
  - uncommitted change inside range => `True`
  - bad SHA => returns `True` (“fail open” / conservative staleness)

- `TestPinLines`  
  Verifies line-range pinning:
  - stores `metadata["pinned_lines"]` as `"start-end"`
  - auto-pins a SHA if missing
  - preserves an existing SHA
  - validates line ranges:
    - start must be >= 1
    - end must be >= start
  - raises `KeyError` for missing node
  - raises `ValueError` for node without source

- `TestCheckStaleLineRange`  
  Verifies interaction between `pinned_lines` and `check_stale`:
  - change outside pinned range => not stale
  - change inside pinned range => stale with `content_changed`
  - no `pinned_lines` => whole-file fallback
  - auto-bump path preserves `pinned_lines`
  - auto-bump updates `source_hash`

---

## Patterns

- **Real git integration tests**: uses `subprocess.run([...], check=True)` against temporary repos instead of mocking git. This tests actual command behavior, path handling, and commit semantics.
- **Class-based organization**: each test class targets one public function or behavioral area.
- **Arrange-Act-Assert**: tests typically construct a `Network`, add a node, mutate repo state, call the function, then assert metadata/result dictionaries.
- **Temporary isolated repos**: `tmp_path` and the `git_repo` fixture keep tests independent.
- **Behavior-focused test names**: names spell out expected outcomes, e.g. `test_auto_bumps_sha_when_content_unchanged`.
- **Dictionary-based contracts**: many functions return lists of result dictionaries (`node_id`, `pinned_sha`, `was_empty`, `error`, `old_sha`, `new_sha`, etc.) rather than custom result objects.
- **Conservative staleness**: if line-level diffing cannot be performed due to a bad SHA, `file_lines_changed_since` returns `True`.

---

## Dependencies

### Imports used by this test file

- stdlib:
  - `subprocess` — creates repos and runs git commands
  - `hashlib` — imported but not directly used in this file
  - `pathlib.Path` — imported but not directly used in this file
- third-party:
  - `pytest` — fixtures, assertions, `pytest.raises`
- project code:
  - `reasons.network.Network` — in-memory node graph
  - multiple functions from `reasons.check_stale`

### What this file depends on

- The `git` executable must be available.
- Git must be able to initialize repos and commit in the test environment.
- `Network.add_node` must accept `source`, `source_hash`, and `source_url` kwargs.
- `NetworkNode` must expose:
  - `.metadata`
  - `.source_hash`
  - `.source_url`
  - `.truth_value`

### What depends on this file

- The pytest suite / CI depends on it to protect the git-aware pinning behavior.
- No production code imports this test module.

---

## Flow

A typical test follows this pattern:

1. Create a temporary git repo via `git_repo`.
2. Create a `Network` and add one or more belief nodes with a `source` pointing at a file in the repo.
3. Optionally set or inspect `metadata["pinned_sha"]`, `metadata["pinned_lines"]`, or `source_hash`.
4. Optionally mutate the repo by writing and committing a change.
5. Call the function under test:
   - `pin_sources(...)`
   - `pin_update(...)`
   - `pin_lines(...)`
   - `check_stale(...)`
6. Assert on:
   - returned result dictionaries/lists
   - node metadata
   - `source_hash`
   - `source_url`
   - stale reasons
   - auto-bump counts

For `check_stale`, tests consistently unpack a 3-tuple:

```python
results, upgraded, sha_bumped = check_stale(net, db_dir=git_repo, git_aware=True)
```

The tests verify `results` for stale findings and `sha_bumped` for automatic re-pinning when content is unchanged.

For line-specific checking, `check_stale` consults `metadata["pinned_lines"]`. If present, it only considers changes intersecting that range. If absent, it falls back to whole-file staleness.

---

## Invariants

- A pinned SHA is represented as a 40-character string.
- `get_file_commit_sha` returns `None`, not an exception, for untracked files or non-git paths.
- `pin_sources` skips:
  - nodes without a source
  - nonexistent source files
  - nodes marked `OUT`
  - already-pinned nodes unless `force=True`
- `pin_sources` backfills an empty `source_hash` when pinning.
- `pin_update` returns error dictionaries instead of raising for expected lookup/source failures.
- `pin_lines` enforces:
  - `start >= 1`
  - `end >= start`
- `pin_lines` stores line ranges in the exact string format `"start-end"`.
- `parse_diff_hunks` returns old-file line ranges and excludes zero-count hunks.
- `file_lines_changed_since` treats a bad SHA as changed (`True`) rather than fresh.
- `check_stale(..., git_aware=False)` ignores `pinned_sha` and uses hash-based comparison.
- When content is unchanged but HEAD has moved, `check_stale` can update `pinned_sha` without reporting the file as stale.

---

## Error Handling

- **Git/setup failures** in fixtures and helpers use `subprocess.run(..., check=True)`, so failures become test failures immediately.
- `get_file_commit_sha` returns `None` for untracked or outside-git files rather than raising.
- `pin_update` returns result dictionaries with an `"error"` key for:
  - missing node
  - missing source
  - source file not found
- `pin_lines` raises:
  - `KeyError` for a missing node
  - `ValueError` for invalid line ranges or missing source
- `file_lines_changed_since` fails open: a bad commit SHA results in `True`.
- `pin_sources` does not raise on skipped nodes; it simply omits them from the returned results.
- `check_stale` returns stale findings in result dictionaries rather than raising for ordinary staleness.

---

## Topics to Explore

- [file] `reasons/check_stale.py` — Implements the actual pinning, diff parsing, and stale detection contracts exercised here
- [function] `reasons/check_stale.py:check_stale` — Core 3-tuple contract for stale results, upgrades, and SHA auto-bumps
- [function] `reasons/check_stale.py:file_lines_changed_since` — Line-range git diff logic and fail-open behavior on bad SHAs
- [file] `reasons/network.py` — Defines `Network` and node attributes such as `metadata`, `source_hash`, `source_url`, and `truth_value`
- [general] `git-aware-staleness-semantics` — How pinned SHAs, content hashes, line ranges, and auto-bumps interact to decide freshness

## Beliefs

- `pin-sources-backfills-source-hash` — `pin_sources` writes a non-empty `source_hash` when pinning a node that started with an empty hash.
- `pin-lines-auto-pins-sha-when-missing` — `pin_lines` records a 40-character `pinned_sha` when the node has no existing pinned SHA.
- `check-stale-git-aware-auto-bumps-sha-when-content-unchanged` — `check_stale` updates `metadata["pinned_sha"]` to the new HEAD and returns `sha_bumped=1` when content matches the stored hash but the repo has new commits.
- `file-lines-changed-since-fails-open-on-bad-sha` — `file_lines_changed_since` returns `True` when the supplied SHA cannot be used for diffing.
- `pin-update-returns-error-dicts` — `pin_update` reports missing node, missing source, and missing source file via an `"error"` key instead of raising.
