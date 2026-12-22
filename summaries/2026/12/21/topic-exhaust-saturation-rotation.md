---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The interaction between `--exhaust` and `--intra-cluster`: how round numbers rotate the focus cluster via `round_num`/`intra_cluster` passed to `build_prompt`.

# The `--exhaust` × `--intra-cluster` Interaction

These two flags are coupled by design — the `--intra-cluster` help text says so explicitly: *"Focus on one cluster per round (rotate in --exhaust mode)"* (`reasons/cli.py:3674`). `--exhaust` (`reasons/cli.py:3663`) supplies the round counter; `--intra-cluster` consumes it to rotate which semantic cluster gets the prompt's belief budget. Neither flag's rotation behavior is meaningful alone.

## The data flow: `round_num`'s journey

**1. The exhaust loop produces round numbers** — When `--exhaust` is set, `cmd_derive` enters a loop (`reasons/cli.py:1926-1929`):

```python
for round_num in range(1, max_rounds + 1):
```

Each iteration calls `_derive_one_round(args, round_num=round_num, ...)` (`reasons/cli.py:1933`). Note the loop starts at **1**, and `max_rounds` defaults to 10 (help text at `reasons/cli.py:3666`).

**2. `_derive_one_round` forwards the round number** — The helper (`reasons/cli.py:1680`) passes `round_num=round_num or 0` into the derive pipeline (`reasons/cli.py:1717`), along with a `cluster_cache`. The `or 0` matters: in single-shot (non-exhaust) mode `round_num` is `None`, so it collapses to `0` — pinning the focus to cluster index 0 forever.

**3. `build_prompt` threads it into beliefs selection** — `build_prompt` accepts `cluster=False, intra_cluster=False, round_num=0` (`reasons/derive.py:441`) and forwards them to `_build_beliefs_section(..., round_num=round_num, cluster_cache=cluster_cache, ...)` (`reasons/derive.py:534`).

**4. `_build_beliefs_section` branches on `intra_cluster`** — When `intra_cluster=True`, it imports and calls `cluster_beliefs_intra(belief_texts, max_beliefs, round_num=round_num, seed=seed, ...)` (`reasons/derive.py:214`). The docstring labels the parameter's purpose plainly: *"round_num: Current round number (for intra-cluster rotation)"* (`reasons/derive.py:197`). Contrast the plain `--cluster` branch, which calls `cluster_beliefs` with **no** `round_num` — it spreads the budget across all clusters instead of focusing on one.

**5. The rotation is a modulo** — `cluster_beliefs_intra` (`reasons/cluster.py:150`) computes `focus_idx = round_num % k` (`reasons/cluster.py:188`), where `k` is the number of clusters. Its docstring: *"Rotates through clusters via round_num % k"* (`reasons/cluster.py:155`). So round 1 focuses cluster 1, round 2 cluster 2, ..., round `k` wraps to cluster 0, and so on cyclically.

## The flag combinations

| Flags | Behavior |
|---|---|
| neither | Default grouping/truncation/sampling in `_build_beliefs_section` |
| `--intra-cluster` only | `round_num` is always 0 → focus is permanently cluster index 0. Rotation is inert. |
| `--exhaust` only | Rounds advance, but `intra_cluster=False` → `round_num` never reaches the selection logic |
| both | Rotation is live: each exhaust round aims the belief budget at a different cluster |

## Supporting machinery

- **Embedding cache**: `ClusterCache` exists specifically to *"cache embeddings across derive rounds for --exhaust mode"* (`reasons/cluster.py:35`). It's threaded `_derive_one_round` → `build_prompt` → `cluster_beliefs_intra` (via `cache=cluster_cache`, `reasons/derive.py:214`), avoiding recomputing embeddings for a mostly-stable corpus every round. Note the docstring says *embeddings* — cluster assignments (and possibly `k` itself) appear to be recomputed per round.
- **Stable corpus**: `in_nodes` in `_build_beliefs_section` excludes derived nodes (`k not in derived`), so beliefs derived in earlier rounds don't enter later rounds' clustering input — which is what makes rotation coherent across rounds.
- **Termination**: the loop stops on saturation (*"Exhaust complete: saturated after {round_num} rounds"*, `reasons/cli.py:1942`), on error (`reasons/cli.py:1938`), or at `max_rounds`. This creates a subtle interaction: **early saturation means later clusters in the rotation never get focused**.
- **Reporting**: per-round report entries record `"round": round_num or 1` (`reasons/cli.py:1776, 1793`) and the mode via `"exhaust"` (`reasons/cli.py:1850, 1907`); covered by `test_derive_exhaust_report_has_rounds` (`tests/test_derive.py:985`, asserting `report["exhaust"] is True` at line 1013).
- **Off-by-one quirk worth verifying**: since the loop starts at `round_num=1` but the modulo yields `1 % k`, the first exhaust round focuses cluster index 1 — cluster 0 isn't focused until round `k`. Meanwhile a single-shot `--intra-cluster` run (round_num=0) focuses cluster 0.

## Gaps in the observations

- The grep for `build_prompt` call sites returned **zero matches**, so the exact link from `_derive_one_round`/`args.intra_cluster` through (presumably) `api.derive` into `build_prompt` isn't directly visible. Likewise, the "intra.cluster" grep returned 0 matches despite the parameter clearly existing (`reasons/derive.py:441`) — likely a pattern-matching artifact.
- The body of `cluster_beliefs_intra` beyond line 188 is unseen: how `k` is estimated, and how the budget is allocated *within* the focused cluster.
- The exact argparse flag names adjacent to the help texts at `reasons/cli.py:3666` and `3674` (`--max-rounds`, `--intra-cluster`) are inferred from help text, not the `add_argument` lines themselves.

## Topics to Explore

- [function] `reasons/cluster.py:cluster_beliefs_intra` — See how `k` is estimated, how `focus_idx` translates into budget allocation within the focused cluster, and whether cluster assignments are recomputed each round
- [file] `reasons/cluster.py` — The `ClusterCache` implementation: what exactly is cached, cache keying, and invalidation when new base beliefs appear between rounds
- [function] `reasons/cli.py:cmd_derive` — The full exhaust loop: the saturation check on `added`, per-round error handling, and how `report_state` accumulates round entries
- [function] `reasons/derive.py:build_prompt` — How `intra_cluster`/`round_num` are forwarded at line 534, and trace the call chain back from `api.derive` (the call-site grep came up empty)
- [file] `tests/test_derive.py` — The rotation test comparing `round_num=0` vs `round_num=1` selections (lines 1067-1068) and the exhaust report test (line 985) to see the expected observable behavior

## Beliefs

- `exhaust-rotates-intra-cluster-focus` — In `--exhaust` mode, each round's `round_num` flows from `cmd_derive`'s loop (`reasons/cli.py:1929`) through `_derive_one_round` (`reasons/cli.py:1717`) into `cluster_beliefs_intra`, which selects the focus cluster via `focus_idx = round_num % k` (`reasons/cluster.py:188`).
- `intra-cluster-without-exhaust-pins-focus-zero` — Running `--intra-cluster` without `--exhaust` collapses `round_num` to 0 (`round_num or 0` at `reasons/cli.py:1717`; default `round_num=0` at `reasons/derive.py:441`), so the focus cluster is always index 0.
- `exhaust-stops-on-saturation` — The `--exhaust` loop terminates early when a round adds no new beliefs ("saturated after {round_num} rounds", `reasons/cli.py:1942`) or errors (`reasons/cli.py:1938`), otherwise runs up to `--max-rounds` (default 10).
- `cluster-cache-reuses-embeddings-across-rounds` — `ClusterCache` (`reasons/cluster.py:35`) caches embeddings across derive rounds and is threaded from `_derive_one_round` (`reasons/cli.py:1717`) into the clustering call (`reasons/derive.py:214`).
- `intra-cluster-corpus-excludes-derived` — `_build_beliefs_section` builds `in_nodes` from IN nodes excluding derived ones, so conclusions derived in earlier exhaust rounds never enter later rounds' clustering corpus.
