---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Function: _warn_regex_experimental in reasons/api.py

# `_warn_regex_experimental` — `reasons/api.py`

## Purpose

A tiny, single-job helper that prints a one-line advisory to **standard error** whenever a caller reaches the regex code path in `search()`. Regex search in this system is implemented as a plain Python `re.compile(...).search(...)` loop over every node (`_regex_search`), so it is **O(nodes)** and can be visibly slow on large networks — the warning exists to set that expectation without blocking the call.

The function is deliberately trivial: it is *not* a logger call, not a decorator, not a context manager. Its only reason to be a named function (rather than an inline `print`) is so that the caller site (`search`) reads as an intent statement ("warn about regex being experimental") and so tests can monkeypatch/stub the behavior.

## Contract

- **Preconditions:** none. It can be called at any time from any thread.
- **Postconditions:** exactly one line has been written to `sys.stderr`. No return value, no state mutation, no DB access.
- **Invariants:** does not modify the network, does not change truth values, does not touch the module-level `_network_cache`, does not raise under normal circumstances.

## Parameters

None. The function takes no arguments and returns nothing (`-> None`).

The fixed message is:

```
⚠️  Regex search is experimental and may be slow on large networks.
```

Note the **two spaces after the warning emoji** — one is the emoji's own space, the second is a deliberate separator so the text does not hug the glyph on terminals that render `⚠️` as a wide character.

## Return Value

`None`. The function's only observable output is the side effect on stderr. There is nothing for the caller to inspect; if the caller needed to know whether regex is "safe" or "fast", this function does not tell it.

## Algorithm

Trivial, in three steps:

1. `import sys` — re-import inside the function body.
2. Construct the string literal (with the emoji prefix).
3. `print(..., file=sys.stderr)` — write to stderr, appending a newline.

That's it. There is no branching, no error handling, no formatting of the `query` being searched.

## Side Effects

- **I/O:** one write to `sys.stderr`. Because stderr is usually unbuffered or line-buffered, the warning normally appears in the terminal immediately — this is why the caller does not need to flush.
- **No** mutation of globals, caches, or the `Network` object.
- **No** logging record is produced — the module-level `logger = logging.getLogger(__name__)` is defined but bypassed here. Applications that configure logging to capture warnings (via a `StreamHandler` bound to stderr) will get the raw print, *not* a `logging` record, and cannot suppress it via `logging.disable` or a log level.

## Error Handling

None. There is **no `try/except`** and no fallback encoding. Two failure modes are possible (both pre-existing, both rare):

1. **`UnicodeEncodeError`** — if `sys.stderr`'s text encoding cannot represent `⚠️` (U+26A0 U+FE0F). This occurs on some Windows consoles defaulting to `cp1252`, and on a few restricted CI log streams. Since the function is called *before* the actual regex search, an encoding failure here prevents the search from running at all.
2. **`AttributeError`/`OSError`** — e.g., if `sys.stderr` has been closed by the embedding process (frozen executables, some embedded Python hosts). Not handled.

Both would propagate to the caller. The code assumes a "normal" terminal-backed `stderr`.

## Usage Patterns

There is exactly **one** caller in the file — the `search()` API:

```python
with _with_network(db_path) as net:
    if regex:
        _warn_regex_experimental()
        matched_ids = _regex_search(query, net)
    elif "|" in query:
        matched_ids = _or_search(query, db_path, net)
    else:
        matched_ids = _fts_search(query, db_path)
        ...
```

Consequences of this placement:

- **Only fires on the SQLite backend.** At the top of `search()`, `if pg_conninfo: return _pg_dispatch(..., "search", ...)` short-circuits to PostgreSQL, so PostgreSQL callers never see the warning.
- **Fires before validation.** `_regex_search` raises `ValueError` for an invalid pattern, but the warning is emitted *first*, so a user typing a malformed regex sees the "experimental" warning and the `ValueError` back-to-back.
- **Not honored by other search surfaces.** `lookup()` and the FTS path in `search()` never call this; only the `regex=True` branch does.
- **No opt-out.** There is no `quiet`, no `--no-warn` flag threading through to this function, and no way to route it into the logging pipeline. Embedding applications that only want `logger.warning` records cannot intercept this call without monkeypatching.

## Dependencies

- `sys` from the standard library. **The local `import sys` is redundant** — `sys` is already imported at the top of `reasons/api.py` and used elsewhere (e.g., in `check_stale`, `challenge`, `review_premises`). The local import is a residue of a refactor and has no functional effect.
- The caller (`search`) and, transitively, `_regex_search` — but this function does not invoke either.
- OS/locale encoding contract of the process's `sys.stderr` (implicit, not enforced).

## Assumptions not enforced by the type system

- The signature says `-> None`, but it does not say "never raises." A `UnicodeEncodeError` will escape.
- There is no indication that the output must be a *human-readable warning*, no structured/typed return, no error code — callers like `search()` treat it as a fire-and-forget side effect.
- The module already has a `logger`; nothing in the type system prevents future refactors from switching the `print` to `logger.warning` (which would be more consistent with other I/O-adjacent warnings in the file, e.g. `classify_defeat_reason_types` and `check_stale`).
- `sys.stderr` being usable is an implicit runtime contract; a stub or mocked `sys` in tests (or a subprocess with a broken stderr) would violate it.

## Topics to Explore

- [function] `reasons/api.py:search` — The sole caller; shows how `regex=True` sits in the search pipeline alongside FTS, OR-pipe, and neighbor expansion.
- [function] `reasons/api.py:_regex_search` — The actual pattern-matching implementation the warning is gating; validates the `ValueError` behavior for bad patterns.
- [file] `reasons/api.py` — Look at how sibling warnings (`classify_defeat_reason_types`, `check_stale`, etc.) use `sys.stderr` vs. `logger`; the inconsistency here is a candidate for refactor.
- [general] `stderr-encoding-in-ci` — The implicit assumption that `sys.stderr` can encode `⚠️`; worth testing in a `PYTHONIOENCODING=ascii` environment.
- [general] `warning-suppression-contract` — How a CLI wrapper (`reasons/cli.py` or `__main__`) would need to be modified to add a `--quiet` flag that suppresses this class of print-based warnings.

## Beliefs

- `regex-warning-targets-stderr` — `_warn_regex_experimental` writes its message to `sys.stderr` via `print(..., file=sys.stderr)`, never to stdout and never through the module-level `logger`.
- `regex-warning-precedes-matching` — The warning is emitted before `_regex_search` runs, so an invalid regex still shows the experimental warning before raising `ValueError`.
- `regex-warning-only-on-sqlite-backend` — `_warn_regex_experimental` is called only from the SQLite branch of `search()`; `pg_conninfo` dispatch bypasses it entirely.
- `sys-import-inside-function-is-redundant` — `sys` is already imported at the top of `reasons/api.py`, so the local `import sys` inside `_warn_regex_experimental` has no functional effect.
- `regex-warning-uses-unicode-emoji` — The literal message contains `⚠️` (U+26A0 U+FE0F), which can raise `UnicodeEncodeError` on stderr streams whose encoding cannot represent it.
