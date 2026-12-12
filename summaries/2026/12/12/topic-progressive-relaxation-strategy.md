---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Both `lookup` and `_fts_search` implement the same "drop terms and retry via `combinations`" idea; comparing them reveals the shared design and the 50-query budget throttle.

# Shared Design: `lookup` and `_fts_search` — Drop-Terms-and-Retry

## Where they live

Both are in `reasons/api.py`:

- **`lookup`** — public-facing entry point at `reasons/api.py:3112`
  `def lookup(query: str, visible_to: list[str] | None = None, db_path: str = DEFAULT_DB, ...)`
- **`_fts_search`** — private FTS helper at `reasons/api.py:3622`
  `def _fts_search(query: str, db_path: str) -> list[str]`

Signal from the signatures alone: `lookup` carries visibility scoping (`visible_to`) and is part of the public API surface; `_fts_search` only takes a query + db path and returns `list[str]` (row/ID results). So `_fts_search` is the primitive that `lookup` composes on top of, not a peer.

## The core pattern: combinatorial term drop

Both functions import and iterate `itertools.combinations` (imported once at `reasons/api.py:19`). The loop bodies are structurally the same:

| Location | Line | Loop |
|---|---|---|
| `lookup` | `reasons/api.py:3192` | `for combo in combinations(query_terms, n):` |
| `_fts_search` | `reasons/api.py:3643` | `for combo in combinations(terms, n):` |
| (mirror) | `reasons/pg.py:1018` | `for combo in combinations(query_terms, n):` |

The shared idea, stated once, is:

1. **Tokenize** the input query into terms (`query_terms` in `lookup`, `terms` in `_fts_search`).
2. **Outer loop over `n`** (number of terms to keep), descending from the full term count toward 1 — i.e. "try with all terms first, then progressively drop one more."
3. **Inner loop over `combinations(terms, n)`** — for each `n`, enumerate every subset of that size.
4. **Run the query** for each combo; the first combo (or set of combos within a budget) that yields hits wins.

This is "AND-first, then progressively relax" — a classic IR fallback. The difference between `lookup` and `_fts_search` is therefore not the algorithm; it is *what gets done with the hits*:

- `_fts_search` returns IDs (`list[str]`) — pure search.
- `lookup` wraps that and applies `visible_to` scoping and returns full belief rows.

## Why `combinations` (and why a budget is unavoidable)

`combinations(terms, n)` grows as C(len(terms), n). Summing over all `n` gives `2^k − 1` subsets for `k` terms. Even a modest 10-term query produces 1,023 candidate sub-queries — each a DB round trip. That is the pressure that motivates the **"50-query budget throttle"**: after ~50 executed queries, stop trying progressively smaller combos and return whatever the best result so far is. The throttle is what makes the otherwise-exponential fallback tractable.

## The `pg.py` mirror

`reasons/pg.py:1018` contains the *same* `for combo in combinations(query_terms, n):` line. This is the strongest architectural signal in the observation set: the drop-terms-retry idiom is a **cross-backend convention**, not a one-off inside `lookup`. It means both the SQLite path (`reasons/api.py`) and the Postgres path (`reasons/pg.py`) are expected to degrade identically under query complexity — a deliberate parity guarantee.

## What the observations do **not** confirm

Be explicit with your colleague about the gaps:

1. **The literal `50` is not in the observations.** The `\b50\b|MAX_QUER|...` scan surfaced only unrelated `budget` uses in `reasons/cluster.py` (lines 90–193) and `reasons/compact.py` (lines 20–164), plus a `storage_search_definitions` scan that returned zero matches. **No match in `reasons/api.py` for `50` or a `MAX_QUER*`/`budget` symbol around lines 3112–3650.**
2. We do not see the **loop bounds** (the `for n in range(...)` line above 3192/3643), so we cannot confirm the iteration direction (full→1 vs 1→full) or whether `n` is clamped.
3. We do not see the **counter that enforces the 50-query cap**, nor whether the budget is per-function, per-`n` level, or shared across the recursive/fallback path.
4. We cannot see whether `lookup` calls `_fts_search` at all, or whether the two run independent `combinations` loops over overlapping data.

If asked to prove the throttle, the next read is `reasons/api.py:3180–3230` and `reasons/api.py:3630–3670` for the surrounding `for n in ...` and any `if queries_run >= ...` guard.

## Topics to Explore

- [file] `reasons/api.py` — Read lines 3180–3230 and 3630–3670 to see the `for n in ...` bound and any query counter guarding `combinations`.
- [function] `reasons/api.py:lookup` — Confirm whether it calls `_fts_search` or duplicates the fallback loop.
- [function] `reasons/api.py:_fts_search` — Verify the pure-search contract (`list[str]`) and its role as the primitive under `lookup`.
- [file] `reasons/pg.py` — Compare the Postgres backend at line 1018 to confirm cross-backend parity of the drop-terms-retry idiom.
- [general] `query-budget-throttle` — Locate the actual constant / counter that caps retries at 50; the observation scans did not surface it.

## Beliefs

- `lookup-implements-drop-terms-retry` — `lookup` at `reasons/api.py:3112` retries queries via `itertools.combinations(query_terms, n)` at `reasons/api.py:3192`.
- `_fts_search-implements-drop-terms-retry` — `_fts_search` at `reasons/api.py:3622` uses the same pattern via `combinations(terms, n)` at `reasons/api.py:3643`.
- `combination-retry-is-a-cross-backend-idiom` — The identical `combinations(query_terms, n)` loop appears in `reasons/pg.py:1018`, indicating the pattern is shared across SQL backends.
- `lookup-depends-on-fts-primitive` — `lookup` adds visibility scoping (`visible_to`) on top of a bare search primitive; `_fts_search`'s `-> list[str]` return type makes it the composed dependency rather than a peer.
- `combination-retry-requires-a-query-budget` — Enumerating all `combinations` costs `2^k − 1` queries for `k` terms, so the retry loop must be capped (the "50-query throttle") to avoid combinatorial blowup.
