---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Capture `claude --help`, `gemini --help`, and `ollama run --help` for installed versions to determine native flag support.

# Capture `claude --help`, `gemini --help`, and `ollama run --help` — Current State

## Short answer: this capability does **not** exist yet

The observation under investigation is a *proposed* addition. Searching the current codebase turns up **no code path that captures `--help` output from `claude`, `gemini`, or `ollama`**, and therefore no mechanism to determine which flags the installed versions actually support.

### What the search actually found

- **`find_help_capture_logic`** returned 10 matches — every single one is a test asserting the *Reasons* CLI exposes `--help` (e.g. `tests/test_repair.py:468`, `tests/test_verify.py:271`). None invoke `claude`, `gemini`, or `ollama` with `--help`.
- **`find_setup_scripts`** returned zero matches — there is no bootstrap/installation step that records provider or version info.
- **`find_command_detection`** shows the only provider-adjacent detection is `shutil.which(binary)` at `reasons/llm.py:297`, used inside `invoke_model` to fail fast if a binary is missing. It checks *presence*, not *capabilities*.

## How the codebase currently decides flags — statically

Flags are **hardcoded literals**, not probed:

```python
# reasons/llm.py:49-52
MODEL_COMMANDS = {
    "claude": ["claude", "-p", "--output-format", "json"],
    "gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""],
}
```

`resolve_model_cmd()` (`reasons/llm.py:172-200`) extends this with submodel and `ollama` forms:

- `claude:<model>` → `["claude", "-p", "--model", submodel, "--output-format", "json"]` (line 185)
- `gemini:<model>` → `["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]` (line 188)
- `ollama:<model>` → `["ollama", "run", ollama_model]` (line 191)

These assumptions are baked into the tests as well — `tests/test_llm.py:30`, `:33-34`, `:38-39`, `:43`, `:46` assert exact command lists. Any adapter that rewrites these commands based on real help output would need those tests to change.

### The exact flags taken for granted

| Provider | Flags assumed | Where |
|---|---|---|
| `claude` | `-p`, `--output-format json`, `--model` | `llm.py:50, 185` |
| `gemini` | `--skip-trust`, `-o json`, `-p ""`, `-m` | `llm.py:51, 188` |
| `ollama` | `run <model>`, no flags | `llm.py:191` |

## Why this matters — the existing code admits fragility

`reasons/llm.py:313-318` contains this telling comment:

```python
# Fragile: ollama thinking markers may change across versions
```

That is the closest thing in the module to acknowledging version drift. Similarly, `_parse_cli_json` (`llm.py:117-159`) depends on `--output-format json` / `-o json` actually being honored — if an installed binary lacks those flags, the parser silently falls back to returning raw output (line 122) and cost tracking (`_record_cost`) records zeros.

The one runtime safety net today is at `invoke_model`:

```python
# reasons/llm.py:297
if not shutil.which(binary):
    ...
# reasons/llm.py:302
result = subprocess.run(...)
```

That is *fail-if-missing*, not *adapt-if-unsupported*. A binary with a renamed flag will fail at the `subprocess.run` call with an opaque CLI error, not a helpful explanation.

## What the change would need to add

To implement the observed capability, the code would need at least:

1. A one-time-per-process capture routine, e.g. `subprocess.run([binary, "--help"], capture_output=True)`, for `claude --help`, `gemini --help`, and `ollama run --help`.
2. A parser that extracts flag tokens from each help text (regex on dash-prefixed tokens, or section heuristics).
3. A cache (module-level dict keyed by `binary` → `{version, flags}`), since `shutil.which` at `llm.py:297` already runs per invocation and help capture must not run per call.
4. A fallback layer inside `resolve_model_cmd` (`llm.py:172`) that drops or substitutes flags not present in the captured help, plus a warning path.
5. Version reporting alongside — `claude --version`, `gemini --version`, `ollama --version` — because flag sets differ by release.

None of these pieces exist. The codebase currently treats the CLI contract as a compile-time constant.

### What's missing from the observations

- The actual `--help` strings for the installed `claude`, `gemini`, and `ollama` builds (needed to know what *native* flag support actually looks like).
- The `__version__` / version detection story — the observations don't say how (or whether) versions are recorded anywhere.
- Lines 200-327 of `reasons/llm.py` are truncated in `read_llm_module`; the invocation path (`invoke_model`) and any inline flag fallbacks are not fully visible.

## Topics to Explore

- [file] `reasons/llm.py` — The module that would own the help-capture helper; lines 49-52 and 172-200 are where static flags live today.
- [function] `reasons/llm.py:resolve_model_cmd` — The single function that turns a model name into a CLI command; any capability probing must feed into this.
- [function] `reasons/llm.py:_parse_cli_json` — Encodes the most fragile flag assumption (`--output-format json` / `-o json`); a version-aware adapter would need to signal when JSON mode is unavailable.
- [file] `tests/test_llm.py` — Contains the exact-command assertions at lines 29-46 that pin the hardcoded flags and would need to be updated for a probing design.
- [general] `help-output-caching-strategy` — Where to cache captured help/version data (module-level, on-disk, or per-process) so invocation latency and subprocess count stay reasonable.

## Beliefs

- `resolve-model-cmd-hardcodes-flags` — `resolve_model_cmd` builds CLI arguments from literal lists in `MODEL_COMMANDS` and inline string literals, with no inspection of the installed binary.
- `binary-existence-checked-not-flag-support` — `invoke_model` calls `shutil.which` (llm.py:297) only to confirm the binary exists; it never validates that flags like `--output-format json` or `-o json` are supported by that version.
- `flag-support-capture-is-not-implemented` — No code path in the observed files invokes `claude --help`, `gemini --help`, or `ollama run --help`, so the proposed capability has no existing implementation to extend.
- `parser-silently-degrades-without-json-flag` — `_parse_cli_json` returns raw text when JSON parsing fails (llm.py:122), so a version mismatch on `--output-format`/`-o` degrades cost tracking to zeros rather than raising.
- `thinking-marker-detection-is-version-fragile` — The inline comment at llm.py:313 explicitly flags ollama's `Thinking...` marker as version-fragile, the only place the module acknowledges install-version dependence.
- `model-command-constants-are-tested-by-exact-equality` — `tests/test_llm.py` asserts exact command lists for claude, gemini, gemini submodels, and ollama, meaning any dynamic flag resolution must preserve or deliberately update those contracts.
