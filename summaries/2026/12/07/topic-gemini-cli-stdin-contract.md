---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Worth verifying how the Gemini CLI handles `-p ""` together with stdin input, since this function relies on that behavior.

## Explanation

The concern is that `invoke_model` relies on an undocumented, version-sensitive idiom in the Gemini CLI: passing an empty string to `-p` while sending the real prompt over **stdin**. Let's trace exactly where that assumption lives and why it's fragile.

### The command shape

The Gemini command is defined in two places:

- **`reasons/llm.py:51`** — `MODEL_COMMANDS["gemini"] = ["gemini", "--skip-trust", "-o", "json", "-p", ""]`
- **`reasons/llm.py:188`** — inside `resolve_model_cmd`, the submodel branch returns `["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]`

Visible in the same dict is the Claude entry (`reasons/llm.py:50`): `["claude", "-p", "--output-format", "json"]`. Note that these look similar but mean completely different things:

- For Claude, `-p` is `--print` — headless mode. Stdin is a natural input channel.
- For Gemini, `-p` is `--prompt` — **takes a value**. Passing `""` is an idiom meant to say "I have no inline prompt; read stdin instead."

### Why the code relies on stdin working

`invoke_model` (in `reasons/llm.py`, around line 276–320) funnels the prompt through `subprocess.run(..., input=prompt)` at **`reasons/llm.py:302`**. The prompt is *never* placed on argv — it's only delivered via `input=`. This is confirmed by the unit test `test_invokes_subprocess` in `tests/test_llm.py`, which asserts:

```python
args[1]["input"] == "hello"
```

So the entire Gemini path hinges on the CLI:

1. Accepting `-p ""` (empty string) without a parse error,
2. Entering non-interactive mode because `-p` was supplied,
3. Falling back to stdin for the actual prompt content.

If any of those three steps fails in a given Gemini CLI version, `invoke_model` will either hang (waiting for input), error out (`--skip-trust` may not help), or send an empty prompt to the model.

### Why it's worth verifying

- **No test exercises the real binary.** `tests/test_llm.py:29–39` only asserts the *list of arguments* returned by `resolve_model_cmd`. All execution tests (`TestInvokeModel`) mock `reasons.llm.subprocess.run`. Nothing verifies Gemini's actual stdin behavior.
- **Centralized via `MODEL_COMMANDS`.** Because the Gemini command strings live in a module-level dict (`reasons/llm.py:50–51`), a change in Gemini CLI semantics is invisible at the call site — the failure only surfaces at runtime.
- **`--skip-trust` is itself a version-specific flag.** It seems to exist specifically to bypass Gemini CLI's interactive trust prompt, which reinforces that the whole path is deliberately driving the CLI into non-interactive mode via a mix of flags — an idiom that can shift.
- **JSON output depends on it too.** `_parse_cli_json` (see `reasons/llm.py`, the `gemini` branch reading `data["response"]` and `data["stats"]["models"]`) assumes `-o json` produces a specific envelope. If `-p ""` causes the CLI to interpret things differently, the JSON shape behavior could change as well.

### What to test concretely

Run the real binary (outside the test suite) and confirm:

1. `echo "hello" | gemini --skip-trust -o json -p ""` returns a JSON object containing `response` and `stats.models`.
2. The same command with a non-empty `-p "hello"` — check whether stdin is ignored (which would indicate the empty string is *load-bearing*).
3. The same command with no `-p` at all — check whether the CLI still exits non-interactively and reads stdin. If this works, `-p ""` could be removed and the version-sensitivity reduced.
4. Confirm the CLI version pin (if any) in docs/requirements — the observations do not show one.

### What the observations do *not* show

- The full body of `invoke_model` (only line 302 is surfaced) — so we can't fully verify how stdin is closed, whether there's a shell quoting issue, or how timeouts interact with reading stdin.
- Any integration or smoke test against the real Gemini CLI.
- A pinned Gemini CLI version or documented contract for `-p ""`.
- Whether `--skip-trust` is still a supported flag in current releases.

Without those, the safest interpretation is "this is a plausible but unproven interface contract."

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — Confirms exactly how `input=` is passed to `subprocess.run` and whether the pipe is closed/flushed correctly for CLI binaries that read from stdin.
- [file] `tests/test_llm.py` — Full suite shows which behaviors are covered (pure argument construction) vs. not (real CLI execution, stdin, JSON envelope).
- [general] `gemini-cli-prompt-flag-semantics` — Official Gemini CLI docs on `-p` / `--prompt`, `--skip-trust`, and non-interactive stdin behavior; verify against the version pinned in your environment.
- [general] `claude-vs-gemini-p-flag-divergence` — Claude uses `-p` as `--print`; Gemini uses `-p` as `--prompt`. Understanding this divergence explains the empty-string workaround and how a future refactor could unify handling.
- [general] `llm-cli-integration-test-gap` — There is no integration test hitting a real CLI, so a CLI behavior change (arg parsing, JSON envelope, trust prompt) would pass CI and only fail in production.

## Beliefs

- `model-commands-contains-gemini-empty-prompt` — `MODEL_COMMANDS["gemini"]` at `reasons/llm.py:51` includes a literal empty string as the value of `-p`.
- `invoke-model-pipes-prompt-via-stdin` — `invoke_model` delivers the prompt through `subprocess.run(..., input=prompt)` at `reasons/llm.py:302`, never via argv.
- `gemini-path-depends-on-empty-prompt-idiom` — The Gemini invocation is only correct if the CLI treats `-p ""` as "non-interactive mode, read prompt from stdin."
- `unit-tests-mock-subprocess` — All execution tests in `tests/test_llm.py` mock `reasons.llm.subprocess.run`, so no unit test exercises the real Gemini binary.
- `claude-and-gemini-p-flags-have-different-semantics` — Claude's `-p` (`--print`) and Gemini's `-p` (`--prompt`) share a flag name but require different call shapes; the empty-string hack only exists for Gemini.
- `resolve-model-cmd-duplicates-gemini-command` — The Gemini command string appears twice — at `reasons/llm.py:51` and `reasons/llm.py:188` — so a fix must be applied in both places.
