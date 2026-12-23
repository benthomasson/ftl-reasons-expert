---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Consider adding HMAC or signed-root anchoring outside `db_path` so `check_integrity` distinguishes "operator" from "writer".

## What the suggestion means

`check_integrity` (defined at `reasons/api.py:2898`) takes exactly one input:

```python
def check_integrity(db_path: str = DEFAULT_DB) -> dict:
```

Everything it can verify, it verifies from inside the file you hand it. The suggestion points out the consequence: if the integrity anchor — the Merkle root the data is checked against — also lives inside that database file, then anyone with write access to the DB (the **writer**) can tamper with the data *and* rewrite the root to match, and the check still passes.

The proposal is to move the anchor **outside** the database file — an HMAC tag computed with a key the writer doesn't hold, or a root signed with a private key the writer doesn't hold. Then `check_integrity` can attribute a matching anchor to a principal: someone who possessed the key (the **operator**, making an authorized change) versus someone who changed data without being able to re-anchor (a writer tampering).

## Where the code stands today

- **The signature is db-only.** `reasons/api.py:2898` — no key, no anchor path, no signature parameter. The trust basis of the check is the file at `db_path` (defaulting to `DEFAULT_DB`, i.e., typically the live database — the same trust domain as the writing process).
- **There is no crypto in the repo.** The search for `hmac|HMAC|sign|signature` returns zero matches. Whatever `check_integrity` does today, it does without cryptographic anchoring — pure self-attestation.
- **The roles don't exist as concepts.** Searches for "operator" and "writer" return zero matches; the distinction the suggestion asks for has no representation in code.
- **The CLI surface matches.** `check-integrity` dispatches to `cmd_check_integrity` (`reasons/cli.py:1249`, registered at `reasons/cli.py:4422`), which forwards only `args.db` (`reasons/cli.py:1251`).
- **The tests pin the call shape.** Eleven of the fifteen references to `check_integrity` are in `tests/test_merkle.py` (lines 56–226), all as `api.check_integrity(db_path=str(db))`. Line 188 checks a *second* database (`db2`) — a copy/verification scenario that external anchoring directly strengthens: verifying a copy against an anchor its writer never controlled.

Two disambiguations from the observations:

1. The `db_path` "definitions" the symbol search found are all pytest fixtures (`tests/test_storage.py:14`, `tests/test_api.py:11`, etc.) — per-test temp databases. The `db_path` in the suggestion is the *parameter* at `reasons/api.py:2898`, not those fixtures.
2. The attempted read of `reasons_lib/merkle.py` failed, and `reasons_lib/storage.py` is a three-line shim whose only content is `from reasons.storage import *`. So `reasons_lib` is a re-export facade over the real `reasons/` package, and the actual Merkle implementation lives somewhere under `reasons/` that these observations didn't capture.

## Why the current design can't tell operator from writer

A Merkle root only detects tampering if the root itself is trustworthy. If the root is persisted inside the same SQLite file as the data:

- The **operator** edits records (migration, redaction, compaction), recomputes the root, stores the new root → check passes.
- The **writer** tampers with records, recomputes the root, stores the new root → check *also* passes.

Both leave the database in an identical state: contents hash to the stored root. The file is its own witness. That's fine for catching *corruption* (bit rot, torn writes) and useless against *forgery* by anyone who can write the file.

Honest caveat: the observations don't include the body of `check_integrity`, so I can't confirm where the root is stored today. But given the single `db_path` parameter and zero signing primitives anywhere in the repo, there is no mechanism by which the function *could* attribute a change to a principal — that conclusion holds regardless of implementation details.

## What anchoring "outside `db_path`" looks like

Two flavors, same principle — put the trust anchor where the writer can't reach:

**HMAC anchoring.** On each anchored write, compute `tag = HMAC(K, root)` where `K` lives outside the DB (env var, operator-owned keyfile with restrictive permissions, a KMS). Persist the tag outside `db_path`. Verification recomputes the root from the data, recomputes the tag, and compares. A writer without `K` can change data but can't produce a matching tag; the operator, holding `K`, re-tags after authorized changes.

**Signed-root anchoring.** The operator signs the root with a private key (Ed25519, say) and pins the signed root outside `db_path` — a WORM file, an append-only log, an external attestation service. Verification needs only the public key, so untrusted parties can verify and you get attribution. HMAC is simpler and faster, but every verifier must hold the secret; signatures trade machinery for public verifiability and non-repudiation.

A sketch of the additive shape:

```python
def check_integrity(
    db_path: str = DEFAULT_DB,
    anchor_path: str | None = None,   # anchor lives OUTSIDE the db file
    public_key: str | None = None,    # or a key reference, depending on scheme
) -> dict:
    root = recompute_root(db_path)
    if anchor_path is None:
        return {"root": root, "verdict": "unsigned", ...}
    if verify_anchor(anchor_path, root, public_key):
        return {"root": root, "verdict": "operator", ...}   # a key-holder moved the anchor
    return {"root": root, "verdict": "writer-tamper", ...}  # data changed without the key
```

Two nuances that matter more than the crypto choice:

1. **Key placement is what creates the operator/writer boundary.** The rule is "only key-holders may move the anchor," enforced by filesystem permissions or secret-store ACLs — i.e., by the anchor being outside `db_path`. If the writer's process can read the key, you've added overhead and gained nothing.
2. **The operator must re-anchor after authorized changes.** An operator who edits data but doesn't re-sign will be reported as a writer-tamper. Anchoring is the *act* that distinguishes the roles; it needs to be part of the operator workflow (a CLI subcommand is the natural home).

The return type is already `dict`, so verdicts slot in without changing the contract shape; the CLI can map them to exit codes.

## Blast radius

- `reasons/api.py:2898` — signature grows; new parameters should default to `None` so the twelve existing call sites keep working.
- `reasons/cli.py:1249–1251` — new flags (`--anchor`, `--key`/`--pubkey`) and per-verdict exit codes; the dispatch entry at 4422 is untouched.
- `tests/test_merkle.py` — new cases: tamper-without-key → writer verdict; operator re-sign → operator verdict; missing anchor → unsigned. The `db2` scenario at line 188 is the natural home for "verify a copy against an anchor its writer never controlled."
- The Merkle module itself — not located by these observations; given the shim pattern it's under `reasons/`, and the anchoring code belongs in the real module, not the `reasons_lib` facade.

## What the observations don't tell us

- The body of `check_integrity` — where the root is persisted today and which keys the returned dict already contains.
- The Merkle implementation — what's hashed (tables, ordering, salting), which determines what an anchor actually protects.
- The real `reasons/storage.py` — the schema, and whether a metadata table already exists where a root could live.
- Deployment context — which OS identities run the CLI versus the writing process; without that, "operator vs writer" is a design boundary, not an enforced one.
- Any existing config/secrets layer the key could plug into.

## Topics to Explore

- [function] `reasons/api.py:check_integrity` — Read the body to see where the Merkle root is persisted and what the result dict contains; that determines what the current "anchor" actually is.
- [file] `tests/test_merkle.py` — The 11 call sites pin the current contract and show which tamper scenarios are already covered; the template for anchor-aware tests.
- [file] `reasons/storage.py` — The real module behind the `reasons_lib` re-export shim; likely holds the schema where a root would be stored today.
- [function] `reasons/cli.py:cmd_check_integrity` — The operator-facing surface that must learn `--anchor`/`--key` flags and verdict-specific exit codes.
- [general] `key-placement` — Where the HMAC or signing key can live (env, keyfile, KMS) and which process identities can read it; this is what actually enforces the operator/writer boundary.

## Beliefs

- `check-integrity-accepts-only-db-path` — `check_integrity` (reasons/api.py:2898) declares a single parameter `db_path: str = DEFAULT_DB`, with no input for a key, anchor, or signature.
- `repo-lacks-signing-primitives` — A repo-wide search for `hmac|HMAC|sign|signature` returns zero matches, so the codebase contains no cryptographic MAC or signature mechanism anywhere.
- `repo-lacks-operator-writer-role-distinction` — The terms "operator" and "writer" appear nowhere in the code, so the trust-role distinction proposed by the suggestion has no current representation.
- `check-integrity-call-shape-is-db-path-only` — Every observed call site (reasons/cli.py:1251 and all 11 sites in tests/test_merkle.py, lines 56–226) passes only `db_path=`, so new parameters must be optional or all call sites change.
- `reasons-lib-maps-to-reasons` — `reasons_lib/storage.py` consists solely of `from reasons.storage import *` and `reasons_lib/merkle.py` does not exist, so `reasons_lib` is a re-export facade over the real `reasons/` package.
