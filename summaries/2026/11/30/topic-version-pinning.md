---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Decide whether to probe `gemini --version` at invocation and warn/fail on unknown versions.

# Should We Probe `gemini --version` and Warn/Fail on Unknown Versions?

## What the code does today

There is **no version probe anywhere in the LLM stack**. The only precondition check in the whole invocation path is a binary-presence check:

```python
# reasons/llm.py, inside invoke_model (lines 295-298)
cmd = resolve_model_cmd(model)
binary = cmd[0]
if not shutil.which(binary):
    raise FileNotFoundError(f"'{binary}' CLI not found in PATH")
```

For gemini specifically, three code sites already assume a specific CLI contract:

1. **Flag set** — `MODEL_COMMANDS["gemini"] = ["gemini", "--skip-trust", "-o", "json", "-p", ""]` at `reasons/llm.py:51`, and the submodel variant at `reasons/llm.py:186-188` adds `-m <submodel>`.
2. **JSON output shape** — `_parse_cli_json` (branch at `reasons/llm.py:136`) assumes:
   - top-level `response` for text
   - top-level `stats.models.*.tokens.{input,candidates}` for token counts
3. **Silent fallback on shape drift** — `_parse_cli_json` returns `output` unchanged in three cases: `json.loads` failure, `data` not a `dict`, and (implicitly) `data.get("response", output)` when the key is missing. So if gemini silently renames `response` → `text` in a future release, the full JSON blob becomes the "LLM response" — no error, just garbage fed back into belief data.

The codebase already has one admitted instance of this class of bug:

```python
# reasons/llm.py:313
# Fragile: ollama thinking markers may change across versions
if model.startswith("ollama:") and "Thinking...\n" in output:
```

That comment is effectively the same rationale that would motivate a gemini version gate — and note that **the existing solution was a brittle inline string match, not a version check**.

The `find_version_probe_logic` search errored (`invalid literal for int()... ' GNU GPL version 3 or later <https'`), so we could not confirm from observations whether any `--version` probe exists elsewhere, nor what `gemini --version` actually prints. The GPL string in that error is a hint that at least one `--version` output in this project contains license text, which would make parsing a semantic version out of it non-trivial.

## What actually breaks across gemini CLI versions

Two independent failure modes, and they are **not correlated with a single version number**:

| Failure | Detection by `--version`? | Detection by trial run / `--help`? |
|---|---|---|
| `--skip-trust`, `-o json`, `-p`, `-m` flags renamed/removed | No | Yes (`gemini --help` grep, or first call fails) |
| JSON schema changes (`response` → `text`, `stats.models` → `stats.model`) | No | Yes (parser currently swallows it silently) |
| Behavioral change in `--skip-trust` semantics | No | Only by trial |

A version string is a **proxy** for these properties, and a weak one: gemini can bump majors without changing flags/schema (false positive), or keep its version stable while changing schema in a patch (false negative).

## Weighing the decision

**Arguments for adding a `--version` probe:**

- Cheap in isolation (`gemini --version` is fast), and cacheable once per process.
- Would let the project ship a "tested with gemini ≥ 0.x.y" contract in the error message, matching what `resolve_model_cmd` already does for its own "Unknown model" list (`reasons/llm.py:196`).
- Provides a clear signal for users on stale installs when `_parse_cli_json` starts returning raw output — today they get no diagnostic.

**Arguments against (stronger, in my view):**

1. **No precedent in this codebase.** `claude`, `ollama`, and `gemini` all rely solely on `shutil.which` (`invoke_model:297`). Introducing a gemini-only version gate fragments the contract.
2. **Version ≠ behavior.** As the table shows, the actual failure modes are flags and schema, neither of which maps to a version number in a way that's stable enough to hard-code.
3. **Robustness against `--version` output itself.** The observed GPL-string error is a cautionary tale: if gemini prints a license banner, a strict `int(...)` parse or a naive regex would produce exactly the same class of fragility it's meant to catch.
4. **The parser already swallows the signal we care about.** Adding a version gate doesn't fix the silent-fallback problem in `_parse_cli_json` (line 136). Fixing *that* is higher value.

## Recommendation

**Do not add a `gemini --version` gate.** It is low-signal for the failure modes that actually bite, and inconsistent with how every other CLI provider is treated. Instead:

1. **One-time cached capability probe of `gemini --help`** (or a `--version` probe *plus* `--help`), performed lazily on first gemini invocation and cached in a module-level dict (mirroring the pattern of `_langfuse_checked` / `_langfuse_handler` at `reasons/llm.py`). Assert that the flags you need are present; raise a clear, actionable error if not. This directly validates `--skip-trust`, `-o`, `-p`, `-m`.
2. **Stop silently swallowing schema drift** in `_parse_cli_json` (line 136). If the parsed JSON is a dict but lacks a `response` key for a gemini call, either raise or emit a one-time warning with the raw payload snippet — the same way the ollama code at line 313 has an admitted fragility marker, but without the silent raw-output fallback.
3. **Add a `# Fragile:` marker** above the gemini branch in `_parse_cli_json` and above `MODEL_COMMANDS["gemini"]` (line 51), documenting the assumed schema and flag set in the same style as line 313.

If a hard version gate is still desired later, the correct home is `pyproject.toml` (declare a tested-with range in `[tool.reasons]` or a metadata entry) plus a runtime warning — not a fail-closed probe at every invocation.

## What we could not confirm from observations

- The actual output format of `gemini --version` (the `find_version_probe_logic` search errored; the GPL string is ambiguous — it may or may not be gemini's banner).
- Whether any *other* part of the codebase (outside `reasons/llm.py`) already probes CLI versions — `find_gemini_docs` returned zero matches, so no docs to cross-reference.
- Whether any CLI-version metadata is exported in the package metadata beyond `version = "0.58.0"` in `pyproject.toml`.

## Topics to Explore

- [function] `reasons/llm.py:_parse_cli_json` — Verify the silent-fallback behavior at the gemini branch (line 136); this is where schema drift becomes silent corruption.
- [function] `reasons/llm.py:_get_langfuse_handler` — The only existing "probe once, cache forever" pattern in the module (`_langfuse_checked`, `_langfuse_handler`); reusable template for a cached capability probe.
- [file] `tests/test_llm.py` — Existing tests mock `subprocess.run` entirely, so neither flag nor schema drift is exercised; any probe design must add tests here.
- [file] `pyproject.toml` — Where an optional declared CLI dependency range would live; note that `gemini` CLI is currently an undeclared external binary.
- [general] `ollama-thinking-marker-fragility` — The precedent for how this project handled a known version-fragile CLI contract (inline string match at `reasons/llm.py:313`); compare against what a cleaner probe would look like.

## Beliefs

- `gemini-command-contract-is-hardcoded` — The gemini CLI contract is fully expressed as a literal argv list at `reasons/llm.py:51` and `:186-188`, with no runtime validation of flag support.
- `parse-cli-json-swallows-schema-drift` — `_parse_cli_json` returns the raw stdout on JSON parse failure and falls back to raw output when the expected `response` key is missing, so a gemini schema rename is not detected.
- `invoke-model-requires-binary-presence-only` — `invoke_model` enforces only `shutil.which(binary)` (line 297) before executing any CLI, and no provider-specific version check exists.
- `ollama-comment-documents-existing-version-fragility` — The comment at `reasons/llm.py:313` explicitly acknowledges version-dependent output markers as a known fragility class.
- `no-version-probe-exists-in-codebase` — The `find_version_probe_logic` search over `--version` produced no results, confirming no version-probing implementation is present in the observed files.
