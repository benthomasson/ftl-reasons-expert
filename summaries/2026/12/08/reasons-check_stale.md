---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: reasons/check_stale.py

# `reasons/check_stale.py`

## Purpose

This module owns **source freshness detection** for the reasons network. A node is considered stale when the file it was sourced from has changed since the node’s `source_hash` was recorded. The file also supports **line-pinned nodes**, where a node is pinned to a source range (`metadata["pinned_lines"] == "start-end"`) and stores a separate `pinned_lines_hash` for only those lines.

Its responsibilities are:

- Compute SHA-256 hashes for whole files and line ranges.
- Detect stale `IN` nodes during `check_stale()`.
- Handle line-pinned nodes specially: fresh if pinned text is unchanged at its pinned lines, `lines_moved` if the same text appears elsewhere, `content_changed` if the text disappears.
- Backfill missing source hashes via `hash_sources()`.
- Support git-aware pinning: `pinned_sha`, `verified_at`, diff-based line movement, and GitHub URL pinning.
- Provide pinning helpers: `pin_sources()`, `pin_update()`, and `pin_lines()`.

There are no classes or module-level constants; the module is a collection of functions operating on `Network` and node objects.

---

## Key Components

### Hashing and line primitives

- `hash_file(path)` — full-file SHA-256 hex digest, 64 characters.
- `_split_lines(data)` — splits bytes on `\n`, drops one trailing empty entry. This matches git line numbering: line terminators are not part of a line.
- `_text_lines(data)` — returns lines only if the data is text: no NUL byte and valid UTF-8. Otherwise returns `None`. This sentinel is the module’s “cannot inspect text” signal.
- `_hash_slice(lines, line_start, line_end)` — hashes the 1-based inclusive line slice by joining with `\n`. Line terminators are intentionally excluded.
- `_range_hash(lines, line_start, line_end)` — returns `None` if there is no text or the range extends past EOF; otherwise hashes the slice.
- `count_lines(path)` — line count using the same line semantics as git.
- `hash_lines(path, line_start, line_end)` — hash of a line range, or `None` for binary/non-UTF-8 files or out-of-range pins.
- `parse_pinned_lines(value)` — parses `"start-end"` into `(start, end)`. Returns `None` for absent or malformed values and validates `start >= 1` and `end >= start`. Note: it only inspects the first two hyphen-separated components, so `"1-2-3"` parses as `(1, 2)`.

### Pinned-line detection

`locate_pinned_lines(path, line_start, line_end, lines_hash)` returns:

```python
{
    "status": "fresh" | "moved" | "changed",
    "line_start": int,
    "line_end": int,
    "matches": int,
}
```

or `None` when the current file is binary/non-UTF-8.

Behavior:

- `"fresh"` — hash of the current pinned range equals `lines_hash`.
- `"changed"` — no range in the file has that hash.
- `"moved"` — the same line text appears elsewhere. It scans every possible window of the same width, finds all matches, and reports the one nearest the original start line. `matches` records how many occurrences exist.

`store_source_hashes(node, path)` stores:

- `node.source_hash = hash_file(path)`
- If `node.metadata["pinned_lines"]` exists, also store `pinned_lines_hash` when `hash_lines()` succeeds.
- If no lines hash can be computed, it removes any existing `pinned_lines_hash`, forcing future checks to fall back to the whole-file hash.

`count_unhashed_pins(network)` is a migration/health metric: it counts `IN` nodes that have a source hash and pinned lines but no `pinned_lines_hash`.

### Path resolution

`resolve_source_path(source, repos, db_dir, agent)` resolves strings like `"repo-name/path/to/file.md"` in this order:

1. If `agent` is set and exists in `repos`, try `repos[agent] / source`.
2. Try `db_dir / source`.
3. If `source` contains no `/`, treat it as a direct path and return it only if it exists.
4. Split into `repo_name/rel_path`; try `repos[repo_name] / rel_path`.
5. Fall back to `~/git/repo_name/rel_path`.

Returns `None` if nothing exists.

### Main stale checker

`check_stale(network, repos=None, db_dir=None, upgrade_hashes=False, git_aware=False) -> (results, upgraded_count, sha_bumped_count)`

Only `IN` nodes with both `source` and `source_hash` are checked. The results list includes stale entries plus `lines_moved` entries, which are explicitly **not stale**.

Result reasons:

| Reason | Meaning |
|---|---|
| `source_deleted` | Source path could not be resolved. |
| `truncated_hash` | Stored hash is a 16-character prefix of the current full hash, but `upgrade_hashes=False`. |
| `content_changed` | Whole file or pinned line content changed. |
| `lines_moved` | Pinned line text is intact but now lives at different line numbers. |

`upgrade_hashes=True` upgrades truncated 16-character hashes in place and may store a missing `pinned_lines_hash` when the file is unchanged. The caller must save the network afterward.

`git_aware=True` uses `pinned_sha` metadata to skip content hashing when git shows no changes since the pin, and can bump `pinned_sha` / `verified_at` when a node is verified fresh.

### Result builder

`_pinned_result(...)` converts a pinned-line verdict into the result dictionary shape used by `check_stale()`. For `"moved"` it adds `old_lines`, `new_lines`, and `matches`. For `"changed"` it reports `content_changed`.

### Backfill and pinning APIs

- `hash_sources(network, repos=None, force=False, db_dir=None)` — backfills `source_hash` for nodes with a source path but no hash, or rehashes all sourced nodes when `force=True`. It also backfills `pinned_lines_hash` through `store_source_hashes()`.
- `pin_sources(network, repos=None, db_dir=None, force=False, pin_urls=False)` — pins `IN` nodes to the current git commit SHA, stores `verified_at`, and backfills `source_hash` only if missing. With `pin_urls=True`, rewrites GitHub blob URLs to commit SHAs.
- `pin_update(network, node_ids, repos=None, db_dir=None)` — bumps `pinned_sha` for specific nodes to current HEAD and re-stores source hashes. It returns per-node error dictionaries for missing nodes, missing sources, missing paths, or non-git sources.
- `pin_lines(network, node_id, line_start, line_end, repos=None, db_dir=None)` — validates line numbers, sets `pinned_lines`, auto-pins a SHA if one is not already present, and stores the file hash plus lines hash. It raises on invalid line ranges, missing nodes, or missing sources.

### Git-aware helpers

- `get_file_commit_sha(filepath)` — last commit SHA touching the file. Returns `None` on non-zero exit or empty output. Unlike most git helpers here, it does not catch `subprocess.TimeoutExpired`.
- `file_changed_since(filepath, since_sha)` — checks committed changes and uncommitted changes since `since_sha`. Returns `True` on git errors to force content-hash fallback.
- `parse_diff_hunks(diff_output)` — old-side changed ranges from unified diff headers, skipping pure insertions.
- `parse_diff_hunks_full(diff_output)` — returns `(old_start, old_count, new_start, new_count)` and keeps pure insertions.
- `map_lines_through_hunks(hunks, line_start, line_end)` — maps old line numbers to new line numbers through diff hunks, or returns `None` when a hunk touches the pinned range. Hunks above the range shift it; hunks that change or delete its lines, or insert between them, invalidate it.
- `git_locate_pinned_lines(filepath, since_sha, line_start, line_end)` — uses `git diff -U0 since_sha` against the working tree to decide whether pinned lines are fresh, moved, or changed. Returns `None` on git errors or binary diffs.
- `git_pinned_lines_hash(filepath, since_sha, line_start, line_end)` — hashes the pinned lines as they stood at `since_sha` via `git show`.
- `file_lines_changed_since(...)` — returns `True` if `git_locate_pinned_lines()` fails or reports `"changed"`; moved lines are not considered changed.
- `pin_source_url(url, sha, source_path="")` — rewrites a GitHub blob URL from branch ref to commit SHA, using `source_path` to handle branch names containing slashes when available.

---

## Patterns

- **Layered fallback strategy**: git-aware fast path → pinned-line text check → whole-file hash → truncated-prefix handling.
- **`None` as an “unavailable text” sentinel**: binary/non-UTF-8/out-of-range line hashes return `None`, causing callers to fall back to whole-file behavior.
- **Result dictionaries instead of exceptions** for bulk operations: `check_stale`, `hash_sources`, `pin_sources`, and `pin_update` return structured results. `pin_lines` is the exception and raises for invalid API usage.
- **Deterministic iteration**: nodes are processed with `sorted(network.nodes.items())`, making output ordering stable.
- **Dependency injection**: `repos` and `db_dir` are passed in, defaulting to `network.repos` when omitted, which keeps filesystem layout configurable and testable.
- **Controlled mutation**: some paths mutate node metadata/hash fields in place; callers are responsible for saving the network.

---

## Dependencies

Project dependency:

- `from .network import Network` — provides `network.nodes` and optional `network.repos`.

Expected node shape:

- `node.truth_value` — string, e.g. `"IN"`.
- `node.source` — string source identifier.
- `node.source_hash` — stored SHA-256, normally 64 hex characters; 16-character truncated hashes are tolerated.
- `node.source_url` — optional URL.
- `node.metadata` — dictionary holding `agent`, `pinned_sha`, `verified_at`, `pinned_lines`, and `pinned_lines_hash`.

Imported by:

- `reasons/verify.py`
- `reasons/check_quotes.py`
- `reasons/api.py`
- `reasons/pg.py`
- `reasons_lib/check_stale.py` (mirror package)
- tests including `test_check_stale.py`, `test_check_stale_issue25.py`, `test_check_stale_pinned_lines.py`, and `test_pin_sources.py`

This means it is part of the verification/API surface, not just an internal helper.

---

## Flow

### `check_stale()` control flow

1. Normalize `repos`: if not supplied, convert `network.repos` values to `Path`.
2. Iterate nodes in sorted ID order.
3. Skip nodes that are not `IN` or lack `source` / `source_hash`.
4. Resolve the source path using the node’s `agent` metadata. If unresolved, emit `source_deleted`.
5. Read metadata: `pinned_sha`, `pinned_lines`, `pinned_lines_hash`.
6. If `git_aware` and `pinned_sha`:
   - For pinned nodes with a lines hash, call `locate_pinned_lines()`.
     - Fresh: optionally bump `pinned_sha`, re-store hashes, count `sha_bumped`, and continue.
     - Moved/changed: emit `_pinned_result()` and continue.
   - For older pins without a lines hash, read the pinned text from the old SHA. If it still stands at the pinned line numbers now, store that hash and proceed as fresh. Otherwise fall back to whole-file logic.
   - For non-pinned nodes, if `file_changed_since()` says false, skip hashing entirely.
7. Compute `current_hash = hash_file(path)`.
8. Determine `unchanged`, accepting a 16-character stored hash as a prefix of the full hash.
9. If the node is pinned, has no lines hash, the file is unchanged, and `upgrade_hashes=True`, store a new `pinned_lines_hash`.
10. If the node is pinned with a lines hash and the whole file changed, use `locate_pinned_lines()`:
    - Fresh: continue.
    - Moved/changed: emit `_pinned_result()` and continue.
    - `None` (binary/non-UTF-8): fall back to whole-file logic.
11. Compare `current_hash` to `node.source_hash`:
    - 16-char prefix match + `upgrade_hashes=True`: replace with full hash, increment `upgraded`, continue.
    - 16-char prefix match + no upgrade: emit `truncated_hash`.
    - Otherwise emit `content_changed`.
12. If content is equal and `git_aware` with `pinned_sha`, bump `pinned_sha` when the current file commit differs from the pin.

### Other workflows

- `hash_sources()` walks all sourced nodes, skips already-hashed nodes unless `force=True`, resolves paths, calls `store_source_hashes()`, and returns backfill reports.
- `pin_sources()` walks `IN` nodes, optionally skips already pinned nodes, resolves paths, gets commit SHA, stores pin metadata, backfills missing source hashes, and optionally rewrites GitHub URLs.
- `pin_update()` handles explicit node IDs, reports per-node errors, updates `pinned_sha` / `verified_at`, and always re-stores source hashes.
- `pin_lines()` validates the range, sets `pinned_lines`, optionally auto-pins the SHA, and stores file and line hashes.

---

## Invariants

- `check_stale()` only checks nodes where `truth_value == "IN"` and both `source` and `source_hash` are present.
- Malformed or absent `pinned_lines` is treated as “no pin”; valid pins require `start >= 1` and `end >= start`.
- `pinned_lines_hash` is only meaningful when `pinned_lines` exists.
- If a pinned lines hash cannot be computed, `store_source_hashes()` removes any existing one so the whole file decides.
- Pinned-line freshness can mask changes elsewhere in the file: if the pinned text is unchanged, the node is fresh even when other parts of the file changed.
- A moved pinned block is reported as `lines_moved`, not stale `content_changed`.
- A 16-character `source_hash` is treated as a truncated prefix; `upgrade_hashes=True` replaces it with the full hash.
- `check_stale()` may mutate `source_hash`, `pinned_lines_hash`, `pinned_sha`, and `verified_at`; the caller must save the network.
- `pin_update()` does not restrict nodes to `truth_value == "IN"`; it updates any requested node with a resolvable source.
- `pin_lines()` accepts and stores `pinned_lines` even when the source path cannot be resolved, but then cannot validate the range or compute hashes.

---

## Error Handling

- Missing source files are not exceptions in `check_stale()`: they become `source_deleted` results.
- Malformed `pinned_lines` values are swallowed by `parse_pinned_lines()` and treated as no pin.
- Binary/non-UTF-8 files or out-of-range line pins yield `None` from line-hash helpers, causing fallback to whole-file hashing.
- Git helpers generally degrade gracefully:
  - `file_changed_since()` returns `True` on git errors/timeouts to force content hashing.
  - `git_locate_pinned_lines()` and `git_pinned_lines_hash()` return `None` on git errors/timeouts.
- `get_file_commit_sha()` does **not** catch `TimeoutExpired` or missing-executable errors; those can propagate from pinning paths.
- `pin_lines()` raises `ValueError` for invalid line numbers, out-of-range positions when the source is readable, or a node without a source; it raises `KeyError` for a missing node.
- `pin_update()` collects per-node failures in dictionaries rather than raising for missing nodes/sources/paths.
- `pin_sources()` silently skips nodes whose source path or git SHA cannot be resolved.
- `hash_file()` and `count_lines()` can still raise filesystem errors if a file disappears between resolution and reading.

---

## Topics to Explore

- [file] `reasons/verify.py` — Shows how `check_stale()` results are consumed in the verification pipeline and whether `lines_moved` is treated as non-stale.
- [function] `reasons/check_stale.py:check_stale` — The core orchestration logic, especially the git-aware branch and whole-file fallback conditions.
- [file] `tests/test_check_stale_pinned_lines.py` — Contains concrete edge cases for pinned lines, moved blocks, changed content, and binary/non-UTF-8 fallback behavior.
- [general] `git-aware-pinning` — Explains how `pinned_sha`, `pinned_lines_hash`, and `store_source_hashes()` interact during migration from older pins.
- [file] `reasons/check_quotes.py` — Another consumer of hashing/pin helpers, useful for seeing how source hashes are used outside stale checking.

## Beliefs

- `check-stale-requires-in-nodes-with-source-hash` — `check_stale()` skips any node that is not `truth_value == "IN"` or that lacks `source` or `source_hash`.
- `pinned-lines-hash-overrides-whole-file-staleness` — When a valid `pinned_lines_hash` exists and the file is readable as text, unchanged pinned lines are treated as fresh even if the whole-file hash changed.
- `moved-pinned-lines-are-not-content-changed` — `locate_pinned_lines()` reports relocated but identical pinned text as `lines_moved`, and `_pinned_result()` preserves that distinction.
- `store-source-hashes-drops-unavailable-lines-hash` — `store_source_hashes()` removes `pinned_lines_hash` when `hash_lines()` returns `None`, so binary/non-UTF-8 or out-of-range pins fall back to whole-file hashing.
- `check-stale-mutates-network-on-upgrade-or-git-aware-paths` — `upgrade_hashes=True` and `git_aware=True` can modify node hash and pin metadata in place, so callers must persist the network afterward.
