---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Line 255 in reasons/ask.py

## `reasons/ask.py:255` — `except (sqlite3.OperationalError, sqlite3.DatabaseError):`

This line is the exception handler for the `_search_source_chunks` helper. It is not a callable symbol; it is the `except` clause paired with the `try:` on line 253 and the guarded call on line 254. It defines **how** `_search_source_chunks` degrades when SQLite fails.

### 1. Purpose

Guard the one call the function makes into the SQLite/FTS5 layer:

```python
try:
    rows = search_source_chunks(question, sources_db, top_k)
except (sqlite3.OperationalError, sqlite3.DatabaseError):
    return ""
```

`search_source_chunks` opens `sources_db`, runs a `chunks_fts MATCH ?` query, and returns structured rows. Any `sqlite3.OperationalError` (e.g. missing file, missing FTS5 table, malformed MATCH, locked DB) or `sqlite3.DatabaseError` (e.g. corrupt DB) raised inside is converted by this clause into an **empty string**. The intent is defensive: a broken or absent `sources_db` should not crash the whole `ask()` pipeline; it should look like "no source excerpts retrieved."

### 2. Contract

- **Precondition (soft):** `sources_db` should be a path to a SQLite file containing `chunks` and `chunks_fts` tables. This is *not* enforced by types; the code assumes it and relies on this clause to hide any mismatch.
- **Postcondition (success path):** returns a markdown string built from rows, or `""` if there were zero rows.
- **Postcondition (failure path):** returns `""` — indistinguishable from the "no rows" case.
- **Invariant:** the connection opened inside `search_source_chunks` is always closed (its `try/finally` runs before any exception propagates to line 255), so the swallow here does not leak file handles.
- **Invariant (implicit):** callers must treat `""` as "no source context available," not as an error to retry.

### 3. Parameters

The `except` clause has no parameters of its own. For the enclosing function `_search_source_chunks(question, sources_db, top_k=10)`:

- `question` — free-form query string. Empty or stopword-only input causes `search_source_chunks` to short-circuit and return `[]` (no exception); `_search_source_chunks` then returns `""`.
- `sources_db` — path passed to `sqlite3.connect`. If it does not exist or is not a SQLite DB, `sqlite3.OperationalError` is raised and swallowed here.
- `top_k` — positive int passed to `LIMIT`. A negative/zero value is not validated; SQLite handles it on its own terms.

### 4. Return Value

Per branch of `_search_source_chunks`:

- Caught SQLite error → `""`.
- `search_source_chunks` returned `[]` → `""`.
- Otherwise → a `"\n\n---\n\n"`-joined markdown block of `### [i] filename [> section]\n\ntext` chunks.

Callers cannot distinguish **"DB broken"** from **"no matching chunks."** Every caller (`_fts_rag_answer`, the `simple` branch, and the tool-loop branch of `ask()`) treats the empty string as "no source context," which is fine for happy-path UI but obscures misconfiguration.

### 5. Algorithm

1. Enter `try:` and call `search_source_chunks(question, sources_db, top_k)`.
2. Inside `search_source_chunks`: tokenize `question` with `re.findall(r'\w+', ...)`, filter stopwords/short words, build `fts_query = '"w1" OR "w2" OR ...'`.
3. Open SQLite, `JOIN chunks_fts` with `chunks`, `MATCH ?`, `ORDER BY rank`, `LIMIT ?`, return list of dict rows. `finally: conn.close()`.
4. If a `sqlite3.OperationalError` or `sqlite3.DatabaseError` was raised anywhere in steps 2–3, control falls into line 255 and the function returns `""`.
5. If no exception, check `if not rows: return ""`.
6. Format surviving rows into markdown, return.

### 6. Side Effects

- The failing call opened a SQLite connection; the connection's `finally` guarantees it is closed before this `except` executes. No side effects remain.
- The swallowed exception is **not logged**. This is a deliberate "quiet degrade" — useful for interactive CLI, painful for debugging.

### 7. Error Handling

- **Caught here:** `sqlite3.OperationalError`, `sqlite3.DatabaseError`.
- **Redundant tuple:** `sqlite3.OperationalError` is a subclass of `sqlite3.DatabaseError` (per the Python sqlite3 hierarchy: `Error > DatabaseError > {DataError, OperationalError, IntegrityError, InternalError, ProgrammingError, NotSupportedError}`). The clause is therefore semantically identical to `except sqlite3.DatabaseError:`. It is a harmless readability smell.
- **Not caught here:** `sqlite3.InterfaceError` (subclass of `Error`, not `DatabaseError`), `sqlite3.Warning`, `ImportError` from `.api`, `TypeError` from regex misuse, `MemoryError` — all propagate.
- **Swallowed silently:** no wrapper, no log, no re-raise. The observable behavior is the same as "no results."

### 8. Usage Patterns

Called from two places in `ask()`:

- `_fts_rag_answer`: `context = _search_source_chunks(...)`. Empty → return `"No relevant documents found for this question."` to the user.
- `simple` and full tool-loop branches: `sources_context = _search_source_chunks(...)`; appended to belief context only if truthy.

Callers rely on the empty-string contract; they do **not** wrap this function in additional `try/except`. So if `_search_source_chunks`'s error domain ever widens (e.g. a `ProgrammingError` from a future schema bug), the caller will now crash — this line is the current safety net.

### 9. Dependencies

- **`sqlite3`** (stdlib) — for exception types only.
- **`search_source_chunks`** (same module, `reasons/ask.py`) — the actual DB I/O.
- **`.api._STOP_WORDS`** (imported inside `search_source_chunks`) — token filter list.

### Assumptions the type system does not enforce

- `sources_db` points to a live SQLite file with `chunks`/`chunks_fts` tables.
- The `sqlite3` module's exception hierarchy as of CPython ≥3.0 (matters for the redundancy).
- `search_source_chunks` never raises outside the `sqlite3.DatabaseError` subtree in normal operation — meaning any future bug in that function could unexpectedly surface to callers of `_search_source_chunks`.
- The distinction between "DB error" and "no data" is irrelevant to every current caller. This is a real design coupling — logging/metrics cannot tell them apart today.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — The chunk of logic that actually raises the errors being swallowed here; understanding its failure modes is the key to judging the catch.
- [file] `reasons/api.py` — Defines `_STOP_WORDS` and the FTS5 schema assumptions that make queries succeed or raise `OperationalError`.
- [function] `reasons/ask.py:_fts_rag_answer` — The primary consumer of `_search_source_chunks`; see how the empty-string contract becomes a user-visible "No relevant documents found."
- [general] `sqlite3-exception-hierarchy` — Understand `Error > DatabaseError > OperationalError` to see why the tuple is redundant and what subclass escapes.
- [general] `swallowed-exception-antipatterns` — Patterns for logging or sentinel-returning instead of silent `return ""` when the caller cannot distinguish error from empty.

## Beliefs

- `_search_source_chunks-swallows-sqlite-errors` — Line 255 catches `sqlite3.OperationalError` and `sqlite3.DatabaseError` from `search_source_chunks` and returns `""` without logging or re-raising.
- `except-tuple-is-redundant` — `sqlite3.OperationalError` subclasses `sqlite3.DatabaseError`, so the tuple is equivalent to `except sqlite3.DatabaseError:`.
- `_search_source_chunks-produces-empty-string-on-db-failure` — A missing, corrupt, or mis-schema'd `sources_db` yields the same empty-string result as "zero rows matched."
- `_search_source_chunks-does-not-catch-sqlite3-interface-error` — `sqlite3.InterfaceError` is a sibling of `DatabaseError` under `sqlite3.Error` and would propagate through this clause.
- `_fts_rag_answer-requires-non-empty-_search_source_chunks-output` — Empty output here causes `_fts_rag_answer` to return the literal user-facing message `"No relevant documents found for this question."`.
