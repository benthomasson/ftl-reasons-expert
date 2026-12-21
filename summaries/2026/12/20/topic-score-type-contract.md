---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Search the full repository for score producers, consumers, type annotations, serialization, and test fixtures.

# Score in This Repository: Three Concepts, One Serialized Key, and a Regex Trap

Searching for "score" across the repo turns up **three distinct concepts** that share nothing but the name — plus two false positives. Here's the map:

| Concept | Produced in | Consumed by | Persisted? | Type-annotated? |
|---|---|---|---|---|
| Entrenchment score (int heuristic) | `reasons/network.py:305-331`, `reasons/pg.py:3344-3373` | `find_culprits` (per `network.py:299`) | Never | No |
| Cosine similarity (float) | `reasons/embeddings.py:200`, ranked at `:429` | `reasons/api.py:3581-3583`, `reasons/embeddings.py:448` | Never | Yes — `list[float]` |
| API response `"score"` key | `reasons/api.py:3581` | External callers / the markdown formatter | Response payload only | n/a |

## 1. Entrenchment score — heuristic, duplicated, never stored

This is a belief-revision heuristic. Per the docstring at `reasons/network.py:292-294`: *"Compute entrenchment score for a node... Higher score = more entrenched = harder to retract."*

**Two producers, identical structure:**
- `reasons/network.py:305-331` (in-memory backend): `score = 0`, then `+= 100` (line 309), `+= 50` (313), `+= 25` (315), `+= len(node.dependents) * 10` (318), and `+= type_scores.get(btype, 20)` (329), where `type_scores` is defined at line 322.
- `reasons/pg.py:3344-3373` (Postgres backend): the same constants in the same order — `+= 100` (3353), `+= 50` (3356), `+= 25` (3358), `len(deps) * 10` (3361), `type_scores` dict at 3364, default 20 (3371). Note `deps` instead of `node.dependents` — the pg version works with plain rows, not node objects.

The guard conditions behind the 100/50/25 branches aren't visible in the observations — only the `+=` lines were captured.

**Consumer:** `find_culprits`, per the docstring at `reasons/network.py:299`: *"The score is used by find_culprits to prefer retracting less-entrenched"* nodes. That's the only documented consumer, and its body wasn't captured.

**Serialization: none.** The scoped searches of storage, pg serialization, and export/metadata all returned zero score references. The entrenchment score lives only in a local variable and is recomputed on demand.

**Risk flag:** two hand-maintained copies of the same heuristic with nothing pinning them — see the test gap below.

## 2. Cosine similarity — the only typed score

`reasons/embeddings.py:200` is the repo's only score function with full annotations:

```python
def cosine_scores(query: list[float], blobs: list[bytes], dim: int) -> list[float]:
```

Blobs are serialized embedding bytes fetched from storage; `dim` is passed explicitly. The ranking function (docstring at `embeddings.py:414`) returns `{"ranked": [(node_id, score)], "missing": [ids], "stale": [ids]}` — the `missing`/`stale` keys imply embedding-cache tracking. Line 428 calls `cosine_scores`; line 429 sorts with `key=lambda t: (-t[1], t[0])` — **descending score, ascending node_id tiebreak**.

## 3. The API `"score"` key — the only serialized score

`reasons/api.py:3539` documents the response shape `{"query", "model", "results": [{"id", "score", "truth_value", "text"}]}`, and line 3581 builds it:

```python
{"id": nid, "score": round(score, 6), ...}
for nid, score in ranking["ranked"]   # line 3583
```

So the interchange format between embeddings and the API is a bare `(node_id, score)` tuple; the named `"score"` key exists **only** in this response dict — it was the single hit for the `score...:` pattern repo-wide. Also note `embeddings.py:448` renders `**Score:** {r['score']:.4f}` alongside `**Status:** {r['truth_value']}` — both keys match the API result shape, so this is almost certainly a markdown formatter over those same dicts, at 4 decimal places versus the API's 6. Same float, two display precisions.

## 4. The regex trap: "underscored"

`reasons/storage.py:18` and `tests/test_api.py:342` matched `[Ss]core` only because "under**score**d" contains the substring. The first is a comment about stemming underscored words; the second is `test_underscored_word_whole_and_part`. Neither has anything to do with scoring. Use `\bscores?\b` in future greps.

## 5. Tests and fixtures

- **Only one scoring test exists:** `tests/test_embeddings.py:125` (`test_cosine_scores`). Nothing tests the entrenchment heuristic in either backend, nor the API's score rounding.
- **Data-quality caveat:** the dedicated `score_in_tests` search reported 0 matches, which contradicts the repo-wide search that found `test_cosine_scores`. Its scope was evidently narrower than "all tests" (possibly `conftest.py` only — which genuinely contains zero score references). Don't conclude "no tests mention score." The same scope ambiguity applies to the other zero-result searches; read them as "no score in the serialization/export-scoped regions," which the repo-wide search corroborates anyway.
- **`tests/conftest.py` (71 lines) does three jobs:**
  1. Registers the `pg` marker (`pytest_configure`), with `pg_available`/`skip_no_pg` gated on `DATABASE_URL`.
  2. Repo hygiene: `pytest_sessionstart` snapshots the repo root's entries; `pytest_sessionfinish` fails the entire session (`ExitCode.TESTS_FAILED`) if new non-tool entries appear (`.pytest_cache`, `__pycache__`, `.venv`, `uv.lock`, `.coverage`, `coverage.xml`, `htmlcov` exempted). Tests must never write into the checkout.
  3. The `pg_api` fixture: constructs `PgApi(DATABASE_URL, uuid4-domain)`, calls `init_db()`, yields, then rolls back and deletes that domain's rows from exactly five tables — `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, `rms_nodes` — then commits and closes. That table list is our best view of the pg schema, and none of the five stores a score.
- No fixture anywhere produces or asserts on scores. The `db_path` fixture used at `tests/test_api.py:342` is **not** in this conftest — presumably local to `test_api.py`, but the observations don't show it.

## What the observations don't establish

- The names and signatures of both entrenchment functions (the `def`s sit above `network.py:292` and `pg.py:3344`). The `score...:` pattern found no annotations, suggesting `score` is an untyped local in both.
- The contents of the `type_scores` dicts (`network.py:322`, `pg.py:3364`) and what `btype` enumerates.
- `find_culprits` itself — how the score actually orders retraction.
- The names of the embeddings ranking function (~`embeddings.py:414`) and the API search handler (~`api.py:3539`).
- Where the tuple→dict conversion consumed at `embeddings.py:448` happens.

## Topics to Explore

- [function] `reasons/network.py:find_culprits` — The only documented consumer of the entrenchment score; read it to see how score comparisons order retraction candidates during belief revision.
- [function] `reasons/embeddings.py:cosine_scores` — The repo's only type-annotated score function; trace how `blobs` (serialized embeddings) and `dim` are decoded into comparable floats.
- [file] `reasons/pg.py` — Compare the entrenchment heuristic at lines 3344-3373 against `network.py:305-331` to verify backend parity and find what (if anything) keeps the two copies in sync.
- [file] `tests/conftest.py` — Study the `pg_api` fixture's UUID-domain isolation, the five-table cleanup, and the session hooks that fail the run on stray repo-root artefacts.
- [general] `score-test-coverage-gap` — Only `test_cosine_scores` touches scoring; entrenchment scoring and API score rounding are untested — assess the drift risk between the two backend implementations.

## Beliefs

- `entrenchment-score-has-two-implementations` — The entrenchment heuristic is implemented twice with identical weights — `reasons/network.py:305-331` (in-memory) and `reasons/pg.py:3344-3373` (Postgres): +100/+50/+25, 10 per dependent, and a `type_scores.get(btype, 20)` lookup.
- `scores-are-never-persisted` — No score value is stored anywhere: the scoped searches of storage, pg serialization, and export/metadata paths all found zero score references, so every score is recomputed on demand.
- `find_culprits-consumes-entrenchment-score` — Per the docstring at `reasons/network.py:299`, `find_culprits` uses the entrenchment score to prefer retracting less-entrenched nodes.
- `api-search-rounds-score-to-six-decimals` — `reasons/api.py:3581` emits the repo's only serialized score field — `"score": round(score, 6)` — built by unpacking `(nid, score)` tuples from `ranking["ranked"]`.
- `pg-api-fixture-cleans-five-rms-tables` — The conftest `pg_api` fixture isolates each test with a fresh UUID `domain_id` and afterwards deletes that domain's rows from exactly five tables: `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes`.
