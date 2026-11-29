---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: reasons/api.py (1a8388f8)

This diff is still relevant. The current file observations confirm both `_compute_sync_diff` (line 3764) and `sync_status` (line 3795) exist in `reasons/api.py`, are wired into `reasons/cli.py` via `cmd_sync_status`, and are exercised by five tests in `tests/test_api.py`. The lines added in the diff have not been removed or rewritten.

## Beliefs

- `sync-status-compares-export-against-file` — `sync_status` computes its diff by calling `export_network` on the DB and comparing the resulting `nodes` dict against the `nodes` dict parsed from a `network.json` file; it never queries storage tables directly for the comparison.
- `compute-sync-diff-reports-single-field-per-node` — `_compute_sync_diff` assigns each differing node exactly one change category using an `elif` priority chain: `text` > `truth_value` > `metadata` > `other` (the last being any residual difference caught by `json.dumps(..., sort_keys=True)`).
- `sync-status-output-schema` — `sync_status` returns `{"in_sync": bool, "new_in_db": [...], "only_in_file": [...], "changed": [...]}` where `new_in_db` enumerates nodes present in the DB but absent from the file, and `only_in_file` enumerates the reverse; `in_sync` is true only when all three lists are empty.
- `sync-status-detects-non-semantic-drift` — because it diffs the full `export_network` payload, `sync_status` flags differences in non-semantic export fields (e.g., `tags`, `sources`, timestamps) as `changed` under field `"other"` even when `text`/`truth_value`/`metadata` match; an on-disk export is only "in sync" if it reproduces every exported field.
- `sync-status-supports-pg-backend` — `sync_status` forwards `pg_conninfo` and `domain_id` to `export_network`, so the comparison works against either the SQLite or PostgreSQL backend rather than being SQLite-only.

## Belief Maintenance Signals

No maintenance signals detected (no existing `sync-status`/`export_network` beliefs were retrievable — the query returned "No reasons.db found", so there are no stored beliefs to invalidate). Any future belief asserting the API lacks a sync-status/export-diff capability, or that `export_network` is only consumed by CLI/Markdown export paths, would need updating to reflect the new `sync_status` consumer.
