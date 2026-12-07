---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Trace callers that pass or default `sort="relevance"` to confirm which public API/CLI paths are affected.

## Trace of `sort="relevance"` defaults and affected public paths

The observations confirm that `"relevance"` is a default in two production layers: the Python API and the CLI. They do **not** provide enough information to name the enclosing API function, CLI subcommand, or actual callers.

### Confirmed production defaults

| Location | Observation | Effect |
|---|---|---|
| `reasons/api.py:3169` | `sort: str = "relevance",` | Any caller of this API function that omits `sort` receives relevance ordering. |
| `reasons/api.py:3194` | Docstring says `"relevance" (default), "newest", or "oldest"` | Confirms the API contract documents relevance as the default. |
| `reasons/cli.py:3778` | `p.add_argument("--sort", choices=[...], default="relevance", ...)` | Any CLI subcommand using this parser defaults `--sort` to `relevance` when the flag is omitted. |
| `reasons/cli.py:1381` | `sort = getattr(args, "sort", "relevance")` | Even if the argparse namespace lacks `sort`, the handler falls back to `relevance`. |

The only test mention is `tests/test_api.py:2011`, which is not a public API/CLI path.

### Public entry points

`pyproject.toml` declares these public console scripts:

- `reasons = "reasons.cli:main"` — reaches the CLI code in `reasons/cli.py`, including the parser at line 3778 and the handler fallback at line 1381 if the relevant subcommand uses them.
- `reasons-mcp = "reasons.mcp_server:main"` — no `sort` mentions were observed in `reasons/mcp_server.py`, but see the caveat below.

So the confirmed affected public surfaces are:

1. **Python API callers** of the function containing `reasons/api.py:3169` that do not pass `sort`.
2. **CLI invocations** through `reasons.cli:main` that reach the parser at `reasons/cli.py:3778` and omit `--sort`.
3. **CLI handler paths** that hit `reasons/cli.py:1381` without an `args.sort` attribute; those also get relevance.

### What cannot be concluded from these observations

The actual caller graph is missing. To fully answer “which public API/CLI paths are affected,” we still need:

- The enclosing function name at `reasons/api.py:3169`.
- Internal callers of that API function, especially public exports in `reasons/__init__.py` or package entry modules.
- The CLI subcommand and handler function containing `reasons/cli.py:3778` and `reasons/cli.py:1381`.
- Whether the CLI handler at line 1381 is shared by multiple commands.
- Whether any public package wrapper, MCP tool, or `reasons_lib` code calls the API function.

Also, the searches for `sort` in `reasons/api.py`, `reasons/cli.py`, `reasons/mcp_server.py`, and `reasons_lib` returned zero matches even though `find_relevance_literals` found `sort` declarations in `reasons/api.py` and `reasons/cli.py`. That inconsistency means the empty `sort` search results should not be treated as reliable evidence that no other `sort` paths exist.

## Topics to Explore

- [file] `reasons/api.py` — Inspect around line 3169 to identify the enclosing public function and its callers.
- [file] `reasons/cli.py` — Inspect around lines 1381 and 3778 to identify the subcommand, parser, and handler affected by the default.
- [file] `pyproject.toml` — Confirm how `reasons` and `reasons-mcp` entry points map to public CLI/MCP behavior.
- [general] `sort-call-graph` — Build a real call/reference graph for the API function and CLI handler rather than relying on literal searches.
- [file] `reasons/mcp_server.py` — Verify whether MCP exposes any equivalent sorting or search path despite the empty `sort` search result.

## Beliefs

- `api-default-sort-is-relevance` — The API parameter at `reasons/api.py:3169` defaults `sort` to `"relevance"`.
- `cli-parser-default-sort-is-relevance` — The CLI argument at `reasons/cli.py:3778` defaults `--sort` to `"relevance"` with choices relevance/newest/oldest.
- `cli-handler-falls-back-to-relevance` — The CLI handler at `reasons/cli.py:1381` uses `getattr(args, "sort", "relevance")`, so a missing `args.sort` becomes relevance.
- `reasons-cli-entry-point-is-main` — `pyproject.toml` maps the public `reasons` console script to `reasons.cli:main`.
- `mcp-sort-path-is-unconfirmed` — Observations show no `sort` mentions in `reasons/mcp_server.py`, but the contradictory empty search results make absence unreliable.
