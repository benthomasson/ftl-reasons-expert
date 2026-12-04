---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Compare `-s`, `-t`, `--debug`, `--eol`, and `--format` to see which output is stable to parse and which is human-oriented.

## Summary

Only `--format` is actually evidenced in the provided observations. The other flags — `-s`, `-t`, `--debug`, and `--eol` — do not appear in the supplied CLI definitions, usages, or README search results. So a full comparison across all five flags is not possible from these observations alone.

The key finding is that `--format` is **not one global output contract**. It is defined separately on many subcommands in `reasons/cli.py`, with different allowed values and defaults. Some values are machine-parseable, while others are clearly human-oriented.

## `--format` behavior

`--format` is declared repeatedly in `reasons/cli.py`:

- `full` / `names-only`, default `full` — lines 3328, 3363, 3423, 3730, 3800, 4086
- `default` / `names-only`, default `default` — line 3702
- `markdown` / `json` / `minimal` / `names-only`, default `markdown` — line 3710
- `compact` / `markdown` / `json` / `minimal` — line 3740
- `text` / `json`, default `text` — line 3765
- `text` / `json` / `markdown`, default `text` — line 3795
- `markdown` / `json`, default `markdown` — line 3989

That means `--format` support varies by command. There is no single `--format` schema across the CLI.

### Stable-to-parse `--format` values

The most machine-friendly choices are:

- **`json`** where supported — structured output intended for parsing. Examples: `reasons/cli.py:3710`, `3740`, `3765`, `3795`, `3989`.
- **`names-only`** — intended to print only node IDs. In `cmd_status`, `reasons/cli.py:1418` reads `fmt = getattr(args, "format", "full")`, then later prints only `node["id"]` when `fmt == "names-only"`. That gives simple line-delimited IDs.
- Tests also exercise `--format names-only` for several commands in `tests/test_cli.py:1738-1786`, which supports the idea that it is the simple/script-friendly format.

### Human-oriented `--format` values

These are presentation formats, not stable machine contracts:

- `full` — default for many commands, includes human labels, counts, brackets, text summaries.
- `default` — command-specific human default.
- `markdown` — documentation/report-oriented.
- `text` — human-readable text.
- `compact` — compressed human summary.
- `minimal` — reduced human output.

For example, `cmd_status` prints headers like `Beliefs: ...`, `Namespaces (...)`, and lines like `[+] id: text` unless `names-only` is used. That output is useful to humans but fragile to parse because it embeds prose, counts, punctuation, and node text.

## Flag comparison table

| Flag | Evidence in observations | Parse stability assessment |
|---|---|---|
| `--format` | Defined many times in `reasons/cli.py` with command-specific choices; used in `cmd_status` at `reasons/cli.py:1418` | Mixed. `json` and `names-only` are stable/script-friendly. `full`, `default`, `markdown`, `text`, `compact`, `minimal` are human-oriented. |
| `-s` | No definitions or usages found in the provided observations | Unknown / insufficient evidence. |
| `-t` | No definitions or usages found in the provided observations | Unknown / insufficient evidence. |
| `--debug` | No definitions or usages found in the provided observations | Unknown / insufficient evidence. |
| `--eol` | No definitions or usages found in the provided observations | Unknown / insufficient evidence. |

The search for README documentation of `--format`, `--eol`, `--debug`, `-s`, or `-t` returned zero matches, so the observations also do not include user-facing documentation for these flags.

## Conclusion

From the available code, the safest parsing strategy is:

1. Prefer `--format json` when the subcommand supports it.
2. Use `--format names-only` when you only need node IDs.
3. Treat `full`, `default`, `markdown`, `text`, `compact`, and `minimal` as human-oriented output.

For `-s`, `-t`, `--debug`, and `--eol`, the observations are insufficient. To compare them reliably, we would need their `add_argument(...)` definitions, their usage sites, and any tests or documentation describing their output.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the parser construction around lines 3300–4100 to see the full subcommand-specific `--format` definitions and locate any `-s`, `-t`, `--debug`, or `--eol` definitions.
- [function] `reasons/cli.py:cmd_status` — Review how `args.format == "names-only"` is handled versus the human-oriented default output.
- [file] `tests/test_cli.py` — Read the tests around lines 1738–1786 for `--format names-only`, and the stats JSON tests, to see which outputs are explicitly parsed.
- [general] `global-cli-flags` — Search the full CLI parser for short flags and global flags like `--debug` and `--eol`, since they were absent from the provided observations.
- [file] `reasons/api.py` — Understand the underlying result dictionaries that `--format json` and other structured outputs expose.

## Beliefs

- `format-is-per-subcommand` — `--format` is defined separately on multiple subcommands with different allowed values, not as one global schema.
- `format-names-only-produces-line-delimited-ids` — `cmd_status` prints only `node["id"]` values when `args.format == "names-only"` in `reasons/cli.py`.
- `format-json-is-structured-choice` — Several `--format` definitions include `json`, enabling structured output for those commands.
- `format-human-defaults-vary` — Default `--format` values include `full`, `default`, `markdown`, and `text` across different subcommands.
- `short-flags-not-present-in-observations` — The provided observations contain no definitions or usages for `-s`, `-t`, `--debug`, or `--eol`.
