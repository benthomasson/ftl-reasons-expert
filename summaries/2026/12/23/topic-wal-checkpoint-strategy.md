---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Decide between (a) `PRAGMA wal_checkpoint(TRUNCATE)` before hashing, (b) `VACUUM INTO` snapshots, or (c) content-level hashes; each has different failure modes and neither `-wal` nor `-shm` can be treated as canonical on their own.

# The Decision: File-Level vs. Content-Level Integrity — and Where This Codebase Already Landed

## TL;DR

This codebase has **already made the decision — it's (c), content-level hashes** — and the probes prove it by absence:

- `pragma_and_checkpoint_usage`: **0 matches** for `wal_checkpoint|VACUUM|journal_mode|PRAGMA` anywhere.
- `wal_shm_file_references`: **0 matches** for `-wal|-shm|reasons\.db` — no code ever touches a sidecar file or even names the database file.
- All integrity logic flows through the content-hash API surface: `compute_text_hash`, `compute_merkle_hash`, `compute_content_hash`, `verify_all`, `backfill_hashes` (imported at `tests/test_merkle.py:6-12`).

Options (a) and (b) answer a *different question* ("have the file bytes changed?") than the one this app actually needs answered ("is the reasoning content consistent with its recorded hash chain?"). Below is why that's the right call, what the failure modes of each option are, and where the residual risks in (c) bite.

---

## What each option actually buys, and how it fails

### (a) `PRAGMA wal_checkpoint(TRUNCATE)` before hashing the main file

**What it does:** In WAL mode, committed transactions live in `-wal` until checkpointed; the main `.db` can lag. `TRUNCATE` forces WAL frames back into the main file and resets the WAL, making the main file self-contained *at that instant*.

**Failure modes:**
- **Silently best-effort.** The pragma returns a row with a `busy` flag rather than raising — if another connection is reading/writing, the checkpoint may not complete and nothing errors out. You must inspect the return value, which no code here does (0 PRAGMA matches).
- **TOCTOU.** The main file is canonical only for an instant. Any commit — including your own process's — between checkpoint and hash invalidates the result.
- **Byte churn on benign operations.** SQLite bumps the file change counter on every commit; page layout shifts under vacuum/defrag. File hashes trip on *routine maintenance*, generating false positives.
- **It mutates the thing being attested.** You alter the file to make it hashable, so the "canonical state" only ever exists momentarily.

### (b) `VACUUM INTO` snapshots

**What it does:** Produces a consistent, self-contained image (including committed WAL content) at a fresh path. This is the *correct* file-level mechanism — the main file, WAL included, is baked into one artifact.

**Failure modes:**
- **Attests the copy, not the live db.** Tampering after the snapshot is invisible; you've spawned a second artifact whose provenance you now must track.
- **TOCTOU gap** between snapshot creation and live writes.
- **Still physical-byte hashing** — the snapshot's hash cannot be compared against a hash of the live file, or across rebuilds of logically identical content.
- Operational constraints: target must not exist; full disk copy per snapshot.

### (c) Content-level hashes (what this codebase implements)

**What it does:** A three-layer hash algebra over the *logical* model:
1. `text_hash` — SHA-256 over node text (`tests/test_merkle.py:20-21` pins this exactly: `hashlib.sha256(b"Safety is established").hexdigest()`).
2. A merkle hash per node that incorporates its antecedents' merkle hashes.
3. `content_hash` per justification, covering the antecedents — so `test_content_hash_incorporates_antecedents` (`:34-57`) shows that mutating `p1` and **even repairing `p1`'s own `text_hash`** still flags `d1` as a `chain_mutation`.

**Failure modes:**
- **Self-referential storage.** The hashes live in the same database they attest. An attacker with write access who recomputes the *entire transitive chain* forges a clean `check_integrity` result. The tests demonstrate partial-version of this: `test_verify_chain_mutation` (`:117-137`) shows the layered defense working — repairing the innermost hash trips the outer justification hash — but nothing stops a full recompute.
- **`backfill_hashes` launders tampering.** `test_backfill_hashes` (`:141-167`) computes missing hashes *from current content*; run it after hash-stripping a tampered node and `check_integrity` reports zero mutations afterward.
- **Coverage bounded by the model.** Anything outside the node/justification graph (schema, metadata, other tables) is unattested. It also says nothing about physical corruption — that's `PRAGMA integrity_check`'s job, also unused.

---

## Why (c) is the right call here

The decisive property is **representation-independence**: `test_export_import_preserves_hashes` (`:170-189`) round-trips content through `api.export_network` → JSON → `api.import_json` into a *different physical file* (`test2.db`), and `check_integrity` passes on the target. Content hashes survive VACUUM, WAL checkpoints, page reordering, backup/restore — every operation that would churn a file hash. Options (a) and (b) would false-positive on exactly those operations.

The threat model also matches. The tests simulate "a raw DB edit or bug" (`:106-110`, via `api._with_network` write access) and stale-hash direct-SQL edits (`:123-131`, via `Storage.save`) — i.e., *accidental or partial* tampering, not a hostile cryptographer who recomputes everything. Content hashes are calibrated precisely to that threat.

## The `-wal`/`-shm` caveat — real, but currently moot

The warning that "neither `-wal` nor `-shm` is canonical on their own" is correct in general:

- **`-wal` alone** lacks the unchanged base pages; **main `.db` alone** misses recent commits. Neither single file is the database.
- **`-shm` is a category error** — it's the wal-index, an ephemeral coordination structure rebuilt on open and removed on clean close. It contains zero durable data and should never be hashed.

However, **this is latent, not live**: since no code issues any `PRAGMA` (0 matches), the databases run in SQLite's *default rollback-journal mode*, where `-wal`/`-shm` files don't exist at all (a transient `-journal` appears only mid-transaction). The caveat becomes operative the moment anyone enables WAL for concurrency — at which point the only sound file-level procedures are a completed TRUNCATE checkpoint on a quiesced system, a `VACUUM INTO` image, or reading under a held read transaction *through* SQLite rather than raw bytes.

## What the observations can't tell us (and one probe artifact)

- **`reasons/merkle.py` was never observed.** The probe hit `reasons_lib/merkle.py` — but `reasons_lib/storage.py` (lines 1–2) is a 3-line backwards-compatibility shim that does `from reasons.storage import *`, so `reasons_lib` is a legacy alias and the real implementation is at `reasons/merkle.py` (as the test imports at `:6` confirm). The hash algebra details — antecedent ordering, separators, salting, what exactly `compute_merkle_hash` covers — are **inferred from test behavior only**.
- **`reasons/storage.py` (the real one) is unobserved.** Connection setup, journal mode, and transaction boundaries are unknown; the "default journal mode" claim is an inference from the 0-match PRAGMA probe, not from reading connect code.
- **`hash_computation_sites` returning 0 matches is a probe-scope artifact** — `tests/test_merkle.py:2` imports `hashlib` and `:20` calls `hashlib.sha256()`. Don't conclude "no hashing exists"; conclude the probe didn't cover the right paths.
- **`tests/test_merkle.py` is truncated** at line ~199 of 246 — `test_cycle_safety` is cut off mid-setup, so cycle-handling in `verify_all` is unverified.
- **Docs have 0 matches** for `checkpoint|merkle|hash|wal` — the rationale for this decision is undocumented anywhere.

**Practical recommendation:** keep (c) as the primary mechanism. If tamper-*evidence* against full-chain recomputation ever becomes a requirement, the complement is a sealed `VACUUM INTO` snapshot whose hash is anchored *outside* the database — that's (b) used as an audit artifact, not as the integrity mechanism. Avoid (a) as a strategy on its own; it's a prerequisite step for file hashing, never sufficient by itself.

---

## Topics to Explore

- [file] `reasons/merkle.py` — The actual hash algebra: how `compute_merkle_hash` orders and combines antecedent hashes, whether there's domain separation or salting, and what `verify_all` actually iterates. The probe only found the `reasons_lib` shim, so this implementation is entirely unobserved.
- [file] `reasons/storage.py` — The real `Storage` class (`load`/`save`/`close` used in tests at `:47-52`): connection setup, journal mode, and whether WAL is ever in play. This determines whether the `-wal`/`-shm` caveat is live or hypothetical.
- [function] `reasons/api.py:check_integrity` — How `text_mutations`/`chain_mutations`/`missing_hashes` are assembled (presumably delegating to `verify_all`), and whether `backfill_hashes` is gated behind any authorization.
- [general] `external-trust-anchor` — Anchoring a merkle root (or a `VACUUM INTO` snapshot hash) outside the database to close the full-chain-recompute forgery gap that content hashes alone cannot catch.
- [general] `sqlite-snapshot-semantics` — The consistency guarantees and failure modes of the three snapshot mechanisms: `wal_checkpoint(TRUNCATE)` (best-effort, busy flag), `VACUUM INTO` (target-must-not-exist, includes committed WAL), and the backup API.

## Beliefs

- `integrity-checking-implements-content-level-hashing` — `api.check_integrity` verifies stored `text_hash`/`content_hash` against recomputed values, and the codebase contains no WAL checkpoint, VACUUM, or db-file hashing code (0 matches for `PRAGMA`-family and `-wal|-shm|reasons\.db` patterns).
- `no-code-sets-journal-mode` — No code issues any `PRAGMA` statement, so databases run in SQLite's default rollback-journal mode and `-wal`/`-shm` sidecar files are not currently produced.
- `content-hash-incorporates-antecedents` — A justification's `content_hash` covers its antecedent nodes' merkle hashes, so mutating an antecedent's text while repairing its own `text_hash` still produces a `chain_mutation` on the dependent node (`tests/test_merkle.py:117-137`).
- `export-import-preserves-hashes` — `text_hash` and `content_hash` survive `api.export_network` → JSON → `api.import_json` into a different physical database file, and `check_integrity` passes on the target (`tests/test_merkle.py:170-189`).
- `backfill-hashes-trusts-current-content` — `api.backfill_hashes` computes missing hashes from present content and post-backfill `check_integrity` reports zero mutations (`tests/test_merkle.py:160-167`), so running it on tampered, hash-stripped data makes the tamper undetectable.
