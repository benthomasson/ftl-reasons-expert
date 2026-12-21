---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Grep for `compact(` and `budget=` to discover whether any caller replaces the 500 default with a larger value.

# Does Any Caller Raise `compact`'s 500 Budget?

## Short answer

**No production caller overrides the 500 default with a larger value.** Every wrapper layer re-declares `budget: int = 500` and forwards its caller's value through unchanged. The only place a budget above 500 appears anywhere is **tests/test_compact.py**, where `budget=5000` is used three times as a deliberate "make the budget irrelevant" device. Two blind spots in the observations (truncated grep output and a multi-line CLI call) keep this from being 100% airtight — see "What the observations can't tell us" below.

## The call graph

| Site | Role | Budget behavior |
|---|---|---|
| `reasons/compact.py:18` | Core implementation: `compact(network, budget=500, truncate=True)` | **Defines** the 500 default |
| `reasons/api.py:3036` | API wrapper, also `budget: int = 500` | **Forwards** at 3082/3083: `_compact(filtered/net, budget=budget, truncate=truncate)` |
| `reasons/mcp_server.py:251` | MCP tool wrapper, also `budget: int = 500` | **Forwards** at 260: `api.compact(budget=budget, include_out=include_out, ...)` |
| `reasons/pg.py:1830` | DB-backed variant: `compact(self, budget=500, ...)` | Also defaults to 500; its callers aren't visible in the matches |
| `reasons/cli.py:1354` | CLI entry: `summary = api.compact(` | **Unknown** — the call spans multiple lines, so the arguments aren't visible |
| `reasons_lib/compact.py` | Backwards-compat shim (`from reasons.compact import *`) | Re-export only |

Key structural point: the wrappers never *modify* the budget — `api.py:3082-3083` and `mcp_server.py:260` pass `budget=budget` straight through. So the effective production budget is 500 unless an *external* caller (an MCP client, an API consumer, or a hypothetical CLI `--budget` flag) supplies something bigger at runtime.

## Test usage — the only budgets ≠ 500

- **Smaller (100, 200):** `tests/test_compact.py:75, 83, 94` (`budget=100`) and `:107` (`budget=200`) exercise the truncation paths — asserting on `"more IN nodes omitted"`, `"more OUT nodes omitted"`, `"more nogoods omitted"`.
- **Larger (5000):** `tests/test_compact.py:121, 133, 145` (`budget=5000`) — `test_most_depended_on_first`, `test_shows_dependencies`, `test_shows_dependent_count`. These tests assert on *content and ordering* (`root_pos < leaf_pos`, `"<- a"`, `"(2 dependents)"`), so they inflate the budget specifically so nothing gets omitted. It's a testing convenience, not a production choice.
- **Explicit 500:** `tests/test_compact.py:152` pins the default by asserting `"/ 500 budget"` in the output footer.
- `tests/test_access_tags.py:293` calls `api.compact(visible_to=[...])` with **no** budget — the default applies.

## Grep noise to filter out

- `_format_compact` (`reasons/api.py:3792`, called at `:3392`; `reasons/pg.py:3644`, called at `:3597`) is a **different function** — it formats search results with matched/neighbor IDs and takes no budget parameter at all.
- `cmd_compact` (`reasons/cli.py:1351`) and the test *names* at `tests/test_ask.py:113, 148` (`test_no_synth_defaults_to_compact`, `test_cli_ask_no_synth_compact`) match `compact\(` incidentally — they're identifiers, not calls.
- The `budget` grep hits in `reasons/cluster.py` (lines 90–193) are a **different concept entirely**: a count of beliefs to select during clustering, not a token budget. Don't conflate the two.

## What the observations can't tell us

1. **Both grep result lists are truncated.** The `compact\(` grep reports 61 total matches but shows only 30 (ending at `tests/test_compact.py:152`); the `budget` grep reports 166 but shows only 30 (ending inside `reasons/compact.py` — so it contributes **nothing** about `api.py`, `cli.py`, `mcp_server.py`, or `pg.py`). The shown matches appear sorted by file, which suggests the `reasons/` production files are fully covered and the missing 31 matches are in later test files (`test_mcp*`, `test_pg*`, etc.) — but that's an inference, not a guarantee.
2. **The CLI call at `reasons/cli.py:1354` is multi-line.** We see `summary = api.compact(` but not whether `args.budget` is passed. If the CLI exposes a `--budget` flag, a user could exceed 500 at runtime. You need to read `cmd_compact` and the argparse setup.
3. **Runtime overrides via external surfaces.** `mcp_server.py:260` forwards whatever an MCP client sends; `api.py:3036` forwards whatever an API caller sends. Defaults are 500, but the interfaces *permit* larger values.
4. **`reasons/pg.py:1830`'s callers are unknown** — no call to `pg.compact` appears in the shown matches.
5. **The ask pipeline.** The test names at `tests/test_ask.py:113/148` hint that `ask` "defaults to compact" output when synthesis is off, which could be an indirect production caller not visible in the (truncated) matches.

## Bottom line

The 500 default is uniform across all four definitions (`compact.py:20`, `api.py:3036`, `mcp_server.py:251`, `pg.py:1830`), and every visible production call site either uses the default or forwards a caller-supplied value. `budget=5000` exists **only in tests, to neutralize truncation**. To call this definitive, verify the CLI call site and the truncated tail of the grep results.

## Topics to Explore

- [file] `reasons/cli.py` — Read `cmd_compact` (line 1351) in full plus the argparse setup to learn whether a `--budget` flag lets CLI users exceed the 500 default at line 1354's call.
- [function] `reasons/api.py:compact` — Read the full body (lines 3036–3083) to confirm `_compact` is an alias of `reasons.compact.compact` and to see how the `visible_to`-filtered branch (3082) versus the full-network branch (3083) each receive the same forwarded budget.
- [general] `ask-pipeline-compact-fallback` — The test names at `tests/test_ask.py:113/148` suggest the `ask` command defaults to compact output when synthesis is disabled; trace that path to find whether it calls `compact` internally and with what budget.
- [function] `reasons/pg.py:compact` — The DB-backed variant at line 1830 also defaults to 500; find its callers and confirm whether it forwards or independently computes the budget.
- [general] `runtime-budget-override-surfaces` — MCP clients and API consumers can pass any budget value at runtime even though server-side defaults are 500; audit these external interfaces to understand the real upper bound on context size.

## Beliefs

- `compact-defaults-budget-500-at-every-layer` — All four `compact` definitions (`reasons/compact.py:18`, `reasons/api.py:3036`, `reasons/mcp_server.py:251`, `reasons/pg.py:1830`) declare a budget default of 500.
- `compact-wrappers-forward-budget-unchanged` — The wrapper call sites at `reasons/api.py:3082-3083` and `reasons/mcp_server.py:260` pass their `budget` parameter through to the next layer without modifying or clamping it.
- `compact-budget-above-500-only-in-tests` — The only call sites passing a budget larger than 500 are `tests/test_compact.py:121, 133, 145` (`budget=5000`), used to disable truncation so content and ordering assertions can be made.
- `format-compact-is-unrelated-to-token-budget` — `_format_compact` (`reasons/api.py:3792`, `reasons/pg.py:3644`) formats search matches and neighbors and takes no budget parameter; it shares only a name with the budgeted `compact`.
- `cluster-budget-is-belief-count-not-tokens` — The `budget` in `reasons/cluster.py` (lines 90–193) caps the number of beliefs selected during clustering, a distinct concept from `compact`'s chars/4 token budget.
