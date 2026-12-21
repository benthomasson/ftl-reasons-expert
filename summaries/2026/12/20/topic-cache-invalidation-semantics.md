---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Explore mtime checks, external file modifications, path normalization, and concurrency/race behavior.

# Mtime checks, external file modifications, path normalization, and concurrency/race behavior

## 1. The mtime-keyed Network cache (`reasons/api.py`)

The system keeps a module-level cache, `_network_cache`, mapping `db_path → (mtime, Network)` (docstring at `reasons/api.py:119`). The protocol, reconstructed from the matched lines, looks like this:

```python
try:
    mtime = os.path.getmtime(db_path)          # api.py:127
except OSError:                                # inferred — line 128
    mtime = None                               # api.py:129

if cached and mtime is not None and cached[0] == mtime and not write:   # api.py:131
    # serve the cached Network (read-only path)
    ...
# after a load or save:
mtime = os.path.getmtime(db_path)              # api.py:163
_network_cache[db_path] = (mtime, self.network)  # api.py:164
```

Four properties fall out of the hit condition at line 131:

1. **Read-only calls hit the cache only if the file's mtime is unchanged.** Every call re-stats the db, so external rewrites (by a CLI invocation, an editor, or another process such as the MCP server) invalidate the cache on the *next* call.
2. **A missing/unreadable db file forces a cache miss.** When `getmtime` raises, `mtime` becomes `None` and the `mtime is not None` guard fails — the Network is always rebuilt.
3. **Write calls always bypass the cache** (`not write`). A write reloads from disk first, so it won't clobber external changes made since the cached copy was built.
4. **After load/save, the entry is refreshed** with a fresh stat (lines 163–164), so the next read-only call hits.

Note that the cache stores the *live* `self.network` object, not a copy — every caller using the same `db_path` spelling shares one mutable graph.

The test suite pins this behavior down: `tests/test_network_cache.py:83` ("If the db file is modified externally, mtime changes and cache is bypassed") captures the cached mtime at line 89, modifies the db, and asserts `_network_cache[db][0] != cached_mtime` at line 99.

## 2. External file modifications: two detection layers (plus a third for the graph)

**Layer 1 — the db file, via mtime.** Cheap (a `stat` per call), suitable for per-call cache invalidation of a file you fully load. Weaknesses: mtime granularity (coarse on some filesystems — two writes within one timestamp tick look identical) and it says nothing about *source* files referenced by nodes.

**Layer 2 — source files, via SHA-256 (`reasons/check_stale.py`).** Each node may carry a `source` path and `source_hash`. `check_stale` re-resolves the path and re-hashes the file, reporting:

- `content_changed` — new hash ≠ stored `old_hash` (see `test_stale_node`)
- `source_deleted` — file unresolvable/missing; `new_hash` and `source_path` are `None` (`test_reports_missing_source_files`)

It skips retracted nodes (`test_skips_out_nodes`) and nodes with no stored hash (`test_skips_nodes_without_hash`). Content hashing is immune to mtime games: an identical-content rewrite isn't flagged, and a content change is caught even if mtime is preserved. The cost is O(file size) per node, which is fine for an explicit audit command but not for per-call cache checks — hence the two-layer split.

**Layer 3 — the graph itself, via Merkle hashes (`reasons/merkle.py`).** `compute_text_hash` (sha256 of node text, lines 13–14) and `compute_content_hash` (a Merkle root over the text hash and antecedent hashes, lines 32–67) provide tamper-detection *within* the network. Integrity checks (lines 71–104) compare stored `j.content_hash` against recomputed values. Note `reasons/network.py:133-134` and `513-514` lazily back-fill missing hashes (`if not j.content_hash: j.content_hash = ...`) — meaning even nominally read-only paths can mutate the shared cached Network, which matters for thread safety (§4).

## 3. Path normalization: mostly content normalization, not path normalization

The grep for `normpath|realpath|abspath|normalize|resolve\(` is dominated by a red herring: `_normalize_markdown`, `_normalize_json`, `_normalize_nogoods_markdown`, `_normalize_nogoods_json` in `reasons/import_agent.py` (lines 95–179) normalize *imported belief content* into canonical claim dicts — nothing to do with filesystem paths. Similarly, `derive.py:595` normalizes node IDs (`.lower().replace(":", "-")`), and `export_card.py:107` normalizes titles — both string munging, not path canonicalization.

The only genuine path canonicalization found is in `reasons/import_agent.py:271` and `:344`:

```python
network.repos[agent_name] = str(Path(source_path).resolve().parent)
```

which stores an absolute repo root per agent — this is what `resolve_source_path` later consumes.

Critically, **no `abspath`/`normpath`/`realpath` is applied to `db_path` before it keys `_network_cache`**. `"db.json"`, `"./db.json"`, and the absolute path are three separate cache entries for one file. The per-call mtime check still catches external writes for each spelling, but you can have multiple live Network objects for one file, doubling memory and widening the write-race window (§4).

`resolve_source_path` (in `reasons/check_stale.py`; the `reasons_lib/check_stale.py` file is just a re-export shim) implements a resolution precedence, confirmed by the tests:

1. Empty source → `None` (`test_resolve_empty_source`)
2. Relative to `db_dir` — **takes precedence over repos** (`test_db_dir_takes_precedence`)
3. The agent's own repo — **takes precedence over split repos** (`test_agent_repo_takes_precedence_over_split`)
4. Named repo mapping (`repos["myrepo"]/rest`) as fallback (`test_falls_back_to_repo_when_not_in_db_dir`)
5. Nonexistent file → `None` (`test_resolve_missing_file`), which `check_stale` reports as `source_deleted`

## 4. Concurrency and race behavior

**The only real lock in the codebase is `reasons/llm.py:57`**: `_cost_lock = threading.Lock()`, held at lines 71, 83, 89, 105, and 323 to guard shared cost-tracking state. Nothing guards `_network_cache` or db writes. (The lock/atomic grep returned ~500 matches, but they're overwhelmingly false positives: "trace" substring hits throughout `network.py`/`mcp_server.py`, and `str.replace` calls like `derive.py:595` and `propose_update.py:256`. No `tempfile`, atomic-rename, or file-locking pattern appears — though with that much noise, a targeted search is warranted, see §5.)

Known race windows in the current design:

| Race | Window | Consequence |
|---|---|---|
| Stat-vs-read TOCTOU | Writer modifies db between `getmtime` (line 127/163) and the load/save | Cached `(mtime, network)` can pair an old Network with a new mtime; subsequent reads hit stale content until the next external write |
| Concurrent writers | Two write calls both reload at T0, both save | Last-writer-wins; one set of changes is silently lost (no lock, no mtime compare-and-swap at save) |
| mtime granularity | Two writes land in the same filesystem timestamp tick | Cache miss not triggered; stale Network served |
| Unlocked shared Network | Threads race on the cached object, including lazy hash back-fills (`network.py:133-134, 513-514`) that mutate during reads | Unsynchronized mutation of shared state |
| Path-spelling fragmentation | Same db accessed via different path strings | Multiple live Networks for one file; wider writer race |

What *does* protect you: the per-call mtime re-stat catches cross-process external modification on reads (this is clearly the design intent, per the test at `test_network_cache.py:83`); writes bypass the cache and reload first; and `check_stale`'s hashing catches content drift in source files regardless of mtime. The MCP server (`mcp_server.py:245` calls `api.trace_assumptions(..., db_path=_get_db())`) implies a long-lived process sharing the db with CLI invocations — exactly the deployment the mtime check handles for reads, and exactly where write races would bite.

## 5. Gaps in the observations

- **`reasons/storage.py` was never read** — only the 3-line `reasons_lib/storage.py` shim. The actual serialization/write path (in-place vs. atomic rename, error handling) is *the* missing piece for the concurrency story.
- **`reasons/check_stale.py` implementation** — only its tests were observed; the exact `OSError` handling around hashing is inferred.
- **The full cache function in `api.py`** — we have the key lines (119–164) but not the complete control flow, including whether `db_path` is coerced to `str` before keying.
- The lock/atomicity grep is too noisy to conclusively rule out atomic writes elsewhere; a targeted pattern (`fcntl|flock|portalocker|os.replace|NamedTemporaryFile`) is needed.

## Topics to Explore

- [file] `reasons/storage.py` — The real persistence module behind the `reasons_lib/storage.py` shim; its write path determines whether db updates are atomic or whether mtime races can produce torn reads.
- [function] `reasons/check_stale.py:resolve_source_path` — Implements the db_dir → agent-repo → named-repos resolution precedence; reading it confirms the ordering the tests imply and its error handling.
- [file] `reasons/api.py` — The full cache protocol around lines 119–164, including what write calls do on cache miss and exactly how `db_path` values become cache keys.
- [file] `reasons/llm.py` — Home of `_cost_lock` (line 57), the only synchronization primitive in the codebase; useful contrast for how shared mutable state is handled when everything else is lock-free.
- [general] `multi-process-db-access` — Whether the MCP server and CLI commands run concurrently against the same db file; the mtime check is the only cross-process invalidation mechanism observed, and write races are unprotected.

## Beliefs

- `network-cache-hit-requires-mtime-match-and-read-only-call` — In `reasons/api.py`, a cached Network is reused only when `os.path.getmtime(db_path)` succeeds, equals the cached mtime, and the call is not a write; after each load/save the entry is refreshed with a fresh mtime (lines 131, 163–164).
- `check-stale-detects-external-changes-via-sha256` — `check_stale` flags a node as stale by re-hashing its resolved source file with SHA-256 and comparing to the stored `source_hash`, reporting `content_changed` or `source_deleted`, while skipping retracted nodes and nodes without a stored hash.
- `resolve-source-path-prefers-db-dir-over-repos` — `resolve_source_path` resolves source references against the db directory first, then the agent's own repo, then named repos, returning `None` for empty sources or nonexistent files.
- `network-cache-keyed-by-unnormalized-db-path` — `_network_cache` is keyed by the `db_path` string exactly as passed (no `abspath`/`normpath`/`realpath` is applied to db paths in the observed code), so different spellings of the same file create separate cache entries and separate Network objects.
- `llm-cost-lock-is-the-only-synchronization` — The only synchronization primitive observed in the codebase is `_cost_lock` (`threading.Lock`, `reasons/llm.py:57`) guarding cost-tracking state; neither `_network_cache` nor db file writes are lock-protected or written atomically.
