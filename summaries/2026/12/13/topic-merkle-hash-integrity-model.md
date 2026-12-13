---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: How the text/chain hash store enables mutation detection and why a backfill is a necessary migration step.

# Text/Chain Hash Store: Mutation Detection & Backfill Migration

## 1. What is stored

Two hashes are persisted per record:

| Where | Column | Computed by | Meaning |
|---|---|---|---|
| `nodes` | `text_hash` | `reasons/merkle.py:12` `compute_text_hash` | SHA-256 of the node's `text` |
| `justifications` | `content_hash` | `reasons/merkle.py:59` `compute_content_hash` | Merkle root over the node's text hash **and** the recursive Merkle hashes of each antecedent |

The column definitions live in the `SCHEMA` string of `reasons/storage.py` (`text_hash TEXT DEFAULT ''` on `nodes`; `content_hash TEXT DEFAULT ''` on `justifications`). `Storage.save()` writes them from the in-memory `Node`/`Justification`, and `Storage.load()` reads them back, passing `text_hash` and `content_hash` into the constructed objects.

The chain is a Merkle tree: `_fresh_content_hash` (`reasons/merkle.py:41`) hashes `text_hash + "|" + sorted(antecedent_hashes)`. Because antecedent hashes are themselves recursive, modifying any node anywhere in a proof chain changes every downstream `content_hash` — that is why the module docstring says "Any text mutation anywhere in the chain causes a hash mismatch."

## 2. How mutation detection works

The critical design decision is that verification **never trusts the stored hashes as input** — `_fresh_merkle_hash` explicitly recomputes from current text (docstring: *"never uses stored hashes"*). This gives two independent checks:

**a) Local tampering → `text_mutation`**
`verify_node` (`reasons/merkle.py:70`) recomputes `sha256(node.text)` and compares it to `node.text_hash`. If someone edits the text in SQLite directly, they only change `text`, not `text_hash`, so the check fires:
```python
current = compute_text_hash(node.text)
if current != node.text_hash:
    return {"type": "text_mutation", ...}
```

**b) Chain tampering → `chain_mutation`**
An attacker who is clever enough to also update `text_hash` cannot silently retro-fit every justification that cites the node. `verify_justification` (`reasons/merkle.py:87`) recomputes `compute_content_hash(node, j, net)` from current text (including all antecedents) and compares to the stored `content_hash`. That mismatch yields `{"type": "chain_mutation", ...}`.

`tests/test_merkle.py` demonstrates both paths:
- `test_verify_text_mutation` — mutates text in-memory, asserts exactly one `text_mutation`.
- `test_verify_chain_mutation` — updates text *and* recomputes `text_hash`, asserts `text_mutations == 0` but `chain_mutations == 1` on the dependent node `d1`.
- `test_content_hash_incorporates_antecedents` and `test_merkle_transitive` — verify the effect cascades: mutating `c` in an `a → b → c` chain flags both `b` and `a`, because both `b` and `a` cite ancestors whose Merkle hash shifted.

`verify_all` (`reasons/merkle.py:111`) walks every node and justification and returns `{"findings": [...], "missing_hashes": int}`, which is surfaced by `api.check_integrity` (`reasons/api.py:2898`) as `{text_mutations, chain_mutations, missing_hashes}`. The CLI's `check_integrity` output tells the user to run `reasons backfill-hashes` when `missing_hashes > 0` (`reasons/cli.py:1266`).

## 3. Why backfill is a necessary migration step

The hash columns are *newer than the data*. `Storage._init_schema` (`reasons/storage.py`) applies them as additive migrations:

```python
if "text_hash" not in cols:
    self.conn.execute("ALTER TABLE nodes ADD COLUMN text_hash TEXT DEFAULT ''")
...
if "content_hash" not in j_cols:
    self.conn.execute("ALTER TABLE justifications ADD COLUMN content_hash TEXT DEFAULT ''")
```

Existing rows therefore receive `''`. That default is intentionally treated as "unknown" rather than "wrong":

- `verify_node` returns `None` when `if not node.text_hash:` (`reasons/merkle.py:75`).
- `verify_justification` returns `None` when `if not j.content_hash:` (`reasons/merkle.py:95`).
- `verify_all` counts these into `missing_hashes` instead of reporting a mutation.

The result is that **the integrity system is silently disabled for legacy rows**. You cannot distinguish "data is clean" from "data was never hashed"—both report zero findings, differing only by `missing_hashes`.

**Why `_init_schema` doesn't just compute them inline:** the IDs of antecedents are needed to compute `content_hash`, and the foreign-key / ordering guarantees come from the in-memory `Network` graph. Recomputing hashes row-by-row in SQL would require the full graph. The clean migration point is *after* `Storage.load()` reconstructs the network, which is what `reasons/merkle.py:130 backfill_hashes` does — it walks the loaded network and only fills empty slots:

```python
if not node.text_hash:
    node.text_hash = compute_text_hash(node.text)
...
if not j.content_hash:
    j.content_hash = compute_content_hash(node, j, net, cache)
```

`api.backfill_hashes` (`reasons/api.py:2915`) wraps this in `_with_network(..., write=True)`, so the result is a normal `Storage.save()` — atomic and idempotent.

**The property that makes it safe:** because the function only writes when the slot is empty, running it twice is a no-op the second time. That's exactly the shape of a migration step: legacy DBs run it once after upgrading; new DBs already have hashes set on creation (`test_text_hash_set_on_creation`, `test_content_hash_set_on_creation`) so `nodes_updated == 0`.

`tests/test_merkle.py:142 test_backfill_hashes` exercises this exact flow: strip all hashes → `check_integrity` reports `missing_hashes >= 2` → `backfill_hashes` reports `nodes_updated == 2`, `justifications_updated == 1` → subsequent `check_integrity` reports zero findings and zero missing hashes.

**Security consequence.** Without the backfill, an attacker who edits a legacy row's `text` cannot be caught, because `verify_node` short-circuits on an empty `text_hash`. The backfill is therefore not just a schema nicety — it is the step that turns detection on for pre-existing data.

## 4. A subtler gap to be aware of

`verify_node` treats a blank hash as "nothing to check." A tamperer with write access to fresh data could blank a hash to hide a mutation, and `check_integrity` would report `missing_hashes` rather than a `text_mutation`. `backfill_hashes` would then silently re-seal the tampered text. The system detects accidental corruption and naive tampering well, but is *not* a defense against an attacker who can also blank hashes—the observations do not show any signature/append-only mechanism that would close that. That is worth confirming in the codebase.

---

## Topics to Explore

- [function] `reasons/merkle.py:backfill_hashes` — Understand the idempotency guarantee (`if not node.text_hash`) and the shared `cache` used across the whole network in a single pass.
- [function] `reasons/api.py:check_integrity` — See how `verify_all`'s `findings` list is partitioned into `text_mutations` vs `chain_mutations` and how `missing_hashes` is surfaced.
- [function] `reasons/storage.py:_init_schema` — Trace every `ALTER TABLE ... ADD COLUMN` migration; note that none of them populate `text_hash`/`content_hash`, which is precisely why a separate backfill step is required.
- [file] `tests/test_merkle.py` — `test_verify_chain_mutation` and `test_merkle_transitive` are the sharpest demonstrations of the transitive property of the Merkle root.
- [file] `reasons/cli.py` — Look at `cmd_backfill_hashes` (line 1277) and the registration at line 4423 to see the operational entry point users actually call during an upgrade.

## Beliefs

- `merkle-verification-ignores-stored-hashes` — `_fresh_merkle_hash` and `_fresh_content_hash` recompute from current text only; the stored `text_hash`/`content_hash` are used solely for comparison, which is what makes any tampering detectable.
- `empty-hash-disables-verification` — Both `verify_node` and `verify_justification` return `None` when the stored hash is `''`, so unhashed rows produce no findings and are only counted in `missing_hashes`.
- `backfill-is-required-because-schema-migration-adds-empty-columns` — `Storage._init_schema` adds `text_hash` and `content_hash` with `DEFAULT ''` but never populates them; `backfill_hashes` is the separate step that closes the gap.
- `backfill-hashes-is-idempotent` — `backfill_hashes` only writes when a hash slot is empty, so re-running on already-backfilled data yields zero updates and cannot mask existing findings.
- `content-hash-covers-transitive-antecedents` — `content_hash` incorporates sorted recursive antecedent Merkle hashes, so a mutation deep in an `a → b → c` chain flags every node that cites a changed descendant.
