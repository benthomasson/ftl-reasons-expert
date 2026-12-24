---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Grep for `hash_file(...)`/`_file_hash(...)`/`read_bytes()` targeting `reasons.db` specifically, to see whether any snapshot/build/staleness path is actually hashing the database bytes.

## Short answer

**No.** Nothing in the observed code hashes the bytes of `reasons.db`. Every hash in the staleness/build/integrity machinery is computed over either (a) a node's *source file* on disk, or (b) node *text in memory*. The only code in the entire repo that touches `reasons.db` at the byte level is a test — `tests/test_check_quotes.py:424` and `:427` — and it does a raw byte-equality comparison, not a hash.

## Where the hashes actually go

**`hash_file` (`reasons/check_stale.py:23`)** is `hashlib.sha256(path.read_bytes()).hexdigest()` — it *can* hash any file — but every call site feeds it a **source path**, never the database:

- `check_stale.py:125` — `node.source_hash = hash_file(path)` inside `store_source_hashes`, which stores the hash of the file a node was *sourced from*.
- `check_stale.py:286` and `:340` — `current_hash = hash_file(path)` in `check_stale`, where `path` comes from `resolve_source_path(node.source, ...)`, resolving strings like `repo-name/path/to/file.md` to the filesystem.
- `pg.py:834` and `:897` — two functions that import `hash_file` **and** `resolve_source_path` together (lines 801, 858), so these are almost certainly single-node staleness rechecks over source files. The actual `path` binding isn't in the observations, so this is inferred from the co-import — see gaps below.

All four production `read_bytes()` sites are in `check_stale.py` (lines 25, 59, 71, 100 — inside `hash_file`, `count_lines`, `hash_lines`, `locate_pinned_lines`) and all operate on the resolved source path.

**`_file_hash` (`reasons/build_wiki.py:423`, called at `:515`)** is the one hash site whose target we cannot verify from these observations — the file body wasn't returned. But the build tests read/write markdown artifacts (`tests/test_build_wiki.py:985, 1004, 1130`), which suggests it digests build inputs/outputs, not the DB.

**`merkle.py`** never does file I/O at all. `compute_text_hash` SHA-256s `node.text` strings, and `compute_content_hash` builds Merkle roots over in-memory justification chains. These hashes are stored *inside* the DB — they fingerprint the network's logical content, not the DB file.

## The three zero-match greps — treat with care

The observation set contains three greps that returned zero matches, and **two of them are provably wrong**, which tells you their scope differs from the productive greps (or they failed):

- `reasons\.db` → 0 matches, yet `tests/test_check_quotes.py:424` literally contains `"reasons.db"`.
- `hashlib|sha256|blake2|md5` → 0 matches, yet `check_stale.py:25` and all of `merkle.py` visibly use `hashlib.sha256`.

The third, `snapshot|backup|iterdump` → 0 matches, is *consistent* with everything visible: there is no `Connection.backup`, no `iterdump`, no snapshot machinery anywhere in the observed code. So for the "snapshot path" part of your question: **it doesn't exist**. There's no snapshot path that could be hashing the DB, because there's no snapshot path at all.

## The one DB-byte touchpoint

`tests/test_check_quotes.py:424–427`:

```python
before = (workdir / "reasons.db").read_bytes()
...
assert (workdir / "reasons.db").read_bytes() == before
```

This is the closest thing to a "DB snapshot" in the codebase — a test-local byte snapshot asserting that some check operation is read-only. It's an idempotence assertion, not an integrity mechanism, and it covers only whatever operation that test wraps.

## What this means architecturally

Integrity here is **logical, not physical**:

- *Node level*: stored `source_hash` vs. current SHA-256 of the external source file (the staleness contract stated in `check_stale.py`'s docstring).
- *Network level*: Merkle text/content hashes stored in the DB and recomputed from in-memory text by `verify_all`.
- *File level*: **nothing**. `reasons.db` has no fingerprint. Corruption, rollback, or tampering that keeps text and stored hashes consistent is invisible to every check in this code.

One edge case worth knowing: `resolve_source_path`'s `db_dir` branch (its docstring says sources "live next to reasons.db") resolves `db_dir / source`. A node whose `source` string was literally `reasons.db` would get its bytes hashed — but as *that node's source data*, not as database integrity. Data-dependent, not by design.

## What's missing from the observations

1. **`reasons/build_wiki.py` body** — the implementation of `_file_hash` (line 423) and the context at line 515; we can't confirm what it digests or even that it uses SHA-256.
2. **`reasons/pg.py` lines ~795–900** — the `path` bindings feeding `hash_file` at lines 834 and 897.
3. **Where the DB filename is defined in production** — since no production literal `reasons.db` appears, the path is constructed somewhere not surfaced (CLI default, constant, `sqlite3.connect` site). Exhaustive DB-touchpoint analysis requires finding it.
4. **What operation `tests/test_check_quotes.py:424–427` wraps** — only the assertion lines were returned.

## Topics to Explore

- [file] `reasons/build_wiki.py` — `_file_hash` (line 423) and its call site (line 515) are the only hash-producing sites not visible in these observations; read them to confirm the build path digests markdown/source files rather than `reasons.db`.
- [file] `reasons/pg.py` — Lines 801–897 contain two function-local imports of `hash_file`/`resolve_source_path` and two hash computations; confirm the hashed `path` is always a resolved node source, never the database.
- [function] `reasons/check_stale.py:resolve_source_path` — The `db_dir` fallback branch means a node citing `reasons.db` as its source would trigger DB-byte hashing as node data; understand the resolution precedence (agent repo → db_dir → repos dict → ~/git).
- [general] `db-path-construction` — The literal `reasons.db` appears in no production file per these greps; find where the DB path is defined (CLI default, constant, `sqlite3.connect` sites) to enumerate every code path that opens the database.
- [general] `db-file-integrity-gap` — Nothing fingerprints `reasons.db`; evaluate whether the logical Merkle/source-hash model is intended to replace file-level integrity, and which failure modes (rollback, on-disk tampering) it leaves undetected.

## Beliefs

- `no-production-path-hashes-reasons-db` — No code under `reasons/` reads or hashes the bytes of `reasons.db`; the only byte-level access in the repo is the raw `read_bytes()` comparison in `tests/test_check_quotes.py:424-427`.
- `hash-file-sites-hash-node-source-files` — Every `hash_file` call site (`reasons/check_stale.py:125,286,340`; `reasons/pg.py:834,897`) digests a filesystem path produced by `resolve_source_path` for a node's `source` field, never the database file.
- `merkle-hashing-has-no-file-io` — `reasons/merkle.py` computes SHA-256 over in-memory `node.text` and justification chains only; it never reads files, so DB file bytes never enter Merkle verification.
- `no-db-snapshot-machinery-exists` — No code matches `snapshot|backup|iterdump`, so the codebase has no database snapshot/backup path at all; consequently no snapshot path can be hashing the DB.
- `resolve-source-path-can-target-reasons-db` — The `db_dir` branch of `resolve_source_path` would resolve a node whose `source` is literally `reasons.db` to the database file itself, causing staleness checks to hash the DB as node data.
