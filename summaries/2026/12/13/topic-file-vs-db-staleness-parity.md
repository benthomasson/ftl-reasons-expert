---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Compare tests and behavior for `reasons/check_stale.py:check_stale` against `reasons/pg.py:855` to identify aggregation, persistence, and output-shape differences.

The two `check_stale` implementations are not equivalent. `reasons/check_stale.py:185` is the full in-memory `Network` implementation, while `reasons/pg.py:855` is a reduced PostgreSQL-backed method that only compares whole-file hashes and persists truncated-hash upgrades. The observed tests primarily exercise the core/API behavior, not the PG method.

> Note: the observation says `grep_stale_references_in_pg` found no matches in `reasons/pg.py`, but the provided `read_pg_context_around_line_855` clearly shows `def check_stale(...)`. I treat the grep result as unreliable and rely on the provided method body.

## Aggregation Differences

| Concern | `reasons/check_stale.py:check_stale` | `reasons/pg.py:855` `check_stale` |
|---|---|---|
| Source of nodes | In-memory `network.nodes` | SQL query against `rms_nodes` |
| Scope | All nodes in the passed `Network` | Only `domain_id = self.domain_id` |
| Filtering | `truth_value == "IN"`, non-empty `source`, non-empty `source_hash` | SQL filters `truth_value = 'IN'`, `source != ''`, `source_hash != ''` |
| Ordering | `sorted(network.nodes.items())` | Python `sorted(rows, key=lambda r: r[0])` |
| Repo resolution | Uses `network.repos` by default, supports `db_dir`, `repos`, and `agent` metadata | Uses `_load_repos()` or supplied `repos`, supports `agent`, but does **not** pass `db_dir` |
| Pinned-line logic | Handles `pinned_lines`, `pinned_lines_hash`, `lines_moved`, backfill, and `git_aware` | Ignores all pinned-line and `pinned_sha` logic |
| `git_aware` | Used for pinned SHA fast path and SHA bumping | Accepted as an argument but never used |
| Move detection | Can emit `lines_moved` entries, which are results but not stale | Cannot emit `lines_moved` |
| Counters | Returns `upgraded` and `sha_bumped` separately | Returns `upgraded`; hardcodes `sha_bumped: 0` |

The core function’s aggregation is richer: it can treat a pinned node as fresh even when unrelated file text changed, because it checks `pinned_lines_hash`. The PG method only compares `current_hash = hash_file(path)` against the stored full-file `source_hash`. So a PG-backed pinned node will be reported as `content_changed` if the whole file changes, even if its pinned lines are intact.

## Persistence Differences

`reasons/check_stale.py:check_stale` mutates the in-memory `Network`:

- With `upgrade_hashes=True`, truncated 16-char hashes can be upgraded in place.
- Pinned-line hashes can be backfilled into `node.metadata["pinned_lines_hash"]`.
- In `git_aware` mode with `pinned_sha`, it can update `node.metadata["pinned_sha"]` and `node.metadata["verified_at"]`, call `store_source_hashes`, and increment `sha_bumped`.
- The docstring explicitly says the caller must save the network after hash upgrades.

The PG method persists directly to PostgreSQL, but only one kind of change:

- When a 16-char stored hash is a prefix of the current full hash and `upgrade_hashes=True`, it appends `(current_hash, nid)` to `upgrades_to_commit`.
- It then runs `UPDATE rms_nodes SET source_hash = %s WHERE id = %s AND domain_id = %s` and commits.
- It does not persist `pinned_lines_hash`, `pinned_sha`, `verified_at`, or any metadata changes.
- It does not return a mutated `Network`; it reads rows and writes selected rows.

This is a significant ownership difference: core `check_stale` is a mutating in-memory helper whose caller saves state, while PG `check_stale` is a direct DB operation with narrower persistence.

## Output-Shape Differences

`reasons/check_stale.py:check_stale` returns:

```python
(results, upgraded_count, sha_bumped_count)
```

The result list contains fresh-excluded entries. Observed/tested keys include:

- For `source_deleted`: `node_id`, `old_hash`, `new_hash`, `source`, `source_path`, `reason`
- For `content_changed`, `truncated_hash`: same shape, with `source_path` set to the resolved path and `new_hash` set
- For pinned-line cases: additional fields such as `pinned_lines`, `old_lines`, `new_lines`, `matches`

Tests in `tests/test_check_stale_issue25.py` assert that `source_deleted` has exactly:

```python
{"node_id", "old_hash", "new_hash", "source", "source_path", "reason"}
```

and that `content_changed` has the same keys.

The core function can include `reason == "lines_moved"` entries. The docstring explicitly says results include `lines_moved` entries, which are not stale.

`reasons/pg.py:855` returns a dict:

```python
{
    "stale": results,
    "checked": len(rows),
    "stale_count": len(results),
    "upgraded": upgraded,
    "sha_bumped": 0,
}
```

Differences:

- `checked` counts every selected IN node with source and hash, including fresh nodes and upgraded nodes.
- `stale_count` is `len(stale)` and includes `source_deleted`.
- `sha_bumped` is always `0`.
- There is no `lines_moved` result path.
- There are no `lines_unhashed` or `lines_backfilled` counters in the PG method. The observed API-level pinned-line test expects those counters from `api.check_stale`, so they are likely added by the API wrapper at `reasons/api.py:2752`, not by `reasons/pg.py:855`.

## Test Coverage Differences

The core function is well covered by the observed tests:

- `tests/test_check_stale.py` uses `results, *_ = check_stale(...)`, confirming the tuple return shape.
- `TestPrefixHashUpgrade` asserts that `upgrade_hashes=True` mutates `net.nodes["a"].source_hash` and returns a nonzero `upgraded` count.
- `tests/test_check_stale_issue25.py` tests `source_deleted`, required result keys, mixed deleted/changed/fresh results, skips, empty files, sorted result order, and `source_path`.
- `tests/test_check_stale_pinned_lines.py` parameterizes `git_aware=False` and `git_aware=True`, checks `lines_moved`, `pinned_lines`, `pinned_lines_hash` backfill, and API counters.

The PG method has no observed direct tests:

- `grep_stale_references_in_pg_tests` found no matches.
- No observed test imports or calls the `Pg...check_stale` method at `reasons/pg.py:855`.
- The PG method’s ignored `git_aware` argument and lack of pinned-line handling are therefore untested in the supplied observations.

## What Is Missing

The observations do not include:

- The rest of `reasons/check_stale.py` after approximately line 300, including `_pinned_result`, `git_pinned_lines_hash`, and the final SHA-bump/upgrade flow.
- The full implementation of `reasons/api.py:check_stale` at line 2752.
- Any PG-specific tests or callers of `reasons/pg.py:855`.
- The exact PG class name containing the method.

Those would be needed for a complete line-by-line behavioral diff, especially around pinned-result key shape and how the API chooses between core `Network` logic and PG logic.

## Topics to Explore

- [file] `reasons/check_stale.py` — Read the remainder after line 300 to confirm `_pinned_result`, `git_pinned_lines_hash`, and the full upgrade/SHA-bump path.
- [function] `reasons/api.py:check_stale` — Determine whether the API wrapper uses the core function, the PG method, or both, and how it adds `lines_unhashed`/`lines_backfilled`.
- [function] `reasons/pg.py:check_stale` — Find callers and confirm whether ignoring `git_aware` and pinned-line metadata is intentional or a gap.
- [general] `pg-check-stale-test-coverage` — Search for any indirect PG backend tests that exercise stale checks through higher-level APIs.
- [diff] `check-stale-core-vs-pg` — Produce a systematic diff of result keys, counters, and persistence side effects between the two implementations.

## Beliefs

- `check-stale-core-returns-tuple` — `reasons/check_stale.py:check_stale` returns `(results, upgraded, sha_bumped)`, while `reasons/pg.py:855` returns a dict.
- `pg-check-stale-ignores-pinned-lines` — The PG method compares only full-file hashes and never reads `pinned_lines`, `pinned_lines_hash`, or `pinned_sha`.
- `core-check-stale-mutates-network` — Core `check_stale` mutates `Network` nodes for hash upgrades, pinned-line hash backfills, and SHA bumps, leaving persistence to the caller.
- `pg-check-stale-persists-only-truncated-upgrades` — The PG method commits only `source_hash` updates for 16-character truncated prefixes when `upgrade_hashes=True`.
- `pg-check-stale-has-no-observed-tests` — The supplied test observations exercise core/API stale behavior but contain no direct tests of `reasons/pg.py:855`.
