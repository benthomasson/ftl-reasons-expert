---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Line 943 in reasons/pg.py

# `line 943`: `from reasons.api import _STOP_WORDS`

This is a **deferred (function-local) import** inside the `lookup` method of `PgApi`. It is not the definition of `_STOP_WORDS`; it is a *use-site reference* to a constant that lives in a sibling module.

---

## 1. Purpose

Within `lookup`, the method performs an "all-terms substring search" over belief blocks. To build `query_terms`, it splits the user query into words and drops any that are **English stop words** ("the", "of", "and", ...) so the search focuses on meaningful tokens:

```python
query_terms = [t.lower() for t in raw_terms
               if t.lower() not in _STOP_WORDS and len(t) > 1]
```

The `from reasons.api import _STOP_WORDS` on line 943 is what supplies that filter set.

The import is placed **inside** `lookup` (rather than at the top of `reasons/pg.py`) for two reasons:

1. **Break a circular-import hazard.** `reasons.api` is the higher-level façade (the file already imports *from* it in two other methods — `list_negative` → `NEGATIVE_TERMS`, `_CLASSIFY_PROMPT`, `_BATCH_SIZE`, and `topics` → `_TOPIC_STOP_WORDS`). It is very likely that `reasons/api.py` imports `reasons.pg` at module load to construct `PgApi`. A top-level `import reasons.api` inside `reasons.pg` would then deadlock/raise on first import. Moving it into function bodies defers resolution until call time, after both modules have fully initialized.
2. **Avoid the import cost on backend construction.** `PgApi.__init__` runs for anyone who uses the PostgreSQL backend; the stop-word set is not needed until `lookup` is actually exercised.

The leading underscore in `_STOP_WORDS` signals "private," so `reasons/pg.py` is knowingly coupling to an internal detail of `reasons.api`.

---

## 2. Contract

- **Binding produced:** the module-level name `_STOP_WORDS` from `reasons.api` is bound into the *local* scope of `lookup`'s frame.
- **Preconditions (implicit, not enforced):**
  - `reasons.api` is importable (no circular dependency at *call* time).
  - `reasons.api._STOP_WORDS` exists.
  - It is a container supporting `x in container` — set, frozenset, dict (keys), or even list.
  - Its members are lowercase strings, matching the `.lower()` applied to query terms.
  - It is not `None`.
- **Postconditions:** after line 943 executes successfully, `_STOP_WORDS` is usable for membership tests. If the import fails, the method raises and `lookup` does not proceed.
- **Invariants assumed but not typed:** query terms are lowercased *before* comparing against `_STOP_WORDS`, so `_STOP_WORDS` must contain lowercase entries only.

---

## 3. Parameters

The `import` statement itself takes no parameters. The symbol `_STOP_WORDS` that it provides is expected to be:

| Aspect | Expectation |
|---|---|
| Type | Unspecified; set/frozenset/dict/list all work for `not in` |
| Contents | Lowercase English stop words, e.g. `"the"`, `"of"`, `"a"` |
| Length | Small (tens to low hundreds) so membership checks are O(1) for hash-based containers |
| Mutability | Not mutated by `lookup`; read-only usage |

Natural edge cases:
- If all query terms are stop words, `query_terms` becomes `[]` and the code falls back to "only length-filtered" terms (`if not query_terms:`).
- If a term is uppercase (e.g. `"The"`), lowering happens first, so `_STOP_WORDS` correctly filters it.

---

## 4. Return Value

The import statement returns nothing to a caller. Its observable output is the **bound local name** `_STOP_WORDS`. On failure it raises; there is no fallback (`lookup` is not tolerant of `_STOP_WORDS` being absent).

The *enclosing* `lookup` returns:
- A multi-line `str` describing matches (default and relax modes), or
- The literal `f"No beliefs found matching '{query}'"` when no matches are found, or
- It will raise `ImportError` if `reasons.api._STOP_WORDS` cannot be resolved.

Callers of `lookup` must therefore tolerate a plain string return **or** an exception from `reasons.api`.

---

## 5. Algorithm (executed by line 943 in context)

1. `lookup` is invoked with `query`.
2. Python resolves `reasons.api` — if not already in `sys.modules`, it executes `reasons/api.py` top-level code (which, importantly, is *now* safe because we are past module initialisation).
3. The attribute `_STOP_WORDS` is read from that module.
4. It is bound to a local `_STOP_WORDS` in the `lookup` frame.
5. `re.findall(r'\w+', query)` splits the query into word characters.
6. Each raw term is lowercased; terms in `_STOP_WORDS` and terms of length ≤ 1 are dropped.
7. If every term was filtered out, the fallback rebuilds terms from length > 1 only (skipping stop-word filtering entirely).
8. The rest of `lookup` proceeds to scan belief blocks and apply progressive relaxation.

---

## 6. Side Effects

- **Module import side effects:** the first time this line executes in a process, `reasons.api` (and anything it imports transitively, e.g. `NEGATIVE_CLASSIFY_PROMPT`, HTTP/LLM helpers) runs its top-level code. Thereafter it's a no-op lookup in `sys.modules`.
- **`sys.modules` keys:** `reasons.api` becomes (or stays) populated in `sys.modules`.
- **No DB / network / file I/O** from this line itself.
- **No mutation** of `_STOP_WORDS`; the local binding is read-only in `lookup`.
- **Frame cost:** negligible — one dictionary lookup per call once cached.

---

## 7. Error Handling

- **`ImportError` / `ModuleNotFoundError`** — `reasons.api` cannot be imported (missing package, broken dependency, circular import at call time). Not caught in `lookup`; propagates to the caller.
- **`ImportError` with "cannot import name '_STOP_WORDS'"** — the symbol was renamed/removed from `reasons.api`. This is the *real* failure mode the code is exposed to if `reasons/api.py` is refactored.
- **`AttributeError`** is not raised here — `from X import Y` raises `ImportError`, not `AttributeError`.
- **No fallback set.** Unlike some libraries which ship a local default stop-word set, this code hard-depends on `reasons.api._STOP_WORDS` staying present.

---

## 8. Usage Patterns

- Called implicitly every time `lookup(query, ...)` is invoked on a `PgApi` instance.
- Not meant to be used outside `lookup`; nothing else in the method needs `_STOP_WORDS`.
- **Caller obligations:**
  - Ensure `reasons.api` imports cleanly — if `reasons.pg` and `reasons.api` ever form a true cycle at module-init time, this runtime import will also fail, because by then Python will still need `reasons.api` fully populated before binding `_STOP_WORDS`.
  - Any rename of `_STOP_WORDS` in `reasons/api.py` breaks `lookup`. A test on `lookup` (or a shared `stopwords` module) guards against this.
- The identical pattern appears at `list_negative` (imports `NEGATIVE_TERMS`, `NEGATIVE_CLASSIFY_PROMPT`, `NEGATIVE_BATCH_SIZE` from `.api`) and `topics` (imports `_TOPIC_STOP_WORDS`). These should be co-considered if refactoring; a cleaner alternative is a small `reasons/stopwords.py` with both `_STOP_WORDS` and `_TOPIC_STOP_WORDS` that neither `api` nor `pg` imports cycle-risquely.

---

## 9. Dependencies

- **`reasons.api`** — sibling module in the same package; provides `_STOP_WORDS`. Also poked at by `list_negative` and `topics`.
- **Python import system** (`sys.modules` cache) — makes repeated calls cheap.
- **No DB / psycopg dependency** — this import is purely for a static vocabulary set.
- **Implicit reciprocal assumption:** that `reasons.api` transitively imports `reasons.pg` (otherwise `lookup` could safely import `_STOP_WORDS` at module level). Worth verifying before "cleaning up" this pattern.

### Assumptions not enforced by the type system

1. `_STOP_WORDS` contains **lowercase** strings — because `pterm.lower()` is done only on the *query* side.
2. `_STOP_WORDS` is a hash-based container (or at least cheap enough for repeated `in`) — big list would silently degrade performance O(n·m) per query.
3. `_STOP_WORDS` is **stable across calls** — the code reads it once per call, so replacing it mid-process is visible immediately, but the method has no snapshot semantics.
4. `reasons.api` does **not** import `reasons.pg` *and* call `PgApi.lookup` during module load — other cycle variants could still hit `ImportError`.
5. `_STOP_WORDS` is not `None` — no `or set()` fallback exists.

---

## Topics to Explore

- [function] `reasons/api.py:_STOP_WORDS` — Where the filter set is defined, and whether `reasons.api` imports `reasons.pg` (the reason this import is deferred)
- [function] `reasons/pg.py:lookup` — The full progressive-relaxation logic built on top of `_STOP_WORDS`
- [function] `reasons/pg.py:topics` — Sibling method sharing the same deferred-import pattern with `_TOPIC_STOP_WORDS`
- [general] `circular-import-avoidance` — Why `reasons.pg` defers `reasons.api` imports to call sites rather than top-of-file
- [file] `reasons/api.py` — Verify whether it imports `reasons.pg`, confirming the cycle the local import breaks

## Beliefs

- `lookup-defers-stop-words-import-to-avoid-circular-import` — The `_STOP_WORDS` import sits inside `lookup` because `reasons.api` likely imports `reasons.pg` at module load
- `stop-words-are-private-symbol` — `_STOP_WORDS` is underscore-prefixed in `reasons.api`, so `reasons.pg` depends on an internal implementation detail rather than a public API
- `stop-word-filter-compares-lowercased-query-terms` — Query terms are `.lower()`ed before the `not in _STOP_WORDS` check, so `_STOP_WORDS` must contain lowercase entries only
- `lookup-falls-back-to-length-only-filtering` — If every term is a stop word, `query_terms` is rebuilt from terms with `len(t) > 1`, bypassing the stop-word set
- `stop-words-import-runs-on-first-lookup-only` — The import executes on the first `lookup` call; subsequent calls hit the `sys.modules` cache and are effectively free
- `lookup-raises-if-stop-words-missing` — No fallback exists: if `reasons.api._STOP_WORDS` is missing or `reasons.api` fails to import, `ImportError` propagates out of `lookup`
