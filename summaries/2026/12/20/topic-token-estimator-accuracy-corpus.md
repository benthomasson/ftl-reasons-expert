---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Design the missing harness: which prompts to sample (prose vs. ID-heavy `compact()` output), which providers to cover, and which error statistics to report.

# Designing the Missing LLM Evaluation Harness

## Where the gap actually is

Three observations establish that the harness is genuinely missing, not just undocumented:

1. **`reasons_lib/llm.py` and `reasons_lib/compact.py` are 3-line backwards-compat shims** re-exporting from `reasons.llm` and `reasons.compact`. The real modules exist, but we've only seen them through their tests and two docstring grep hits (`reasons/llm.py:1` — "Shared LLM invocation via CLI subprocesses and API providers", and `:5` — "API-based providers via 'api:<model>' and 'vertex:<model>'").
2. **Nothing composes the two halves.** The grep for `prompt` returned zero matches, and the grep for `compact(` call sites returned zero matches in the LLM path. There is no code that takes `compact(net)` output and feeds it to `invoke_model(...)`. Transport and summarizer were built; the join was not.
3. **There's precedent for exactly this study.** `CLAUDE.md`'s Design Decisions section (near the end of its 99 lines) records that "rms" was renamed to "reasons" because a tool-name ablation showed a **5pp accuracy improvement**. That study needed prompts, providers, and error/accuracy stats — the same three axes we're designing — but its harness isn't in the observed code.

So the harness is greenfield, assembled from three existing pieces: `reasons/llm.py:invoke_model` (transport), `reasons/compact.py:compact` (prompt material), and `reasons/network.py:Network` (ground truth).

## 1. Which prompts to sample

Sample **both regimes, paired**, plus degenerate cases. The pairing is what makes the comparison rigorous.

**Regime A — prose.** Natural-language belief text: what `test_compact.py` stuffs into nodes ("Premise A", "Depends on root") and what `reasons/import_beliefs.py` ingests from beliefs.md. Present the belief state as plain sentences with no IDs. This measures raw comprehension.

**Regime B — ID-heavy `compact()` output.** The output grammar is pinned down by test assertions, so fixtures can be generated deterministically from `test_compact.py`:
- Header: "Belief State Summary", "N nodes tracked"
- Sections: `## IN (active)`, `## OUT (retracted)`, `## Nogoods`
- Node lines: `a: Premise A` (ID-first)
- Dependency arrows `<- a`; dependent counts `(2 dependents)`
- Nogood IDs like `nogood-a-b`; staleness markers `stale: new data`
- Footer `Token count: N / B budget`; omission markers ("more IN nodes omitted")
- Truncation `...` under `truncate=True`; most-depended-on-first ordering

This regime measures whether the model can use compact notation as a **tool interface**: recall IDs exactly, follow `<-` chains, respect OUT/nogood semantics. Those are precisely the failure modes the stats must count.

**Sampling matrix** — cross three dimensions:

| Dimension | Values (anchored in existing tests) |
|---|---|
| Network shape | empty network ("0 nodes tracked" path), small diamond, retracted+stale chain, nogood/backtracking scenario, 50-node saturated net, summary-node scenario |
| Budget | loose (5000, nothing omitted) vs. tight (100–200, omission markers appear) |
| Task wrapper | mirror CLI verbs with Network-computed ground truth: status(NODE), trace(NODE) premise sets, explain(NODE), culprit ID after `nogood`, challenge/defend transitions |

Two cautions from the tests:
- `estimate_tokens` is `len(text) // 4`, and `test_budget_respected_across_all_sections` tolerates ~250 actual tokens against a 200 budget — so record **actual token counts per prompt**, never assume the budget was honored.
- Every task is machine-scorable because the Network holds the answer key — no human grading needed, which is what made the 5pp ablation cheap to run.

An optional third arm: the lossless JSON export (`import-json` round-trip per CLAUDE.md) as a structured-but-verbose contrast.

## 2. Which providers to cover

`invoke_model` has five dispatch paths visible in the tests; cover all five **transports** even with fewer distinct **models**:

| Path | Command/client | Test-pinned behavior |
|---|---|---|
| `claude[:sub]` | `claude -p --output-format json [--model sub]` | JSON envelope `{result, usage, total_cost_usd}` via `_parse_cli_json`; `CLAUDECODE` stripped from env |
| `gemini[:sub]` | `gemini --skip-trust [-m sub] -o json -p ""` | short aliases (`gemini:flash`) and full names both resolve |
| `ollama:model:tag` | `ollama run model:tag` | raw text out; thinking-block stripping; no cost envelope |
| `api:model` | `ChatAnthropic` | default timeout 300s |
| `vertex:model` | `ChatAnthropicVertex` | requires `GOOGLE_CLOUD_PROJECT`; region defaults `us-east5` |

Minimum matrix: one frontier API model (capability ceiling — errors there are transport, not model), one CLI model per binary (exercises JSON-envelope parsing), one small local model (`ollama:gemma3:4b` — cheapest, most likely to fail on ID-heavy prompts, which is the signal you want), one thinking model (`ollama:qwen3:4b` — exercises thinking-strip, enables leakage stats), and one `vertex:` model (same family as `api:`, so it tests the config-dependent transport, not capability).

Record the **exact model string**, not the alias — `claude:sonnet` and `claude:claude-sonnet-4-6` resolve differently, and gemini aliases likewise. Transport coverage matters even for identical underlying models because each transport has a distinct error surface; without that separation you'll misattribute transport failures to model quality.

## 3. Which error statistics to report

**Config errors** (should be zero post-setup; nonzero means harness bugs): `FileNotFoundError` (binary not in PATH), `ValueError: Unknown model` / `Unknown API prefix` (the message helpfully lists `api:<model>` and `vertex:<model>` per `test_error_message_lists_api_models`), `ImportError` for missing `langchain-anthropic` / `langchain-google-vertexai`, `RuntimeError: GOOGLE_CLOUD_PROJECT` missing.

**Runtime transport errors:** `subprocess.TimeoutExpired` — the unified timeout class, since `_invoke_api` deliberately re-raises API timeouts as this (`test_timeout_reraises_as_timeout_expired`), so one bucket covers both transports. Report timeout rate per provider against the timeout budget. Plus `RuntimeError: "<model> failed"` (nonzero CLI exit / API failure), with stderr captured for clustering.

**Parse & post-processing:** `_parse_cli_json` failure rate (note: no test in the visible 300 lines covers malformed CLI JSON — the harness will expose this gap immediately); empty-result rate; **thinking-marker leakage** — only *complete* `Thinking...`/`...done thinking.` blocks are stripped, incomplete ones pass through by design (`test_ollama_incomplete_thinking_unchanged`), so leakage can be legitimately nonzero.

**Task-level, per prompt regime:** ID hallucination rate (referenced IDs ∉ network); dependency-trace accuracy vs. Network ground truth (exact-match and F1 over premise sets); OUT-status respect rate (does the model cite retracted nodes as active?); omission awareness (claims completeness when "more IN nodes omitted" is present); and the **paired prose-vs-compact accuracy delta** — the headline stat, directly comparable to the 5pp tool-name result.

**Economics & observability:** cost via `_record_cost` / `get_cost_summary` / `format_cost_summary` (with `reset_cost_tracker` between runs). Coverage will be asymmetric — the Claude CLI envelope carries `total_cost_usd`, ollama returns raw text with no usage data, and the API path's cost recording isn't verifiable from the observed mocks — so report a **cost-recorded rate** per provider alongside cost-per-run and cost-per-success. Add latency percentiles (p50/p95/p99) and the share of runs with a Langfuse handler attached (`_get_langfuse_handler` returns one only when `LANGFUSE_PUBLIC_KEY` is set) so failures can be traced.

Report shape: a matrix keyed `(provider, prompt-regime, task)` with per-error-class rates, accuracy, cost, latency — plus raw transcripts keyed by prompt ID.

## What the observations can't settle

- `reasons/llm.py` itself was never read — `_record_cost`, `_parse_cli_json`, and the cost tracker are inferred from test imports and mocks only.
- `tests/test_llm.py` is 470 lines; we saw 300, cutting off mid-`TestLangfuseHandler`. Cost-tracker and parse tests likely live in the unseen tail.
- `reasons/compact.py`'s implementation wasn't read; the output grammar above is reconstructed from assertions — fine for fixtures, but confirm summary-node rendering against the real code (`test_summarize.py`, also unobserved).
- The ablation harness behind the 5pp result isn't in the observed files; if it exists elsewhere, reuse its prompt set for comparability.

## Topics to Explore

- [file] `reasons/llm.py` — The real transport implementation; only its shims, tests, and docstring were observed, and harness error taxonomy depends on `_record_cost` and `_parse_cli_json` behavior
- [file] `reasons/compact.py` — The actual output grammar (headers, ID formats, summary nodes) that ID-heavy prompt fixtures must replicate exactly
- [file] `reasons/network.py` — Ground-truth engine for scoring; status/trace/culprit/entrenchment answers should be computed from it, not reimplemented in the harness
- [file] `tests/test_summarize.py` — Summary nodes are a documented compact feature (per CLAUDE.md) but were never observed; prompt sampling should include summary-node scenarios
- [general] `tool-name-ablation-methodology` — The rms→reasons 5pp study is the design precedent for the paired prose-vs-compact comparison; recovering its prompt set and scoring method would make results directly comparable

## Beliefs

- `invoke-model-dispatches-two-transport-families` — `invoke_model` routes `api:`/`vertex:`-prefixed models to `_invoke_api` (LangChain clients) and resolves claude/gemini/ollama strings to CLI subprocess commands via `resolve_model_cmd`
- `api-timeout-maps-to-subprocesstimeoutexpired` — `_invoke_api` re-raises API timeouts as `subprocess.TimeoutExpired`, giving the harness a single unified timeout error class across both transports
- `no-code-composes-compact-with-invoke-model` — The observed codebase contains no code constructing LLM prompts from `compact()` output; the grep for `prompt` and for `compact(` call sites in the LLM path returned zero matches, so the harness must be built new
- `compact-produces-id-heavy-output` — `compact()` embeds node IDs, `nogood-*` IDs, `<-` dependency arrows, and `(N dependents)` counts in its output, which is why it constitutes the ID-heavy prompt regime distinct from prose
- `ollama-strips-only-complete-thinking-blocks` — Ollama thinking-marker stripping fires only when both start and end markers are present; incomplete blocks pass through to the caller by design, so leakage statistics can be nonzero
