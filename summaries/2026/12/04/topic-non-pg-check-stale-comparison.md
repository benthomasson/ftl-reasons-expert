---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Compare with the file-backed `Network.check_stale` variant to understand intentional behavior drift (which aggregates same outputs, which adds git awareness, etc.).

## What the observations establish

There is an important correction up front: **there is no `check_stale` method on the file-backed `Network` class** in the provided observations. `reasons/network.py:17` defines `class Network`, but `find_check_stale_in_network` returned zero matches.

Instead, the file-backed staleness logic is a **module-level function**:

- `reasons/check_stale.py:62` — `def check_stale(network: Network, repos=None, db_dir=None, upgrade_hashes=False, git_aware=False)`

The method-shaped variant is in the DB-backed module:

- `reasons/pg.py:855` — `def check_stale(self, repos=None, upgrade_hashes=False, git_aware=False):`

There is also an API-layer `check_stale` at:

- `reasons/api.py:2752` — `def check_stale(`

So the useful comparison is **file-backed helper `reasons/check_stale.py:check_stale`** vs **DB-backed method `reasons/pg.py:check_stale`**. The API wrapper body is not shown.

## Comparison

| Concern | File-backed variant | DB-backed variant |
|---|---|---|
| Surface | Free function at `reasons/check_stale.py:62`, takes explicit `network` | Method at `reasons/pg.py:855`, uses `self` |
| Parameters | `repos`, `db_dir`, `upgrade_hashes`, `git_aware` | `repos`, `upgrade_hashes`, `git_aware`; no `db_dir` |
| Source resolution | Uses `resolve_source_path(...)` with agent repo, `db_dir`, repo map, then `~/git/...` fallback | Body not shown; cannot verify |
| Git awareness | Body contains `pinned_sha`, `pinned_lines`, `get_file_commit_sha`, `file_changed_since`, `file_lines_changed_since` | Exposes `git_aware` flag, so API surface includes it; implementation not visible |
| Missing source | Emits `reason == "source_deleted"` with `new_hash=None`, `source_path=None` | Not shown |
| Truncated hashes | Detects 16-char prefix hashes; either upgrades in place when `upgrade_hashes=True` or reports `reason == "truncated_hash"` | Not shown |
| Output shape | Returns `(stale_results, upgraded_count, sha_bumped_count)` | Not shown |
| Aggregation | Per-node results; does **not** deduplicate nodes sharing the same source. `tests/test_check_stale_issue25.py::TestMixedResults::test_multiple_nodes_same_deleted_source` expects two results for two nodes sharing one deleted file. | Cannot determine from observations; if it aggregates duplicate sources, that is a real drift point |
| Mutation | Mutates `node.source_hash`, `node.metadata["pinned_sha"]`, `node.metadata["verified_at"]`; caller must save the network | Likely persists through DB layer, but body not shown |
| Result key consistency | `source_deleted`, `content_changed`, and `truncated_hash` results use the same key set, verified by `tests/test_check_stale_issue25.py` | Not shown |

The visible file-backed behavior is heavily test-pinned:

- `tests/test_check_stale.py` covers `hash_file`, `resolve_source_path`, fresh/stale nodes, prefix hash upgrades, and `hash_sources`.
- `tests/test_check_stale_issue25.py` covers `source_deleted`, mixed deleted/changed results, skip behavior, empty files, sorting, and `source_path` population.

Those tests describe the file-backed contract, but they do **not** validate `reasons/pg.py:855`.

## Intentional drift

The clearest intentional drift visible from signatures is:

1. **Storage/call-shape drift**: the file-backed implementation is a function taking an explicit `Network`; the DB-backed implementation is a method on a DB-backed object.
2. **Source-root drift**: the file-backed function accepts `db_dir` because it resolves expert sources relative to the database directory or agent repo. The DB-backed method has no `db_dir`, suggesting it resolves sources from the DB context or `repos` instead.
3. **Git-awareness is not exclusive to one layer**: the file-backed module contains the actual git helper functions and pinning logic, while the DB-backed method exposes `git_aware=True`. The DB variant likely needs to delegate or reimplement this behavior, but the body is missing from the observations.
4. **Aggregation is not present in the visible file-backed code**: it returns one result per stale node. If the DB-backed method groups by source/hash to avoid duplicate rows, that would be a meaningful behavioral difference and should be verified.

## Insufficient observations

The following are missing, so a full drift audit cannot be completed:

- The body of `reasons/pg.py:855:check_stale`. We cannot confirm whether it returns the same tuple, emits `source_deleted`, handles `truncated_hash`, bumps `pinned_sha`, or aggregates duplicate sources.
- The class containing `reasons/pg.py:855`.
- The body of `reasons/api.py:2752:check_stale`.
- Any tests targeting `reasons/pg.py:check_stale`.

Also, the `find_git_awareness_in_reasons` observation is internally inconsistent: it reports zero matches for `"git"`, but `reasons/check_stale.py` clearly contains `git` commands and git-aware helpers. Treat that scan as unreliable.

## Topics to Explore

- [file] `reasons/pg.py` — Read the method body at line 855 to confirm whether it returns `(results, upgraded, sha_bumped)`, handles `source_deleted`/`truncated_hash`, and whether it aggregates duplicate sources.
- [file] `reasons/api.py` — Inspect `check_stale` at line 2752 to see how the API chooses between file-backed and DB-backed implementations and how results are serialized.
- [function] `reasons/check_stale.py:resolve_source_path` — The agent-repo → `db_dir` → repo-map → `~/git` fallback order explains much of the file-backed drift.
- [function] `reasons/check_stale.py:file_lines_changed_since` — This is the line-level git-aware pinning logic that the DB variant may or may not mirror.
- [general] `file-vs-db-staleness-parity` — Compare tests and behavior for `reasons/check_stale.py:check_stale` against `reasons/pg.py:855` to identify aggregation, persistence, and output-shape differences.

## Beliefs

- `file-backed-check-stale-is-module-level` — The file-backed staleness logic is the module-level `check_stale` function at `reasons/check_stale.py:62`, not a method on `reasons/network.py:Network`.
- `pg-check-stale-is-method` — The DB-backed staleness logic is exposed as `check_stale(self, repos=None, upgrade_hashes=False, git_aware=False)` at `reasons/pg.py:855`.
- `file-backed-check-stale-returns-tuple` — `reasons/check_stale.py:check_stale` returns `(stale_results, upgraded_count, sha_bumped_count)`.
- `file-backed-check-stale-emits-source-deleted` — Missing source paths produce result dicts with `reason == "source_deleted"` and `new_hash is None`, as tested in `tests/test_check_stale_issue25.py`.
- `file-backed-check-stale-is-per-node` — The file-backed implementation returns one result per stale node; multiple nodes sharing a deleted source produce multiple results.
