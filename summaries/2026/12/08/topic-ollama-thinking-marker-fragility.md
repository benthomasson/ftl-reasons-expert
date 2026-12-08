---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: The precedent for how this project handled a known version-fragile CLI contract (inline string match at `reasons/llm.py:313`); compare against what a cleaner probe would look like.

## The precedent at `reasons/llm.py:313`

The ollama "thinking" contract is handled entirely inline inside `invoke_model` (`reasons/llm.py`, `def invoke_model` begins around line 274). After running the CLI and checking the exit code, the code does:

```python
output = result.stdout                              # line 311
# Fragile: ollama thinking markers may change across versions
if model.startswith("ollama:") and "Thinking...\n" in output:  # line 313
    parts = output.split("...done thinking.\n", 1)  # line 314
    if len(parts) == 2:                             # line 315
        output = parts[1]                           # line 316
if model.startswith("ollama:"):                     # line 317
    return output                                   # line 318
return _parse_cli_json(output, model)               # line 319
```

So the precedent consists of four concrete choices:

1. **Hard-coded marker strings.** Both the opening marker `"Thinking...\n"` and the closing marker `"...done thinking.\n"` are literals, with no constant, config, or central definition. The only concession is the comment on line 312: `# Fragile: ollama thinking markers may change across versions`.
2. **Prefix-gated, not content-gated.** The strip only runs when `model.startswith("ollama:")` — a claude response containing the exact same markers is left untouched. `tests/test_llm.py:test_claude_does_not_strip_thinking` locks this in.
3. **Graceful degradation, not detection.** If the opening marker is missing, nothing happens. If the opening marker is present but the closing marker is absent, `split(..., 1)` returns a 1-element list, `len(parts) == 2` is false, and the output is returned *as-is including the partial thinking text*. Both behaviors are pinned by `test_ollama_no_thinking_markers_unchanged` and `test_ollama_incomplete_thinking_unchanged`.
4. **No version awareness.** `grep_version_checks` (`--version|version|Version|version_info`) returned `0` matches in the searched scope, so there is no `ollama --version` probe, no help-text check, and no runtime validation of the output schema. The project's precedent for a version-fragile contract is to *tolerate silence* rather than detect drift.

Two supporting observations from the code/tests:

- Ollama **bypasses `_parse_cli_json` entirely** (line 317–318 returns early). So the thinking-strip path and the structured-JSON path are mutually exclusive: claude/gemini go through `_parse_cli_json`, ollama goes through raw stdout + string surgery. This asymmetry means a future ollama `--format json` flag would require a separate code path.
- The behavior is fully covered by tests in `tests/test_llm.py` (`TestInvokeModel.test_ollama_strips_thinking_output`, `..._no_thinking_markers_unchanged`, `..._incomplete_thinking_unchanged`, `test_claude_does_not_strip_thinking`). The test suite is the de-facto specification of the current marker contract.

### Caveat on the observations

Several greps returned `0` matches for patterns that visibly exist in the read content (`subprocess.run` appears at line 301; `# Fragile:` appears at line 312; `_parse_cli_json` is called at line 319). That strongly suggests the greps were scoped narrowly (or on a stale snapshot), so we **cannot conclude** from these observations that "this is the only CLI contract in the project" or that "no other fragile comments exist elsewhere." The one contract we can describe with confidence is the ollama one above.

## What a cleaner probe would look like

Same file, same function, but shifting the contract from "string surgery swallowing unknowns" to "explicit probe with observable failure mode":

```python
# reasons/llm.py
_OLLAMA_THINK_RE = re.compile(
    r"^Thinking\.\.\.\n.*?\.\.\.done thinking\.\n", re.DOTALL
)

def _probe_ollama_thinking_contract(cmd: list[str]) -> bool:
    """Return True if this ollama build emits the 'Thinking...' envelope."""
    try:
        out = subprocess.run(
            cmd + ["--help"], capture_output=True, text=True, timeout=10
        ).stdout
    except Exception:
        return False
    return "--think" in out or "--no-think" in out  # documented flag wins


def _strip_ollama_thinking(output: str) -> str:
    if "Thinking...\n" not in output:
        return output
    m = _OLLAMA_THINK_RE.match(output)
    if m is None:
        # formatting drifted from the version we know about
        warnings.warn(
            "ollama thinking markers present but envelope did not match; "
            "leaving stdout unchanged (possible version drift)",
            stacklevel=2,
        )
        return output
    return output[m.end():]
```

The differences from the current precedent:

| Concern | Current (line 313) | Cleaner probe |
|---|---|---|
| Marker definition | Two inline literals | Module-level constants / regex |
| Detecting drift | Silent — partial markers pass through | `warnings.warn` / counter when opening marker exists but no closing match |
| Version awareness | None | `--help` or `--version` probe cached per binary |
| Output schema | Raw stdout text | Prefer `--format json` if the probe shows support |
| Test target | `invoke_model` end-to-end | A pure `_strip_ollama_thinking` function, plus a stub-binary integration test |
| Scope | Two separate `model.startswith("ollama:")` checks (313 and 317) | Single branch |

The important shift is not "use regex" — it's **turning a silent toleration into a signal**. The current code is defensible precisely because it fails *safe* (returns the raw output rather than dropping data), but it fails *quietly*: a future ollama that renames the marker to `Thinking: ` will silently start leaking reasoning into answers, and the only evidence will be degraded output quality. A cleaner probe converts that from a silent behavior change into a `warnings.warn` / metric increment / test failure, and provides a `--help`-based path to prefer a documented flag over text parsing entirely.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — Entry point holding the ollama marker block at lines 312–318; the `try/finally` also owns the elapsed-time accounting, so any refactor of the ollama branch must preserve the cost tracker update.
- [file] `tests/test_llm.py` — The four ollama-thinking tests (`test_ollama_strips_thinking_output`, `..._no_thinking_markers_unchanged`, `..._incomplete_thinking_unchanged`, `test_claude_does_not_strip_thinking`) are the de-facto spec for the current marker contract.
- [function] `reasons/llm.py:_parse_cli_json` — The structured-output path that ollama bypasses; any `--format json` migration would need to route ollama through this or a sibling parser.
- [function] `reasons/llm.py:resolve_model_cmd` — Where CLI flag contracts (`claude -p --output-format json`, `gemini --skip-trust -o json -p ""`, `ollama run <m>`) are declared, and thus where a `--version`/`--help` probe would most naturally be added.
- [general] `cli-contract-version-probing` — Whether to adopt `--help`/`--version` probing, structured output, or a drift-warning as the project-wide pattern for CLI fragility (currently there is *no* version checking anywhere in the searched scope).

## Beliefs

- `ollama-thinking-strip-is-prefix-gated` — The strip only applies when `model.startswith("ollama:")`; identical marker strings in a claude response are returned untouched.
- `ollama-thinking-strip-requires-both-markers` — `invoke_model` strips only when `"Thinking...\n"` is present *and* `"...done thinking.\n"` appears after it; otherwise `output` is returned verbatim.
- `ollama-bypasses-cli-json-parser` — The early `return output` at `reasons/llm.py:318` means ollama responses never flow through `_parse_cli_json`, so ollama produces no `usage`/`total_cost_usd` JSON.
- `ollama-markers-are-hardcoded-literals` — Both the opening and closing thinking markers are inline string literals at lines 313–314, with no constant, config, or regex indirection.
- `no-cli-version-probe-in-searched-scope` — The `--version|version|Version|version_info` grep returned zero matches, so there is no evidence of any CLI version probing in the inspected scope (though the other zero-match greps suggest the search was scoped narrowly).
