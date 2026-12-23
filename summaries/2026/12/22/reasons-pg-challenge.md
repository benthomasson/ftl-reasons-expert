---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Function: challenge in reasons/pg.py

# `challenge` in `reasons/pg.py`

## 1. Purpose

`PgApi.challenge` is the public, transactional entry point for the **challenge** operation — one half of the system's dialectical pair (`challenge` / `defend`). In this reason-maintenance network, a *challenge* creates a new IN premise node (its text is the `reason`) and wires that node into the target's **outlists**, so that the challenge's mere IN-ness defeats every justification of the target, flipping it OUT and cascading through its dependents.

The method itself is intentionally a three-line wrapper: open a cursor, delegate to `_challenge_internal`, commit, return. The split exists because `_challenge_internal` is reused by `defend` (a defense is literally a challenge against the challenge node) inside a *larger* transaction — so the mutation logic must be callable without committing. This is the same "internal helper takes a cursor, public method owns the transaction" pattern used throughout the file (`add_node` / `_add_node_raw`, etc.).

## 2. Contract

**Preconditions**
- `self.conn` is an open psycopg connection; when constructed from a conninfo string it was opened with `autocommit=False`, so the `commit()` here is what makes changes durable.
- `target_id` must exist in this `domain_id` → otherwise `KeyError`.
- If `challenge_id` is supplied, it must not already exist in this `domain_id` → otherwise `ValueError`.

**Postconditions** (on success, after commit)
- A new node exists: an IN **premise** (no justifications) with `text = reason`, `source = 'challenge'`, `metadata = {"challenge_target": target_id}`.
- Every justification of the target has `challenge_id` appended to its `outlist` (JSONB concat); if the target *was* a premise, a new `SL` justification with `antecedents=[]`, `outlist=[challenge_id]` was inserted — **the target is no longer a premise** (it now shows up as "derived" and is excluded from `premise_count` queries).
- The target's metadata gained `challenge_id` appended to its `challenges` list.
- The target's truth value was recomputed (always to `OUT` — see §5) and, if it flipped, BFS-propagated to dependents; propagation-log rows were written.

**Invariants**
- Everything happens in **one SQL transaction**, committed by this method — concurrent readers never see a half-applied challenge.
- Every statement is scoped by `domain_id` (multi-tenant isolation); IDs need only be unique within a domain.

## 3. Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `target_id` | `str` | Node to defeat. Must exist in this domain (`KeyError` otherwise). No namespace auto-prefixing here, unlike `add_node`. |
| `reason` | `str` | Stored verbatim as the challenge node's `text`. **No validation** — an empty string creates an empty-text node. |
| `challenge_id` | `str \| None` | If `None`: auto-generated as `challenge-{target_id}`, then `challenge-{target_id}-2`, `-3`, … via a SELECT-uniqueness loop. If provided: used as-is; `ValueError` if taken. The check-then-INSERT is racy — a concurrent writer can still trigger a raw `UniqueViolation` at INSERT. |

## 4. Return Value

Returns the dict produced by `_challenge_internal`:

```python
{"challenge_id": str, "target_id": str, "changed": [str, ...]}
```

- `changed` is `[target_id] + went_out + went_in` when the target flipped (i.e., when it was previously IN), listing the full downstream blast radius in BFS order (nodes that went OUT first, then nodes that went IN).
- `changed` is `[]` when the target was already `OUT` — the challenge node is still created and attached; the operation is *not* a no-op.
- Errors are never signaled via the return value — only via exceptions.

## 5. Algorithm

The wrapper: (1) open cursor, (2) delegate, (3) `self.conn.commit()`, (4) return. The real logic lives in `_challenge_internal`:

1. **Verify target**: fetch `truth_value` + `metadata`; `KeyError` if missing; parse JSONB if it came back as a string.
2. **Resolve challenge ID**: auto-generate with the collision loop, or validate the caller-supplied ID.
3. **Insert the challenge node** as a hardcoded `truth_value='IN'` premise with `source='challenge'`, `date = datetime.now()` (naive local time — note this is inconsistent with the `datetime.now(timezone.utc)` used elsewhere in the file), and `metadata={"challenge_target": target_id}`. Log `"add"`.
4. **Attach the challenge to the target**: if the target has justifications, `UPDATE rms_justifications SET outlist = outlist || '["<cid>"]'::jsonb` — note this hits **all** of the target's justifications, so a multi-justification node is defeated wholesale, not per-derivation. Otherwise insert the new empty-antecedent SL justification (premise → derived conversion).
5. **Update target metadata**: append `challenge_id` to the `challenges` list and write it back.
6. **Recompute** via `_compute_truth`: a justification is valid iff all antecedents are IN *and* all outlist entries are OUT. Since the challenge node is IN, **every** justification of the target now fails its outlist check — so the recomputed value is always `OUT`.
7. **Propagate** (only if `old_value != new_value`): update the row, log `"challenge"`, run `_propagate` — a batched BFS over dependents (via `_find_dependents`' JSONB containment queries) with a truth-value cache, skipping nodes whose metadata has `_retracted`. Collect `went_out` / `went_in`.
8. Return the result dict.

Consequence of step 6: `changed` is non-empty **iff** the target was previously IN.

## 6. Side Effects

- **DB writes, all in one committed transaction**: insert into `rms_nodes`; insert-or-update `rms_justifications`; update target `metadata` and (maybe) `truth_value`; update downstream `truth_value`s; insert rows into `rms_propagation_log`.
- **Connection state**: the transaction is committed on success. Note the challenge node is created *without* calling `_inherit_access_tags` and with no access tags — so `_is_visible` will treat it as visible to every viewer, even if the target is tag-gated.
- No external I/O (no LLM, no file hashing) — this operation is pure database work.

## 7. Error Handling

- `KeyError` (target missing) and `ValueError` (explicit ID taken) are raised **before any writes**, by `_challenge_internal`.
- Raw psycopg exceptions (e.g., `UniqueViolation` from the ID race) propagate uncaught.
- **The wrapper has no `try/except` and no rollback.** If `_challenge_internal` raises, the connection's transaction is simply left open: Python-level errors leave it idle-in-transaction; SQL errors leave it aborted (subsequent statements fail with "current transaction is aborted" until someone rolls back). Only `PgApi.__exit__` (context-manager usage) performs a rollback. For a long-lived connection (e.g., a server holding one `PgApi`), swallowing these exceptions accumulates open transactions — a real footgun.

## 8. Usage Patterns

- Typically called from the CLI/API layer: `api.challenge("node-a", "The cited study was retracted")` with an auto ID, or with an explicit ID when a stable handle is needed for a later `defend`.
- **Undo paths**: `defend(target, challenge_id, reason)` challenges the challenge node — once the challenge is OUT, the target's outlist check passes again and the target returns to IN via propagation. Alternatively, retracting the challenge node achieves the same unblocking.
- Contrast with `what_if_retract`/`what_if_assert`, which run the same mutation machinery but roll back in a `finally` block — the public method decides commit-vs-rollback; the internals are agnostic.
- Caller obligations: handle `KeyError`/`ValueError`; if you need rollback-on-error semantics, use `PgApi` as a context manager or manage the transaction yourself.

## 9. Dependencies

- **Instance state**: `self.conn` (psycopg v3), `self.domain_id` (multi-tenant scope).
- **Internal collaborators**: `_challenge_internal` → `_compute_truth`, `_propagate` → `_find_dependents`, `_log`.
- **Schema tables**: `rms_nodes`, `rms_justifications`, `rms_propagation_log`.
- **stdlib** (inside the internal): `json`, `datetime`.

**Assumptions not enforced by the type system**: all IDs are strings; metadata JSONB is parseable and its `challenges` key (if present) is a list of strings; the connection is open with autocommit disabled; `reason` needs no escaping/validation; no concurrent writer inserts the same challenge ID between the check and the INSERT; `challenge_id` doesn't need namespace prefixing even in namespaced deployments.

---

## Topics to Explore

- [function] `reasons/pg.py:_challenge_internal` — The actual mutation logic this wrapper delegates to; also reused by `defend`, which is why the transaction boundary lives in the public method.
- [function] `reasons/pg.py:defend` — The inverse operation; shows how challenging a challenge node restores the original target to IN via propagation, and how defense metadata is layered on afterward.
- [function] `reasons/pg.py:_propagate` — The batched BFS cascade that computes the `changed` list; the heart of truth maintenance in this backend.
- [file] `tests/test_dialectical.py` — Behavioral expectations for challenge/defend round-trips, including what happens when challenging an already-OUT node.
- [general] `tms-outlist-semantics` — Why an IN node in a justification's outlist defeats it (SL/CP semantics); the foundational rule that makes `challenge` work.

## Beliefs

- `challenge-causes-target-out` — Because the challenge node is inserted as IN and appended to the outlist of every justification of the target, the target's recomputed truth value is always OUT; `changed` is non-empty iff the target was previously IN.
- `challenge-converts-premise-to-derived` — Challenging a node with no justifications inserts a new SL justification (antecedents=[], outlist=[challenge_id]), so the target stops counting as a premise.
- `defend-reuses-challenge-internal` — `defend` is implemented by calling `_challenge_internal` against the challenge node inside its own transaction, which flips the challenge OUT and restores the original target to IN via propagation.
- `challenge-has-no-rollback-on-error` — The wrapper commits on success but performs no rollback when `_challenge_internal` raises, leaving the connection's transaction open (idle-in-transaction or aborted).
- `challenge-node-lacks-access-tags` — The created challenge node skips `_inherit_access_tags` and carries no access tags, so `_is_visible` treats it as visible to all viewers.
