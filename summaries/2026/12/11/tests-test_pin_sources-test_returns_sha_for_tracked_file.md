---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Function: test_returns_sha_for_tracked_file in tests/test_pin_sources.py

# `test_returns_sha_for_tracked_file`

## Purpose
`test_returns_sha_for_tracked_file` is a pytest test method in `TestGetFileCommitSha`. It exercises the happy path of `reasons.check_stale.get_file_commit_sha`: given a file that is tracked by Git, the function should resolve it to a non-null commit SHA string.

This is the primitive used by the pinning logic to associate a source file with a Git commit SHA. The test ensures the function works against a real temporary Git repository rather than a mock.

## Contract
- **Preconditions**
  - The `git_repo` fixture has created a temporary Git repository.
  - `source.md` exists, is tracked, and has been committed.
  - Git is installed and executable.
- **Postconditions**
  - The test passes only if `get_file_commit_sha(git_repo / "source.md")` returns a non-`None` value.
  - The returned value must have length exactly `40`.
- **Invariants / assumptions**
  - The returned value is assumed to be a string.
  - The test assumes Git commit SHAs are 40-character SHA-1 object IDs.
  - The test does not verify that the SHA is hexadecimal.
  - The test does not verify that the SHA equals `HEAD`, even though in this fixture the file was just committed.
  - The test does not verify that the value is specifically a commit SHA versus some other 40-character Git object ID.

## Parameters
- `self`: Standard pytest test method instance; not used.
- `git_repo`: A `pathlib.Path` returned by the local `git_repo` fixture. It points to a temporary Git work tree containing a committed `source.md`.

The test passes the absolute temp path `git_repo / "source.md"` to `get_file_commit_sha`. It does not test relative paths, symlinks, submodules, worktrees, or paths with spaces.

## Return Value
The test method itself returns `None`. Pytest treats it as passing if no assertion fails and no exception escapes.

The function under test is expected to return:
- A non-`None` 40-character string for the tracked `source.md`.
- The related tests establish that it should return `None` for untracked files or paths outside a Git repository.

## Algorithm
1. Pytest resolves the `git_repo` fixture.
2. The fixture:
   - Runs `git init`.
   - Configures `user.email` and `user.name`.
   - Writes `source.md` with `"initial content"`.
   - Runs `git add source.md`.
   - Runs `git commit -m init`.
3. The test calls:
   ```python
   get_file_commit_sha(git_repo / "source.md")
   ```
4. It asserts that the result is not `None`.
5. It asserts that `len(sha) == 40`.
6. The test ends. No exact SHA value is asserted.

## Side Effects
- The fixture mutates a temporary directory by creating and committing a Git repository.
- The test body itself only performs a read operation through `get_file_commit_sha`.
- If `get_file_commit_sha` shells out to Git, those Git commands are expected to be read-only.
- Pytest is responsible for cleaning up the temporary directory.

## Error Handling
- If `get_file_commit_sha` returns `None`, the first assertion raises `AssertionError`.
- If the returned value has a length other than `40`, the second assertion raises `AssertionError`.
- If `get_file_commit_sha` raises an exception, the test errors rather than handling it.
- If the Git fixture fails to initialize or commit, `subprocess.run(..., check=True)` raises during fixture setup.
- The test does not exercise the function’s `None`-returning error paths; those are covered by neighboring tests.

## Usage Patterns
This test is collected and run automatically by pytest. It is not called by production code.

It is a happy-path contract test for `get_file_commit_sha`. Callers of that function are expected to provide a path inside a valid Git work tree, with the file tracked and committed if they expect a SHA.

## Dependencies
- `pytest`
- The local `git_repo` fixture in `tests/test_pin_sources.py`
- `reasons.check_stale.get_file_commit_sha`
- The Git executable
- `pathlib.Path` via the fixture

## Assumptions Not Enforced by the Type System
- The SHA is assumed to be a 40-character SHA-1 string, not a 64-character SHA-256 object ID.
- The returned object is assumed to be a `str`; the test only uses `len`, so a non-string 40-element sequence could technically satisfy the second assertion if the first also passed.
- The test does not assert that the SHA is the current `HEAD` SHA or the last commit that touched the file.
- The test does not assert that the SHA contains only hexadecimal characters.

## Topics to Explore
- [function] `reasons/check_stale.py:get_file_commit_sha` — Inspect the actual Git command and fallback behavior used to resolve a file path to a commit SHA.
- [function] `tests/test_pin_sources.py:_get_head_sha` — Compare file commit SHA against repository `HEAD` in a stronger test.
- [file] `reasons/check_stale.py` — Understand how `get_file_commit_sha` fits into pinning, stale checking, and line-range handling.
- [general] `git-sha1-vs-sha256` — Explore why the test assumes a 40-character object ID and what changes for SHA-256 Git repositories.
- [function] `tests/test_pin_sources.py:git_repo` — Review fixture setup details, especially whether the working tree is clean and what commits exist.

## Beliefs
- `get-file-commit-sha-requires-git-repository` — `get_file_commit_sha` can return a non-`None` SHA only when the path is inside an initialized Git repository with the file tracked and committed.
- `tracked-file-test-asserts-only-non-none-and-length` — This test verifies only that the result is non-`None` and exactly 40 characters long, not the exact SHA value or hexadecimal format.
- `git-repo-fixture-provides-committed-source-md` — The `git_repo` fixture creates a temporary repo and commits `source.md` before this test runs.
- `test-body-is-read-only` — The test body itself does not mutate the repository; setup mutations occur in the `git_repo` fixture.
- `get-file-commit-sha-is-imported-from-check-stale` — The function under test is `reasons.check_stale.get_file_commit_sha`, not a helper defined in the test file.
