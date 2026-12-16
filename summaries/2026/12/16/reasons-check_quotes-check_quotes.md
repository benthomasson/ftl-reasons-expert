---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Function: check_quotes in reasons/check_quotes.py

## Purpose

`check_quotes` is the top-level audit function for belief quotations. It scans selected beliefs, extracts quoted text from each belief’s `text`, splits quotations at ellipses, resolves each belief’s source references to files, and checks whether each quotation literally appears in a source file.

It is intentionally literal: no model, no semantic matching. Matching is case-sensitive, whitespace-collapsed, order-sensitive for ellipsis pieces, and word-boundary-aware where a piece starts or ends with an alphanumeric character.

It exists to produce a structured report showing, per node and per quotation, whether the quotation is:

- `FOUND`
- `FOUND ELSEWHERE`
- `MISSING`
- `UNRESOLVED`

and to aggregate counts of those statuses.

## Contract

### Preconditions

- `min_length` must be at least `1`; otherwise `ValueError` is raised.
- If `node_ids` is provided, every id must exist in `network.nodes`; otherwise `KeyError` is raised.
- `network` must expose at least:
  - `network.nodes`: a mapping of node id to node objects.
  - optionally `network.repos`: a mapping of repo name to path-like values.
- Each selected node is assumed to expose:
  - `text`
  - `source`
  - `metadata`
  - `truth_value`
- Node metadata, when present, is assumed to be dict-like and support `.get`.
- Source references are assumed to be strings accepted by `split_source_lines` and `resolve_source_path`.
- `sources` maps a node id to a list of `(source_ref, pinned_lines)` pairs.
- `repos`, when provided, maps repo names to path-like values.
- `db_dir`, when provided, is passed through to `resolve_source_path`.

### Postconditions

Returns a dictionary with these keys:

- `"nodes"`: list of per-node reports.
- `"counts"`: dict with keys `FOUND`, `FOUND ELSEWHERE`, `MISSING`, `UNRESOLVED`.
- `"nodes_checked"`: number of selected nodes, i.e. `len(selected)`.
- `"min_length"`: the effective `min_length`.

Each node report contains:

- `node_id`
- `truth_value`
- `sources`: original source refs considered for that node, in priority order.
- `unresolved_sources`: source refs that did not resolve to a readable regular file.
- `quotations`: list of per-quotation results.

A node report is only produced if the node yielded at least one usable quotation/piece after extraction and `min_length` filtering. Nodes with no qualifying quotations are included in `nodes_checked` but omitted from `"nodes"`.

Each quotation result contains:

- `quote`: the original extracted quotation text, whitespace-collapsed.
- `status`: one of the status constants.
- `source`: the chosen source ref, or `None` if unresolved.
- `path`: the resolved file path as a string, or `None`.
- `line`: line number of the first piece when status is not `MISSING`; otherwise `None`.
- `pinned_lines`: formatted pinned range or `None`.
- `pieces`: only present for resolved multi-piece quotations. It is a list of `{text, status, line}` entries.

### Invariants

- If `node_ids` is provided, selection order is exactly the order of `node_ids`; `include_out` is ignored.
- If `node_ids` is not provided, nodes are sorted by node id and filtered to `truth_value == "IN"` unless `include_out=True`.
- Source refs for a node are ordered as:
  1. `node.source`, if present.
  2. Additional refs from `sources[node_id]`, in list order.
- Additional sources with a ref already present are skipped, regardless of their pinned lines.
- A quotation is checked against every resolved source. The best status wins by rank:
  - `FOUND` rank `0`
  - `FOUND ELSEWHERE` rank `1`
  - `MISSING` rank `2`
- Ties keep the first source encountered.
- If a node has no resolved sources at all, every quotation for that node is `UNRESOLVED`.
- If at least one source resolves, unresolved refs are reported at node level, but quotations are still checked against the resolved sources.
- Counts are per quotation, not per node.
- `UNRESOLVED` source refs do not become quotation-level `UNRESOLVED` if another source resolved.

### Assumptions not enforced by the type system

- `network.nodes`, `network.repos`, and node attributes are not structurally validated.
- `node.metadata` may be `None`, but if it is non-None it is assumed to support `.get`.
- `node.metadata["pinned_lines"]`, if present, is assumed to be `None`, `""`, or a string accepted by `parse_line_range`.
- `node.metadata["agent"]`, if present, is passed through to `resolve_source_path`; its expected type is not enforced here.
- `node.source` is expected to be a string. Passing a `Path` or other object may fail in `split_source_lines`.
- `node_ids` may contain duplicates; duplicates are checked multiple times.
- `min_length` is expected to be an `int`; a non-comparable type can raise `TypeError`.
- Source refs containing a trailing `:<line>` or `:<first>-<last>` are interpreted as pinned source refs. If the path portion before that suffix does not resolve, the function falls back to metadata/extra-source pinned lines and attempts to resolve the full original ref.
- File existence is checked with `path.is_file()`. File content is read later and cached. A file deleted after indexing may not be noticed until a future run.

## Parameters

### `network: Network`

The belief network to inspect. Must provide `nodes` and may provide `repos`.

- `network.nodes` is indexed directly when `node_ids` is supplied.
- `network.repos` is used only if `repos` is `None` and `network.repos` is truthy.
- Repo values are converted with `Path(v)`.

### `sources: dict[str, list[tuple[str, str]]] | None = None`

Additional source refs per node id, beyond `node.source`.

- Defaults to `{}` via `sources = sources or {}`.
- Each tuple is `(source_ref, pinned_lines)`.
- `source_ref` must be truthy to be added.
- Duplicate refs already present on the node are ignored.
- Pinned lines are passed through as a string; falsy values become `""`.

### `repos: dict[str, Path] | None = None`

Registered repository name to path mapping.

- If `None` and `network.repos` is truthy, it is populated from `network.repos`.
- If `None` and `network.repos` is falsy, it remains `None`.
- Passed directly to `resolve_source_path`.

### `db_dir: Path | None = None`

Directory of the database, passed to `resolve_source_path` so relative sources can be resolved against it.

### `node_ids: list[str] | None = None`

If provided, only these node ids are checked.

- Selection order is preserved.
- Duplicates are allowed and will cause duplicate work/reports.
- Unknown ids raise `KeyError`.
- `include_out` is ignored when this is provided.
- No truth-value filtering is applied.

### `include_out: bool = False`

Only used when `node_ids` is `None`.

- `False`: select only nodes whose `truth_value == "IN"`.
- `True`: select all nodes regardless of truth value.

### `min_length: int = DEFAULT_MIN_LENGTH`

Minimum length after whitespace collapse for:

- an extracted quotation to be considered, and
- each ellipsis-separated piece to be kept.

`DEFAULT_MIN_LENGTH` is `12`. Values below `1` raise `ValueError`.

Edge case: if a quotation contains ellipses and splitting/filtering leaves no pieces, the quotation is skipped entirely. If it leaves exactly one piece, the quotation is checked as a single piece even though the original quote contains an ellipsis.

## Return Value

Returns:

```python
{
    "nodes": reports,
    "counts": counts,
    "nodes_checked": len(selected),
    "min_length": min_length,
}
```

`counts` always contains all four status keys, initialized to zero, and increments per quotation result.

Per-node report shape:

```python
{
    "node_id": nid,
    "truth_value": node.truth_value,
    "sources": [ref for ref, _ in refs],
    "unresolved_sources": unresolved,
    "quotations": results,
}
```

Per-quotation result shape for unresolved quotations:

```python
{
    "quote": quote,
    "status": UNRESOLVED,
    "source": None,
    "path": None,
    "line": None,
    "pinned_lines": None,
}
```

Per-quotation result shape for resolved quotations:

```python
{
    "quote": quote,
    "status": status,
    "source": ref,
    "path": str(path),
    "line": checked[0][2] if status != MISSING else None,
    "pinned_lines": _format_range(pin),
}
```

If the chosen quotation has more than one surviving piece, a `"pieces"` key is added:

```python
{
    "pieces": [
        {"text": p, "status": s, "line": line}
        for p, s, line in checked
    ]
}
```

Important caller notes:

- `"nodes"` may omit selected nodes that had no qualifying quotations.
- `"nodes_checked"` is still `len(selected)`, so it is not simply `len(result["nodes"])`.
- For `MISSING` quotations, `line` is `None` even if some pieces were individually found.
- `UNRESOLVED` quotations do not include a `"pieces"` list.
- `unresolved_sources` is per node, not per quotation.

## Algorithm

1. Validate `min_length >= 1`.
2. If `repos is None` and `network.repos` is truthy, build `repos = {k: Path(v) ...}`.
3. Normalize `sources` to `{}` if falsy.
4. Select nodes:
   - If `node_ids` is supplied, select exactly those ids in order.
   - Otherwise, sort `network.nodes.items()` and filter by `include_out or truth_value == "IN"`.
5. Initialize:
   - local `_FileIndex` cache keyed by `Path`,
   - `counts` for all statuses,
   - `reports` list.
6. For each selected node:
   1. Extract quotations from `node.text` using `extract_quotations(node.text, min_length)`.
   2. For each extracted quote, split at ellipses with `split_pieces(quote, min_length)`.
   3. Keep `(quote, pieces)` only if `pieces` is non-empty.
   4. If no quotations survive, skip the node entirely.
   5. Build source refs:
      - Add `node.source` first, using `node.metadata["pinned_lines"]` if present.
      - Add refs from `sources.get(nid, [])` if truthy and not already present by ref string.
   6. Extract `agent` from node metadata for source resolution.
   7. Resolve each source ref:
      - Call `split_source_lines(ref)` to pull off an embedded `:<line>` or `:<first>-<last>` suffix.
      - If an embedded pin exists, try resolving the path portion.
      - If that fails, parse the metadata/extra pinned string and try resolving the full original ref.
      - If no path resolves, or the path is not a file, add the original ref to `unresolved`.
      - If the path is new, construct `_FileIndex(path)` and cache it. Catch `OSError` during file read and treat that ref as unresolved.
      - Otherwise add `(ref, path, pin)` to `resolved`.
   8. For each quotation:
      - If `resolved` is empty, emit an `UNRESOLVED` result.
      - Otherwise, check the quotation against every resolved source:
        - `_check_pieces` first checks the pinned line range if `pin` is not `None`.
        - If all pieces are found in order within the pinned range, status is `FOUND`.
        - Otherwise, it checks the whole file.
        - If all pieces are found in the whole file:
          - `FOUND_ELSEWHERE` if the source had a pin.
          - `FOUND` if the source had no pin.
        - Otherwise status is `MISSING`.
      - Rank statuses with `_RANK`; choose the lowest rank. Ties keep the first source ref.
      - Build the result fields. For multi-piece resolved quotations, include per-piece details.
   9. Increment `counts[result["status"]]`.
   10. Append the node report with sources, unresolved refs, and quotation results.

### Helper behavior that matters

- `extract_quotations` extracts outermost typographic quotations first and straight-quoted spans only outside them.
- `split_pieces` splits at ellipses, optionally bracketed, and drops pieces shorter than `min_length`.
- `CollapsedText.find` searches collapsed text and enforces word boundaries when a piece starts or ends with an alphanumeric character.
- `CollapsedText.find_sequence` searches pieces in order. Each piece is searched after the end of the previous found piece. If a piece is missing, the next piece is still searched after the last successfully found position.
- `_FileIndex.lines(first, last)` builds a collapsed view of only the pinned line range, preserving original line numbers via `first_line`.
- `_check_pieces` labels found pieces in the whole-file fallback as `FOUND_ELSEWHERE` when a pin exists, even if a particular piece also happened to be inside the pinned range.

## Side Effects

- Reads files from disk via `Path.read_text(encoding="utf-8", errors="replace")`.
- Calls `Path.is_file()` on resolved paths.
- Caches file indexes locally in `indexes`.
- Does not mutate `network`, `sources`, `repos`, `db_dir`, `node_ids`, or node objects.
- May call `resolve_source_path`, whose own side effects are outside this function.
- Does not write files or update database state.

## Error Handling

Raises:

- `ValueError` if `min_length < 1`.
- `KeyError` if `node_ids` contains an id not present in `network.nodes`.
- `AttributeError` or `TypeError` if network/node/metadata/source shapes are malformed.
- Exceptions from `resolve_source_path` are not caught and will propagate unless the resolver returns `None`.

Swallows / converts to unresolved:

- Missing source refs that do not resolve.
- Resolved paths that are not regular files.
- `OSError` while constructing `_FileIndex`, i.e. while reading a source file.
- Invalid pinned line strings are parsed to `None` by `parse_line_range`.
- Invalid embedded line suffixes are not parsed as pins by `split_source_lines`.

Does not raise for:

- A node with no quotations after `min_length` filtering; it is simply omitted from `"nodes"`.
- A node with no resolved sources; its quotations are marked `UNRESOLVED`.
- Quotations with missing pieces; they get `MISSING`.

## Usage Patterns

Typical usage:

```python
result = check_quotes(
    network,
    sources=extra_sources,
    repos=repo_paths,
    db_dir=db_dir,
    node_ids=["belief-123"],
    min_length=12,
)
```

Common patterns:

- Call with no `node_ids` to audit all `IN` beliefs.
- Set `include_out=True` to audit `OUT` beliefs as well.
- Pass `node_ids` to audit specific beliefs regardless of truth value.
- Provide `sources` for beliefs that have extra add-source refs beyond `node.source`.
- Inspect `result["counts"]` for aggregate status totals.
- Inspect `result["nodes"][*]["unresolved_sources"]` to distinguish missing source files from missing quotations.
- Inspect per-piece details on multi-piece quotations to see which ellipsis fragments were found.

Caller obligations:

- Ensure selected node ids are valid.
- Treat `nodes_checked` and `len(result["nodes"])` as different metrics.
- Do not assume `line` is present for `MISSING` quotations.
- Remember that source refs are priority-ordered; ties in status resolve to the first ref.

## Dependencies

Internal to the module:

- `extract_quotations`
- `split_pieces`
- `parse_line_range`
- `split_source_lines`
- `CollapsedText`
- `_FileIndex`
- `_check_pieces`
- `_format_range`
- constants `FOUND`, `FOUND_ELSEWHERE`, `MISSING`, `UNRESOLVED`, `STATUSES`, `DEFAULT_MIN_LENGTH`, `_RANK`

External/internal imports:

- `bisect`
- `re`
- `pathlib.Path`
- `.check_stale.resolve_source_path`
- `.network.Network`

## Topics to Explore

- [file] `tests/test_check_quotes.py` — Explore the expected status behavior, source resolution cases, pinned-line handling, and quotation extraction edge cases.
- [function] `reasons/check_quotes.py:extract_quotations` — Understand how typographic and straight quotation marks pair and how outermost spans are selected.
- [function] `reasons/check_quotes.py:CollapsedText.find_sequence` — See exactly how ordered ellipsis pieces, word boundaries, and line mapping are implemented.
- [function] `reasons/check_stale.py:resolve_source_path` — Learn how repo names, `db_dir`, agents, and source refs are resolved to actual files.
- [general] `pinned-lines-semantics` — Investigate the precedence between embedded `:line` suffixes, metadata `pinned_lines`, and additional source pinned lines.

## Beliefs

- `check-quotes-produces-status-counts` — `check_quotes` returns counts for `FOUND`, `FOUND ELSEWHERE`, `MISSING`, and `UNRESOLVED`, incrementing per quotation result.
- `check-quotes-requires-valid-node-ids` — Passing an unknown id in `node_ids` raises `KeyError` because the function indexes `network.nodes[nid]` directly.
- `check-quotes-skips-nodes-without-checked-quotations` — A selected node with no quotation or ellipsis piece at least `min_length` long produces no entry in the returned `"nodes"` list.
- `check-quotes-ranks-found-over-elsewhere-over-missing` — When multiple sources resolve, `check_quotes` chooses the best source by `_RANK`, with first source ref winning ties.
- `check-quotes-treats-file-read-oserror-as-unresolved` — An `OSError` while constructing `_FileIndex` marks that source ref as unresolved instead of aborting the check.
