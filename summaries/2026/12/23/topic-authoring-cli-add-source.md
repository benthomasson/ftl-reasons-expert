---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Locate the CLI `add_source`/`add_tags` entry point referenced in `reasons/storage.py` to see how `node_sources` gets its `pinned_sha` and `pinned_lines` set.

## Short answer

The premise doesn't hold up against the code. There is **no CLI `add_source`/`add_tags` entry point** — `add_source` lives in `reasons/api.py:1079`, the CLI never mentions it, and `reasons/storage.py` doesn't contain `node_sources` at all. The `pinned_sha`/`pinned_lines` fields aren't set by the add path or by storage code; they're stamped by the pinning functions (`pin_sources`, `pin_lines`) in `reasons/check_stale.py`, as a *separate* pass after sources are recorded.

## The evidence, piece by piece

### 1. `add_source` is an API function, not a CLI command

- The only definition found anywhere is `reasons/api.py:1079`:
  ```python
  def add_source(node_id: str, source_ref: str, source_type: str = "", ...
  ```
- A grep of `reasons/cli.py` for `add_source|add_tags|add-source` returned **zero matches**.
- `reasons/cli.py` imports only `argparse`, `json`, `os`, `sys`, `Path`, `version`, and — the telling one — a relative import of the `api` module. So the CLI is a thin argparse shell that delegates everything to `reasons/api.py`. Any "entry point" is `api.add_source` itself, reached through that delegation; there's no `add-source` command string in the file. Note also that no definition of `add_tags` was located at all — only the (empty) CLI grep covered it.

### 2. `node_sources` isn't in `reasons/storage.py`

Greps of `reasons/storage.py` for `node_sources` — and of the searched files for `pinned_sha|pinned_lines` — all returned zero. Whatever reference you remember from `storage.py` is stale: either the schema was refactored (pinned state now lives in per-node `metadata` rather than a `node_sources` table), or the reference was in a different file. `git log -S node_sources` would settle it.

### 3. Where `pinned_sha` actually gets set

`tests/test_pin_sources.py` imports the entire pinning surface from a single module (lines ~9–20):

```python
from reasons.check_stale import (
    check_stale, get_file_commit_sha, file_changed_since,
    file_lines_changed_since, hash_file, parse_diff_hunks,
    pin_lines, pin_source_url, pin_sources, pin_update,
)
```

The tests in `TestPinSources` (~line 117) pin down the behavior:

- `pin_sources(net, db_dir=...)` walks the network's nodes. For a node added via `net.add_node("belief-1", "Test belief", source="source.md", source_hash="")` it:
  - resolves the source file to the **git commit SHA** of the last commit touching it via `get_file_commit_sha` (40 hex chars — see `TestGetFileCommitSha`, ~line 52),
  - writes that SHA into `node.metadata["pinned_sha"]`,
  - backfills the empty `node.source_hash` (`test_backfills_source_hash`),
  - adds a `verified_at` key to node metadata,
  - returns result dicts `{"node_id", "pinned_sha", "was_empty"}`.
- It's idempotent: a node whose `metadata["pinned_sha"]` is already set yields zero results (`test_skips_already_pinned`); `test_force_re_pins` implies a force flag overrides that.
- `pin_lines` is imported alongside it — by symmetry, that's where `pinned_lines` comes from (pinning a line range at pin time), though no visible test line shows its body, so treat that as inference.
- `pin_source_url` (`TestPinSourceUrl`, ~line 92) rewrites `github.com/.../blob/<branch>/...` URLs to `blob/<sha>/...`, including slash-containing branch names when given a `source_path`; non-GitHub URLs pass through untouched.
- The staleness half — `check_stale`, `file_changed_since`, `file_lines_changed_since`, `parse_diff_hunks` — consumes those pins later (`TestFileChangedSince`, ~line 76, shows `file_changed_since(path, sha)` flips to true only after the file's own commit).

### 4. The resulting two-phase flow

1. **Record**: `reasons/api.py:add_source` attaches a source reference to a node.
2. **Pin**: a separate `pin_sources` (and `pin_lines` for ranges) pass in `reasons/check_stale.py` resolves recorded sources against the repo (`db_dir`) and stamps `pinned_sha` (+ `verified_at`, backfilled `source_hash`) into node metadata.
3. **Verify**: `check_stale` and friends compare current files against the pins.

So `pinned_sha`/`pinned_lines` are set *after* `add_source`, by the pinning pass — not by the add path, and not by `reasons/storage.py`.

## What the observations can't tell us

- **The body of `reasons/api.py:add_source`** — only the signature line was read; we can't confirm whether it calls `pin_sources` or merely records the ref.
- **The contents of `reasons/check_stale.py`** — everything about `pinned_lines` and `pin_update` is inferred from the test import list and test names; the `pinned_sha|pinned_lines` grep was scoped to storage/CLI and found nothing.
- **`reasons/cli.py`'s dispatch body** — we know its imports but not its subcommands; the grep pattern wouldn't have matched a `pin` or `check-stale` command, so one may exist.
- **Where the `node_sources` reference actually lives** — the storage.py grep says it's not there.

## Topics to Explore

- [function] `reasons/api.py:add_source` — Read the full body (the signature continues past line 1079) to see whether it only records the source ref or also seeds pin metadata, and check for a sibling `add_tags` nearby.
- [file] `reasons/check_stale.py` — The real home of `pin_sources`, `pin_lines`, `pin_update`, and the staleness helpers; confirms exactly how `pinned_sha`/`pinned_lines` are computed and stored.
- [file] `reasons/cli.py` — Read the argparse setup and dispatch to learn which subcommands exist (e.g., a `pin`/`check-stale` command) and how they delegate to the `api` module.
- [function] `reasons/check_stale.py:pin_lines` — See how line ranges are captured into `pinned_lines` and consumed by `file_lines_changed_since`/`parse_diff_hunks` for line-level staleness checks.
- [general] `node-sources-schema-history` — Run `git log -S node_sources` to find when the `node_sources` table/field was removed or renamed, explaining why `reasons/storage.py` no longer contains it.

## Beliefs

- `add-source-lives-in-api-not-cli` — The only `add_source` definition is at `reasons/api.py:1079`; `reasons/cli.py` contains zero references to `add_source`, `add_tags`, or `add-source` and merely imports the `api` module.
- `check-stale-owns-pinning-api` — `reasons/check_stale.py` exports `pin_sources`, `pin_lines`, `pin_source_url`, `pin_update` plus staleness helpers (`check_stale`, `get_file_commit_sha`, `file_changed_since`, `file_lines_changed_since`, `hash_file`, `parse_diff_hunks`), per the imports at `tests/test_pin_sources.py:9-20`.
- `pin-sources-writes-pinned-sha-to-node-metadata` — `pin_sources` writes the source file's 40-character git commit SHA into `node.metadata["pinned_sha"]`, backfills an empty `node.source_hash`, adds a `verified_at` metadata key, and returns dicts with `node_id`, `pinned_sha`, and `was_empty`.
- `pin-sources-is-idempotent-until-forced` — Nodes with an existing `metadata["pinned_sha"]` produce zero results from `pin_sources`; a force flag re-pins them despite the existing value.
- `storage-node-sources-reference-is-stale` — `reasons/storage.py` contains no `node_sources`, `pinned_sha`, or `pinned_lines` references; pinned state lives in node metadata set by `reasons/check_stale.py`, not in storage code.
