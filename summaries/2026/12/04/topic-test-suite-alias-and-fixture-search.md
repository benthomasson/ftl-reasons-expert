---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Search for `Network`, `network`, `net`, and aliases of `what_if_*` to catch indirect usage not found by the literal patterns.

## Search strategy and what it found

The search was broadened beyond literal `Network` / `what_if_*` strings to catch three kinds of indirect usage:

1. **Public/entry-point aliases** such as `what_if` and `"what-if"`.
2. **Object aliases** such as `net` for a `Network` instance.
3. **Typed and imported references** such as `network: Network` parameters, `from .network import Network`, and helper names like `import_into_network` / `download_network`.

The observations show the search results are **truncated samples**: `total_count` is larger than the number of displayed matches in several searches (`what_if_`: 72, `what_if|whatif`: 82, `Network`: 397, `network`: 926, `\bnet\b`: 2089, network imports: 51). So the explanation below covers the representative matches shown, not an exhaustive audit.

## `what_if_*` aliases and indirect entry points

The `what_if_*` search found the expected API, CLI, MCP, PG, and test references.

- `reasons/mcp_server.py:176` defines `what_if(node_id, action, text, ...)`, a single MCP wrapper that dispatches based on `action`:
  - `api.what_if_assert` at `reasons/mcp_server.py:190`
  - `api.what_if_supersede` at `reasons/mcp_server.py:194`
  - `api.what_if_retract` at `reasons/mcp_server.py:197`
- The no-underscore search catches `mcp_server.what_if(...)` in `tests/test_mcp_server.py:180`, which a literal `what_if_*` search would miss because the function name ends in `what_if`, not `what_if_`.
- `reasons/cli.py:415` defines `cmd_what_if`, and `reasons/cli.py:4109` maps the CLI command `"what-if"` to it. That hyphenated command name would not be found by `what_if_`.
- `cmd_what_if` calls the API at `reasons/cli.py:419`, `430`, and `437`, and prints results through `_print_what_if_results` at `reasons/cli.py:373`, invoked at `448` and `453`.
- The public API functions are defined in `reasons/api.py`:
  - `what_if_retract` at `512`
  - `what_if_assert` at `580`
  - `what_if_supersede` at `647`
- Those API functions dispatch to PG with matching operation names at `reasons/api.py:524`, `591`, and `659`.
- The PG backend implements them at `reasons/pg.py:439` (`what_if_retract`), `484` (`what_if_assert`), and helper `_collect_what_if_results` at `529`, called from `470` and `515`.
- Indirect internal callers appear inside higher-level API logic: `reasons/api.py:4954`, `5682`, and `5766` call `what_if_retract` / `what_if_supersede` during cascade or impact analysis.

This matters because `reasons/pg.py:101` explicitly notes “No in-memory Network object.” A search only for `Network` would miss PG-side what-if behavior entirely; the `what_if_*` search catches it.

## `Network` / `network` / `net` usage

`reasons/network.py:17` defines `class Network`. Its constructor creates `nodes`, `nogoods`, `repos`, `log`, and `meta`, and the class provides core methods such as `add_node`, `retract`, `assert_node`, `_rebuild_dependents`, `verify_dependents`, `_inherit_access_tags`, `_propagate_access_tags`, and `trace_access_tags`.

The `Network` search catches imports and type annotations:

- `reasons/check_stale.py:14`, `63`, `161`, `312`, `369`, `429`
- `reasons/compact.py:10`, `19`
- `reasons/export_card.py:4`, `31`
- `reasons/export_markdown.py:4`, `7`
- `reasons/import_agent.py:24`, `523`, `548`, `565`, `586`
- `reasons/import_beliefs.py:18`, `172`
- `reasons/storage.py:14`, `124`, `206`, `349`
- `reasons/network.py:17`
- `reasons_lib/network.py:2` re-exports the module with `from reasons.network import *`

The lowercase `network` search catches actual object usage that the class-name search often misses:

- `reasons/storage.py:351` constructs `network = Network()`.
- `reasons/check_stale.py` uses `network.repos` and `network.nodes` at lines such as `79–86`, `174–179`, and `385`.
- `reasons/storage.py:206` defines `save(self, network: Network)`, and `349` defines `load(self) -> Network`.

The `\bnet\b` search catches the most important alias: local variables and parameters named `net`.

- `reasons/merkle.py` uses `net` as a parameter and object alias across `_fresh_merkle_hash` (`17`), `_fresh_content_hash` (`41`), `compute_merkle_hash` (`52`), `compute_content_hash` (`59`), `verify_justification` (`88`), `verify_all` (`110`), and `backfill_hashes` (`130`). Bodies access `net.nodes` at lines such as `25`, `115`, and `135`.
- `reasons/api.py` uses `with _with_network(...) as net:` at lines `230`, `253`, `336`, and `451`, then operates through `net.nodes` / `net.add_node` at nearby lines such as `232–233`, `255`, `343–344`, and `386`.
- `tests/test_network.py` uses `net = Network()` throughout the first 250 lines, including `TestAddNode`, `TestRetraction`, `TestRestoration`, `TestMultipleAntecedents`, and `TestNogood`.

The import search also catches functional aliases:

- `reasons/api.py:1991` imports `import_into_network`
- `reasons/api.py:2383` imports `download_network`
- `reasons/api.py` performs local `from .network import Network` imports at lines `2628`, `2670`, `2699`, `2740`, and `2978`
- `reasons_lib/network.py:2` re-exports the network module

## What is missing / limitations

- The result arrays are **not exhaustive**. The JSON repeatedly shows a smaller list of matches than `total_count`; for example, `\bnet\b` has `total_count: 2089` but only a sample is shown.
- The definition of `_with_network` in `reasons/api.py` is not included, so we can infer it yields a `Network`-like object named `net`, but we cannot inspect its implementation from these observations.
- `reasons/network.py` is only read through line 250, so later methods such as truth recomputation and nogood handling are not visible here.
- `\bnet\b` is a broad search and may include false positives in the full result set; the visible samples are consistent with `Network` aliases, but the complete 2089 matches were not provided.

## Topics to Explore

- [file] `reasons/network.py` — Read beyond line 250 to inspect `_compute_truth`, `recompute_all`, nogood handling, and other core propagation methods.
- [function] `reasons/api.py:_with_network` — Confirms how `net` is produced and why many API methods operate through the `net` alias.
- [function] `reasons/pg.py:what_if_retract` — Shows the PG-side implementation of what-if behavior and how `_collect_what_if_results` is used.
- [file] `tests/test_network.py` — Demonstrates the standard `net = Network()` alias pattern and expected retraction/restoration semantics.
- [general] `full-search-results` — Fetch the complete matches for the truncated searches to verify all indirect `Network`, `network`, `net`, and `what_if` references.

## Beliefs

- `network-is-defined-in-reasons-network-py` — `Network` is defined at `reasons/network.py:17`; instances own `nodes`, `nogoods`, `repos`, `log`, and `meta`.
- `mcp-what-if-dispatches-to-what-if-api-functions` — `reasons/mcp_server.py:176` `what_if` calls `api.what_if_assert` (190), `api.what_if_supersede` (194), or `api.what_if_retract` (197) based on `action`.
- `what-if-api-functions-dispatch-to-pg` — `reasons/api.py` `what_if_retract` (512), `what_if_assert` (580), and `what_if_supersede` (647) pass matching operation names to `_pg_dispatch` at lines 524, 591, and 659.
- `net-is-a-local-alias-for-network` — `reasons/merkle.py` and `reasons/api.py` use `net` as the local name for `Network` instances, including `with _with_network(...) as net:` at `reasons/api.py:230`, `253`, `336`, and `451`.
- `cli-what-if-maps-to-cmd-what-if` — `reasons/cli.py:4109` registers `"what-if": cmd_what_if`, and `cmd_what_if` is defined at `reasons/cli.py:415`.
