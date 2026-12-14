---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Design a pure `reasons/scoring.py` API plus adapters for `Network` and `PgApi`.

# Designing a Pure `reasons/scoring.py` API with `Network` and `PgApi` Adapters

## 1. What the current code shows

Two implementations of the *same* entrenchment heuristic already exist:

- `Network._entrenchment` — `reasons/network.py:292-331`. Reads `node.justifications`, `node.source`, `node.source_hash`, `len(node.dependents)`, and `node.metadata["beliefs_type"]`, then adds the constants `100 / 50 / 25 / len * 10 / type_scores.get(..., 20)`.
- The equivalent logic inside `PgApi` — `reasons/pg.py:3344-3373`. Same constants (`100`, `50`, `25`, `len(deps) * 10`, the same `type_scores` dict, the same default of `20`). The visible comment block (`reasons/pg.py:3344`) mirrors `reasons/network.py:305`.

The behavioral contract is asserted by `tests/test_backtracking.py:218` — *"Entrenchment scoring prefers retracting speculation over evidence."* — which pins the ordering, not the absolute numbers.

Two more "score"-shaped things exist but should stay separate:

- `reasons/api.py:3539`, `reasons/api.py:3581` — a `"score"` field in search results that comes from embedding similarity, *not* entrenchment.
- `reasons/embeddings.py:200` (`cosine_scores`) and `reasons/embeddings.py:414-429` — that already is a pure function taking primitives, and it is a good style reference for `scoring.py`.

`reasons/api.py:186-188` (`_pg_dispatch`) already establishes the pattern of unifying `Network` and `PgApi` behind a common front door — `scoring.py` should do that for scoring.

## 2. Goals of the extraction

1. **One source of truth.** Move the arithmetic + constants out of both classes into a module that depends on nothing from `network.py`, `pg.py`, `storage.py`, or `psycopg`.
2. **Pure core.** Inputs are primitives (or a frozen dataclass of primitives), outputs are primitives. No I/O, no DB, no object graphs. This makes it unit-testable without a DB, without `Network`, and without `psycopg`.
3. **Adapters.** Thin shims that gather primitive inputs from `Network.nodes[...]` and from a `PgApi` cursor, then call the pure function. Use `TYPE_CHECKING` imports so `scoring.py` has no runtime dependency on either backend.
4. **Protocol.** Define a small `ScoringAdapter` protocol so call sites (`find_culprits` in both backends) depend on an interface, not a concrete class — matching `reasons/api.py:186-188`.

## 3. Proposed `reasons/scoring.py`

```python
"""Pure scoring functions and backend adapters.

The pure core (entrenchment_score, EntrenchmentInput) imports nothing
from network.py, pg.py, or storage.py. Adapters use TYPE_CHECKING only.
"""
from __future__ import annotations

import json
from dataclasses import dataclass
from typing import TYPE_CHECKING, Protocol

if TYPE_CHECKING:
    from .network import Network
    from .pg import PgApi


# ── Pure core ────────────────────────────────────────────────────────

TYPE_SCORES: dict[str, int] = {
    "AXIOM": 90, "WARNING": 90,
    "OBSERVATION": 80,
    "DERIVED": 40,
    "PREDICTED": 30,
    "NOTE": 10,
}
DEFAULT_TYPE_SCORE = 20

PREMISE_BONUS     = 100
SOURCE_BONUS      = 50
SOURCE_HASH_BONUS = 25
PER_DEPENDENT     = 10


@dataclass(frozen=True, slots=True)
class EntrenchmentInput:
    has_justifications: bool
    source: str = ""
    source_hash: str = ""
    dependent_count: int = 0
    beliefs_type: str = ""


def entrenchment_score(inp: EntrenchmentInput) -> int:
    """Pure entrenchment score — mirrors reasons/network.py:299-331."""
    score = 0
    if not inp.has_justifications:
        score += PREMISE_BONUS
    if inp.source:
        score += SOURCE_BONUS
    if inp.source_hash:
        score += SOURCE_HASH_BONUS
    score += inp.dependent_count * PER_DEPENDENT
    score += TYPE_SCORES.get(inp.beliefs_type.upper(), DEFAULT_TYPE_SCORE)
    return score


# ── Adapter protocol ─────────────────────────────────────────────────

class ScoringAdapter(Protocol):
    def entrenchment(self, node_id: str) -> int: ...


# ── Network adapter ──────────────────────────────────────────────────

class NetworkScoringAdapter:
    def __init__(self, network: "Network"):
        self._net = network

    def entrenchment(self, node_id: str) -> int:
        node = self._net.nodes.get(node_id)
        if node is None:
            return 0
        return entrenchment_score(EntrenchmentInput(
            has_justifications=bool(node.justifications),
            source=node.source or "",
            source_hash=node.source_hash or "",
            dependent_count=len(node.dependents),
            beliefs_type=node.metadata.get("beliefs_type", ""),
        ))


# ── PgApi adapter ────────────────────────────────────────────────────

class PgScoringAdapter:
    def __init__(self, pg: "PgApi"):
        self._pg = pg

    def entrenchment(self, node_id: str) -> int:
        # One query, reusing the JSONB GIN indexes at reasons/pg.py:80-81.
        with self._pg.conn.cursor() as cur:
            cur.execute(
                """
                SELECT n.source, n.source_hash, n.metadata,
                  (SELECT COUNT(*) FROM rms_justifications
                     WHERE domain_id = n.domain_id
                       AND (antecedents ? %s OR outlist ? %s)) AS dep_count,
                  (SELECT COUNT(*) FROM rms_justifications
                     WHERE domain_id = n.domain_id
                       AND node_id = n.id) AS j_count
                FROM rms_nodes n
                WHERE n.id = %s AND n.domain_id = %s
                """,
                (node_id, node_id, node_id, self._pg.domain_id),
            )
            row = cur.fetchone()
        if row is None:
            return 0
        source, source_hash, metadata, dep_count, j_count = row
        if isinstance(metadata, str):
            metadata = json.loads(metadata)
        return entrenchment_score(EntrenchmentInput(
            has_justifications=j_count > 0,
            source=source or "",
            source_hash=source_hash or "",
            dependent_count=dep_count,
            beliefs_type=(metadata or {}).get("beliefs_type", ""),
        ))
```

Key properties:

- The two `type_scores` blocks (`reasons/network.py:322-328` and `reasons/pg.py:3364-3371`) collapse into one `TYPE_SCORES` constant.
- The string normalization (`btype = node.metadata.get(..., "").upper()` at `reasons/network.py:321`) is preserved — `.upper()` is applied inside `entrenchment_score`, so the adapter is not responsible for it.
- `PgScoringAdapter` uses `rms_nodes.metadata` (JSONB, `reasons/pg.py:26`), not a Python `Node`, so the pure function never touches a `Node`.
- The `ScoringAdapter` protocol lets `find_culprits`-style callers accept either adapter or swap in a future in-memory adapter for tests.

## 4. Migration at the call sites

**`Network`** — replace the body of `_entrenchment` (`reasons/network.py:292-331`) with a one-line delegation:

```python
def _entrenchment(self, node_id: str) -> int:
    from .scoring import NetworkScoringAdapter
    return NetworkScoringAdapter(self).entrenchment(node_id)
```

The signature is unchanged, so `find_culprits` (`reasons/network.py:340-406`, which calls `self._entrenchment(premise_id)`) and any external caller keep working. The `if node_id not in self.nodes: return 0` guard that currently lives at `reasons/network.py:298` is preserved inside the adapter.

**`PgApi`** — replace the scoring block at `reasons/pg.py:3344-3373` with:

```python
def _entrenchment(self, cur, node_id):
    from .scoring import PgScoringAdapter
    return PgScoringAdapter(self).entrenchment(node_id)
```

If the block at `reasons/pg.py:3344` currently receives an already-open cursor (as most of the surrounding methods do — see `_add_node_raw` at `reasons/pg.py:210`, `_compute_truth(cur, ...)` at `reasons/pg.py:250`), I'd add an optional `cur` parameter to `PgScoringAdapter.entrenchment` so it reuses the caller's transaction instead of opening a second one. That preserves the "each operation is a SQL transaction" invariant stated at `reasons/pg.py:3-4`.

## 5. What stays out of `scoring.py`

- **Similarity scores** (`reasons/api.py:3539`, `reasons/api.py:3581`, `reasons/embeddings.py:200-208`, `reasons/embeddings.py:414-429`). The `"score"` on search results is cosine similarity, not entrenchment. If you want one home for both, put `cosine_scores` into `scoring.py` too — it is already pure and already takes primitives — but do not conflate the two numbers.
- **`find_culprits` itself** (`reasons/network.py:340-406`). That function does graph traversal in addition to scoring; only the scoring primitive belongs in `scoring.py`.
- **Propagation** of truth values (`reasons/network.py:_propagate`, called at `reasons/network.py:196`; `reasons/pg.py:_propagate`). Not scoring.

## 6. Testing

The payoff is a new `tests/test_scoring.py` that exercises `entrenchment_score` directly, with no fixtures:

- `EntrenchmentInput(has_justifications=False, ...)` ≥ any derived variant.
- Adding `source` and `source_hash` on top moves the score by exactly `+75`.
- `dependent_count * 10` is linear.
- `beliefs_type="axiom"` (lowercase) maps to `90` — the `.upper()` lives in the pure function, not the adapter.
- Unknown `beliefs_type` falls back to `20`.

Then keep `tests/test_backtracking.py:218` as the integration-level guard; it should still pass unchanged because the constants and ordering are byte-identical to `reasons/network.py:305-331`.

## 7. What's missing / hedged

The observation snippets truncate before `PgApi`'s version of `find_culprits`, so I cannot confirm the exact method name around `reasons/pg.py:3344` or whether it already receives a cursor. `Network._entrenchment` returns `0` for a missing node (`reasons/network.py:298`) — I preserved that in both adapters, but confirm the `PgApi` block does the same before merging. Also, `reasons/pg.py` did not show the exact `metadata` column type access pattern (JSONB decoded by `dict_row` at `reasons/pg.py:20`) — the `isinstance(metadata, str)` guard in the adapter is defensive; drop it if `dict_row` is always used.

## Topics to Explore

- [function] `reasons/network.py:find_culprits` — Where the current `_entrenchment` is consumed; verify the sort key still maps to the same ordering after the refactor.
- [function] `reasons/pg.py:_add_node_raw` — Example of the `cur`-threaded transaction style that `PgScoringAdapter` should mirror.
- [file] `reasons/embeddings.py` — Reference implementation of an already-pure scoring function (`cosine_scores` at line 200) and its ranking entry point (line 414).
- [file] `reasons/api.py` — `_pg_dispatch` at line 186 is the existing pattern for unifying `Network` and `PgApi` behind one front door; `scoring.py` should imitate it.
- [general] scoring-regression-tests — Whether `tests/test_backtracking.py:218` is sufficient or needs siblings for `source` / `beliefs_type` weighting.

## Beliefs

- `entrenchment-scoring-is-duplicated` — The same constants (`100`, `50`, `25`, `len(deps)*10`, `TYPE_SCORES`) appear at `reasons/network.py:305-331` and `reasons/pg.py:3353-3373`.
- `api-search-score-is-not-entrenchment` — The `"score"` returned by `reasons/api.py:3581` is embedding cosine similarity, not the entrenchment score computed by `_entrenchment`.
- `premise-bonus-protects-evidence` — `EntrenchmentInput(has_justifications=False)` adds exactly `+100`, which is what `tests/test_backtracking.py:218` asserts structurally.
- `pg-scoring-requires-justification-count` — A `PgScoringAdapter` cannot determine `has_justifications` from `rms_nodes` alone; it must query `rms_justifications` (schema at `reasons/pg.py:40-49`).
- `type-scores-default-is-20` — Unknown or absent `beliefs_type` receives `+20`, per `reasons/network.py:329` and `reasons/pg.py:3371`.
