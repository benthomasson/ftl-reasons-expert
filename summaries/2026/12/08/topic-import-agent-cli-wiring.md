---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: How `reasons import-agent` and `reasons sync-agent` subcommands in `cli.py` route into `import_agent`; the search for this wiring returned no matches, so it must be inspected directly

# How `reasons import-agent` / `reasons sync-agent` route into `import_agent`

## What the layers look like

The observations point to a three-layer call chain:

1. **CLI layer** — `reasons/cli.py` (4468 lines). The only internal import at the top is `from . import api`. The visible handlers (lines 1–300) follow a uniform pattern: a `cmd_*` function calls exactly one `api.*` function and formats the returned dict for the terminal. For example:
   - `cmd_init` → `api.init_db(...)` (line ~17)
   - `cmd_add` → `api.add_node(...)` (line ~47)
   - `cmd_add_justification` → `api.add_justification(...)` (line ~71)
   - `cmd_retract` → `api.retract_node(...)` (line ~140)

2. **API layer** — `reasons/api.py:1996` defines `def import_agent(`. This is the function a CLI handler would call, mirroring how `cmd_add` calls `api.add_node`.

3. **Implementation layer** — `reasons/import_agent.py:522` defines `def import_agent(`. Its module docstring documents the intended invocations verbatim:

   ```
   reasons import-agent aap-expert ~/git/aap-expert/beliefs.md
   reasons sync-agent  aap-expert ~/git/aap-expert/beliefs.md
   ```

   That docstring confirms `import_agent.py` is the implementation behind **both** subcommands. The presence of helpers `_justifications_match` (line ~78) and `_update_node_justifications` (line ~91) — which replace existing justifications and re-register dependents — matches the semantics of `sync-agent`: re-importing into an existing network without duplicating nodes.

So the intended chain is:

```
argparse subparser "import-agent"/"sync-agent"
        │  set_defaults(func=cmd_import_agent / cmd_sync_agent)
        ▼
cmd_import_agent(args)  /  cmd_sync_agent(args)     # in reasons/cli.py
        ▼  api.import_agent(agent_name=..., source_path=..., sync=...)
reasons/api.py:1996  def import_agent(...)
        ▼
reasons/import_agent.py:522  def import_agent(...)
```

## Where the observed wiring breaks down

The searches for `import-agent|sync-agent`, `agent`, and `import_agent|sync_agent` in `cli.py` returned **zero matches**, and the dynamic-dispatch scan (`importlib|import_module|__import__|getattr|runpy`) also returned zero. That is inconsistent with the documented usage in `import_agent.py` unless one of these is true:

- The grep scope did **not** cover the full 4468-line file. Only lines 1–300 (`read_cli_parser_setup`) were actually inspected; the parser construction — which is where a literal like `sub.add_parser("import-agent", ...)` would live — is almost certainly below line 300 (typically a `_build_parser()` / `main()` region near the end of such a file). The "0 matches" results are reported without a stated line range, so their coverage is unconfirmed.
- The handler is named without the token "agent" (unlikely given the visible `cmd_add` / `cmd_add_justification` naming convention, which would predict a `cmd_import_agent` / `cmd_sync_agent`).
- The subcommand names are assembled from fragments (e.g., `"-".join(["import", "agent"])`), which the `importlib|getattr` patterns would not catch and the literal grep would miss.

## What is missing to close the trace

The observations are **insufficient to prove the exact binding line**. To finish the trace the following must be read directly:

- The remainder of `reasons/cli.py` (lines 301–4468), especially:
  - the `argparse.ArgumentParser(...)` / `add_subparsers(...)` call,
  - `add_parser("import-agent"|"sync-agent", ...)` calls,
  - `set_defaults(func=cmd_import_agent)` / `set_defaults(func=cmd_sync_agent)`.
- The body of `reasons/api.py:1996` `import_agent` — to confirm whether `sync-agent` calls the *same* API function with a `sync=True`-style flag, or a separate `api.sync_agent`.
- The body of `reasons/import_agent.py:522` `import_agent` — to see how the `sync`/`only_in` parameters from the docstring flow into the helpers (`_ensure_agent_nodes`, `_build_justifications`, `_topo_sort_claims`).
- The console-script entry point (`pyproject.toml` / `setup.py`) — to confirm the `reasons` executable actually points at `reasons.cli:main` and not a sibling module.

## Topics to Explore

- [file] `reasons/cli.py` — Read lines 301–4468 for the parser construction; this is where the `"import-agent"` / `"sync-agent"` subparsers and `set_defaults(func=...)` binding live
- [function] `reasons/api.py:import_agent` — The API-layer adapter; confirms whether `sync-agent` reuses `import_agent` with a flag or calls a distinct `sync_agent`
- [function] `reasons/import_agent.py:import_agent` — Implementation at line 522; check its `sync` / `only_in` parameters and how `_update_node_justifications` supports re-import
- [file] `pyproject.toml` — Locate the `reasons` console-script entry point to verify it resolves to `reasons.cli:main`
- [general] `argparse-subparser-registry` — How `cmd_*` handlers are registered with subparsers; whether registration is literal or loop-driven (explains the zero-match grep)

## Beliefs

- `cli-imports-api-relative` — `reasons/cli.py` depends on `from . import api` as its only internal (non-stdlib) import, making `api` the sole bridge to the rest of the package
- `import-agent-has-two-definitions` — `import_agent` is defined in `reasons/api.py:1996` (API layer) and `reasons/import_agent.py:522` (implementation layer)
- `import-agent-docstring-documents-both-subcommands` — The `reasons/import_agent.py` module docstring explicitly lists `reasons import-agent` and `reasons sync-agent` invocations, asserting both subcommands target this module
- `cli-handlers-delegate-to-api` — Visible `cmd_*` functions each call exactly one `api.*` function and format the returned dict (e.g., `cmd_init` → `api.init_db`, `cmd_add` → `api.add_node`)
- `agent-strings-absent-from-searched-cli-scope` — Searches for `agent`, `import-agent|sync-agent`, and `import_agent|sync_agent` returned zero matches, so the subparser registration is not present in the inspected 1–300 line window and its exact location remains unconfirmed
