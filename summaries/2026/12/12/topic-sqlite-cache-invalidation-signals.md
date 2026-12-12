---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Compare `PRAGMA data_version`, WAL metadata, `st_mtime_ns`, file size/inode, and content fingerprints for cache invalidation.

## Comparison for cache invalidation

The observations show that this codebase currently uses **content fingerprints** for some logical caches, but does **not** use `PRAGMA data_version`, filesystem stat fields, or WAL metadata for cache invalidation.

Key evidence:

- `PRAGMA data_version`: **0 matches**.
- `st_mtime_ns`, `st_ino`, `st_size`: **0 matches**.
- WAL usage: only real WAL setup is `PRAGMA journal_mode=WAL` at `reasons/storage.py:154` and `reasons/api.py:5994`. There is no observed `wal_checkpoint` or WAL metadata read. Many grep hits for `wal` are false positives such as `_walk` in `reasons/network.py:248`.
- Fingerprints: present in `reasons/merkle.py:14`, `reasons/merkle.py:32-49`, `reasons/merkle.py:59-67`, and used as cache keys in `reasons/cluster.py:58`, `reasons/cluster.py:67`, `reasons/cluster.py:73`.

| Mechanism | What it detects | Cost | Strengths | Weaknesses | Use in this repo |
|---|---|---:|---|---|---|
| `PRAGMA data_version` | SQLite database changes made by **other connections** | Very low | Cheap, WAL-aware, avoids relying on main DB file mtime | Connection-local; same-connection writes do not change it; SQLite-only; whole-DB granularity | Not used at all |
| WAL metadata | WAL activity/checkpoint state, sidecar size/frames | Low to medium | Useful for storage health and understanding uncheckpointed writes | Not a logical content version; checkpoint can reset/truncate WAL; can be racy as a cache token | WAL is enabled at `reasons/storage.py:154` and `reasons/api.py:5994`, but metadata is not read |
| `st_mtime_ns` | File modification time | Very low | Cheap high-resolution timestamp | Can change without content change; can miss changes if timestamp granularity/clock issues; main DB may not change while WAL has new writes | Not used |
| File size / inode | Length and file identity | Very low | Inode catches replacement/rename; size catches truncate/append | In-place same-size updates invisible; SQLite WAL main file may be stale; need to stat sidecars too | Not used |
| Content fingerprints | Logical content identity | O(content) | Strong semantic correctness; can key caches by exact content; works across files/DBs | Expensive; must canonicalize inputs; truncated hashes can collide | Used for Merkle content hashes and cluster embedding cache keys |

### Practical interpretation

For a SQLite database in WAL mode, as enabled at `reasons/storage.py:154` and `reasons/api.py:5994`, `PRAGMA data_version` is usually the best DB-level invalidation signal. It is cheap and is designed to detect commits from other connections. However, writes made through the same connection do not change that connection’s `data_version`, so the application must still update or invalidate its own cache after local writes.

Filesystem stat fields are weaker here. In WAL mode, recent writes may live in the `-wal` file and not yet be reflected in the main database file’s `st_mtime_ns`, `st_size`, or inode. If stat-based invalidation were used, it would need to inspect the main DB plus `-wal`/`-shm` sidecars, and even then it would be heuristic.

WAL metadata is more about checkpoint/storage management than logical cache validity. A growing WAL file does not necessarily mean the logical database changed in a new way; a checkpoint can reset or truncate WAL state. It is not a replacement for `PRAGMA data_version` or content fingerprints.

Content fingerprints are used in this repo for application-level correctness and caching:

- `reasons/merkle.py:14` computes `sha256(text)` for node text.
- `reasons/merkle.py:32-49` computes content hashes that incorporate justification antecedents.
- `reasons/merkle.py:59-67` defines `compute_content_hash(node, justification, net)`, so a change in the justification graph changes the resulting content hash.
- `reasons/merkle.py:89-99` recomputes and compares `j.content_hash`, which acts as a validation/refresh mechanism.
- `reasons/cluster.py:58-73` uses `(nid, sha256(text)[:16])` as an embedding cache key. If the text changes, the key changes and the cache misses. There is no observed explicit invalidation; old entries remain in `self._cache` at `reasons/cluster.py:41`.

So the codebase’s existing fingerprint strategy is **content-addressed and semantic**, while the missing mechanisms are **database/file-level change detectors**. The observations do not show a Storage-level cache invalidation layer. The tests in `tests/test_storage.py` show `save()`/`load()` round trips and `test_save_overwrites`, but not cache invalidation behavior.

## Topics to Explore

- [file] `reasons/storage.py` — Confirm how `Storage` owns connections, when WAL is enabled, and whether `save`/`load` use transactions or any in-memory cache.
- [function] `reasons/storage.py:Storage.save` — Determine whether writes are full-state overwrites and whether same-connection writes are tracked for cache purposes.
- [file] `reasons/merkle.py` — Understand how `compute_content_hash`, `_fresh_content_hash`, and verification at `reasons/merkle.py:89-99` detect stale stored hashes.
- [function] `reasons/cluster.py:ClusterCache.embed` — Inspect the `(nid, sha256(text)[:16])` embedding cache key and whether any eviction or invalidation exists.
- [general] `sqlite-wal-cache-invalidation` — Evaluate `PRAGMA data_version` versus main-DB/`-wal`/`-shm` stat checks for long-lived SQLite connections.

## Beliefs

- `storage-enables-wal-journal-mode` — `reasons/storage.py:154` and `reasons/api.py:5994` execute `PRAGMA journal_mode=WAL`.
- `data-version-is-not-used` — No `PRAGMA data_version` usage appears in the observations.
- `filesystem-stat-fields-are-not-used` — No `st_mtime_ns`, `st_ino`, or `st_size` usage appears in the observations.
- `merkle-content-hash-implements-graph-sensitive-fingerprint` — `reasons/merkle.py:59-67` computes content hashes from node text hashes plus sorted antecedent hashes.
- `cluster-embedding-cache-requires-content-hash` — `reasons/cluster.py:58-73` keys cached embeddings by `(nid, sha256(text)[:16])`.
