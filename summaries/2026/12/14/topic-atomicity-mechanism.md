---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Identify the real same-commit guarantee (git commit, transaction file, manifest hash) before deciding whether hash-matching is even a candidate substitute

# Identifying the "same-commit" guarantee before blessing hash-matching

The observations do **not** show a single, repo-wide same-commit guarantee. There are five distinct mechanisms that could be mistaken for one, and each has a different scope. Before hash-matching (manifest sha256 or Merkle hash) can be argued as a substitute, you have to know which of these it would actually replace.

## What actually guarantees "sameness"

### 1. Per-source git SHA pinning (narrowest scope)
`api.py:2957` and `check_stale.py:597` expose `pin IN nodes to their current git commit SHA`. That value lands in `node_sources.pinned_sha` / `pinned_lines` (schema visible in `storage.py`, `node_sources` table). The CLI at `cli.py:3899` (`pin-sources`) and `cli.py:3876` (`Use git commit SHA for faster staleness detection`) drive it.

Scope: **one source reference per node**. This is not a snapshot of the repo the database was built from — you can have 500 IN nodes each pinned to a different commit.

### 2. Build-wiki manifest (output-level, not input-level)
`build_wiki.py:363` defines `.build-wiki-manifest`; `_read_manifest` (370) and `_write_manifest` (393, docstring at 394: *"Replace the manifest atomically with {file name: set of sha256}"*) write a **per-output-file sha256 map**. The comment at line 470 says *"The manifest is written before any page"* — this is a crash-recovery / idempotence manifest for `wiki/` output.

Scope: **files in the build output directory**. It does not record a git SHA, and it does not describe the database or the reasons network.

### 3. SQLite write-transaction + proposal snapshot (the closest thing to a "transaction file")
`storage.py:save` wraps the whole rewrite in `with self.conn:` under `PRAGMA journal_mode=WAL`. Separately, `api.py:6445` (`apply_proposal`) is documented as *"Apply a pending proposal atomically after re-validation"*: it loads `snapshot_json` from the proposal row (6475–6476), then before committing it checks drift at `6532-6538`:

- `truth_value` mismatch → `"Truth value drifted: was ..."`
- `text_hash` mismatch → treated the same way.

Scope: **the specific node the proposal targets**, for the duration of one apply. That is a genuine "same-state" check — but it's keyed off the proposal's own snapshot, not a repo commit. There is no `propagation_log` entry that associates the apply with a git SHA (`storage.py` schema: `propagation_log` has `timestamp, action, target, value` only).

### 4. Merkle hashes (integrity of the belief graph, not of the repo)
`merkle.py:compute_text_hash` / `compute_content_hash` / `verify_all` (118–127) recompute from **current** text (`_fresh_merkle_hash` never trusts stored hashes — docstring on line 21). These detect *text mutation inside the reason network*; they say nothing about source code, files on disk, or git state.

### 5. Metadata (what's actually stored about the environment)
`metadata.py:build_meta` (34–47) writes `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`. `storage.py` `network_meta` stores the same four keys (`schema_version`, `project_name`, `created_at`, `updated_at`). **No `commit_sha` field exists in either.**

## So what is the "real" guarantee?

Roughly: **"the DB mutation is atomic and each proposal re-verifies its own node snapshot before it commits."** Nothing in the codebase guarantees that *the reasons network as a whole* was produced from a single git commit. The closest artifacts are:

| Mechanism | Location | Guarantees | Does NOT guarantee |
|---|---|---|---|
| `node_sources.pinned_sha` | `storage.py` schema; set from `api.py:2957`, `check_stale.py:597` | One source ref matches a commit | The DB was built from that commit |
| `.build-wiki-manifest` | `build_wiki.py:393-409` | Output `wiki/*.md` matches last successful build | Anything about the network, the DB, or the git tree |
| `with self.conn:` in `save()` | `storage.py:save` | WAL-atomic rewrite | Which input tree produced the data |
| `apply_proposal` snapshot re-check | `api.py:6475-6538` | The targeted node hasn't drifted since the proposal | Anything else hasn't drifted |
| Merkle `text_hash`/`content_hash` | `merkle.py:118` | Justification chain is internally consistent | It was written in the same commit as the source |

## Why hash-matching is *not yet* a candidate substitute

To substitute hash-matching for a same-commit guarantee, a hash would need to be computed over **the exact input tree** (source files + config + schema version) at commit time, stored alongside the DB, and re-verified at load time. Neither available hash does this:

- **Manifest hash** is derived from *output* pages (`build_wiki.py:394`) — the input tree that produced them is not part of the digest, so a page could be produced from a dirty tree and still match its manifest entry.
- **Merkle hash** is derived from *node text and antecedent ids* (`merkle.py:14, 33, 41-49`) — it verifies belief-graph integrity, not that sources were read from one commit.
- **`pinned_sha`** is per-source and unconnected to the network's `network_meta` (`storage.py`).

There is a legitimate "same-state" candidate here — `apply_proposal`'s `snapshot_json` re-check (`api.py:6532-6538`) — but it is local to a single node and is only meaningful inside the proposal/apply lifecycle. Generalising it to a same-commit guarantee would require a **repo-wide** snapshot, which is missing.

## What is missing from the observations

- No `git rev-parse HEAD` / git plumbing invocation anywhere in the grep results.
- No `commit_sha` / `git_sha` column or `network_meta` key in `storage.py` or `metadata.py`.
- Full bodies of `_read_manifest` / `_write_manifest` (`build_wiki.py:370, 393`) and `_write_manifest` order relative to page writes are only partially shown; the manifest is described as "written before any page" (line 470) but the exact failure-mode semantics at line 926 (`test_interruption_at_the_final_manifest_leaves_pages_recorded`) deserve a read.
- No visible "transaction file" (the SQLite WAL is a transaction *log*, not a commit manifest) and no per-build file that binds DB state to a git SHA.
- `save()` (storage.py, around line 200) clears and rewrites every table inside one transaction — but nothing records *which input tree* preceded or produced that rewrite.

## Topics to Explore

- [function] `reasons/api.py:apply_proposal` — The only place a "same-state since snapshot" check is actually enforced (`snapshot_json` at 6475–6476, drift at 6532–6538); the pattern to generalise if you want a repo-wide same-commit check.
- [function] `reasons/storage.py:save` — The single write-transaction boundary; confirms nothing outside `network_meta` (which lacks a commit field) marks the input tree.
- [function] `reasons/build_wiki.py:_write_manifest` — Shows exactly which files are hashed and the "manifest written before any page" ordering (build_wiki.py:470); check whether order is the actual guarantee or just a crash-recovery heuristic.
- [file] `reasons/metadata.py` — `build_meta` is the single place new "environment" fields (schema_version, generator, timestamps) are defined; the natural insertion point for a `commit_sha` if you want to build a substitute.
- [general] `repo-wide-commit-recording` — Search for `git rev-parse`, `HEAD`, or `subprocess` calls that might already capture a repo SHA outside the grepped files; none appear in the observations.

## Beliefs

- `proposal-apply-requires-snapshot-revalidation` — `apply_proposal` refuses to commit when `truth_value` or `text_hash` differs from `snapshot_json` (api.py:6532–6538).
- `manifest-hash-does-not-cover-git-commit` — `.build-wiki-manifest` stores per-output-file sha256 (build_wiki.py:394–409) with no git SHA key, so it cannot stand in for a same-commit check.
- `git-sha-pinning-is-per-source-not-per-database` — `pinned_sha` lives on `node_sources` (storage.py schema) and is populated by `pin-sources` (cli.py:3899), not by a build or save path.
- `network-meta-lacks-commit-field` — `network_meta` and `build_meta` carry only `schema_version`, `project_name`, `created_at`, `updated_at` (storage.py; metadata.py:34–47); no `commit_sha` is recorded.
- `merkle-hash-is-a-justification-integrity-check` — `verify_all` (merkle.py:118–127) recomputes text/content hashes from current text and never compares them to a repository commit.
