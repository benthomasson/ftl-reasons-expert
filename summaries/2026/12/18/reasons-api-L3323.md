---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Line 3323 in reasons/api.py

# `reasons/api.py:3323` — OUT-hidden recording guard

```python
if out_ids and out_hidden is not None and (regex or re.search(r"\w", query)):
    _note_out_hidden(out_hidden, _filter(out_ids))
```

This line lives inside `search()` in `reasons/api.py`. It is a **guard clause** that decides whether the search should record the IDs of matching `OUT` beliefs into the caller's `out_hidden` side-channel, so a caller can later report "N more results were hidden because they are OUT."

## 1. Purpose

`search()` defaults to `include_out=False`, meaning `OUT` beliefs are dropped from results. When the caller wants to know *what was hidden* — e.g. to append a "…and N OUT results hidden" hint to a CLI/markdown output — they pass a mutable `list[str]` as `out_hidden`. Line 3323 is the gate that controls whether that side-channel is populated, and under what conditions. It exists to:

- Avoid computing and appending hidden IDs when the caller didn't ask (`out_hidden is None`).
- Avoid computing them on queries that are not "substantive" (no word characters) in FTS/substring mode — such queries (e.g. `":"`, `"..."`) commonly match a huge fraction of the network and would make the hidden count meaningless.
- Still populate them in `regex` mode, where even a pattern without literal word chars (e.g. `.*`, `^$`) is a meaningful query.

## 2. Contract

**Preconditions (implicit, not enforced by types):**
- Executed only in the SQLite path — the PostgreSQL branch returns early at the top of `search()`.
- Executed only when `include_out is False`; the whole block is inside `if not include_out:`.
- `net.nodes` is a dict keyed by node id (from `_with_network(db_path)`).
- `_filter` closes over the current `namespace`, `visible_to`, `tag`, `net`, and `db_path` so `_filter(out_ids)` yields exactly the ids that `search(include_out=True)` would have returned, minus OUT-excluded pagination.
- If `out_hidden` is not `None`, it must support `+`/`extend` semantics (it's used as `list[str]`).

**Postconditions:**
- If all three conditions hold, `out_hidden` is extended in place with the filtered OUT ids. Otherwise `out_hidden` is untouched.
- No exception is raised when the conditions don't hold; the failure to record is silent.
- The recorded ids are **pre-pagination**: they are the OUT matches after `_filter`, before `offset`/`limit` are applied.

**Invariants:**
- `out_hidden` content is always a subset of the OUT matches of the raw search (`matched_ids` before the OUT filter on lines 3325-3326).
- Recorded ids respect `namespace`, `visible_to`, and `tag` filters identically to non-OUT result filtering.

## 3. Parameters (evaluated in condition order)

| Name | Type | Meaning | Edge case |
|---|---|---|---|
| `out_ids` | `list[str]` | OUT nodes among the raw `matched_ids` (FTS, OR, regex, or substring results). Computed on lines 3321-3322. | Empty if there are no OUT matches → whole condition short-circuits false; no work done. |
| `out_hidden` | `list[str] \| None` | Caller-owned accumulator for hidden ids. | `None` is the default and disables the feature. |
| `regex` | `bool` | Whether the query was interpreted as a regex (set by the caller of `search()`). | Truthy → skip the `re.search` character check entirely. |
| `query` | `str` | The raw search query. | `re.search(r"\w", query)` fails (returns `None`) for queries with no Unicode word characters (e.g. `":"`, `"***"`, `""`). Empty string → `False`. |

Note: `re.search(r"\w", query)` uses Python 3 defaults, so `\w` matches Unicode letters/digits/underscore, not only ASCII.

## 4. Return Value

None (it is a statement). Its only output is the potential mutation of `out_hidden`, performed by `_note_out_hidden`:

```python
def _note_out_hidden(out_hidden, ids):
    if out_hidden is not None:
        out_hidden.extend(ids)
```

Note the redundancy: `_note_out_hidden` re-checks `out_hidden is not None`. The outer check on line 3323 is a **short-circuit optimization**, so `_filter(out_ids)` isn't run when there's nowhere to put the result. `_filter` can hit the database (`_filter_by_tags`) — so this short-circuit saves real work.

## 5. Algorithm

1. Determine the raw candidate set in the branches above (regex / OR / FTS-then-substring).
2. If `include_out` is `False` (line 3320), branch into the OUT-hidden handling.
3. Line 3321-3322: compute `out_ids` — every matched id that is *known to `net.nodes`* and whose truth value is `"OUT"`. Nodes not in `net.nodes` (e.g. from FTS but dropped by the graph) are skipped.
4. Line 3323: three predicates **ANDed in this order**:
   - `out_ids` — must be nonempty.
   - `out_hidden is not None` — caller must have opted in.
   - `(regex or re.search(r"\w", query))` — in regex mode always true; otherwise true only if the query contains at least one word character.
5. Line 3324: `_filter(out_ids)` — re-applies namespace, `visible_to`, and tag filters to the OUT ids (same filters the non-OUT path will apply to `matched_ids`), then appends to `out_hidden`.

Python's `and` short-circuits, so `re.search` is skipped when `out_ids` is empty or `out_hidden` is `None`.

## 6. Side Effects

- Mutates the caller's `out_hidden` list in place via `extend`. **Appends**, does not replace — if the caller passed a pre-populated list, existing entries are preserved.
- Indirect I/O: `_filter(out_ids)` can call `_filter_by_tags` → `_get_node_tags` → a short-lived `sqlite3.connect` when `tag` is truthy. This only runs when the outer guard allows it.
- No writes, no network, no exception side effects.

## 7. Error Handling

- The condition itself is defensive; a false predicate is a silent no-op (no error reported if `out_hidden` wasn't populated).
- Potential exceptions if the caller violates the (loosely typed) contract:
  - `AttributeError` if `out_hidden` is not list-like (has no `extend`) — would occur inside `_note_out_hidden`.
  - `TypeError` from `re.search` if `query` is not a string (e.g. `bytes`).
  - `KeyError` is not expected here because `out_ids` was built with `nid in net.nodes` filtering first.
  - `_filter_by_tags` may raise if `tag` has the wrong shape (e.g. not a `dict[str, list[str]]`), but that would also have failed later on `matched_ids = _filter(matched_ids)`.
- No exceptions are raised on the normal negative path.

## 8. Usage Patterns

Typical callers:
- CLI code that wants to render something like `"Found 12 results (5 OUT results hidden — use --include-out)"`, so it does:
  ```python
  hidden: list[str] = []
  out = search("auth flow", out_hidden=hidden)
  if hidden:
      out += f"\n({len(hidden)} matching OUT beliefs hidden)"
  ```
- LangGraph/tool wrappers that need to know which belief IDs were dropped by the `include_out=False` default, so they can decide whether to re-run with `include_out=True`.

Obligations on callers:
- Pass a real `list[str]` (or `None`).
- Do not assume `out_hidden` is populated when the query is punctuation-only or empty in non-regex mode — this is intentional. The `search()` docstring calls this out explicitly: *"nothing for a query without word characters unless regex is set."*
- Do not assume the hidden list is paginated. It is populated from all matched OUT ids before `offset`/`limit`.

## 9. Dependencies

- `re` (module-level import): `re.search(r"\w", query)`.
- `_note_out_hidden` (same file) — the trivial `list.extend` helper.
- The `_filter` closure — which itself calls `_is_visible` for `visible_to` and `_filter_by_tags` (→ `_get_node_tags` → `sqlite3`) for `tag`.
- `_with_network(db_path)` provides `net`, whose `.nodes` dict and truth values feed `out_ids`.

**Assumptions not enforced by the type system:**
- `out_hidden` is a mutable list; passing a tuple/immutable sequence would raise at `extend` time.
- `net.nodes[nid].truth_value` is a plain string `"IN"`/`"OUT"`; nothing in the signature guarantees this.
- The `regex` flag tracks the search mode selected earlier in the function; if a future branch is added that doesn't preserve this correspondence, the guard would silently skip populating `out_hidden`.
- `_filter(out_ids)` filtering is considered *the same filter* the caller cares about; there is no separate "pre-filter"/"post-filter" toggle.

## Topics to Explore

- [function] `reasons/api.py:_note_out_hidden` — The tiny helper that actually mutates the caller's `out_hidden`; worth understanding as the sole side-effect point for the hidden-ids protocol.
- [function] `reasons/api.py:_fts_search` — Explains *why* the `\w` word-character guard exists: no-word-char queries extract no FTS terms and fall through to `_substring_search`, which can match many nodes, making the hidden count nonsensical.
- [function] `reasons/api.py:search` — The full function containing this guard; read the whole thing to see where `out_hidden` is consumed and how the OUT-exclusion interacts with pagination and neighbor expansion.
- [function] `reasons/api.py:_filter_by_tags` — The tag-filtering path reached by `_filter(out_ids)`; relevant because it opens an SQLite connection, which is exactly the work this guard short-circuits.
- [general] `out-hidden-caller-convention` — How CLI/tool surfaces (e.g. `compact()`, CLI markdown renderers) consume `out_hidden` to produce the "hidden OUT results" hint; worthwhile to see the end-to-end convention.

## Beliefs

- `out-hidden-is-opt-in` — When `out_hidden` is `None` (the default), no OUT ids are ever recorded, even if the query matched OUT nodes.
- `out-hidden-requires-word-character` — In non-regex mode, `out_hidden` is populated only when the query contains at least one Unicode word character; a punctuation-only or empty query leaves it untouched.
- `out-hidden-appends-not-replaces` — `_note_out_hidden` calls `extend` on the caller's list, so pre-existing entries survive the search call.
- `out-hidden-respects-filters-before-pagination` — Ids appended to `out_hidden` pass through the same namespace / `visible_to` / `tag` filters as non-OUT results and are captured before `offset`/`limit` are applied.
- `regex-mode-bypasses-word-char-check` — When `regex=True`, the `re.search(r"\w", query)` predicate is short-circuited, so regex patterns with no literal word characters still populate `out_hidden`.
