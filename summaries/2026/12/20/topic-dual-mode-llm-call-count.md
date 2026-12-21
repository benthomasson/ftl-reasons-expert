---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Determine the exact number of LLM invocations in `--dual` mode (per branch, and with/without `--simple`) so the worst-case wall-clock time under the 600 s per-call default is quantified.

# LLM Invocations in `--dual` Mode

## The control flow: three sequential legs

`ask()` (`reasons/ask.py:383-385`) handles `dual` before anything else:

- **Guard** (`ask.py:403-404`): `dual=True` without `sources_db` raises `ValueError("--dual requires --full-sources")` — zero LLM calls are made.
- **Dual branch** (`ask.py:406-427`): runs three *strictly sequential* legs and returns. Because it returns first, the `no_synth` check (`ask.py:429-431`) and `simple` check (`ask.py:433`) are never reached — `--no-synth` and `--format` are silently ignored under `--dual`.

| Leg | Call site | Implementation |
|---|---|---|
| 1. TMS | `ask.py:408-410` | Recursive `ask()` with `dual` **and** `sources_db` stripped — the belief leg never sees source documents |
| 2. FTS RAG | `ask.py:412-413` | `_fts_rag_answer` (`ask.py:322-328`) |
| 3. Merge | `ask.py:426-427` | `_merge_answers` (`ask.py:331-336`), gated by emptiness checks at `ask.py:414-424` |

## Exact per-leg counts

**Leg 1 (TMS) with `--simple`** (`ask.py:433-460`): **0 or 1 calls**. Zero if the belief search is empty (early `return NO_BELIEFS_MSG` at `ask.py:447-448` — the inner call has no `sources_db` to rescue it); exactly one `invoke_model` otherwise (`ask.py:453`).

**Leg 1 (TMS) without `--simple`** (tool loop, `ask.py:493-565`): `max_iters = MAX_ITERATIONS = 3` (`ask.py:339`, set at `481`; `--mcp` bumps it to `max(3, 5) = 5` at `ask.py:489`). One `invoke_model` per iteration (`ask.py:506`); the last iteration already uses the tool-free `build_final_prompt` (`ask.py:496`), and if the model emits a tool call anyway, a **forced extra "Synthesizing (final)..." call** runs (`ask.py:549-554`). So:

- **Hard cap: 4 calls** (no MCP) or **6** (with `--mcp`)
- Well-behaved-model cap: 3 (or 5), since a compliant model answers directly on the tool-free final prompt
- Minimum 1 call — there is no early return on empty beliefs; the model is invoked even with "No results found." as context

`test_final_tool_call_triggers_extra_synthesis` (in `TestAskWithMockedLLM`, `tests/test_ask.py`) asserts `calls[0] == 4`, proving the 4-call path is reachable; the same code runs as the dual TMS leg.

**Leg 2 (FTS)**: **0 or 1 calls**. Zero if no chunks match (sentinel `"No relevant documents found..."`, `ask.py:325-326`); one otherwise (`ask.py:328`).

**Leg 3 (merge)**: **0 or 1 calls**. One only if both legs are non-empty per the string heuristics at `ask.py:414-416` (TMS answer ≠ `NO_BELIEFS_MSG` and doesn't contain "don't have enough beliefs"; FTS answer doesn't start with "No relevant documents"); otherwise one of the three early returns at `ask.py:417-424` fires.

## Totals and worst-case wall-clock at 600 s/call

The `reasons ask` subcommand defines `--timeout` default **600** (`reasons/cli.py:4005-4006`; `--simple` at 4009, `--dual` at 4015). `cmd_ask` threads it into every call (`reasons/cli.py:1562-1573`), and `invoke_model` (`reasons/llm.py`) enforces it per call — `subprocess.run(..., timeout=timeout)` for CLI models, request timeouts for `api:`/`vertex:`/`openai:` models — with **no retries**. The docstring confirms "Timeout applies per call" (`ask.py:398`). Since legs are sequential, wall-clock is the sum:

| Invocation | TMS | FTS | Merge | Max calls | Worst-case wall-clock |
|---|---|---|---|---|---|
| `--dual --simple` | 1 | 1 | 1 | **3** | **1800 s (30 min)** |
| `--dual` (tool loop) | 4 hard cap (3 well-behaved) | 1 | 1 | **6** (5) | **3600 s (60 min)** (3000 s) |
| `--dual --mcp` (tool loop) | 6 hard cap (5) | 1 | 1 | **8** (7) | **4800 s (80 min)** |

Minimums: 0 calls (`--dual --simple` with both legs empty), 1 call (non-simple TMS refusal + empty FTS → both-empty return at `ask.py:423-424`).

## The docstring undercounts

The docstring (`ask.py:394-398`) claims "3 LLM calls with simple=True … or up to 5 with simple=False (up to 3 TMS tool-loop rounds + 1 FTS + 1 merge)". The "3" is correct and pinned by `test_dual_calls_three_times` (`tests/test_ask.py:792`, asserts `calls[0] == 3` at line 808+). The "5" **misses the forced final-synthesis call** (`ask.py:549-554`), so the true hard cap is **6** — the real worst case is 3600 s, not 3000 s.

## Timeout semantics that bound real wall-clock

- **TMS-leg timeouts are caught** inside the recursive call (`ask.py:507-509`, `555-557`): the leg returns the raw belief context and dual continues. That raw context counts as a *non-empty* "Answer A", so the merge call still fires.
- **FTS/merge timeouts are not caught**: `_fts_rag_answer` and `_merge_answers` have no try/except, and the dual branch doesn't wrap them — `subprocess.TimeoutExpired` propagates through `cmd_ask` (which only has a `finally` for MCP bridges) and kills the command with a traceback. A crashing run can therefore end at, e.g., ~2400 s (four maxed TMS rounds) + 600 s (FTS timeout).

## What the observations don't establish

- **No test exercises `--dual` with `simple=False`** — the 6-call worst case is unpinned by the suite; only the 3-call simple case is tested.
- **`McpBridge.call_tool` latency** (`reasons/mcp_client.py`, not in the observations) is unbounded by the 600 s LLM timeout, so the 4800 s figure for `--dual --mcp` excludes tool-execution time.
- `reasons/api.py:5277` (`timeout: int = 600`) belongs to a different API function, not the ask path; the `ask()` *library* default is 300 s (`ask.py:383`) — the 600 s figure holds only via the CLI.

## Topics to Explore

- [file] `reasons/mcp_client.py` — `McpBridge.call_tool` latency and error behavior are the one wall-clock component not bounded by the 600 s per-call LLM timeout; needed to complete the `--dual --mcp` worst-case estimate.
- [function] `reasons/llm.py:invoke_model` — How the per-call timeout is enforced per provider (subprocess vs LangChain vs OpenAI) and how the shared cost tracker accumulates `elapsed_seconds` across all dual legs.
- [general] `dual-nonsimple-test-gap` — Write or locate a test pinning the 6-call hard cap for `--dual` without `--simple`; currently only the 3-call simple case is covered, and the docstring's "up to 5" is unverified.
- [function] `reasons/ask.py:_merge_answers` — The string heuristics gating the third call ("don't have enough beliefs", "No relevant documents") are brittle against paraphrased model refusals; worth checking how often they misfire.
- [diff] `reasons/ask.py` — History of the dual branch versus the forced final-synthesis block, to determine whether the "up to 5" docstring predates that extra call and is simply stale.

## Beliefs

- `dual-requires-full-sources` — `ask(dual=True)` without `sources_db` raises `ValueError("--dual requires --full-sources")` before any LLM invocation (`reasons/ask.py:403-404`).
- `dual-simple-makes-three-calls` — `--dual --simple` makes at most 3 LLM invocations (1 TMS + 1 FTS + 1 merge), bounding worst-case wall-clock at 1800 s under the 600 s CLI default.
- `dual-nonsimple-hard-cap-six-calls` — Without `--simple`, the dual TMS leg can invoke the model 4 times (3 loop rounds plus the forced final synthesis at `ask.py:549-554`), making the dual hard cap 6 calls / 3600 s — the docstring's "up to 5" undercounts by one.
- `dual-merge-skipped-when-leg-empty` — The merge invocation is skipped when the TMS answer equals `NO_BELIEFS_MSG` or contains "don't have enough beliefs", or when the FTS answer starts with "No relevant documents" (`ask.py:414-424`).
- `dual-fts-merge-timeout-crashes-command` — TMS-leg timeouts are caught and degrade to belief context, but timeouts in the FTS or merge legs propagate uncaught through `cmd_ask` and terminate the command with a traceback.
