---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Why legacy nodes have 16-char hashes, why `upgrade_hashes` is opt-in instead of automatic, and what `reason="truncated_hash"` means for a user running `check_stale` without the flag.

## Why legacy nodes have 16-character hashes

The current code treats 16-character `source_hash` values as **legacy/truncated SHA-256 hashes**: they are the first 16 hex characters of the full SHA-256 digest. The test setup makes this explicit:

- `full_hash = hashlib.sha256(...).hexdigest()`
- `truncated = full_hash[:16]`
- the node is stored with `source_hash=truncated`

See `tests/test_check_stale.py:245` and the corresponding assertion at `tests/test_check_stale.py:261`. The `upgrade_hashes` docstrings also describe “truncated hashes that prefix-match the current” full hash (`reasons/api.py:2761`, `reasons/check_stale.py:194`).

So behaviorally: older records were written with only a 16-character SHA-256 prefix as `source_hash`. Today’s checker still recognizes those as legacy short hashes. The exact historical call site that originally truncated source hashes is not in the observations, but the compatibility behavior and tests are clear.

## Why `upgrade_hashes` is opt-in instead of automatic

`check_stale` is primarily a diagnostic/read path. The default is explicitly non-mutating:

- `upgrade_hashes: bool = False` in `reasons/api.py:2754`
- `upgrade_hashes: bool = False` in `reasons/check_stale.py:189`
- `upgrade_hashes=False` in the Postgres backend signature at `reasons/pg.py:855`

Writes are gated:

- `needs_write = upgrade_hashes or git_aware` at `reasons/api.py:2788`
- the docstring says `upgrade_hashes=True stores one (only when the file is unchanged)` at `reasons/check_stale.py:208`

This means a normal `check_stale()` run should not silently rewrite the database. Upgrading a legacy 16-character hash is a data migration: the checker verifies that the short hash is a prefix of the current full SHA-256, then backfills the full hash only if the source is unchanged. That is useful, but it should require explicit consent because it mutates stored node state. The CLI exposes it as an explicit flag and passes `args.upgrade_hashes` at `reasons/cli.py:1136`.

It also avoids “auto-blessing” data during a check. The upgrade path only applies when the legacy hash prefixes the current full hash; otherwise the normal stale/content-changed logic applies.

## What `reason="truncated_hash"` means without the flag

If a node has a legacy 16-character hash and the current file’s full SHA-256 begins with that short hash, but `check_stale` is run with `upgrade_hashes=False`, the checker does **not** rewrite the node. Instead it reports a result with:

```python
"reason": "truncated_hash"
```

See `reasons/check_stale.py:313` and the Postgres backend equivalent at `reasons/pg.py:910`. The test `test_prefix_hash_without_flag_warns` plus the assertion at `tests/test_check_stale.py:261` confirm this behavior.

For a user, that means:

- the source file is probably unchanged because the stored short hash is a prefix of the current full hash;
- the stored hash is still legacy/truncated;
- `check_stale` did not mutate the node;
- re-running with `upgrade_hashes=True` or the CLI’s upgrade flag will backfill the full hash when the file is unchanged.

The CLI then separates these entries from real stale results:

- `truncated = [i for i in result["stale"] if i.get("reason") == "truncated_hash"]`
- `stale = [i for i in result["stale"] if i.get("reason") != "truncated_hash"]`

See `reasons/cli.py:1158-1159`. So a user should read `truncated_hash` as a migration warning, not as `content_changed` or `source_deleted`.

## Topics to Explore

- [function] `reasons/check_stale.py:check_stale` — Shows the exact branch that detects prefix-matching legacy hashes, emits `truncated_hash`, and optionally upgrades.
- [function] `reasons/api.py:check_stale` — Wraps the core checker and decides persistence via `needs_write = upgrade_hashes or git_aware`.
- [file] `reasons/cli.py` — Contains CLI flag wiring and the separate display handling for `truncated_hash` entries.
- [file] `tests/test_check_stale.py` — `TestPrefixHashUpgrade` validates prefix matching, no-flag warning behavior, and full-hash backfill.
- [file] `reasons/pg.py` — Postgres backend mirrors the same `upgrade_hashes` and `truncated_hash` semantics.

## Beliefs

- `legacy-source-hashes-are-truncated-sha256-prefixes` — 16-character legacy source hashes are prefixes of full SHA-256 digests, as tested by `full_hash[:16]` in `tests/test_check_stale.py`.
- `upgrade-hashes-defaults-to-false` — API, core checker, and Postgres backend all default `upgrade_hashes=False`.
- `upgrade-hashes-enables-hash-backfill` — `api.check_stale` sets `needs_write` true only when `upgrade_hashes` or `git_aware` is enabled.
- `truncated-hash-reason-requires-prefix-match` — `reason="truncated_hash"` is emitted for a legacy short hash that prefix-matches the current full hash and was not upgraded.
- `cli-separates-truncated-hash-from-stale` — The CLI filters `reason == "truncated_hash"` into a distinct list from other stale results.
