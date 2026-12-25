---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Test moving `reasons.db` relative to its source tree and observe `check_stale` / `verify` behavior; confirms the "db_dir-anchored" failure mode.

# Moving `reasons.db`: the "db_dir-anchored" failure mode

## What the test does

This test isolates a single contract: a node's `source` field may be a path **relative to the database file's own directory** — the "expert repo" layout where sources live next to the db (see the docstring fragment at `reasons/check_stale.py:154`: "…then db_dir (for expert repos where sources live next [to it]…)").

The scenario:

1. Build a source tree adjacent to the db: `entries/topic.md` in the same directory as the db file.
2. Record a node with `source="entries/topic.md"` and the matching sha256 in `source_hash`.
3. Run the check/verify pipeline → everything is fresh / verified.
4. Move **only the db file** (e.g., into a subdirectory); the sources stay put.
5. Re-run the same pipeline against the db's new location → every db-relative node reports `source_deleted`, and every db-relative quote fails verification.

Steps 3 and 5 differ in exactly one variable — the db's location — which is what "confirms" the anchoring as the cause.

## The anchoring chain

**1. The API layer derives `db_dir` from the db file, always.** Every entry point in `reasons/api.py` computes `db_dir = P(db_path).resolve().parent` before dispatching: lines 2786 (→ `_check` at 2801), 2852 (→ call at 2891), 2938 (→ `_hash` at 2947), 2966 (→ `_pin` at 2975), 2992 (→ `_update` at 3001). There is no user-facing "source root" parameter at this boundary — the anchor *is* the db's parent directory, canonicalized via `.resolve()`. Note that `_check` returns `(results, upgraded, sha_bumped)` (line 2801), matching the tuple unpacking `results, upgraded, *_ = check_stale(...)` used throughout `tests/test_check_stale.py`.

**2. `resolve_source_path` probes `db_dir` before named repos.** `reasons/check_stale.py:148` declares `db_dir: Path | None = None`; lines 165–166 perform the probe: `if db_dir: p = db_dir / source`. All five check-family call sites thread it through (lines 237, 383, 619, 678, 739). The test suite pins the precedence:

- `test_db_dir_takes_precedence` — a match under `db_dir` wins over a `repos` match.
- `test_falls_back_to_repo_when_not_in_db_dir` — `repos` is consulted only when `db_dir` lacks the file.
- `test_agent_repo_takes_precedence_over_split` — the agent's repo wins over named repos.

So the inferred order is: **agent repo → db_dir → named repos**, with no cwd fallback and no persisted source root anywhere in the captured code.

**3. `verify` anchors identically.** `reasons/verify.py:59–60`:

```python
db_dir = Path(db_path).parent if db_path else None
path = resolve_source_path(source, db_dir=db_dir)
```

`reasons/check_quotes.py` follows the same pattern (signature at 296, docstring at 308 — "db_dir: directory of the database, for sources relative to it" — and resolution attempts at 358/361). One subtle asymmetry: `verify.py` uses bare `Path(db_path).parent` while `api.py` uses `.resolve().parent`, so canonicalization differs for symlinked/relative db paths, but the anchoring semantics are the same.

## Expected observations

**Baseline** (db next to sources): the shape of `test_fresh_node_via_db_dir` — `results == []`.

**After the move**: `db_dir` is now the new parent; `db_dir / "entries/topic.md"` doesn't exist; no agent-repo or `repos` fallback applies; `resolve_source_path` returns `None`. `check_stale` then emits, per live hashed node, exactly the `test_reports_missing_source_files` shape:

```python
{"node_id": ..., "reason": "source_deleted",
 "old_hash": <recorded hash>, "new_hash": None, "source_path": None}
```

The relocation is **indistinguishable from actual deletion** — a false positive with no diagnostic hinting that the anchor moved. `verify` resolves the source to `None` at line 60 and fails the quote for the same reason.

**Immune populations**: nodes with repo-prefixed sources (`myrepo/source.md`) resolve via the `repos` mapping and don't care where the db lives (`test_fresh_node`); agent-imported nodes resolve via the agent repo first; nodes without `source_hash` or retracted nodes are skipped entirely (`test_skips_nodes_without_hash`, `test_skips_out_nodes`).

## Why this counts as a failure mode

The db file *looks* like a self-contained artifact, but its semantics depend on its filesystem location. Any workflow that relocates `reasons.db` — backups, syncing to another machine, reorganizing directories — silently invalidates staleness checks and verification for db-relative sources, and the diagnostics blame "deleted sources" rather than "wrong anchor." The test documents that the db's location is load-bearing metadata.

## Test-design constraints

- Per `tests/conftest.py` (session-start snapshot + session-finish diff of the repo root), the test must create and move the db entirely under pytest's `tmp_path` — never inside the checkout, or the session fails.
- Import from the `reasons` package: `reasons_lib/storage.py`, `reasons_lib/check_stale.py`, and `reasons_lib/verify.py` are one-line back-compat shims re-exporting `reasons.*`; the existing suite imports `from reasons.check_stale import check_stale, hash_file, hash_sources, resolve_source_path`.

## Gaps in the observations

- **No such test is visible.** Lines 0–300 of `tests/test_check_stale.py` contain no db-move test; lines 300–377 weren't returned, so one might exist there.
- **`reasons.db` is a zero-match literal.** The filename appears nowhere in code; the default must come from a CLI parser or docs not captured.
- **The full body of `resolve_source_path`** isn't shown — the probe order above is reconstructed from the docstring fragment plus precedence tests, not the implementation.
- **`verify.py`'s failure shape** when `path` is `None` (beyond line 60) is unknown.
- **The public API names** at `reasons/api.py:2786/2852/2938/2966/2992` aren't shown.
- **Storage semantics**: whether `net.repos` (set as `net.repos["code"] = str(agent_dir)` in tests) is persisted inside the db determines which fallbacks survive a move; `reasons/storage.py` itself wasn't read.

## Topics to Explore

- [function] `reasons/check_stale.py:resolve_source_path` — Read the full body to confirm the probe order (agent repo → db_dir → named repos) and verify there is no cwd or persisted-root fallback; this function is the entire mechanism behind the failure mode.
- [file] `reasons/api.py` — Trace the entry points at lines 2786–3001: where `db_path` originates, why `db_dir` is always derived rather than a parameter, and which wrapper maps to check/verify/hash/pin/update.
- [file] `reasons/verify.py` — What happens after line 60 when `resolve_source_path` returns `None` — the exact error/result shape for quotes whose sources can't be found.
- [file] `reasons/storage.py` — Whether `net.repos` and any absolute paths are serialized into the db; this decides which fallbacks survive moving the file (the shim `reasons_lib/storage.py` points here).
- [file] `tests/test_check_stale.py` — The unseen tail (lines 300–377) and the `TestHashSources` fixtures; the natural home for a move-the-db regression test alongside `test_reports_missing_source_files`.

## Beliefs

- `db-dir-maps-to-db-path-parent` — Every API entry point for check/verify/hash/pin/update derives `db_dir` as the resolved parent of the db file path (`reasons/api.py:2786, 2852, 2938, 2966, 2992`), so relative-source resolution is anchored to the db's location, never the current working directory.
- `db-dir-precedes-repos-in-resolution` — `resolve_source_path` probes `db_dir / source` (`reasons/check_stale.py:165–166`) before named repos and only falls back to repos when db_dir has no match.
- `db-move-causes-false-source-deleted` — Relocating the db away from its adjacent source tree makes every live, hashed, db-relative node report `reason == "source_deleted"` with `new_hash` and `source_path` both `None`, indistinguishable from real deletion.
- `verify-shares-db-dir-anchoring` — `reasons/verify.py:59–60` computes `db_dir` from `db_path` and resolves quote sources through it, so verification breaks for db-relative sources after the same move (using non-resolved `Path(db_path).parent`, unlike api.py's `.resolve().parent`).
- `reasons-db-filename-absent-from-code` — The literal `reasons.db` appears zero times in the codebase; the filename is an external convention, and only the parent-directory anchoring is load-bearing.
