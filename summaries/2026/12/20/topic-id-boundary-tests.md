---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Add or review tests for IDs containing `-`, `.`, `_`, and `:` to confirm grouping and similarity behavior.

# Testing IDs with `-`, `.`, `_`, and `:` in Grouping & Similarity

## The behavior under test

This codebase compares belief **IDs** (not just belief text) in two places, and both hinge on how an ID string is tokenized:

1. **Derive-time retraction guard** — `find_similar_out(proposal_id, nodes, threshold=0.5)` at `reasons/derive.py:605` finds OUT (retracted) beliefs whose ID is similar to a proposed ID, using the Jaccard helper documented at `reasons/derive.py:599`. The caller at `reasons/derive.py:638-641` skips such proposals with the user-visible message `similar to retracted belief: {best_id} ({best_sim:.0%} overlap)`.
2. **Duplicate clustering** — the routine documented at `reasons/api.py:5799-5807` "find[s] clusters of IN beliefs with similar IDs or text (likely duplicates). Uses Jaccard similarity on ID tokens by default, or embedding cosine similarity when semantic=True," with `threshold` defaulting to 0.5. This backs the `cluster-list` CLI command (`reasons/cli.py:4046`) and its `--semantic` flag (`reasons/cli.py:4035`: "Use embedding similarity instead of ID token similarity").

Note the contrast with the `similar` *command* (`reasons/api.py:3506`, `reasons/cli.py:1488`): that one is embedding-based ("nearest in meaning", `reasons/cli.py:3968`), SQLite-only (`_require_sqlite` at `reasons/cli.py:1489`; `NotImplementedError` under PostgreSQL at `reasons/api.py:3544`), and its docstring explicitly says a similarity is "a hint for a reader, not a ground to merge or retract" (`reasons/api.py:3528`). The **ID-token Jaccard paths are the load-bearing ones** — derive.py uses them to *enforce* skipping, so tokenization bugs have real consequences.

## Why the four separators matter

Whether `cfg.timeout`, `cfg-timeout`, `cfg_timeout`, and `cfg:timeout` count as the same belief depends entirely on the tokenizer:

- If all four separators split tokens: all four yield `{cfg, timeout}`, pairwise Jaccard **1.0** → one duplicate cluster, and a retracted `cfg.timeout` blocks re-proposing `cfg-timeout`.
- If only `-` splits: `cfg.timeout` is one opaque token → Jaccard **0.0** → no grouping, and a retracted belief re-enters the corpus under a different separator.

The 0.5 threshold makes this binary, and the boundary itself is worth pinning down:

- `auth:login` vs `auth:logout` → `{auth, login}` vs `{auth, logout}` → 1/3 ≈ 0.33, below threshold (good negative control).
- `metric:cpu:load` vs `metric:mem:load` → 2/4 = **0.50 exactly**. Here the two docstrings disagree in wording: `reasons/derive.py:608` says "above threshold" (reads exclusive) while `reasons/api.py:5805` says "Minimum similarity to consider a pair" (reads inclusive). A test at exactly 0.5 will either surface this inconsistency or confirm the convention.

## What existing tests cover — and what they don't

- `tests/test_cluster.py` covers **embedding-based** clustering (`cluster_beliefs`, `list_clusters`, `ClusterCache`, `_auto_k`). Its IDs contain only `-` (`b-{i}`, `auth-{i}`, `db-{i}`, `new-{i}`) or no separator at all (`a`, `b` in `test_list_clusters_small_set`) — and since those tests cluster on *text*, IDs are opaque keys there. Separator behavior in the token-similarity path is never exercised.
- `tests/test_contradictions.py:389` (`test_semantic_groups_by_cluster`) is likewise semantic grouping.
- Tellingly, the separator character-class search returned **only false positives** — docstrings and type annotations like `reasons/api.py:1632` (`{"migrated": [...]}`) and list slices in `tests/test_check_stale_pinned_lines.py`. No `[-._:]`-style tokenizer was found, meaning tokenization may be `split('-')`, a regex like `[A-Za-z0-9]+`, or a replace-chain — the observations don't say.

## Suggested tests (or review targets, if they exist in files not retrieved)

1. **Tokenizer contract** — assert the token set for something like `"a-b.c_d:e"` against whatever helper `find_similar_out` uses. If no shared helper exists, extract one so `reasons/derive.py` and `reasons/api.py` can't drift apart.
2. **Cross-separator retraction skip** — OUT node `user.login`, proposal `user-login`; assert similarity is 1.0 and the skip message from `reasons/derive.py:641` fires (the `:.0%` format makes the assertion crisp).
3. **Duplicate clustering, `semantic=False`** — the four `cfg` variants land in one cluster via the `reasons/api.py:5799` path.
4. **Negative control** — `auth:login` vs `auth:logout` stays unclustered (0.33 < 0.5).
5. **Boundary case** — the exact-0.50 pair, resolving the "above" vs "minimum" wording discrepancy.
6. These tests need **no optional dependencies** — unlike `tests/test_cluster.py`, which is skipped wholesale without sentence-transformers/scikit-learn (`pip install 'ftl-reasons[cluster]'`). Jaccard over sets is pure Python, so these can run in the default test environment. There's also nothing to reuse in `tests/conftest.py` — the `pg_api` fixture only generates uuid4 domain IDs.

## Gaps in the observations

- The bodies of `reasons/derive.py:599-650` and `reasons/api.py:5760-5830` were not read, so the actual tokenization logic and the name of the api-level duplicate-cluster function are unknown.
- ID validation rules are unobserved — if `:` is reserved (namespace syntax) or rejected on write, the test matrix changes from "should group" to "should reject".
- Files like `tests/test_derive.py` / `tests/test_api.py` weren't retrieved, so existing coverage of `find_similar_out` can't be ruled out — the greps show absence of evidence, not evidence of absence.
- Case handling (`UserLogin` vs `user_login`) is unobserved and belongs to the same risk class.

## Topics to Explore

- [function] `reasons/derive.py:find_similar_out` — Read the implementation (around lines 599–650) to find the actual token-splitting logic; every assertion about `- . _ :` behavior must match what this code does today.
- [file] `reasons/api.py` — The duplicate-cluster routine documented at lines 5799–5807 may re-implement tokenization instead of reusing derive's; drift there would make `cluster-list` results disagree with derive-time skips.
- [general] `id-character-validation` — Find where node IDs are validated on write to learn whether `.` and `:` are legal ID characters and whether any normalization happens before similarity is computed.
- [file] `tests/test_cluster.py` — Template for new tests (skip-marking, seeds, the cross-domain shape of `test_cluster_beliefs_cross_domain`) — though new Jaccard tests should not inherit its dependency-gated skip.
- [general] `threshold-boundary-semantics` — Reconcile "above threshold" (`reasons/derive.py:608`) with "minimum similarity to consider a pair" (`reasons/api.py:5805`); a test at exactly 0.5 similarity decides whether the two paths agree.

## Beliefs

- `duplicate-clustering-uses-jaccard-id-tokens-by-default` — The duplicate-cluster routine at reasons/api.py:5799 groups IN beliefs by Jaccard similarity over ID tokens by default (threshold 0.5), switching to embedding cosine similarity only when semantic=True.
- `id-similarity-prevents-reproposal-of-retracted-beliefs` — In the derive pipeline (reasons/derive.py:638-641), a proposal whose ID is similar to an OUT belief's ID is skipped and recorded with a "similar to retracted belief: <id> (<pct>% overlap)" message.
- `similar-command-requires-sqlite-backend` — The `similar` CLI command requires SQLite (reasons/cli.py:1489), and api.similar raises NotImplementedError under PostgreSQL (reasons/api.py:3544).
- `cluster-tests-lack-separator-id-coverage` — tests/test_cluster.py exercises only embedding-based clustering with IDs containing at most `-` (e.g., `b-{i}`, `auth-{i}`) or no separators (`a`, `b`); no retrieved test covers `.` `_` `:` in ID-token similarity.
- `semantic-clustering-requires-optional-cluster-extras` — tests/test_cluster.py is skipped when sentence-transformers and scikit-learn are absent (install via `pip install 'ftl-reasons[cluster]'`), whereas the Jaccard helper at reasons/derive.py:599 is pure set arithmetic with no embedding dependency.
