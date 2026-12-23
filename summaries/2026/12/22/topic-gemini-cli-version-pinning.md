---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Consider pinning or asserting a minimum Gemini CLI version to avoid silent token-accounting regressions.

# Pinning the Gemini CLI: Why It Matters Here

The repo treats Google's `gemini` CLI as an LLM backend and depends on a *very specific* JSON schema in its output for token accounting. Nothing in the repository constrains — or even records — which version of that CLI is expected. That combination is exactly how silent telemetry regressions happen. Let me walk the chain.

## The contract the code assumes

**Invocation.** `reasons/llm.py:51` builds the base command, and `resolve_model_cmd` (`reasons/llm.py:186-188`) builds the submodel variant:

```python
"gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""],
```

The `-o json` flag is the entire basis for cost tracking — the module docstring (`reasons/llm.py:9-10`) says CLI models use JSON output "to capture token counts and costs." Users select this path directly via `--model` help text in `reasons/cli.py:4148`.

**Parsing.** `_parse_cli_json` (`reasons/llm.py:122-153`) has a Gemini-specific branch starting at line 136:

```python
if model.startswith("gemini") or model.startswith("gemini:"):
    text = data.get("response", output)
    stats = data.get("stats", {})
    ...
    for model_stats in stats.get("models", {}).values():
        tokens = model_stats.get("tokens", {})
        input_tokens += tokens.get("input", 0)
        output_tokens += tokens.get("candidates", 0)
    _record_cost(model, input_tokens, output_tokens, 0.0)   # line 144
    return text
```

That's a hardcoded contract over four nesting levels: `response`, `stats` → `models` → per-model dict → `tokens.input` / `tokens.candidates`. Note also that cost is hardcoded to `0.0` at line 144 — token counts are the *only* usage signal captured for Gemini. `_record_cost` (`reasons/llm.py:102-119`) aggregates into the global `_cost_tracker`, surfaced by `get_cost_summary()` / `format_cost_summary()` ("N input + M output tokens").

## Why a CLI upgrade breaks this silently

1. **Every read is permissive.** All schema access uses `.get()` with defaults: `data.get("stats", {})`, `tokens.get("candidates", 0)`. If a new CLI version renames `candidates` to `output` or restructures `stats.models`, parsing still "succeeds" — it just records **0 tokens for every Gemini call**, forever, with no exception or log. If the `response` key moves, `data.get("response", output)` returns the **raw JSON blob as the model's answer**, silently corrupting downstream output. This permissiveness is deliberate (`_parse_cli_json`'s docstring: "Falls back to returning raw output if JSON parsing fails") — good for response robustness, terrible for telemetry.

2. **The tests can't catch it.** `test_gemini_json` and `test_gemini_submodel_json` (`tests/test_llm.py:371-396`) feed hand-written JSON fixtures to `_parse_cli_json`, and the `invoke_model` tests patch `subprocess.run`. The suite validates the parser against a *frozen snapshot* of one CLI version's output format. A user who upgrades the CLI passes your entire test suite while their accounting zeroes out.

3. **Packaging can't pin it.** `pyproject.toml` declares `dependencies = []`, and the optional extras carefully floor *Python* packages (`langchain-anthropic>=0.3`, `langfuse>=2.0`, …) — but pip cannot constrain a globally-installed npm binary. The only runtime check is binary *presence* (`shutil.which`; see `test_missing_binary_raises` expecting `FileNotFoundError` "not found in PATH"). Presence ≠ version.

4. **It's undocumented.** The docs scan in the observations found **zero** Gemini mentions — the CLI requirement, let alone a supported version range, is implicit knowledge.

5. **Contrast with the failure mode you *would* notice:** if an upgrade renames `--skip-trust` or `-o`, the subprocess exits non-zero and `invoke_model` raises (`test_nonzero_exit_raises` shows the pattern). Flag changes are loud; JSON schema changes are silent. Silent is the dangerous one.

(Side note: `reasons/llm.py:136` — `model.startswith("gemini") or model.startswith("gemini:")` — the second clause is dead code, subsumed by the first. Harmless, but indicative of how loosely this branch is guarded.)

The Claude branch (`reasons/llm.py:147-152`) has the same structural exposure via `usage.input_tokens` / `total_cost_usd`, so any fix should probably cover both — but Gemini is the sharper risk given tokens are its only recorded signal.

## What pinning or asserting would look like

- **Runtime floor check.** On first Gemini use (cache it, like `_langfuse_checked`), run `gemini --version`, parse it, and warn — or fail — below the oldest version you've verified the `stats.models…candidates` schema against. Keep the floor as a constant next to `MODEL_COMMANDS` (`reasons/llm.py:48-51`).
- **Make drift loud.** Cheap heuristic in the Gemini branch: if `stats` is missing or both sums are 0 while `response` is non-empty, emit a "schema may have changed" warning. Zero input tokens on a real prompt is essentially impossible.
- **Pin in CI.** Install an exact `@google/gemini-cli` version in CI and add one integration test running the real binary, so drift breaks the build instead of your dashboards.
- **Document it.** Note the tested CLI version where users are told about the `gemini` model option.

## What the observations don't tell us

- `reasons/llm.py` lines 200-333 (`invoke_model`, `_invoke_api`) weren't returned. Tests strongly imply a `shutil.which` presence check and no version logic, but I can't confirm there's no existing version handling there.
- No CI workflow files were observed — whether any pipeline installs or exercises a real Gemini CLI is unknown.
- Only grep lines 371-396 of `test_gemini_json` are visible; I can't confirm the fixture includes the complete `stats` envelope.
- Which CLI version the expected schema came from is external knowledge the repo never states.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — The unobserved remainder (lines ~200-333) where subprocess launch, env handling, and any version-check logic would live; confirm only `shutil.which` presence is checked
- [function] `reasons/llm.py:_parse_cli_json` — The insertion point for drift warnings; compare the Gemini and Claude branches to design a shared schema-drift guard
- [file] `tests/test_llm.py` — The `test_gemini_json` fixtures (line 371+) freeze a schema snapshot; evaluate adding an integration test against a real pinned CLI
- [repo] `.github/workflows` — No CI config was observed; check whether any workflow installs a specific Gemini CLI version before tests run
- [general] `gemini-cli-release-history` — Upstream changelog for the `stats.models[*].tokens.candidates` output shape and `--skip-trust` / `-o json` flag stability, needed to pick a defensible minimum version

## Beliefs

- `gemini-token-accounting-requires-stats-models-schema` — Gemini token counts are read exclusively from `stats.models[*].tokens.input` and `.candidates` in the CLI's JSON output (reasons/llm.py:137-144); any renamed or restructured key silently records 0
- `permissive-parsing-causes-silent-schema-drift` — `_parse_cli_json` never raises on unrecognized JSON shapes: a missing `response` key returns the raw JSON string as model text, and missing usage fields record zeros with no warning
- `gemini-cost-hardcoded-zero` — All Gemini calls record `cost_usd` as 0.0 (reasons/llm.py:144), so token counts are the only usage metric captured on the Gemini path
- `gemini-cli-version-unpinned` — `pyproject.toml` declares `dependencies = []` with no Gemini CLI entry; the binary is resolved at runtime via `shutil.which`, which verifies presence but not version
- `gemini-parser-tests-freeze-schema-snapshot` — `tests/test_llm.py:371-396` validates `_parse_cli_json` against hand-written JSON fixtures with the subprocess mocked, so a schema change in an installed CLI cannot fail the test suite
