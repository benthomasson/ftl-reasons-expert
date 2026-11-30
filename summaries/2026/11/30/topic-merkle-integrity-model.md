---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: How `text_hash`, `content_hash`, and `source_hash` chain together; critical before discussion of `check_integrity` tamper detection.

# How `text_hash`, `content_hash`, and `source_hash` chain together

The three hashes serve **two independent jobs**, and this distinction is essential before reading `check_integrity`:

| Hash | Scope | Owns which class? | Chained? |
|---|---|---|---|
| `text_hash` | One node's own text | `Node` (`reasons/__init__.py:42`) | Yes — feeds into `content_hash` |
| `content_hash` | One justification (node text + antecedents) | `Justification` (`reasons/__init__.py:23`) | Yes — recurses via antecedent Merkle hashes |
| `source_hash` | One external file the node cites | `Node` (`reasons/__init__.py:41`) and `node_sources` | **No** — orthogonal to the Merkle chain |

The first two form a Merkle tree used for internal tamper detection; the third is an external-world drift signal used by `check_stale`.

## 1. `text_hash` — per-node integrity

Defined in `Node` at `reasons/__init__.py:42`, set at node creation (asserted in `tests/test_merkle.py:test_text_hash_set_on_creation`), and computed by `compute_text_hash` in `reasons/merkle.py` as `sha256(text.encode("utf-8")).hexdigest()`.

`verify_node` (`reasons/merkle.py`) recomputes this from the *current* `node.text` and compares to the stored `node.text_hash`. A mismatch produces a `"text_mutation"` finding.

Persisted in `storage.py` at column `nodes.text_hash` (see the `SCHEMA` in `reasons/storage.py`, top of file) and loaded/saved in `Storage.save`/`Storage.load`.

## 2. `content_hash` — Merkle root per justification

Defined on `Justification` at `reasons/__init__.py:23`. Its formula, from `_fresh_content_hash` in `reasons/merkle.py`:

```
content_hash = SHA256( node_text_hash
                       + "|"
                       + "|".join(sorted(antecedent_merkle_hashes)) )
```

The key detail: each `antecedent_merkle_hash` is **not** the antecedent's `text_hash` — it is the antecedent's *node Merkle hash*, computed by `_fresh_merkle_hash`:

```
# leaf / axiom (no justifications, or no supporting_justification):
antecedent_merkle_hash = antecedent.text_hash

# derived node (has a supporting_justification):
antecedent_merkle_hash = SHA256( antecedent.text_hash
                                 + "|"
                                 + content_hash_of_supporting_justification )
```

So a justification's `content_hash` transitively binds the node's own text **and** the full sub-tree below every antecedent. This is exactly why `test_merkle_transitive` (in `tests/test_merkle.py`) mutates `c`'s text and asserts both `b`'s **and** `a`'s `content_hash` go stale.

Two subtleties worth flagging:

- **Only `supporting_justification` feeds the parent's identity.** `_fresh_merkle_hash` checks `node.supporting_justification is None`. Other justifications still get their own `content_hash` and are checked individually by `verify_justification`, but they don't shape the node's Merkle hash when *it* becomes an antecedent. `test_multiple_justifications_each_hashed` exercises this.
- **"Fresh" means stored hashes are ignored.** Both `_fresh_merkle_hash` and `_fresh_content_hash` recompute from `node.text`; they never read `node.text_hash` or `j.content_hash`. This is what makes transitive detection work even if a lower-level hash was updated.

### Cycle safety

`_fresh_merkle_hash` maintains a `visiting` set; a back-edge returns `compute_text_hash("")`. `verify_all` guards against infinite ancestor loops — demonstrated by `test_cycle_safety`.

## 3. `source_hash` — orthogonal external-drift signal

`source_hash` lives on `Node` (`reasons/__init__.py:41`) and on `node_sources` (see `SCHEMA` in `reasons/storage.py`). It is **never an input to any Merkle computation** — search the `reasons/merkle.py` module and you'll find no reference to `source_hash`.

Instead, `check_stale.py` owns its lifecycle:

- `check_stale.py:89` — bails out if the node has no `source` or no `source_hash`.
- `check_stale.py:120, 192, 353, 416, 465` — assigns `node.source_hash = hash_file(path)` after recomputing the source file's SHA-256.
- `check_stale.py:127–130` — compares current file hash to stored `source_hash`, with a legacy-16-char prefix fallback for older databases.
- `import_agent.py:380–381` — overwrites `source_hash` when importing a claim whose hash differs.

Consequence: `check_integrity`'s Merkle findings are **entirely independent** of `source_stale` findings. A source file changing does not produce a `chain_mutation`; it produces a stale-source entry in `check_stale`. Conversely, tampering with a node's text does not change `source_hash`.

## 4. How the chain turns into two finding types

`verify_node` (`reasons/merkle.py`) → `text_mutation` when `sha256(node.text) != node.text_hash`.
`verify_justification` (`reasons/merkle.py`) → `chain_mutation` when `compute_content_hash(node, j, net, cache) != j.content_hash`.

The most important test is `test_verify_chain_mutation` in `tests/test_merkle.py`: an attacker edits `p1`'s text **and** updates `p1.text_hash` to match. `verify_node` is happy (no `text_mutation`), but `d1`'s stored `content_hash` was computed over the old `p1` Merkle hash, so recomputing from the current `p1` text yields a different value → `chain_mutation` on `d1`. This is the entire point of the recursion.

`verify_all` (`reasons/merkle.py`) walks every node and every justification, sharing a `cache` so the recursive Merkle walks don't recompute across the whole network. It returns `{"findings": [...], "missing_hashes": N}`. Nodes/justifications with empty hashes are counted as *missing* (see the early `return None` guards in `verify_node` / `verify_justification`) rather than as mismatches — the recovery path is `backfill_hashes`.

`check_integrity` at `reasons/api.py:2803` is the public wrapper; tests show its return shape exposes `text_mutations`, `chain_mutations`, and `missing_hashes` (see `tests/test_merkle.py:test_verify_clean`), and likely folds in the `check_stale` result as well.

## What the observations do *not* show

- The body of `check_integrity` (`reasons/api.py:2803`) is not included, so how it partitions `verify_all`'s combined `findings` list into `text_mutations` vs `chain_mutations` vs `source_stale` is inferred from tests.
- The write path where `text_hash` / `content_hash` are first populated on `add_node` / `add_justification` is not shown, though tests assert they are set at creation.
- Whether `content_hash` is ever computed for non-supporting justifications using the parent's own text (the formula implies yes — `_fresh_content_hash` receives `text_hash` for *any* justification passed to it).

## Topics to Explore

- [function] `reasons/api.py:check_integrity` — The orchestrator that merges Merkle findings with `check_stale` results; the surface you'll reason about next.
- [function] `reasons/merkle.py:verify_all` — The loop that produces `findings` and `missing_hashes`; note both `verify_node` and `verify_justification` return `None` when a stored hash is empty, which is why erasing hashes evades detection until `backfill_hashes` runs.
- [file] `reasons/check_stale.py` — Full `source_hash` lifecycle and the legacy 16-char prefix branch at lines 127–130.
- [function] `reasons/merkle.py:backfill_hashes` — The recovery path; it recomputes from current state and would quietly "repair" an attacker-erased hash, so it belongs in any tamper-threat-model discussion.
- [general] `hash-tamper-threat-model` — Hashes are unsigned (no MAC/signature), so `check_integrity` detects accidental drift and lazy tampering, not an adversary with write access who recomputes both `text_hash` and every ancestor `content_hash`.

## Beliefs

- `content-hash-incorporates-text-hash-and-antecedents` — `_fresh_content_hash` computes `SHA256(node.text_hash + "|" + "|".join(sorted(antecedent_merkle_hashes)))`, so a node's own text is bound into its justifications.
- `merkle-recomputation-ignores-stored-hashes` — `_fresh_merkle_hash` and `_fresh_content_hash` always recompute from `node.text`; they never read stored `text_hash` or `content_hash`, which is what enables transitive detection.
- `source-hash-is-orthogonal-to-merkle-chain` — `source_hash` is maintained solely by `check_stale.py` (e.g., lines 120, 192, 353, 416, 465) and is not referenced anywhere in `reasons/merkle.py`.
- `chain-mutation-detected-after-text-hash-updated` — `verify_justification` flags a `chain_mutation` on a parent even when the child's `text_hash` has been updated to match the tampered text (`tests/test_merkle.py:test_verify_chain_mutation`).
- `supporting-justification-selects-antecedent-chain` — Only the `supporting_justification` contributes to a node's Merkle hash when that node is used as an antecedent; other justifications are verified independently via their own `content_hash`.
