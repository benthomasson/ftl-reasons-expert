---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Verify empirically whether real Claude/Gemini CLI `--output-format json` output ever contains fenced payloads, or if the strict JSON assumption is safe in practice.

# Verdict up front

The strict-JSON assumption is **almost certainly safe in practice**, for an architectural reason: the JSON envelope emitted by `claude --output-format json` / `gemini -o json` is serialized by the *CLI runtime*, not by the model, so model-generated fences can only ever appear *inside* a JSON string field — never around the document. The code also degrades gracefully if the assumption is ever violated. However, **nothing in these observations constitutes empirical verification against real CLIs** — there are no captured outputs, and every test mocks the subprocess. The verification still has to be done live.

## Two layers, two trust models

The pipeline in `reasons/llm.py` handles two distinct text layers, and conflating them is where the "fenced payload" worry originates:

**Layer 1 — the envelope.** `resolve_model_cmd` pins structured output: `MODEL_COMMANDS` builds `["claude", "-p", "--output-format", "json"]` and `["gemini", "--skip-trust", "-o", "json", "-p", ""]` (`reasons/llm.py:49-51`), and the submodel branches do the same (`reasons/llm.py:185` for `claude:<model>`, ~line 186 for `gemini:<model>`). The resulting stdout document is machine-serialized by the CLI itself. The model never touches the top-level bytes; its text is escaped into the `result`/`response` field by the serializer.

**Layer 2 — the payload.** The model's text *inside* that field. This is where fences genuinely appear — by this repo's own design (below).

So the question decomposes: can the model's fences reach the top level? No — the serializer escapes them. Can anything else put non-JSON bytes around the envelope? Only something *other than the model* writing to the CLI's stdout (hooks, update notices, version bugs). That's the residual risk, and it's a CLI-behavior question.

## What happens if the assumption fails anyway

`_parse_cli_json` (immediately after `_record_cost`, ~`reasons/llm.py:122-153`) is a strict parser wrapped in a lenient contract. Three early-return fallbacks, none of which raise or log:

1. `json.loads(output)` raises → return raw output (catching `ValueError` alongside `JSONDecodeError` is redundant but harmless — the former subclasses the latter)
2. Parsed value isn't a dict → return raw output
3. Missing `result`/`response` key → `data.get("result", output)` returns the **entire raw envelope** as the "response text"

Critically, in branches 1 and 2 `_record_cost` is never called. **A violation is silent: you get raw text instead of the answer, and `format_cost_summary()` undercounts with no error.** The only observable signal is invocations happening while `get_cost_summary()["calls"]` stays flat.

Note this fallback is not dead code — it's the *designed* path for ollama, whose command (`["ollama", "run", <model>]`) has no output-format flag and returns raw model text. `test_ollama_strips_thinking_output` proves the authors expected unstructured stdout there and handle it in `invoke_model`. The architecture is explicit: CLIs that machine-serialize → trust the envelope; CLIs that don't → raw-text fallback.

## The repo's own evidence: fences are a payload-layer phenomenon

The fence grep found 24 matches, and **every one is at the prompt or model-text layer**:

- **Prompts demanding fenced JSON:** `reasons/verify.py:31,39`, `reasons/review.py:36,50`, `reasons/review_premises.py:37,47`, `reasons/review_justifications.py:38,48`, `reasons/repair_premises.py:28,37`, `reasons/propose_update.py:64,76`
- **Response-side fence handling:** paired `lines.append("```")` calls in `reasons/verify.py:84,86`, `reasons/review_premises.py:79,81`, `reasons/repair_premises.py:74,76`
- **A fenced model-response fixture:** `tests/test_propose_update.py:145-157`

None touch the envelope. This is the strongest in-repo empirical signal: **this codebase's normal operating mode is "model text always contains fences."** Every `verify`/`review`/`repair` call asks for fenced JSON. If fences could wrap or break the top-level document, the fallback would fire on essentially *every* call, cost tracking would record nothing, and the feature documented at `reasons/llm.py:9-10` would be visibly broken. The existence of downstream fence-strippers is itself evidence that fences arrive strictly inside `result`/`response`.

## The schema fingerprint

`_parse_cli_json`'s field names aren't guesses: `result`, `usage.input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`, `total_cost_usd` exactly match Claude Code's real `--output-format json` output; `response` + `stats.models.<model>.tokens.{input,candidates}` exactly match Gemini CLI's `-o json` output (which carries tokens but no cost — hence the hardcoded `0.0` in the gemini `_record_cost` call). The parser was written against observed real output, from serializers that emit exactly one JSON document to stdout and route warnings to stderr.

## What these observations cannot tell you

- **No captured real CLI output appears anywhere** — no fixture, log, or golden file.
- **Every test mocks the subprocess.** `tests/test_llm.py` patches `subprocess.run` throughout (`test_invokes_subprocess`, `test_nonzero_exit_raises`, …), and the visible `TestParseCliJson` cases feed only clean JSON. Caveat: only 400 of 470 lines were observed — the truncated tail could contain a fallback test.
- **`invoke_model`'s body is unobserved** (lines 0-199 of 327 shown; docstring at `reasons/llm.py:278`). Tests imply separate stdout/stderr capture (mocks have both attributes) and a nonzero-exit guard, but the pipe configuration itself should be verified — if stderr were merged into stdout, warning noise would break the parse.
- **The docs grep found no incident notes** — matches in `.claude/skills/reasons/SKILL.md` and `CLAUDE.md` are all ordinary markdown fences. Weak negative evidence, but consistent.
- **One observation is unreliable:** `grep_cli_command_construction` with pattern `claude|gemini` returned *zero* matches, contradicting every other grep in the same batch. Treat it as a failed/empty tool call.

## The live verification protocol (~30 minutes)

1. **Capture:** run both CLIs with fence-inducing prompts, dump stdout to a file, and assert it is exactly one JSON document with fences only inside the string field. Check stderr separately.
2. **Tripwire:** add a counter/warning to `_parse_cli_json`'s three fallback branches, run a real fenced-prompt flow (e.g., `reasons verify`), and reconcile invocation count against `get_cost_summary()["calls"]`.
3. **Pin behavior:** add a regression test feeding fenced-wrapped stdout to `_parse_cli_json`, asserting the raw-return fallback.
4. **Probe pollution vectors:** Claude Code hooks that echo to stdout, update/auth notices, and stale CLI versions — the realistic ways the envelope could gain prefixed bytes, and what the fallback exists to absorb.

**Bottom line:** safe in practice with high confidence, but the honest residual risk isn't fences at all — it's *schema drift* (branch 3 returning the whole envelope as model text) and the *silent cost undercount* in branches 1-2. Both warrant the tripwire regardless of the fence question.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — The body beyond line ~200 (docstring at line 278) was never observed; confirm stdout/stderr are separate pipes and whether `_parse_cli_json` runs for ollama output or only claude/gemini.
- [file] `reasons/verify.py` — Shows both sides of the fence contract: a prompt demanding ```json-fenced output (lines 31-39) and response-side fence handling (lines 84-86), revealing where fences are consumed relative to envelope parsing.
- [general] `claude-code-result-envelope` — The full documented stdout schema of `claude -p --output-format json` (`type`, `subtype`, `is_error`); `_parse_cli_json` ignores these fields, so CLI-level error results parse as successful answers.
- [file] `tests/test_propose_update.py` — The fenced-response fixture (lines 145-157) shows the expected shape of extracted model text and how downstream code strips fences before parsing.
- [general] `stdout-pollution-vectors` — Realistic ways non-JSON bytes could reach CLI stdout (hooks echoing, update/auth notices, CLI version regressions) — the residual risk the `_parse_cli_json` fallback exists to absorb.

## Beliefs

- `cli-envelope-excludes-model-fences` — With `claude -p --output-format json` and `gemini -o json`, the top-level stdout document is serialized by the CLI runtime, so model-emitted fences appear only inside the `result`/`response` string fields, never around the envelope.
- `json-parse-failure-prevents-cost-recording` — When `_parse_cli_json` takes a fallback branch (JSONDecodeError or non-dict), it returns raw output without calling `_record_cost`, so `get_cost_summary()` silently undercounts calls and tokens.
- `fences-live-in-prompts-and-model-text` — All 24 fence occurrences in the repo are prompt construction or model-text formatting in per-command modules (e.g., `reasons/verify.py:31-39`, `reasons/propose_update.py:64-76`); none wrap or validate the CLI JSON envelope.
- `missing-result-key-returns-raw-envelope` — If the envelope parses as a dict but lacks the expected key, `data.get("result", output)` returns the entire raw JSON blob as the model response while recording zero-cost stats.
- `llm-tests-mock-all-subprocess-calls` — Every observed test in `tests/test_llm.py` patches `shutil.which`/`subprocess.run` and feeds synthetic JSON; no test captures real CLI stdout, so the strict-JSON assumption is unverified against live CLIs.
