---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Hashes are unsigned (no MAC/signature), so `check_integrity` detects accidental drift and lazy tampering, not an adversary with write access who recomputes both `text_hash` and every ancestor `content_hash`.

## What `check_integrity` is actually comparing

`check_integrity` is defined at `reasons/api.py:2898`. Its body isn't in the observations, but the verification primitives it must wrap live in `reasons/merkle.py`:

- `verify_all` (`reasons/merkle.py:109-128`) iterates every node/justification and calls the two checkers.
- `verify_node` (`reasons/merkle.py:69-86`) recomputes `compute_text_hash(node.text)` (line 77) and compares it to `node.text_hash` (line 78).
- `verify_justification` (`reasons/merkle.py:88-107`) recomputes `compute_content_hash(node, j, net, cache)` (line 98) and compares it to `j.content_hash` (line 99).

The recompute path is `_fresh_merkle_hash` / `_fresh_content_hash` (`reasons/merkle.py:16-49`), and it deliberately ignores the stored hashes — the docstring says "from current text (never uses stored hashes)" and the body re-derives everything from `node.text` and `justification.antecedents`. So `check_integrity` is fundamentally a **consistency check between two copies of the same state**: the current text vs. a digested snapshot of it.

## Why "unsigned" collapses the threat model

`compute_text_hash` (`reasons/merkle.py:12-14`) is:

```python
hashlib.sha256(text.encode("utf-8")).hexdigest()
```

and `_fresh_content_hash` (`reasons/merkle.py:41-49`) is also plain SHA-256 over `text_hash + "|" + sorted(ant_hashes)`. There is **no key, no HMAC, no signature, and no external anchor**. Nothing binds the digest to a party who is authorized to produce it.

The "expected" values live in the same database as the text they cover:

- `node.text_hash` field — `reasons/__init__.py:42`
- `justification.content_hash` field — `reasons/__init__.py:23`
- `content_hash TEXT DEFAULT ''` column — `reasons/storage.py:50`
- `text_hash` column is persisted alongside it (visible in the same table definitions)

An attacker with write access to `db_path` can `UPDATE nodes SET text = ...` **and** `UPDATE nodes SET text_hash = ...` **and** `UPDATE justifications SET content_hash = ...` in the same transaction. The code even ships a helper that does this for them: `backfill_hashes` (`reasons/merkle.py:130-147`) recomputes and writes `node.text_hash` and `j.content_hash` for anything missing. `reasons/network.py:129-134` and `reasons/network.py:513-518` invoke the same idea automatically on load. So the "recompute and write the hashes" step is already a first-class operation.

### Concrete attack

1. Pick any node and rewrite `node.text`.
2. Recompute `node.text_hash = compute_text_hash(node.text)`.
3. Because `_fresh_merkle_hash` (line 31-35) folds the justification's content hash into the node's merkle hash, and `_fresh_content_hash` (line 46-49) folds antecedent merkle hashes into each parent's content hash, every ancestor that transitively cites this node must also have its `j.content_hash` refreshed. The attacker can just call `compute_content_hash` (line 59) for each such justification — or import `backfill_hashes` after nulling the values.
4. Run `check_integrity`. `verify_node` matches (line 78), `verify_justification` matches (line 99), `verify_all` returns `{"findings": [], "missing_hashes": 0}` (line 128).

This is exactly the property the observation calls out: with write access and knowledge of the algorithm, the "tampered" tree is indistinguishable from a clean one.

## What it does catch

- **Accidental drift** — migrations, buggy mutation paths, partial writes, filesystem corruption where `text` changes but the stored digest does not. `verify_node` emits a `text_mutation` finding (`reasons/merkle.py:79-85`).
- **Lazy tampering** — the common case where someone edits `text` in SQLite without realizing hashes exist. `verify_justification` emits `chain_mutation` (`reasons/merkle.py:100-106`).
- **Tampering that misses descendants** — because `_fresh_merkle_hash` (line 31-35) mixes ancestor merkle hashes into the parent's hash, editing a deep antecedent and only updating its own `text_hash` is still caught, since the ancestor's stored `content_hash` no longer matches the freshly recomputed one. This is the "Merkle" part doing real work — from `reasons/merkle.py:1-6`.

## Where the boundary actually is

The invariant is roughly:

> `check_integrity` catches any divergence between current text and the stored digests, *provided the writer did not have the knowledge or capability to recompute the stored digests.*

To close the gap you need one of:

- A keyed construction — HMAC-SHA256 with a key not stored alongside `db_path`, so `compute_text_hash`/`_fresh_content_hash` can't be re-run by anyone with just DB access.
- An anchored Merkle root — sign the root (or commit it to git / a transparency log) with an asymmetric key so the DB can't supply its own expected value.

Neither is present in `reasons/merkle.py`; every hash there is plain `hashlib.sha256` with no secret.

## Gaps in the observations

- The body of `reasons/api.py:2898` (`check_integrity`) is not in the gathered data. The above assumes it delegates to `merkle.verify_all`; worth confirming line-by-line.
- `find_integrity_tests` returned 0 matches, so there is no CI coverage exercising `check_integrity` today — the semantics are inferred from the module, not from tests.
- `check_integrity` returning a `dict` (per the signature) is assumed to be the `verify_all` shape at `reasons/merkle.py:128`; the exact keys are unverified.

## Topics to Explore

- [file] `reasons/api.py` — Read the body of `check_integrity` around line 2898 to confirm it delegates to `merkle.verify_all` and what it returns.
- [function] `reasons/merkle.py:backfill_hashes` — This is the "recompute and store" primitive an attacker would use (and which the network calls on load); it's the clearest demonstration of the unsigned-hash weakness.
- [function] `reasons/merkle.py:_fresh_merkle_hash` — Traces how ancestor hashes fold into descendants, which is the property that makes lazy tampering detectable but recompute-all tampering not.
- [file] `reasons/network.py` — Look at lines 129-134 and 513-518 to see when backfilling happens implicitly during load/save.
- [general] `hash-trust-boundary` — Consider adding HMAC or signed-root anchoring outside `db_path` so `check_integrity` distinguishes "operator" from "writer".

## Beliefs

- `hashes-are-unkeyed-sha256` — `compute_text_hash` (`reasons/merkle.py:12`) and `_fresh_content_hash` (`reasons/merkle.py:41-49`) use `hashlib.sha256` with no HMAC, signature, or external anchor.
- `stored-hashes-live-in-same-db-as-text` — `node.text_hash` and `j.content_hash` are persisted in the same SQLite DB (`reasons/storage.py:50` for `content_hash`, plus the node table) as the text they cover, so they are not an external anchor.
- `backfill-hashes-enables-recompute-tampering` — `backfill_hashes` (`reasons/merkle.py:130-147`) recomputes and stores missing hashes, which is exactly the operation needed to make a tampered tree verify clean.
- `merkle-hash-folds-antecedents` — `_fresh_merkle_hash` (`reasons/merkle.py:31-35`) mixes the justification's content hash into the node hash, so descendant digests depend on ancestor text; this is what makes "edit ancestor, forget descendants" detectable.
- `check-integrity-detects-mutation-findings` — `verify_node` (`reasons/merkle.py:79-85`) emits `type: "text_mutation"` and `verify_justification` (`reasons/merkle.py:100-106`) emits `type: "chain_mutation"` when recomputed values diverge from stored ones.
