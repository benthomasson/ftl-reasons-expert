---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Compare using an explicit source path, GitHub API ref lookup, or local git refs to rewrite branch URLs to SHAs.

# Comparing Branch-URL → SHA Rewrite Strategies

## What the observations establish

The observable surface here is mostly in `tests/test_pin_sources.py` (507 lines, first 400 returned) plus two `pin_sources` definitions:

- `reasons/check_stale.py:311` — `def pin_sources(`
- `reasons/api.py:2856` — `def pin_sources(`

The tests exercise three different **inputs to a URL-rewrite decision**, and each maps to one of the strategies in your question:

1. A pure string rewrite in `pin_source_url(url, sha)` — the *explicit source path* case.
2. Local-git-derived SHA material (`get_file_commit_sha`, `git rev-parse HEAD`) — the *local git refs* case.
3. A GitHub-API-shaped lookup — the one that is **not** directly evidenced in this snapshot (see "What's missing" below).

---

## 1. Explicit source path — `pin_source_url(..., source_path=...)`

This is the only strategy with direct, unambiguous test coverage. The relevant class is `TestPinSourceUrl` in `tests/test_pin_sources.py`:

| Test | Input | What it proves |
|---|---|---|
| `test_rewrites_branch_url` | `.../blob/main/path/to/file.py` | Simple branch names are parsed deterministically. |
| `test_preserves_non_github_url` | `https://example.com/docs/file.md` | Non-GitHub hostnames are left untouched. |
| `test_rewrites_any_branch` | `.../blob/feature-branch/src/main.py` | A dashed branch is still rewritten without a `source_path` hint. |
| `test_rewrites_slashed_branch_with_source_path` | `.../blob/feature/fix/src/main.py` + `source_path="src/main.py"` | **Without `source_path`, a slashed branch is ambiguous** — the function cannot tell where the ref ends and the path begins. |

The critical comparison point is `test_rewrites_slashed_branch_with_source_path`:

```python
url = "https://github.com/owner/repo/blob/feature/fix/src/main.py"
result = pin_source_url(url, sha, source_path="src/main.py")
assert result == f"https://github.com/owner/repo/blob/{sha}/src/main.py"
```

Interpretation: the rewrite algorithm — inferred from the test names — splits at `/blob/` and treats the trailing segment as `ref/path`. That works only if the ref has no `/`. Passing `source_path` **removes the guesswork**: the function strips the known suffix and treats everything before it as the ref. This makes it the most robust method *when the caller already knows the file path* (which it usually does — the source node holds it).

Downstream proof that this composes with local git:
`TestPinSources.test_pin_urls_rewrites_source_url` calls `pin_sources(net, db_dir=git_repo, pin_urls=True)` against a node whose `source_url` is `.../blob/main/source.md`, and asserts `f"/blob/{sha}/source.md"` ends up in `net.nodes["belief-1"].source_url`. So the flow is: resolve SHA first, then call `pin_source_url` with that SHA.

**Pros**
- Deterministic, offline, no network.
- Handles slashed branches correctly (the exact case the test targets).
- Cheap — no API quota, no git subprocess for the rewrite itself.

**Cons**
- Requires the caller to know `source_path`; for a URL-only entry point you must fall back to heuristics (which is why the non-`source_path` variants exist).

---

## 2. GitHub API ref lookup

**This strategy is not evidenced in the observations.** The targeted search `api\.github\.com|github\.com|git/ref|refs/heads|rev-parse|ls-remote|git ` returned `total_count: 0` — but that is misleading because the **same file** clearly contains `git rev-parse HEAD` (in `_get_head_sha`) and `git init`/`git commit` (in the `git_repo` fixture). So the search harness for this query is returning stale/empty results and **cannot be trusted** to prove absence or presence.

That said, from what *is* visible:

- No test in the returned 400 lines exercises an HTTP client, auth header, or `/git/ref` endpoint.
- The nearest GitHub-shaped assertion is purely string-rewriting (`TestPinSourceUrl`).
- `pin_sources` takes `db_dir=...` (a *local* path), not a repo slug — suggesting the resolved SHA comes from local git, not from a remote API call.

So the strongest defensible statement is: **on the observed surface, the API-ref lookup path is not exercised.** If it exists, it lives in `reasons/api.py:2856` (the second `pin_sources` overlay) rather than in `reasons/check_stale.py`.

**Hypothetical pros/cons** (for comparison, since the code is not shown here):
- Pros: correctly resolves slashed branches server-side; works without a local clone.
- Cons: network dependency, rate-limits, auth token plumbing, latency, and it disagrees with the local checkout when the local repo is ahead/behind the remote.

---

## 3. Local git refs — `get_file_commit_sha` + `git rev-parse`

This strategy **is** directly evidenced, both in production (`reasons/check_stale.py`, imported at the top of the test file) and in test helpers.

Production path:
- `get_file_commit_sha(path)` — used by `pin_sources` / `pin_update` (imported from `reasons.check_stale`).
- Test-asserted contract:
  - `TestGetFileCommitSha.test_returns_sha_for_tracked_file` → 40-hex SHA.
  - `test_returns_none_for_untracked_file` → `None`.
  - `test_returns_none_outside_git` → `None` (i.e., falls through gracefully).
  - `test_sha_changes_after_commit` → SHA is the **per-file** commit, not just HEAD.

Test helper (shows the underlying git call shape):
```python
def _get_head_sha(repo_path):
    result = subprocess.run(["git", "rev-parse", "HEAD"], cwd=repo_path, ...)
    return result.stdout.strip()
```

Downstream consumers that depend on it:
- `TestPinSources.test_pins_node_with_source` — `pinned_sha` is 40 chars, written to `metadata["pinned_sha"]`, plus a `verified_at` timestamp.
- `TestPinUpdate.test_updates_pinned_sha` — `old_sha`/`new_sha` in the return dict.
- `TestCheckStaleGitAware.test_auto_bumps_sha_when_content_unchanged` — the whole `check_stale` mechanism hinges on comparing commit history; it bumps `pinned_sha` when content is byte-identical but a new commit exists (`sha_bumped == 1`).

**Pros**
- Offline, no rate limits, zero auth.
- Per-file SHA is more precise than branch-level SHA (matches the file's true last-modified commit).

**Cons**
- Requires the caller to have a local checkout (`db_dir=` must point at a real repo — see `TestPinSources` and `TestCheckStaleGitAware`).
- Tracks the *local* checkout state, which can diverge from the remote — the `sha_bumped`/`verified_at` metadata exists precisely to detect that drift.
- Cannot resolve an arbitrary GitHub URL for a repo you haven't cloned.

---

## Side-by-side

| Dimension | Explicit `source_path` | GitHub API ref lookup | Local git refs |
|---|---|---|---|
| Evidence in observations | `TestPinSourceUrl` (4 tests) | **None visible** | `get_file_commit_sha`, `_get_head_sha`, `pin_sources(db_dir=…)` |
| Network required | No | Yes | No |
| Handles slashed branches | **Yes** (the tested reason for the kwarg) | Yes (server resolved) | Yes (git itself) |
| Requires local clone | No | No | **Yes** |
| Per-file precision | No (URL only) | No (branch/ref) | **Yes** (`get_file_commit_sha`) |
| Can drift from remote | N/A | As current as the API | **Yes** — hence `sha_bumped` in `check_stale` |
| Deterministic | Yes | Depends on API state | Yes (for that checkout) |

**Bottom line:** they are complementary rather than competing. Local git (`get_file_commit_sha` / `git rev-parse`) *produces* the SHA. `pin_source_url(url, sha, source_path=...)` *applies* that SHA to the URL and needs `source_path` only because a slashed branch makes the URL ambiguous. A GitHub API lookup would be an alternative *producer* of the SHA when no local clone is available — and it is precisely the producer that is not demonstrated in the observed tests.

---

## What's missing

To fully close the comparison, these files/symbols need to be read (they were not returned):

- `reasons/check_stale.py:311` `pin_sources` — does it call `get_file_commit_sha` or an HTTP helper? What is the `pin_urls` branch doing?
- The body of `pin_source_url` — the exact parser rules (the split at `/blob/`, the `source_path` strip logic) are inferred from tests only.
- `reasons/api.py:2856` `pin_sources` — this second definition is the most likely home for any GitHub-API-backed variant.
- The body of `get_file_commit_sha` — whether it uses `git log -1 --format=%H -- <path>` or `rev-parse`, since the test `test_sha_changes_after_commit` implies a **per-file** SHA rather than HEAD.

---

## Topics to Explore

- [function] `reasons/check_stale.py:pin_sources` — Confirms whether the SHA producer is local-git-only or also tries a remote/API path, and how `pin_urls=True` branches into `pin_source_url`.
- [function] `reasons/api.py:pin_sources` — The second definition; likely the layer that any GitHub-API ref lookup would live behind.
- [general] `pin_source_url-parser-rules` — Read the implementation to confirm the `/blob/` split and exactly how `source_path` disambiguates slashed branches (test-implied but not test-shown).
- [diff] `sha_bumped-logic-in-check_stale` — Trace how `check_stale(..., git_aware=True)` distinguishes content changes from ref advances, since this is where local-git vs. API freshness diverge.
- [file] `reasons/check_stale.py` — Home of `get_file_commit_sha`, `pin_source_url`, `pin_sources`, `pin_update`, `pin_lines`, and `parse_diff_hunks`; the single best place to settle the comparison.

---

## Beliefs

- `pin-source-url-requires-source-path-for-slashed-branches` — Without an explicit `source_path`, a GitHub URL whose branch contains `/` is ambiguous, as asserted by `TestPinSourceUrl.test_rewrites_slashed_branch_with_source_path`.
- `pin-source-url-preserves-non-github-urls` — URLs whose host is not `github.com` are returned unchanged by `pin_source_url`, per `test_preserves_non_github_url`.
- `pin-sources-uses-local-git-to-derive-pinned-sha` — `pin_sources(net, db_dir=...)` writes a 40-char SHA into `metadata["pinned_sha"]` using the local repo at `db_dir`, as shown by `TestPinSources.test_pins_node_with_source` and `TestPinUpdate.test_updates_pinned_sha`.
- `get-file-commit-sha-returns-none-outside-git` — `get_file_commit_sha` returns `None` for untracked files and for paths outside any git repo, rather than raising (`test_returns_none_for_untracked_file`, `test_returns_none_outside_git`).
- `check-stale-git-aware-auto-bumps-sha-when-content-unchanged` — When a node's source content is byte-identical but the pinned commit is older than HEAD, `check_stale(git_aware=True)` returns zero stale results but reports `sha_bumped == 1` and rewrites `pinned_sha` (`TestCheckStaleGitAware.test_auto_bumps_sha_when_content_unchanged`).
- `github-api-ref-lookup-not-exercised-in-observed-tests` — No test in the returned 400 lines of `tests/test_pin_sources.py` mocks or asserts a GitHub API ref lookup; the only SHA producers exercised are local git calls.
