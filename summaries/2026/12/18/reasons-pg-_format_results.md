---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: _format_results in reasons/pg.py

## Purpose

`_format_results` is a small, private dispatch helper on `PgApi`. It takes search results already collected by `PgApi.search` and chooses one of four string formatters based on the requested `format`.

It exists to keep `search()` focused on querying/filtering/neighbor expansion while centralizing presentation-format selection in one place. It is not a general-purpose formatter itself; it delegates to `_format_json`, `_format_minimal`, `_format_compact`, or `_format_markdown`.

An important context detail: `PgApi.search` handles `format == "dict"` itself before calling `_format_results`. So `_format_results` only handles string-output formats, and `"dict"` would actually fall through to markdown if passed here.

## Contract

### Preconditions

- `matched` is expected to be a list of dicts for nodes that matched the search.
- `neighbors` is expected to be a list of dicts for related/neighbor nodes.
- In the normal `search()` flow, `matched` is non-empty before `_format_results` is called, because `search()` returns `"No results found."` earlier when filtering produces no matches.
- `neighbors` may be empty.
- Each result dict is expected to contain the keys required by the selected formatter:
  - `_format_json`: `id`, `text`, `truth_value`; `source` is accessed with `.get()`.
  - `_format_minimal`: `text` only.
  - `_format_compact`: `id`, `text`, `truth_value`.
  - `_format_markdown`: `id`, `text`, `truth_value`; `source` is optional on matched nodes.
- `format` is expected to be a lowercase string such as `"json"`, `"minimal"`, `"compact"`, or `"markdown"`.
- Case-sensitive matching is used. `"JSON"` is not recognized and falls back to markdown.
- Unknown values, including `None`, `"dict"`, or `"JSON"`, silently fall back to markdown.

### Postconditions

- Returns a `str` under normal, valid inputs.
- Does not mutate `matched`, `neighbors`, or `format`.
- Performs no database access, cursor use, commits, logging, or I/O.
- Dispatches to exactly one formatter.
- The `else` branch makes the dispatch total: every unrecognized format gets markdown.

## Parameters

### `matched`

List of matched-node result dicts. In the `search()` path these entries include:

```python
{
    "id": ...,
    "text": ...,
    "truth_value": ...,
    "source": ...,
    "metadata": ...,
}
```

The formatters ignore `metadata`. Depending on the formatter, some keys are mandatory and some are optional.

### `neighbors`

List of neighbor-node result dicts from `_expand_neighbors`. They are already visibility-filtered by `search()`/`_expand_neighbors`. Typical entries have `id`, `text`, `truth_value`, `source`, and `metadata`.

### `format`

A string selecting the output formatter. Exact comparisons are made against:

- `"json"`
- `"minimal"`
- `"compact"`

Anything else, including `"markdown"`, is sent to `_format_markdown` via the `else` branch.

## Return Value

Always returns a string in normal operation:

- `"json"` → JSON-encoded string via `_format_json`.
- `"minimal"` → plain text via `_format_minimal`.
- `"compact"` → compact text via `_format_compact`.
- any other value → Markdown via `_format_markdown`.

Specific helper behavior:

- `_format_json` returns a JSON array string. Matched nodes have `"match": True`; neighbor nodes have `"match": False` and `"relation": "neighbor"`. It does not return a Python dict.
- `_format_minimal` returns matched texts, then neighbor texts if present. It returns `""` if both lists are empty.
- `_format_compact` returns one-line `[STATUS] id — text` entries for matched and neighbor nodes. If there are no lines, it returns `"No results found."`
- `_format_markdown` returns Markdown sections with headings and optional source, then a related-nodes section if neighbors exist. It returns `""` if both lists are empty.

The caller, `search()`, normally returns this string directly to its caller.

## Algorithm

1. Compare `format` exactly to `"json"`.
   - If equal, call `_format_json(matched, neighbors)` and return its result.
2. Otherwise compare to `"minimal"`.
   - If equal, call `_format_minimal(matched, neighbors)`.
3. Otherwise compare to `"compact"`.
   - If equal, call `_format_compact(matched, neighbors)`.
4. Otherwise call `_format_markdown(matched, neighbors)`.

There is no validation pass, no normalization of `format`, and no checking of whether `matched` or `neighbors` contain the required keys.

## Side Effects

None.

- No database reads or writes.
- No transaction commit or rollback.
- No logging.
- No mutation of input lists or dicts.
- No file or network I/O.
- The only internal external dependency is `json.dumps` inside `_format_json`.

## Error Handling

This function has no explicit error handling and raises no custom exceptions.

Possible failures come from the delegated formatters if input assumptions are violated:

- Missing required keys can raise `KeyError`, for example if a compact-formatted item lacks `"truth_value"`.
- Non-dict entries can raise `TypeError`.
- `json.dumps` inside `_format_json` could raise `TypeError` if a field value is not JSON-serializable, though expected fields are strings.
- Unknown `format` values are not errors; they silently fall back to markdown.
- `format="dict"` is not handled here. If it reaches this function it becomes markdown, which is why `search()` handles `"dict"` separately.

## Usage Patterns

Called only from `PgApi.search`:

```python
return self._format_results(matched, neighbors, format)
```

But only after `search()` has already handled `format == "dict"` and empty-match cases.

Caller obligations:

- Filter matched nodes for visibility and `OUT` status before calling.
- Expand/filter neighbors before calling.
- Handle `"dict"` separately if a Python object is desired.
- Pass result dicts with the keys required by the chosen formatter.
- Use exact lowercase format names for intended dispatch.

## Dependencies

Internal dependencies:

- `PgApi._format_json`
- `PgApi._format_minimal`
- `PgApi._format_compact`
- `PgApi._format_markdown`

External dependency:

- `json.dumps` inside `_format_json`.

No database cursor, connection, psycopg, or network dependency is used by `_format_results` itself.

## Topics to Explore

- [function] `reasons/pg.py:PgApi.search` — Shows how `matched` and `neighbors` are built, how visibility/OUT filtering happens, and why `format="dict"` bypasses `_format_results`.
- [function] `reasons/pg.py:PgApi._format_json` — Clarifies the exact JSON string shape and how it differs from the earlier `format="dict"` return path.
- [file] `tests/test_pg_dispatch.py` — Covers dispatch behavior and expected outputs for the supported format strings.
- [function] `reasons/pg.py:PgApi._format_compact` — Documents the compact output syntax and its empty-result fallback.
- [general] `search-format-contract` — Useful for understanding how CLI/API consumers expect markdown, compact, minimal, JSON, and dict formats to differ.

## Beliefs

- `format-dispatch-requires-exact-match` — `_format_results` selects formatters by exact string equality and falls back to markdown for any unrecognized value.
- `json-format-produces-json-string` — `format="json"` returns a JSON-encoded array string via `_format_json`, not a Python dict.
- `dict-format-bypasses-format-results` — `PgApi.search` handles `format="dict"` before calling `_format_results`, so `_format_results` would treat `"dict"` as markdown.
- `format-results-is-pure` — `_format_results` performs no database access, cursor use, logging, or input mutation.
- `format-results-requires-formatter-specific-keys` — JSON, compact, and markdown formatting require `id`, `text`, and `truth_value`; minimal formatting only requires `text`.
