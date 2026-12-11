---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Decide whether to keep relying on `add_parser` only or maintain an explicit command registry for introspection.

## Answer: Keep `add_parser` as the source of truth, extract `build_parser()`, and derive introspection from argparse — do **not** add a parallel command registry yet.

### What the code actually looks like

- `reasons/cli.py` is 4,468 lines and registers 96 subcommands through repeated `sub.add_parser("...", help="...")` calls (e.g. `reasons/cli.py:3406`, `:3411`, `:3604`, `:3786`).
- There is **no** `build_parser` or `create_parser` factory — both symbol searches returned `count: 0`. So the parser is assembled inline (most likely inside `main()`), and the parser object is not importable for inspection.
- There is **no** CLI command registry. The `COMMANDS|registry` grep hits are unrelated: `MODEL_COMMANDS` in `reasons/llm.py:49` maps LLM model names to command templates (used at `:181-195`), and the "registry" strings in `reasons/import_beliefs.py:209-211` / `reasons/pg.py:2423-2424` refer to belief-import dependencies, not CLI commands.
- Introspection is essentially absent: the `introspect|list_commands|subcommands` grep produced one hit in `reasons/llm.py:171`, unrelated to the CLI.
- The module docstring at `reasons/cli.py:1-11` reinforces that commands are "thin wrappers around `reasons.api`" — the parser wiring is deliberately boilerplate.
- `reasons_lib/cli.py:1-3` is a `from reasons.cli import *` shim, so any helper added to `reasons.cli` is automatically re-exported.
- Tests (`tests/test_cli.py:15-27`) patch `sys.argv` and call `main()`, so every test round-trips through the full parser; there is no test that enumerates commands.

### The decision

The pain here is **not** lack of introspection — no consumer of an introspection API exists in the observations. The pain is a 4,468-line module with 96 repeated `add_parser` blocks and no factory function.

A **parallel registry** would duplicate metadata that argparse already owns (the `help=` strings at each `add_parser` line, the `add_argument` specs, the default handlers). That creates a drift hazard: registry says X, parser says Y, and nothing mechanically proves they match.

Keeping `add_parser` as the *only* place commands are declared, but refactoring the assembly, gives you introspection without duplication:

1. **Extract `build_parser() -> argparse.ArgumentParser`** from `main()`. This alone makes the parser importable and testable, and gives you a stable hook.
2. **Add a small `list_subcommands(parser)` helper** that walks `parser._subparsers._group_actions[0].choices` (or, less privately, iterates `parser._actions`). This is the introspection surface: `--help`, docs generation, shell completion, a `reasons commands` listing.
3. **Keep `main()` as `parser = build_parser(); parser.parse_args(); args.func(args)`**.

Only escalate to a declarative registry if:
- A real consumer needs structured per-command metadata beyond argparse's reach (examples, aliases, categories, doc URLs), **or**
- The `add_parser` boilerplate itself becomes the dominant maintenance cost.

If you cross that line, make the registry **drive** parser construction (registry → `build_parser`), never shadow it, so the parser remains the single executable truth. `reasons/llm.py:49`'s `MODEL_COMMANDS` dict + `list(MODEL_COMMANDS)` at `:195` is the existing precedent for that "dict as source, enumerate from it" pattern.

### Why not a full registry now

- **No current consumers.** The only introspection hit is LLM model resolution — not the CLI.
- **Real metadata already exists.** Each `sub.add_parser(..., help=...)` carries the description; duplicating it risks stale entries.
- **The actual hazard is elsewhere.** Zero `build_parser`/`create_parser` symbols means the parser isn't reusable at all. Fixing that is a two-level refactor (function extraction + helper), far cheaper than maintaining 96 registry entries plus their parser counterparts.
- **Tests won't validate a registry.** `tests/test_cli.py:15-27` only exercises behavior via `main()`; a registry would be untested ceremony unless you add parity assertions.

### What's missing from the observations

- The body of `main()` (lines beyond 500) — I cannot confirm whether `set_defaults(func=...)` is used uniformly or whether any ad-hoc dispatch table exists.
- Whether any docs generator, shell-completion script, or `--help` snapshot test consumes a command list today.
- Whether the 96 `add_parser` calls are truly uniform (some may have custom `formatter_class`, aliases, or nargs quirks that a registry would have to model).

## Topics to Explore

- [function] `reasons/cli.py:main` — Confirm how the 96 `add_parser` calls are sequenced and whether `set_defaults(func=...)` is the dispatch pattern; this determines how easy `build_parser()` extraction is.
- [file] `reasons/llm.py` — Inspect `MODEL_COMMANDS` (line 49) and its `list(...)`-based introspection at 181-195 as the in-repo precedent for a dict registry.
- [file] `tests/test_cli.py` — Verify no test currently asserts a command inventory; if you add introspection, this is where parity tests belong.
- [general] `argparse-subparser-introspection` — Evaluate `parser._subparsers._group_actions[0].choices` versus `parser._actions` stability across supported Python versions.
- [file] `reasons_lib/cli.py` — Confirm the shim `import *` will pick up a new `build_parser`/`list_subcommands` without `__all__` changes.

## Beliefs

- `add-parser-is-only-command-registration` — All CLI subcommands in `reasons/cli.py` are declared exclusively via `sub.add_parser(...)`; no command registry or dispatch table exists.
- `no-build-parser-factory` — Neither `build_parser` nor `create_parser` is defined anywhere in the codebase (symbol searches returned 0), so the parser is assembled inline.
- `model-commands-precedent` — `reasons/llm.py:49` defines `MODEL_COMMANDS` as a dict and `:181-195` introspects it via `list(MODEL_COMMANDS)`, demonstrating an established dict-registry pattern in this repo.
- `cli-tests-require-full-main` — `tests/test_cli.py:15-27` runs commands by patching `sys.argv` and calling `main()`, so command discovery currently requires full parser construction.
- `reasons-lib-cli-is-reexport-shim` — `reasons_lib/cli.py` is a bare `from reasons.cli import *` shim, so any introspection helper added to `reasons.cli` is automatically exposed there.
