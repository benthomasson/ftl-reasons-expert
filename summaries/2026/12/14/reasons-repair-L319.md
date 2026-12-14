---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Line 319 in reasons/repair.py

# Explanation of `reasons/repair.py:319`

```python
317      try:
318          search_results = json.loads(raw) if isinstance(raw, str) else raw
319      except (json.JSONDecodeError, TypeError):
320          search_results = []
```

Line 319 is the `except` clause of a small defensive parsing block. On its own it isn't a symbol, so the meaningful unit is the whole **try/except wrapper around deserializing search results** inside `_do_search_and_link`.

## Purpose

`search_fn(...)` is injectable (tests pass a fake; production passes an `api.search` wrapper). Its return contract is loose: it may return either **a raw JSON string** or **an already-parsed Python object**. This block normalizes that ambiguity and guarantees that `search_results` is at least iterable so the loop at line 323 (`for sr in search_results:`) cannot blow up on a malformed/empty response. Failing open to `[]` lets repair treat "the search produced garbage" the same as "the search produced nothing" — the caller collapses both to the `"no_candidates"` status downstream.

## Contract

- **Precondition (implicit):** `raw` is whatever `search_fn` returned. If it's a `str`, it must be JSON-decodable to a list of objects for full success. If it's a non-`str`, the code *assumes* it's already a list of dicts — but does not verify this.
- **Postcondition:** `search_results` is bound. If `raw` was a valid JSON string, it is the decoded list. If decoding raised `JSONDecodeError` or `TypeError`, it is `[]`. Otherwise it is `raw` unchanged.
- **Invariant:** The subsequent loop `for sr in search_results` expects each element `sr` to support `.get(...)`. This is *not* enforced — see "Assumptions not enforced" below.

## Parameters (of the enclosing function, `_do_search_and_link`)

| Name | Meaning |
|---|---|
| `belief_id` | The node id being repaired. |
| `node` | The belief's node dict (`text`, `justifications`, etc.). |
| `nodes` | Full network map `{id: node}`.
| `comment` | Review finding used to seed `extract_smuggled_claim`. |
| `model`, `timeout` | Passed through to LLM calls. |
| `db_path` | Database path for `api.search` / `api.add_justification`. |
| `dry_run` | If `True`, skip mutations. |
| `search_fn` | `callable(query, format=..., db_path=...) -> str | list`. **This is where `raw` comes from.** |
| `claim` (local) | Extracted smuggled claim passed to `search_fn`. |

## Return Value

Line 319 returns nothing itself; it's the exception handler. Its effect is that `search_results` becomes `[]`. `_do_search_and_link` as a whole returns a tuple `(status, claim, matched_ids, rationale)` — this block's failure mode surfaces as `("no_candidates", claim, [], "")` because `[]` produces no candidates.

## Algorithm

```python
raw = search_fn(claim, format="json", db_path=db_path)
try:
    search_results = json.loads(raw) if isinstance(raw, str) else raw
except (json.JSONDecodeError, TypeError):
    search_results = []
```

Case analysis on `raw`:

| `raw` type | Branch | Result |
|---|---|---|
| JSON string that decodes to a list | `isinstance` → `json.loads` succeeds | parsed list |
| Non-JSON string (`"oops"`, truncated JSON, HTML) | `isinstance` → `json.loads` raises `JSONDecodeError` | `[]` |
| Anything not a `str` (list, dict, None, int) | else-branch, no call | `raw` unchanged |

`TypeError` is **effectively unreachable** given the `isinstance(raw, str)` guard on line 318 — `json.loads` only raises `TypeError` for non-`str`/`bytes`/`bytearray` inputs, and that branch is skipped. It is defensive/legacy boilerplate.

## Assumptions not enforced by the type system

1. **`search_fn` return type**: The signature is untyped. If `raw` is `bytes`, the `isinstance(raw, str)` check is `False`, and `raw` is used *as-is*. Iterating over `bytes` yields ints, then `sr.get("id", "")` at line 324 raises `AttributeError` — not caught here.
2. **`search_fn` return shape**: If `raw` is a `dict`, the else-branch would put it directly into `search_results`; iterating yields string keys, and `sr.get(...)` fails with `AttributeError`. The code assumes non-string responses *are lists of dicts* but never asserts it.
3. **JSON payload shape**: Even a valid JSON string can decode to `null`, a number, or an object. The code assumes it decodes to a list.
4. Any exception other than `JSONDecodeError`/`TypeError` from `search_fn` itself (e.g., network errors) is **not** caught here — it propagates.

## Side Effects

- **No mutations.** This block is pure normalization. The one I/O call (`search_fn`) happens *before* the try block, so exceptions from the search itself bypass this handler.
- Line 319 itself executes only on parse failure; the sole state change is the reassignment `search_results = []`.

## Error Handling

Catches exactly two exception types:

- `json.JSONDecodeError` — malformed JSON from `search_fn`. **Swallowed silently**; the caller cannot distinguish "search returned `[]`" from "search returned garbage".
- `TypeError` — currently dead code due to the `isinstance(raw, str)` guard.

Any other exception (`AttributeError` on iterating a dict/bytes, `KeyError`, network errors) propagates to the caller. In `repair_beliefs`, that is caught by the outer `try/except Exception` around each belief and stored as `result["error"]`.

Note: this **exact** try/except block is duplicated verbatim in `repair_smuggled_beliefs` (~line 512). Both copies parse `search_fn` output the same way, so a bug fix or behavior change here should be mirrored there.

## Usage Patterns

Typically called through:

- `repair_beliefs(...)` — orchestrator that triages each invalid belief, then dispatches to `_do_search_and_link` when the triage pattern is `search_and_link`.
- `repair_smuggled_beliefs(...)` — the direct "just do search-and-link" variant, containing the same parse block.

Callers are not required to inspect `search_results` — they only see the resulting `status` (`"linked"`, `"no_candidates"`, `"no_match"`, `"extraction_failed"`, `"error"`). The parser is invisible to the caller.

Typical test injection:

```python
repair_beliefs(case, nodes, search_fn=lambda q, **kw: '[]')
repair_beliefs(case, nodes, search_fn=lambda q, **kw: [{"id": "x", "text": "..."}])
```

The `format="json"` argument is passed to `search_fn`, so production really returns a JSON string; the `else raw` branch exists primarily for tests that skip serialization.

## Dependencies

- **Stdlib:** `json` (`JSONDecodeError`, `loads`).
- **Internal:** `search_fn` (injected; defaults to `lambda q, **kw: api.search(q, include_out=True, **kw)` — imported lazily inside `_do_search_and_link` to avoid circulars).
- **Callers:** `repair_beliefs` and `repair_smuggled_beliefs`.

## Topics to Explore

- [function] `reasons/repair.py:_do_search_and_link` — The enclosing function; see how `search_results` feeds into the candidate filter loop at line 323.
- [function] `reasons/repair.py:repair_smuggled_beliefs` — Contains a **verbatim copy** of this try/except; keep the two in sync.
- [file] `reasons/api.py` — Where `api.search(...)` is defined; determines the real wire format of `search_fn`'s return value.
- [general] `search-result-deserialization` — The broader pattern of trusting looseness at serialization boundaries; consider typing `search_fn` to avoid the dict/bytes footguns.
- [function] `reasons/repair.py:parse_match_response` — A sister parser using `JSONDecoder.raw_decode` (more robust than bare `json.loads`); useful contrast.

## Beliefs

- `search-fn-may-return-str-or-list` — `search_fn` is expected to return either a JSON string or an already-parsed list; both are handled by the `isinstance(raw, str)` branch on line 318.
- `malformed-search-results-fail-open-to-empty-list` — A `JSONDecodeError` from `json.loads` silently sets `search_results = []`, causing `_do_search_and_link` to return `"no_candidates"` rather than raising.
- `typeerror-catch-is-defensive-only` — The `TypeError` arm of line 319 is unreachable given the `isinstance(raw, str)` guard, since `json.loads` only raises `TypeError` for non-str/bytes inputs.
- `non-string-search-results-are-assumed-to-be-list-of-dicts` — If `search_fn` returns a dict or bytes, the sibling loop at line 323 will raise `AttributeError` on `sr.get(...)`, which is not caught by line 319.
- `json-parse-error-handling-is-duplicated` — The same try/except pattern appears in both `_do_search_and_link` and `repair_smuggled_beliefs`, so any change must be applied twice.
