---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Determine whether `node.metadata["verified_at"]` is ever synchronized into the top-level `Node.verified_at` / database column.

## Answer: No — there is no observable synchronization

Based on the code shown, `node.metadata["verified_at"]` and the top-level `Node.verified_at` field/database column are **two independent, non-synchronized data paths**. There is no read of `metadata["verified_at"]` anywhere in the observations, and no assignment that copies one into the other.

### Evidence

**1. Writes go only into `metadata`.**
All five writes in `reasons/check_stale.py` target the metadata dict:

- `check_stale.py:119` — `node.metadata["verified_at"] = date.today().isoformat()`
- `check_stale.py:154` — `node.metadata["verified_at"] = date.today().isoformat()`
- `check_stale.py:350` — `node.metadata["verified_at"] = today`
- `check_stale.py:415` — `node.metadata["verified_at"] = today`
- `check_stale.py:463` — `node.metadata["verified_at"] = date.today().isoformat()`

None of these follow up with `node.verified_at = ...`.

**2. Top-level `verified_at` is written from other sources only.**
- `reasons/network.py:84,112` — `add_node(verified_at="")` sets it as a constructor kwarg (defaulted to `""`).
- `reasons/api.py:2260,2304` — `node.verified_at = ndata.get("verified_at", "")` — pulled from a JSON top-level key, not from metadata.

**3. Persistence keeps the two streams separate.**
- `reasons/storage.py:251–253` — `json.dumps(node.metadata)` goes into `metadata_json`; `node.verified_at` goes into its own `verified_at` column.
- `reasons/storage.py:427` — on load, `verified_at=verified_at or ""` reads from the dedicated column, never from `metadata_json`.
- `reasons/pg.py:36` — PostgreSQL schema stores `verified_at TIMESTAMPTZ` as its own column, and `metadata JSONB` separately (line 18).

**4. API reads never consult metadata.**
- `reasons/api.py:980` — `"verified_at": node.verified_at`
- `reasons/api.py:1937` — `"verified_at": n.verified_at`

Both emit the top-level field. Nothing in the observations shows an API response exposing `node.metadata["verified_at"]`.

### What this means in practice

- After `check_stale` stamps `node.metadata["verified_at"]`, the DB's `verified_at` column and every API response will still report the (usually empty) top-level value.
- The top-level field is only ever populated by `Network.add_node(verified_at=...)` or by importing a JSON doc that has a top-level `verified_at` key.
- The metadata value survives a round-trip **only inside the metadata JSON blob**, so downstream consumers reading the dedicated column will not see it.

### Caveat / what is missing

The docstring at `check_stale.py:320` says "Stores pinned_sha and verified_at in node metadata. **Also backfills** …". The observations do not include the body of that function, so a backfill step (possibly from older data *into* metadata) cannot be fully ruled out. To be certain, inspect the function containing line 320. Also worth scanning `api.py` around lines 2260–2304 for any code path that might sync metadata → top-level during import.

## Topics to Explore

- [file] `reasons/check_stale.py` — Full file, especially the function containing the line-320 docstring "Also backfills", to confirm no metadata→top-level copy exists
- [function] `reasons/check_stale.py:check_staleness` — Entry point that stamps metadata; confirm it never touches `node.verified_at`
- [file] `reasons/api.py` — Inspect lines 2260–2304 and surrounding import logic for any metadata→top-level sync during JSON ingest
- [function] `reasons/storage.py:load` — Confirm the DB load path at lines 410–430 populates `verified_at` only from the column
- [general] verified-at-dual-sourcing — Search the repo for the literal string `metadata["verified_at"]` reads (not writes) to prove the value is never consumed

## Beliefs

- `metadata-verified-at-not-synchronized-to-node-verified-at` — Writes to `node.metadata["verified_at"]` in `check_stale.py` have no corresponding assignment to `node.verified_at` in the observed code.
- `two-verified-at-paths-are-independent` — `metadata["verified_at"]` persists inside `metadata_json`/`metadata JSONB`, while `node.verified_at` persists in a dedicated `verified_at` column.
- `check-stale-writes-metadata-only` — All five `verified_at` writes in `check_stale.py` target `node.metadata`, never the top-level attribute.
- `storage-load-populates-top-level-from-column` — `Storage.load` (`storage.py:427`) sets `verified_at=` from the DB column, not from `metadata_json`.
- `api-output-uses-top-level-only` — API responses at `api.py:980` and `api.py:1937` emit `node.verified_at`, never `node.metadata["verified_at"]`.
