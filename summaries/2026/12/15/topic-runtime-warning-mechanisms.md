---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Search for `warnings.warn`, `DeprecationWarning`, `sys.stderr` writes, and custom argparse actions near the deprecated aliases.

The observations show a **soft-deprecation pattern in the CLI help text only**, not Python warning machinery. There are deprecated aliases, but no observed `warnings.warn`, no `DeprecationWarning`, no custom `argparse.Action`, and no evidence that `sys.stderr` writes are being used as deprecation notices near the aliases.

### Deprecated aliases found

- `reasons/cli.py:3402`  
  `help="(deprecated alias for --domain-id)")`  
  This is an argparse `help=` string. The option name and enclosing function are not visible in the provided excerpt, so we cannot confirm what runtime behavior, if any, accompanies this alias.

- `reasons/cli.py:4300`  
  `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")`  
  This registers a `research` subparser whose help text calls it a deprecated alias for `repair`. The surrounding parser wiring is not included in the observations.

- `reasons/api.py:4735`  
  `'outdated', 'deprecated', 'fragile', 'brittle', 'hack', 'workaround',`  
  This is a term in a list, not an alias or warning mechanism. It appears unrelated to CLI deprecation handling unless surrounding API code says otherwise.

### Warning APIs

- `warnings.warn`: **0 matches**
- `DeprecationWarning`: **0 matches**

So the observed codebase does **not** currently emit Python warnings for deprecated CLI aliases. The deprecation signal is documentation in argparse help text, at least for the two CLI matches above.

### `sys.stderr` writes

`sys.stderr` is used heavily: **192 total matches** in the search, though only the first 30 are shown. Visible examples are in:

- `reasons/ask.py:407`, `:411`, `:418`, `:421`, `:425`, `:451`, `:455`, `:458`, etc. — progress/error messages such as `"Dual path: running TMS..."` and `"LLM timed out after ..."`
- `reasons/contradictions.py:165`, `:178`, `:239`, `:255` — batching/progress and warnings
- `reasons/propose_update.py:315`, `:329` — batching/progress and warnings
- `reasons/repair.py:411`, `:427`, `:442`, etc. — progress and error output

The first 500 lines of `reasons/cli.py` also contain many `sys.stderr` writes in command handlers such as `cmd_init`, `cmd_add`, `cmd_remove_justification`, etc. However, the supplied observations do **not** include the code around `reasons/cli.py:3402` or `reasons/cli.py:4300`, so we cannot determine whether any `sys.stderr` writes occur immediately near those deprecated aliases.

### Custom argparse actions

- `argparse.Action`: **0 matches**
- `class .*Action`: **1 match**, but it is a test class:
  - `tests/test_repair_premises.py:287` — `class TestRepairActionMetadata:`

There is no observed custom argparse action implementation that could intercept deprecated aliases and emit warnings or special behavior. `reasons_lib/cli.py` is only a 3-line star re-export of `reasons.cli`, so it does not add separate alias handling.

### Bottom line

The deprecated CLI aliases appear to be handled by argparse parser/help declarations, not by runtime warning APIs or custom argparse actions. To confirm whether deprecated aliases emit any stderr message or have special handling, the missing context is the code directly around `reasons/cli.py:3402` and `reasons/cli.py:4300`, plus the full `sys.stderr` match list filtered to those regions.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the parser construction around lines 3402 and 4300 to see the exact deprecated aliases and any adjacent behavior.
- [general] `deprecated-cli-alias-behavior` — Determine whether deprecated aliases should emit runtime warnings or remain help-text-only.
- [file] `tests/test_repair_premises.py` — Check `TestRepairActionMetadata`; it is the only `.*Action` class found and may clarify repair metadata behavior.
- [general] `stderr-vs-warnings` — Decide whether CLI deprecation notices should use `sys.stderr`, `warnings.warn`, or argparse help text.
- [file] `reasons/ask.py` — Review representative `sys.stderr` usage patterns for progress/error reporting conventions.

## Beliefs

- `deprecated-cli-aliases-use-help-text` — The observed deprecated CLI aliases are documented through argparse `help=` strings at `reasons/cli.py:3402` and `reasons/cli.py:4300`.
- `warnings-warn-absent` — No `warnings.warn` calls were found in the searched codebase.
- `deprecationwarning-absent` — No `DeprecationWarning` references were found in the searched codebase.
- `research-subparser-is-deprecated-repair-alias` — `reasons/cli.py:4300` adds a `research` subparser whose help text describes it as a deprecated alias for `repair`.
- `no-custom-argparse-action-implemented` — No `argparse.Action` subclasses were found; the only matching `.*Action` class is `TestRepairActionMetadata` in tests.
