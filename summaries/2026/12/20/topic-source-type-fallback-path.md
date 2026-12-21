---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Determine what happens when `source_type` is absent, empty, or unknown during scoring.

# What Happens to `source_type` (Absent / Empty / Unknown) During Scoring

**Short answer: nothing.** No scoring code in this codebase reads `source_type`. All three cases behave identically at score time — the distinctions between them are enforced entirely at the *write* boundary and surface only in display. "Unknown" mostly can't even reach the database, because `add_node` rejects it up front with a `ValueError`.

## The scoring surface is metadata-blind

The `def \w*score` sweep found exactly one production scoring function:

```python
# reasons/embeddings.py:200
def cosine_scores(query: list[float], blobs: list[bytes], dim: int) -> list[float]:
```

It takes a query vector, serialized embedding blobs, and a dimension — no node object, no metadata parameter. The `source_type` usage sweep (which shows 30 of 81 matches) contains **zero** hits in `reasons/embeddings.py`; the field only appears in `derive.py`, `export_markdown.py`, `import_beliefs.py`, `api.py`, `cli.py`, and `storage.py`. So for cosine-similarity scoring, absent ≡ empty ≡ unknown ≡ `"code"` — the score is computed from vectors alone.

Two caveats about what "scoring" means here:

- `find_score_references_in_lib` (pattern `score`, **0 matches**) doesn't state its search scope. Since `cosine_scores` demonstrably exists in `reasons/`, the scope was presumably `reasons_lib/` (the backwards-compat shim) — meaning that result only tells us the shim re-exports nothing score-related.
- CLAUDE.md documents a second, doc-named scoring concept: **entrenchment scoring** in backtracking ("traces backward to find the responsible premise using entrenchment scoring"; "protects evidence over speculation"). Nothing matching `def \w*score` implements it, and the test map (`test_backtracking.py # Trace, find_culprits, entrenchment`) suggests it lives under names like `find_culprits` — names the regex wouldn't catch. That code was never observed, so we **cannot confirm** whether *it* reads `source_type` — and "evidence over speculation" is exactly the kind of policy that might. (Similar naming-blindness applies to `compact.py`'s token-budgeted ranking, also unobserved.)

## Where the three cases actually differ: the write boundary

**Absent** — `add_node` defaults `source_type: str = ""` (`reasons/api.py:290`) and only writes the key when truthy (`api.py:381–382`); `test_empty_type_not_stored` confirms `"source_type" not in node["metadata"]`. Readers normalize absent to empty: export uses `.get("source_type", "")` (`api.py:3943`), the sources table column is `source_type TEXT NOT NULL DEFAULT ''` (`storage.py:90`), and `list_nodes` returns `""` (`test_list_empty_when_absent`). The markdown parser also defaults claims to `"source_type": ""` (`import_beliefs.py:86`), so a beliefs file without a `- Source type:` line parses to empty (`test_missing_source_type`).

**Empty** — behaviorally identical to absent. The write path collapses empty→absent (`if source_type:` at `api.py:381`); read paths collapse absent→empty; and every display consumer gates on truthiness (`export_markdown.py:69`, `cli.py:551`, `cli.py:595`, `cli.py:2292`), so both render as simply omitted. `cli.py:60` even pre-normalizes `None` to `""` via `getattr(args, "source_type", None) or ""`.

**Unknown** — converted into a write-time error before it can exist:

```python
# reasons/api.py:370-372
if source_type and source_type not in SOURCE_TYPES:
    raise ValueError(f"Invalid source_type '{source_type}'. ...")
```

`test_invalid_type_raises` proves `source_type="unknown"` raises from `add_node`. Per `test_all_valid_types`, the valid set is `code`, `document`, `self-description`, `derived`; derivations auto-tag themselves `source_type="derived"` (`derive.py:663`), keeping machine-generated nodes inside the valid set.

The validation perimeter does look leaky at two spots, though:

- `import_into_network` copies `claim["source_type"]` into metadata guarded only by truthiness (`import_beliefs.py:249–250`) — no `SOURCE_TYPES` check is visible.
- `add_source` (`api.py:1079`) inserts into the sources table (`api.py:1094–1096`) with no visible validation, unlike `add_node`.

Even if an unknown value slips in through those routes (or a direct DB write), it still has **no scoring effect** — worst case, `show`/export echo it verbatim.

## What the observations can't tell us

1. **Entrenchment scoring is unobserved** — if it ranks evidence vs. speculation it might consult `source_type` or justification structure. This is the biggest open question behind the headline answer.
2. **The `source_type` sweep is truncated** — 30 of 81 matches shown; a scoring consumer could hide among the unshown 51 (especially more `api.py` hits).
3. **`SOURCE_TYPES` was never read** — its members are inferred from tests only.
4. **`cosine_scores` callers weren't traced** — a caller in `api.py` could in principle pre-filter or re-weight search results by metadata before or after scoring.

## Topics to Explore

- [function] `reasons/embeddings.py:cosine_scores` — Read the implementation and trace its callers (the search path) to confirm no metadata-based pre-filtering or post-weighting surrounds the pure vector math.
- [general] `entrenchment-scoring` — CLAUDE.md places entrenchment scoring inside backtracking; locate `find_culprits` (likely `reasons/network.py` or `api.py`) and check whether it reads `source_type` to protect evidence over speculation.
- [function] `reasons/import_beliefs.py:import_into_network` — Determine whether the markdown import path validates `source_type` against `SOURCE_TYPES` or admits arbitrary strings into node metadata.
- [function] `reasons/api.py:add_source` — Compare its apparently missing `source_type` validation with `add_node`'s check at `api.py:370-372`; the sources table may accept unknown values.
- [general] `source-type-usage-completeness` — The sweep reported 81 matches but showed 30; retrieve the remainder to definitively rule out scoring consumers in `api.py` and elsewhere.

## Beliefs

- `scoring-ignores-source-type` — The only production scoring function, `reasons/embeddings.py:cosine_scores`, takes `(query, blobs, dim)` with no metadata input, and no observed code path lets `source_type` influence a score.
- `add-node-rejects-unknown-source-type` — `api.add_node` raises `ValueError("Invalid source_type '...'")` for any non-empty `source_type` outside `SOURCE_TYPES` (`api.py:370-372`), making "unknown" a write-time error rather than a scoring-time state.
- `empty-source-type-maps-to-absent` — The write path stores the metadata key only when truthy (`api.py:381-382`) while read paths default it to `""` (`api.py:3943`, `storage.py:90`), so empty and absent are indistinguishable to every consumer.
- `import-beliefs-bypasses-source-type-validation` — `import_beliefs.py:249-250` copies a claim's `source_type` into node metadata with only a truthiness guard, so markdown import can store values outside `SOURCE_TYPES` (testable by importing `- Source type: bogus`).
- `derive-auto-tags-derived-source-type` — The derivation pipeline stamps result nodes with `source_type="derived"` (`derive.py:663`), a member of `SOURCE_TYPES` per `test_all_valid_types`.
