---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Claude uses `-p` as `--print`; Gemini uses `-p` as `--prompt`. Understanding this divergence explains the empty-string workaround and how a future refactor could unify handling.

# `-p` Is a Homoglyph: One Token, Two Flags

Both CLIs in `MODEL_COMMANDS` (`reasons/llm.py`, lines ~49–53) are invoked with a `-p` token, but it's a *different flag* in each:

```python
MODEL_COMMANDS = {
    "claude": ["claude", "-p", "--output-format", "json"],           # -p == --print (boolean mode flag)
    "gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""],    # -p == --prompt (consumes a value)
}
```

- **Claude**: `-p` is short for `--print` — a boolean switch meaning "non-interactive: read the prompt from stdin, write the response to stdout, exit." It takes no value.
- **Gemini**: `-p` is short for `--prompt` — an option that *consumes the next argv token as its value*.

Nothing in the repo spells this out. A repo-wide grep for `--print` and `--prompt` returns **zero** matches — only the short forms are ever used, so the two `-p`s look identical and the semantic difference is invisible. Even the module docstring (lines 9–10) says "CLI models use `--output-format json`", which is Claude's vocabulary; Gemini actually uses `-o json`.

## The invariant that forces the empty-string workaround

`reasons/llm.py` has one unified prompt-delivery path. The docstring (line 7) states it: *"CLI-based models pipe prompts to stdin and read responses from stdout."* `test_invokes_subprocess` in `tests/test_llm.py` confirms the mechanism — `invoke_model` calls `subprocess.run(cmd, ..., input="hello")`. The prompt is **stdin, never argv**.

That invariant is exactly what the `""` reconciles:

- For **Claude**, `-p` + stdin is a natural fit: the flag takes no value, and print mode reads stdin by design.
- For **Gemini**, the code still wants the prompt on stdin (same code path), but `-p` demands a value. Omit the value and argument parsing breaks (or `-p` swallows the next flag); omit the flag entirely and the CLI may drop into its interactive REPL. So the command passes `-p ""`: the empty string satisfies parsing, forces non-interactive mode, and the real prompt still arrives via stdin.

So `""` is not data — it's a **placeholder** whose entire job is letting Gemini's value-consuming `-p` coexist with stdin-based delivery. Passing the real prompt as the `-p` value instead would fork the code path, reintroduce quoting hazards, hit argv length limits for long prompts, and leak prompt contents to `ps`.

## The ordering is also a consequence

Notice where `-p` sits in each list. Claude's boolean `-p` is *first* — safe, because it consumes nothing. Gemini's `["-p", ""]` pair is *last* — necessary, because `-p` grabs the next token; placed earlier it would eat `--skip-trust`, `-m`, or `-o`. The same forced ordering repeats in `resolve_model_cmd`'s submodel branches (lines ~183–188):

```python
return ["claude", "-p", "--model", submodel, "--output-format", "json"]
return ["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]
```

## The divergence doesn't end with input

The provider split shows up a third time on the output side. `_parse_cli_json` branches at line 136 on `model.startswith("gemini")` because the JSON schemas differ: Claude emits `result` + `usage` (with cache tokens) + `total_cost_usd`; Gemini emits `response` + `stats.models.<name>.tokens.input/.candidates` and no cost (records `0.0`). So "how Gemini differs from Claude" is smeared across three sites: `MODEL_COMMANDS` (~line 50), the `gemini:` branch of `resolve_model_cmd` (line 186), and the gemini branch of `_parse_cli_json` (line 136).

## How a refactor could unify this

Unification means turning provider differences into **data** instead of scattered branches:

1. **Minimal**: keep the lists but name the quirk — e.g. a `GEMINI_PROMPT_PLACEHOLDER = ""` constant, or at least a comment ("gemini's `-p/--prompt` requires a value; empty value keeps prompt delivery on stdin"). Today the `""` is a bare literal whose meaning lives only in the tests.
2. **Structured**: a per-provider spec owning all divergence in one place:

```python
@dataclass(frozen=True)
class CliProviderSpec:
    binary: str
    mode_flags: tuple[str, ...]      # ("-p",) for claude; ("-p", "") for gemini
    model_flag: str                  # "--model" vs "-m"
    output_flags: tuple[str, ...]    # ("--output-format", "json") vs ("-o", "json")
    extra: tuple[str, ...]           # ("--skip-trust",) for gemini
    parse_output: Callable[[str, str], str]
```

`resolve_model_cmd` collapses to a spec lookup + assembly; `_parse_cli_json`'s branch becomes `spec.parse_output`. The workaround stops being a magic literal and becomes a documented spec field. The deeper insight: what actually differs per provider is (a) how the prompt enters and (b) what the output JSON looks like — today those two facts live ~70 lines apart.

**Refactor cautions**: `tests/test_llm.py` (lines 26–39) pins exact argv lists, so those tests are the executable spec of the workaround and must change in lockstep. And note the unit tests mock `subprocess.run` — they verify *what we send*, not *how the real gemini binary behaves*. The `-p ""` → reads-stdin contract has zero test coverage in this repo; if gemini-cli changes it upstream, only live runs would notice.

## What the observations don't show

- `invoke_model` itself — the read of `reasons/llm.py` stops at line 200 of 327, so the function that actually calls `subprocess.run(..., input=prompt)` isn't visible; its behavior is inferred from the docstring and `test_invokes_subprocess`.
- The gemini-cli's own semantics: *why* an empty `--prompt` value yields stdin reading rather than an error or an empty prompt. That's external to this repo and is the load-bearing assumption behind the workaround.
- Any in-code explanation of the `""` — the grep for "workaround"/"empty string" found nothing in `llm.py`; the four matches (`reasons/review.py:118`, `reasons/api.py:4735`, `reasons/cli.py:4171/4257`) are unrelated.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — The actual subprocess dispatch lives past line 200 of the read; it's where the stdin-piping invariant is implemented and where any unified refactor lands.
- [general] `gemini-cli-prompt-semantics` — Upstream gemini-cli source/docs for `-p/--prompt`: what an empty value does, whether the stdin fallback is version-dependent, and whether `--skip-trust` has a config-file alternative.
- [function] `reasons/llm.py:_parse_cli_json` — The output-side half of the divergence: Claude's `result`/`usage`/`total_cost_usd` schema vs Gemini's `response`/`stats` schema (gemini branch at line 136).
- [file] `tests/test_llm.py` — Lines 26–39 pin exact argv lists; these tests are the only place the empty-string workaround is effectively documented and are the starting point for any refactor.
- [general] `cli-provider-spec-design` — Sketching the `CliProviderSpec` dataclass (mode flags, model flag, output flags, parser) that would turn the scattered per-provider branches into data.

## Beliefs

- `cli-prompt-delivery-uses-stdin` — `invoke_model` delivers every CLI prompt via `subprocess.run`'s `input=` kwarg (stdin), never as an argv value; `test_invokes_subprocess` asserts `args[1]["input"] == "hello"`.
- `claude-p-is-boolean-print-flag` — Claude's `-p` (`--print`) consumes no argument value, which is why it can safely appear first in the argv list.
- `gemini-p-requires-value` — Gemini's `-p` (`--prompt`) consumes the next token as its value, so every gemini command ends with the pair `["-p", ""]`, where the empty string is a placeholder keeping prompt delivery on stdin.
- `provider-divergence-spans-three-sites` — Claude-vs-Gemini differences are encoded in three separate places: `MODEL_COMMANDS` (~line 50), the `gemini:` branch of `resolve_model_cmd` (line 186), and the gemini branch of `_parse_cli_json` (line 136).
- `tests-pin-exact-argv-lists` — `tests/test_llm.py` asserts exact command lists per model (lines 26–39), so any refactor of command construction must update those assertions in lockstep.
