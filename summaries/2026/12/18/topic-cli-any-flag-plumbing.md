---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Since the observations did not find literal `--any` matches, locate the CLI parser that maps `--any` to `any_mode=True`.

## Explanation

The observations are **sufficient to trace the `--any` → `any_mode` flow after argparse parses the flag**, but they are **not sufficient to identify the exact `add_argument("--any", ...)` line** in the CLI parser. The returned excerpt of `reasons/cli.py` only covers lines 1–500 of 4,468, and the parser construction is not in that excerpt. Also, the search result claiming 0 matches in `reasons/cli.py` is inconsistent with the read output, which clearly contains `any_mode` at line 35 and `argparse` at line 5, so treat that search result as inconclusive/buggy.

What the observations do establish is this mapping chain:

1. **CLI dispatch layer reads `args.any` and converts it to `any_mode`.**
   - In `reasons/cli.py`, `cmd_add` calls `api.add_node(...)` with:
     ```python
     any_mode=getattr(args, "any", False),
     ```
     at `reasons/cli.py:57`.
   - In `reasons/cli.py`, `cmd_add_justification` calls `api.add_justification(...)` with the same:
     ```python
     any_mode=getattr(args, "any", False),
     ```
     at `reasons/cli.py:80`.
   - The warning helper `_warn_multi_premise(premise_count, any_mode)` at `reasons/cli.py:35` also consumes the same boolean at `reasons/cli.py:37`.

2. **The CLI argument name is `any`, not `any_mode`.**
   - The parser therefore sets `args.any = True` for `--any`, and the wrappers translate that into the API keyword `any_mode=True`.
   - The exact argparse declaration is likely later in `reasons/cli.py` in the top-level parser-building/dispatch code, e.g. something equivalent to:
     ```python
     parser.add_argument("--any", action="store_true")
     ```
     but that line is not shown in the observations.

3. **The API layer receives `any_mode` and performs the expansion.**
   - `reasons/api.py:287` defines `any_mode: bool = False` for `add_node`.
   - `reasons/api.py:324` checks `if any_mode and len(antecedents) > 1:` to expand an SL into per-antecedent justifications.
   - `reasons/api.py:413` defines `any_mode: bool = False` for `add_justification`.
   - `reasons/api.py:457` checks `if any_mode and jtype == "SL" and len(antecedents) > 1:` for the same expansion.

4. **`reasons_lib/cli.py` is not the parser.**
   - It is only a re-export shim:
     ```python
     from reasons.cli import *  # noqa: F401,F403
     ```
     so the real CLI and parser live in `reasons/cli.py`.

5. **`reasons/derive.py:664` is a separate mapping.**
   - `any_mode=p.get("mode") == "any"` maps a proposal payload field `mode` to the API argument. It is not the command-line `--any` parser.

So the correct answer is: **the `--any` flag becomes `args.any` via argparse, then `reasons/cli.py:57` and `reasons/cli.py:80` map `args.any` to `any_mode` when calling `reasons.api.add_node` and `reasons.api.add_justification`.** The missing observation is the actual `add_argument("--any", ...)` declaration, which should be in the remaining ~3,968 lines of `reasons/cli.py`.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the remainder after line 500 for the argparse construction and the exact `--any` declaration.
- [function] `reasons/cli.py:cmd_add` — Shows the CLI wrapper conversion from `args.any` to `any_mode` at line 57.
- [function] `reasons/cli.py:cmd_add_justification` — Shows the same conversion at line 80 for justification additions.
- [function] `reasons/api.py:add_node` — Receives `any_mode` and expands multi-antecedent SL justifications.
- [function] `reasons/api.py:add_justification` — Receives `any_mode` and performs the analogous expansion.

## Beliefs

- `cli-any-flag-maps-to-args-any` — The CLI wrappers read `args.any` via `getattr(args, "any", False)` and pass it as `any_mode` to API calls.
- `api-add-node-uses-any-mode-expansion` — `api.add_node` accepts `any_mode` and expands an SL into per-antecedent justifications when `any_mode` is true and there is more than one antecedent.
- `api-add-justification-uses-any-mode-expansion` — `api.add_justification` accepts `any_mode` and applies the same expansion logic for SL justifications.
- `reasons-lib-cli-reexports-reasons-cli` — `reasons_lib/cli.py` only re-exports `reasons.cli`, so the parser is implemented in `reasons/cli.py`.
- `derive-any-mode-maps-proposal-mode` — `reasons/derive.py:664` maps proposal payload `mode == "any"` to `any_mode`, separately from CLI flag parsing.
