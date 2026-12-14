---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Investigate why `inspect_forge_directory` reports "Directory not found" for `.forge`; likely the inspector shares the same hidden-path restriction or a differing CWD.

## Investigation

The supplied observations do **not** contain the code for `inspect_forge_directory`, the `.forge` path, or the exact string `"Directory not found"`:

- `find_inspect_forge_directory_symbol` reports `count: 0`.
- `find_inspect_forge_directory_usages` reports `total_count: 0`.
- `search_forge_references` reports `total_count: 0`.
- `search_directory_not_found_message` reports `total_count: 0`.

So the immediate conclusion is: **there is not enough evidence in these observations to confirm either hypothesis** — a hidden-path restriction or a differing CWD — because the inspector code itself is not present in the observed search results.

### What the observed matches do suggest

The search for `hidden` does not show filesystem hidden-path filtering. The displayed matches are about hiding graph nodes or IDs from summaries/UI output, for example:

- `reasons/compact.py:133` computes `hidden_count` from visible vs. total nodes.
- `reasons/api.py:3107-3109` defines `_note_out_hidden(...)`, which appends node IDs to an `out_hidden` list.
- `reasons/build_wiki.py:61-67` filters hidden node IDs when building links.

Those are not evidence that `.forge` is excluded as a dot-directory. They are unrelated visibility/summarization concepts.

The search for CWD-related code does show a real CWD-sensitive path resolution mechanism in `reasons/mcp_server.py:31-34`:

```python
"""Walk up from cwd looking for reasons.db, matching CLI behavior."""
d = os.getcwd()
```

That code walks upward from the **MCP server process's CWD** to find `reasons.db`. This is relevant as a pattern: if the inspector also runs inside a server/subprocess, its CWD may not match the user's shell or project root. However, the observed code resolves `reasons.db`, not `.forge`, and there is no observed connection to `inspect_forge_directory`.

The other CWD matches, such as `reasons/check_stale.py:408`, `:427`, `:438`, etc., pass `cwd=str(filepath.parent)` to subprocess calls. Those are subprocess execution contexts for stale checks, not directory inspection.

### Most likely next diagnostic path

The missing pieces are:

1. The actual definition of `inspect_forge_directory`.
2. The code that constructs the `.forge` path.
3. The code that emits or formats `"Directory not found"`.
4. Any hidden-file/directory filtering in the inspector's directory traversal or listing code.
5. The runtime CWD of the inspector process, especially if it runs under `reasons/mcp_server.py` or another subprocess.

Without those, the most defensible explanation is: **the inspector is probably not part of the observed code path, or the relevant symbol/message is named differently or generated dynamically.** The CWD hypothesis remains plausible because `reasons/mcp_server.py:31-34` proves this codebase has CWD-dependent root discovery elsewhere. The hidden-path hypothesis is not supported by the shown `hidden` matches.

## Topics to Explore

- [general] `inspect-forge-directory-implementation` — Locate the actual definition and callers of `inspect_forge_directory`; these observations show zero matches.
- [general] `directory-not-found-emission` — Find where the error text is constructed, formatted, localized, or returned from a UI/error layer.
- [general] `hidden-path-filtering` — Search directory-walking code for dotfile exclusion patterns such as `startswith(".")`, filtered `Path.iterdir()`, or glob options.
- [file] `reasons/mcp_server.py` — Review the CWD-based root discovery at lines 31-34 and determine what CWD the MCP server process actually receives.
- [file] `reasons/check_stale.py` — Examine subprocess `cwd=` usage at lines 408+ to contrast subprocess path resolution with inspector path resolution.

## Beliefs

- `inspect-forge-directory-is-absent-from-observations` — The supplied searches find zero definitions and zero usages of `inspect_forge_directory`.
- `forge-has-zero-observed-code-references` — The supplied search for `forge` returns no matches in the observed codebase.
- `directory-not-found-string-has-zero-observed-matches` — The exact string `"Directory not found"` does not appear in the supplied search results.
- `mcp-server-resolves-reasons-db-from-process-cwd` — `reasons/mcp_server.py:31-34` walks upward from `os.getcwd()` searching for `reasons.db`.
- `hidden-matches-relate-to-graph-node-visibility` — The displayed `hidden` matches in `reasons/compact.py`, `reasons/api.py`, and `reasons/build_wiki.py` concern hiding graph nodes or IDs, not excluding dot-directories.
