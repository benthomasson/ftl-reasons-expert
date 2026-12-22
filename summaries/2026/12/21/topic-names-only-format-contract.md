---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The `--format names-only` convention pinned by `TestNamesOnlyFormat`; worth checking every subcommand honors it uniformly.

# The `--format names-only` Convention

## What the convention is

`names-only` is a machine-readable output mode: emit **bare node IDs** — no text, no status markers, no neighbor context. The stated motivation is visible in `reasons/mcp_server.py:258`, which markets it as *"bare IDs (900x compression)"* — i.e., token-efficient output for LLM contexts and shell pipelining.

Two things make it a *convention* rather than a feature:

1. **The token is a bare literal, everywhere.** There is no enum, no shared constant. Every dispatch site is a string comparison: `if fmt == "names-only":` (`reasons/cli.py:479, 665, 859, 2282, 2320`), `if format == "names-only":` (`reasons/api.py:3049, 3213, 3347`), `if output_format == "names-only":` (`reasons/mcp_server.py:122, 551, 566`). The pattern `names-only` appears 74 times as a literal.
2. **The parameter name differs per layer, but the value doesn't.** CLI calls the flag `--format`, the API calls the parameter `format`, MCP calls it `output_format`, and `reasons/embeddings.py:437` has its own formatter for `api.similar` results. Uniformity applies to the *value* and the *output shape*, not the flag spelling. (Note also the kebab/snake split: user-facing `"names-only"`, internal identifiers `names_only`.)

## Where it lives

Four independent implementations, one per surface:

| Layer | Dispatch sites | Formatter |
|---|---|---|
| CLI (`reasons/cli.py`) | 5 branches (479, 665, 859, 2282, 2320) | local per-command code |
| API (`reasons/api.py`) | 3 branches (3049, 3213, 3347) | `_format_names_only(matched_ids: list[str], neighbor_ids: set[str]) -> str` at **api.py:3804** — the canonical formatter |
| MCP (`reasons/mcp_server.py`) | 3 branches (122, 551, 566) | local per-tool code |
| Embeddings (`reasons/embeddings.py:437`) | — | its own markdown/json/names-only formatter |

The API layer has one important semantic wrinkle: at `api.py:3346-3348`, names-only **short-circuits before neighbor expansion** (`# names-only: skip neighbor expansion (flat ID list, no context)`) and calls `_format_names_only(matched_ids, set())` with an *empty* neighbor set. Yet `_format_names_only` accepts a `neighbor_ids` parameter, so other callers (likely `compact`, whose branch is at `api.py:3213`) presumably pass real neighbors. "Uniform" here means uniform *token and bare-ID output*, not identical result sets.

## What `TestNamesOnlyFormat` pins

There are **three identically-named classes**, one per interface, plus one standalone test — 19 test functions total:

- `tests/test_cli.py:1744` — 6 tests: status, search, list, compact, trace, explain
- `tests/test_api.py:2081` — 7 tests: search (incl. a `no_results` case), compact (incl. `respects_budget` and `excludes_out` cases), lookup (incl. `no_results`)
- `tests/test_mcp_server.py:608` — 5 tests: search, list-beliefs, compact, status, list-gated
- `tests/test_embeddings.py:543` — `test_names_only`

These classes are the **only cross-layer consistency mechanism**. Nothing in the implementation forces uniformity — the tests do.

## Is it honored uniformly? What holds, what's at risk

**What holds:** the token. All nine CLI `--format` definitions include exactly `"names-only"`:

| cli.py line | choices | default |
|---|---|---|
| 3519, 3554, 3614, 3990, 4062, 4359 | `full`, `names-only` | `full` |
| 3919 | `default`, `names-only` | `default` |
| 3927 | `markdown`, `json`, `minimal`, `names-only` | `markdown` |
| 3971 | `markdown`, `json`, `names-only` | `markdown` |

**What's at risk — the audit you're proposing is warranted, for these reasons:**

1. **Accepting the flag ≠ honoring it.** Argparse's `choices` validates the token but can't detect a handler that never branches on it — such a subcommand would silently print full output and exit 0. There are **9 argparse sites but only 5 local `fmt == "names-only"` branches** in cli.py. The cli.py docstring ("thin wrappers around reasons.api") suggests the gap is delegation to api/embeddings formatters, but the mapping is unverified.
2. **Test coverage is narrower than the flag surface.** CLI tests cover 6 commands; 9 subcommands accept the flag. The API layer also supports a `compact` format value (`api.py:3262`) that CLI site 3927 doesn't expose — the layers' format vocabularies have drifted slightly.
3. **Defaults disagree even within a layer.** MCP docstrings say `"json" (default)` at `mcp_server.py:112, 548, 563` but `"default"` at `mcp_server.py:258`.
4. **Backend parity is unpinned.** All these tests use a sqlite `db_path` fixture, while cli.py contains multiple `--pg` guards ("no PgApi implementation"), so a second API backend exists whose names-only behavior these classes don't cover.

## What the observations can't tell you

- **The exact output contract.** The body of `_format_names_only` (api.py:3804) wasn't read — separator, ordering, dedup, and how `neighbor_ids` render are unknown.
- **Which subcommands own which argparse sites.** The `add_parser(` and `--format` searches both returned 0 matches — clearly a tooling failure, since the `names-only` search shows `p.add_argument("--format", ...)` lines. We cannot name the three untested `--format` subcommands.
- **What the tests actually assert.** `tests/test_cli.py` was only read through line 400; `TestNamesOnlyFormat` starts at 1744, so the pass/fail criteria (exact output shape, exit codes, empty-result behavior) are unseen.

## Topics to Explore

- [function] `reasons/api.py:_format_names_only` — The canonical formatter (line 3804); its body defines the output contract (separator, ordering, neighbor rendering) that all four implementations should match.
- [file] `reasons/cli.py` — Map the nine `--format` argparse sites (3519–4359) to subcommand names and the five `fmt == "names-only"` branches (479, 665, 859, 2282, 2320) to their `cmd_*` functions, to find which subcommands delegate formatting and which might accept the flag without honoring it.
- [file] `tests/test_cli.py` — Lines 1744–1807 hold the CLI `TestNamesOnlyFormat` bodies; the assertions define what "honoring" means operationally (output shape, exit codes, empty results).
- [file] `reasons/embeddings.py` — Line 437 hosts a fourth, independent names-only formatter; check whether its output matches `_format_names_only` or has drifted.
- [general] `pg-backend-names-only-parity` — All names-only tests pin the sqlite backend; whether PgApi implements the same format branches is unverified.

## Beliefs

- `names-only-is-a-literal-string-token` — The convention is carried by the exact literal `"names-only"` compared with `==` at eleven dispatch sites across cli.py, api.py, and mcp_server.py; no enum or shared constant exists.
- `TestNamesOnlyFormat-pins-each-interface-layer` — Three same-named classes (tests/test_cli.py:1744, tests/test_api.py:2081, tests/test_mcp_server.py:608) plus tests/test_embeddings.py:543 pin names-only behavior per layer, 19 test functions total.
- `search-names-only-excludes-neighbors` — In reasons/api.py:3346-3348, the names-only branch skips neighbor expansion and calls `_format_names_only(matched_ids, set())` with an empty neighbor set.
- `cli-format-defaults-vary-by-subcommand` — The nine `--format` sites in cli.py (3519–4359) use three different default labels (`full` ×6, `default` ×1, `markdown` ×2); only the `names-only` value is uniform.
- `cli-accepts-more-than-it-handles-locally` — cli.py defines nine `--format` options accepting `names-only` but contains only five local `fmt == "names-only"` branches, so the remaining subcommands must rely on reasons/api.py or reasons/embeddings.py formatting paths whose mapping is unverified.
