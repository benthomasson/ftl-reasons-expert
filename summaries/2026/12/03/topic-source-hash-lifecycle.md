---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: How `source_hash` is written, upgraded (`check_stale(upgrade_hashes=True)`), and checked (integrity/Merkle verification), so you understand where `hash_sources` sits in the lifecycle.

# `source_hash` Lifecycle: Write → Upgrade → Check

## Two independent hash systems

Before tracing `source_hash`, it's worth separating the two integrity systems in this codebase:

| Layer | Field | Stored on | Purpose |
|---|---|---|---|
| **External content provenance** | `source_hash` | `nodes.source_hash`, `node_sources.source_hash` | "Does the source file still match what the belief was based on?" |
| **Internal chain integrity (Merkle)** | `text_hash`, `content_hash` | `nodes.text_hash`, `justifications.content_hash` | "Has the belief text, or any antecedent in its justification chain, been mutated?" |

`source_hash` is **not** part of the Merkle tree. Merkle verification lives in `reasons/merkle.py` and only touches `text_hash` / `content_hash`. The two systems are checked by different modules, mutated at different times, and answer different questions.

---

## 1. How `source_hash` is written

`Node.source_hash` defaults to `""` (`reasons/__init__.py:41`). It gets populated from four main sources:

### a) `hash_sources` — the explicit backfill/re-hash tool
`reasons/check_stale.py:160` `hash_sources(network, repos=None, force=False, db_dir=None)`:

- Iterates all nodes; **skips nodes without `source`** — but noticeably does **not** filter on `truth_value` (unlike `check_stale` and `pin_sources`).
- Skips nodes that already have a hash **unless `force=True`** (lines 182–183).
- Resolves the file via `resolve_source_path(...)`, then:
  ```python
  new_hash = hash_file(path)          # full 64-char SHA-256
  was_empty = not node.source_hash
  node.source_hash = new_hash
  ```
  (lines 191–192)
- Returns a list of `{node_id, source, hash, was_empty}` dicts — the `was_empty` flag distinguishes "filled a blank" from "overwrote an existing hash" under `force=True`.

### b) `pin_sources` — writes `source_hash` when pinning to a git commit
`reasons/check_stale.py` around line 320. Only for `truth_value == "IN"` nodes, only when no `pinned_sha` exists (unless `force=True`). After computing `sha = get_file_commit_sha(path)`:
```python
if not node.source_hash:
    node.source_hash = hash_file(path)   # line 352–353
```
So pinning a node also backfills the empty `source_hash` as a side effect.

### c) `pin_update` — bumps `source_hash` alongside `pinned_sha`
`reasons/check_stale.py` around line 400. When a node's `pinned_sha` is advanced to the current HEAD, the corresponding `source_hash` is re-computed (`node.source_hash = hash_file(path)`, usage list lines 416 and 465).

### d) Import paths and git-aware stale detection
- `reasons/import_agent.py:380–381` copies `claim["source_hash"]` from an agent's incoming data (with a comparison guard so it doesn't clobber an already-set hash).
- `reasons/import_beliefs.py:105` parses `"- Source hash: ..."` from markdown.
- `check_stale` itself also writes `source_hash` inside the `git_aware=True` `pinned_lines` branch: `node.source_hash = hash_file(path)` at line 120 prior to bumping `pinned_sha`.

### e) Persistence
`reasons/storage.py`:
- Schema column `nodes.source_hash` (and `node_sources.source_hash`) in `SCHEMA`.
- `save()` writes both — `nodes` at the node-row insert, and separately into `node_sources` for the per-source record.
- `_init_schema` migration (the `if "node_sources" not in pre_tables:` block) copies the existing `nodes.source_hash` into `node_sources.source_hash`, which is how older DBs get the new table populated.
- `load()` reads `nodes.source_hash` back into the `Node` object.

The primitive is `hash_file(path)` at `reasons/check_stale.py:16` — a straight full-file SHA-256 hex digest (64 chars).

---

## 2. How it's upgraded: `check_stale(upgrade_hashes=True)`

`check_stale` (`reasons/check_stale.py:62`) is the drift detector. For each `IN` node with both `source` and `source_hash`:

```python
current_hash = hash_file(path)
if current_hash != node.source_hash:
    if len(node.source_hash) == 16 and current_hash.startswith(node.source_hash):
        if upgrade_hashes:
            node.source_hash = current_hash       # line 130
            upgraded += 1
            continue
        # else surface as stale with reason="truncated_hash"
    # else surface as stale with reason="content_changed"
```

The **`upgrade_hashes` flag targets a specific legacy state**: older versions stored a 16-char prefix of the full SHA-256. If the stored prefix still matches the current full hash, `upgrade_hashes=True` promotes it in place to the full 64-char hash and counts it as `upgraded` rather than reporting the node as stale. Without the flag, the same node is still *reported* as stale (`reason="truncated_hash"`) — the detector is conservative by default.

Important contract in the docstring: `check_stale` **mutates nodes in memory but does not save**. The caller must persist. The wrapper `reasons/api.py:2752` `check_stale(...)` sets `needs_write = upgrade_hashes or git_aware` (line 2779) precisely so the API layer triggers a save when mutations are possible. The pg-dispatch wrapper `reasons/pg.py:855` forwards `upgrade_hashes` (line 900), and the CLI hook is `reasons/cli.py:1136` (`args.upgrade_hashes`).

`check_stale` returns `(stale_results, upgraded, sha_bumped)`. `sha_bumped` counts git-aware cases where `pinned_sha` was re-pinned to the file's current commit; those paths also refresh `source_hash`.

---

## 3. How it's checked

There are **three** things called "checking" in this codebase — only one of them involves `source_hash`:

### a) Content provenance — `check_stale`
This is the hash check that touches `source_hash`. It compares the stored hash against a freshly computed `hash_file(path)` and classifies drift into `content_changed`, `truncated_hash`, or `source_deleted` (`resolve_source_path` returned `None`). This is a **whole-file** check; the optional `git_aware=True` path uses `pinned_sha` and `pinned_lines` to short-circuit the hash when git history shows no touching commit or no touching diff hunks (via `file_changed_since` / `file_lines_changed_since`), falling back to content hashing otherwise.

### b) Merkle / chain integrity — `reasons/merkle.py`
Completely separate from `source_hash`. `verify_node` (line ~68) recomputes `sha256(node.text)` and compares to `node.text_hash`. `verify_justification` (line ~85) recomputes the Merkle root incorporating the node's text hash and the recursive Merkle hashes of all antecedents (`_fresh_content_hash` → `_fresh_merkle_hash`) and compares to the stored `justification.content_hash`. `verify_all` (line ~105) walks everything. `backfill_hashes` (line ~124) fills missing `text_hash` / `content_hash` values. **None of these functions read or write `source_hash`** — the columns are disjoint.

### c) Semantic verification — `reasons/verify.py`
A third, orthogonal layer: `verify_beliefs` calls an LLM to check whether the belief text is supported by the source document's *content*. It resolves the source path via `resolve_source_path` (`read_source`, line ~47) but never looks at `source_hash` — LLM verdicts are semantic, not hash-based.

So "integrity/Merkle verification" and "source_hash checking" are different checks that share no code path.

---

## 4. Where `hash_sources` sits in the lifecycle

`hash_sources` is the **explicit backfill / re-baseline tool**, not an automatic step:

```
           ┌─ import_agent / import_beliefs ──┐
new node ──┤                                  ├──► source_hash set (or "")
           └─ pin_sources / pin_update ──────┘
                     │
                     ▼
           ┌─ hash_sources(force=False) ──┐  ← fill blanks
           │                              │
           └─ hash_sources(force=True) ───┘  ← re-baseline after expected change
                     │
                     ▼
   ┌─ check_stale() ──────────────────┐
   │  detects: content_changed        │
   │           truncated_hash         │
   │           source_deleted         │
   └──────────────────────────────────┘
                     │
                     ▼
   ┌─ check_stale(upgrade_hashes=True) ┐  ← promote 16-char legacy → 64-char
   │  or check_stale(git_aware=True)   │  ← git short-circuit + pinned_sha bump
   └───────────────────────────────────┘
                     │
                     ▼
             storage.save(network)  ← persists to nodes + node_sources
```

In short:

1. **Created** by import or pinning; often left blank when the source isn't available at creation time.
2. **Backfilled** by `hash_sources` (or incidentally by `pin_sources`), which is the canonical "make sure every source has a hash" pass.
3. **Refreshed** by `check_stale(upgrade_hashes=True)` (in-place promotion of legacy 16-char hashes) or by the git-aware pin-bump path.
4. **Checked** by `check_stale` (content drift) and, separately, by `merkle.py` (internal text/chain drift) and `verify.py` (LLM semantic check).
5. **Persisted** by `storage.save` into both `nodes.source_hash` and `node_sources.source_hash`.

`hash_sources` is therefore upstream of drift detection — it establishes the baseline that `check_stale` will later compare against. It's also the tool you run *after* confirming a source change is expected (`force=True`), so subsequent `check_stale` calls don't keep flagging the node.

---

## Topics to Explore

- [function] `reasons/check_stale.py:resolve_source_path` — The shared path resolver used by `hash_sources`, `check_stale`, `pin_sources`, and `verify.read_source`; the agent → db_dir → repos → `~/git/` fallback chain determines which file `hash_file` actually hashes.
- [file] `reasons/pg.py` — The PG-dispatch wrapper `check_stale` that forwards `upgrade_hashes` / `git_aware` and decides when the mutated network is persisted, since `check_stale` itself does not save.
- [file] `reasons/storage.py` — Full `save`/`load` round-trip and the `_init_schema` migration that backfills `node_sources` from legacy `nodes.source_hash`; the duplicate `source_hash` storage (two tables) is a subtle invariant.
- [general] `truncated-hash-migration` — Why legacy nodes have 16-char hashes, why `upgrade_hashes` is opt-in instead of automatic, and what `reason="truncated_hash"` means for a user running `check_stale` without the flag.
- [function] `reasons/check_stale.py:file_lines_changed_since` — The `git_aware=True` short-circuit that can skip `hash_file`; understanding when it falls back to hashing is required to reason about when `source_hash` actually gets recomputed inside `check_stale`.

## Beliefs

- `source-hash-is-not-part-of-merkle-verification` — `source_hash` is a whole-file SHA-256 of the external source, disjoint from `text_hash` and `content_hash`; `merkle.py` never reads or writes it.
- `hash-sources-does-not-filter-on-truth-value` — `hash_sources` skips only nodes without `source` and (unless `force=True`) nodes with an existing hash, while `check_stale` and `pin_sources` additionally filter on `truth_value == "IN"`.
- `upgrade-hashes-enables-in-place-truncation-promotion` — `check_stale(upgrade_hashes=True)` promotes a 16-char stored hash to the current 64-char hash only when the stored value is a prefix of it, otherwise the node is still reported as `truncated_hash`.
- `check-stale-mutates-without-persisting` — `check_stale` in `reasons/check_stale.py` mutates `node.source_hash` / `node.metadata["pinned_sha"]` in memory but never saves; `api.check_stale` sets `needs_write = upgrade_hashes or git_aware` so the caller persists.
- `pin-sources-backfills-source-hash` — `pin_sources` writes `source_hash = hash_file(path)` whenever an `IN` node being pinned has no existing source hash, coupling git pinning to content-hash backfill.
