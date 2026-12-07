---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search for `--json`, `json.dumps`, `output_format`, or similar to confirm whether a machine-readable mode exists.

# Does a Machine-Readable Mode Exist? Yes — But It's Per-Subcommand, Not Global

Short answer: **machine-readable output exists in this codebase, but there is no single global `--json` switch.** Instead the CLI exposes JSON output through two mechanisms (`--json` on some subcommands, `--format json` on others), and the MCP server exposes a consistent `output_format` parameter that defaults to `"json"` for most tools.

The first-pass search (`search_cli_json_flag`) reported **0 matches for `--json`**, but that is a **false negative**: the argparse-discovered search (`search_json_argparse`) found `p.add_argument("--json", ...)` three times in `reasons/cli.py` (lines **3386, 3886, 3935**). The printed text of those matches contains the literal substring `--json`, so the earlier search either used a broken regex or an exact-token-match mode. Trust the argparse result, not the zero-count.

---

## Evidence by mechanism

### 1. Explicit `--json` flags on selected CLI subcommands

From `search_json_argparse`:

| File | Line | Declaration |
|---|---|---|
| `reasons/cli.py` | 3386 | `p.add_argument("--json", action="store_true", help="Output as JSON")` |
| `reasons/cli.py` | 3886 | `p.add_argument("--json", action="store_true", help="Output as JSON for programmatic use")` |
| `reasons/cli.py` | 3935 | `p.add_argument("--json", action="store_true", help="Machine-readable JSON output")` |

This is confirmed end-to-end by the test suite: `tests/test_cli.py::TestStats::test_stats_json` runs `reasons stats --json` and asserts `json.loads(out)` parses successfully with `data["total"] == 2` and other expected keys. `TestStats::test_stats_with_gated` also depends on `stats --json`. So at least the `stats` subcommand (and two others) emits valid JSON.

Caveat: the `p = subparsers.add_parser(...)` context above each of these lines is not shown, so which exactly three subcommands own these flags is not fully pinned down (see *Gaps*).

### 2. `--format json` on other CLI subcommands

From `search_json_argparse`:

| Line | Choices | Default |
|---|---|---|
| `reasons/cli.py:3734` | `["text", "json"]` | `"text"` |
| `reasons/cli.py:3776` | `["markdown", "json", "minimal", "names-only"]` | `"markdown"` |
| `reasons/cli.py:3806` | `["compact", "markdown", "json", "minimal"]` | `"compact"` |
| `reasons/cli.py:3831` | `["text", "json"]` | `"text"` |
| `reasons/cli.py:3861` | `["text", "json", "markdown"]` | `"text"` |
| `reasons/cli.py:4055` | `["markdown", "json"]` | `"markdown"` |

Notably the `search` command supports **four** machine-oriented formats (`markdown`, `json`, `minimal`, `names-only`). This is confirmed in `cmd_search`-style code at `reasons/cli.py:2986`:

```python
output_format = getattr(args, "format", "markdown") or "markdown"
```

…with a downstream branch at line **3031** (`if output_format == "markdown":`), i.e. the non-markdown path is where JSON/minimal formatting lives.

### 3. MCP server: consistent `output_format` (default `"json"`)

`reasons/mcp_server.py` is the *most* machine-readable surface in the codebase. It uses `output_format` uniformly across tools:

- `search` — `output_format: str = "markdown"` (line **58**), documented as `"markdown"`, `"json"`, `"minimal"`, or `"names-only"` (line **64**), routed to `api.search(..., format=output_format, ...)` (line **70**).
- `list_beliefs` — `output_format: str = "json"` (line **103**), with `"names-only"` branch at line **122**.
- `compact` — `output_format: str = "default"` (line **252**), documented as `"default"` or `"names-only"` for 900× compression (line **258**).
- `status` — `output_format: str = "json"` (line **544/548**), `"names-only"` branch at line **551**.
- `list_gated` — `output_format: str = "json"` (line **557/563**), `"names-only"` branch at line **566**.

These tools return `json.dumps(..., indent=2)` — see lines **82, 95, 124, 140, 154, 167, 198, 217, 232, 245, 312, 340, 374, 414**, plus error envelopes like `json.dumps({"error": ...})`. So the MCP layer is a *guaranteed* machine-readable interface.

The MCP path is exercised directly in `tests/test_mcp_server.py:80` (`mcp_server.search("true", output_format="json")`) and in the `names-only` variant tests at lines 611–637.

### 4. Where `json.dumps` is used *outside* a machine-readable mode

The 278 `json.dumps` hits are *not* all evidence of a user-facing JSON mode:

- `reasons/ask.py:537` — `print(f"  MCP tool: {tool_name}({json.dumps(args)[:80]})", file=sys.stderr)` is a **debug trace** to stderr, not programmatic output.
- `reasons/hf.py:100` — `payload = json.dumps({...})` is the **request body for an HTTP call**, not a CLI output format.
- `reasons/mcp_server.py` — the bulk of the hits, all returning JSON to the MCP client (see §3).

Conflating these with "CLI JSON mode" is the trap this audit needs to avoid.

### 5. The `reasons_lib/cli.py` shim

`reasons_lib/cli.py` is literally:

```python
from reasons.cli import *  # noqa: F401,F403
```

So all `--json` / `--format` behavior described above applies unchanged to the `reasons_lib.cli` entrypoint — there is no separate implementation to audit.

---

## Gaps in the observations

- **Which subcommands own each `--json`/`--format`** — the `p = subparsers.add_parser("...")` lines immediately preceding 3386, 3734, 3776, 3806, 3831, 3861, 3886, 3935, 4055 are not shown. Only line counts are visible, so we cannot say *"`stats` supports `--json`; `search` supports `--format`; `explain` supports neither"* definitively.
- **The actual JSON emission path in `cmd_stats` (or whichever handler owns 3886/3935)** — `reasons/cli.py` imports `json` at the top, but no `json.dumps` call in the CLI file appears in the `search_json_dumps` results. Either the handler uses `json.dump`/`print(json.dumps(...))` on a line the search didn't reach (search result totals are truncated at 30 shown entries), or it hands off to `api.get_stats` which returns a dict that is serialized elsewhere. The tests (`test_stats_json` using `json.loads`) prove it works; the actual call site is not in the shown slice.
- **`reasons/api.py` schema** — not read here. So we cannot confirm that `api.search(format="json")` returns a JSON-serializable dict versus a pre-serialized string; the MCP server passes `format=output_format` and then `json.dumps(result)` at line 124, implying the API returns a dict. Worth verifying.
- **`reasons/cli.py:3031`** shows `if output_format == "markdown":` but the JSON branch (~lines 3032–3050) is cut off by the 500-line read window, so the exact `json.dumps`/`print` pattern is not directly observed.
- **Regex discrepancy** — the `--json` search returning zero while argparse found it is worth re-running manually (`grep -n -- '--json' reasons/cli.py`) to confirm no other false negatives exist for patterns like `--format=json`.

---

## Topics to Explore

- [file] `reasons/cli.py` — Read lines ~2950–3100 and ~3370–3960 to map each `--json`/`--format` flag to its exact subparser and its JSON emission code path (especially the `cmd_stats` handler and `cmd_search` non-markdown branch).
- [file] `reasons/api.py` — Verify the return type of `search(format=...)` and `get_stats(...)` — do they return dicts (to be `json.dumps`-ed by callers) or pre-serialized strings?
- [function] `reasons/cli.py:cmd_search` — Confirm which `output_format` values produce parseable JSON vs. the human-only `markdown`/`minimal` renderers.
- [file] `tests/test_cli.py` — Enumerate every test that calls `--json` or `--format json` (e.g. `test_stats_json`) to build the definitive supported-subcommand list from test coverage.
- [general] `cli-json-flag-search-false-negative` — Re-run the `--json` search manually to confirm no additional subcommands were missed by the reported zero-match result.

## Beliefs

- `cli-machine-readable-output-is-per-subcommand` — The CLI has no global `--json` flag; instead, JSON output is opt-in per subcommand via `--json` (cli.py:3386, 3886, 3935) or `--format json` (cli.py:3734, 3776, 3806, 3831, 3861, 4055).
- `mcp-server-implements-machine-readable-mode` — `reasons/mcp_server.py` exposes `output_format` parameters (defaults `"json"` on list_beliefs/status/list_gated, `"markdown"` on search, `"default"` on compact) and returns `json.dumps(...)` strings for every tool.
- `search-cli-maps-format-to-output_format` — `search` accepts `--format markdown|json|minimal|names-only` (cli.py:3776) and reads it back as `output_format = getattr(args, "format", "markdown")` at cli.py:2986 before branching at cli.py:3031.
- `stats-json-flag-produces-parseable-json` — `reasons stats --json` emits JSON that `json.loads` parses successfully, as asserted by `tests/test_cli.py::TestStats::test_stats_json` (keys `total`, `in_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, `blocker_count`).
- `mcp-server-enables-900x-compression-via-names-only` — `output_format="names-only"` in `reasons/mcp_server.py` reduces payloads to bare node IDs (documented as "900x compression" at mcp_server.py:258) and is exercised by `tests/test_mcp_server.py:611-637`.
- `reasons-lib-cli-reexports-reasons-cli` — `reasons_lib/cli.py` contains only `from reasons.cli import *`, so the JSON-mode surface is identical for both import paths.
