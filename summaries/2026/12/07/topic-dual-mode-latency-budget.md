---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: No config exposes a total timeout across the 3–5 calls in dual mode; worthwhile to check whether callers (CLI `--dual` at `reasons/cli.py:3754`) wrap it with an outer deadline.

## What the observation is claiming

The claim has two parts:

1. **No configuration value (CLI flag, env var, config file field) represents a *total* timeout for the whole dual-mode run.** Dual mode is implemented as "run TMS and FTS RAG separately, then merge" (per the `--dual` help text), which implies **3–5 LLM calls** in sequence (one or more per branch, plus a merge/synthesis).
2. **The reviewer therefore wants to verify whether an *outer* deadline is applied by the caller** — specifically the CLI path that handles `ask --dual` at `reasons/cli.py:3754`.

## What the observations actually establish

From `read_cli_dual_option_context`, the `ask` subparser contains:

- `--timeout`, `type=int`, `default=600`, help `"LLM timeout in seconds (default: 600)"` — this is clearly a **per-LLM-call** timeout, not a total wall-clock budget.
- `--dual`, `action="store_true"`, help `"Run TMS and FTS RAG separately, then merge (requires --full-sources)"` — this is the flag the observation is about.

So in dual mode the only timeout surface is per-call. With a 600 s default and 3–5 calls, the practical worst case is roughly **30–50 minutes** of wall-clock time with no upper bound from this parser.

From `find_cli_timeout_imports`, `reasons/cli.py` imports only:

- stdlib: `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`
- one relative import: `from . import api`

Critically, there is **no `signal`, `asyncio`, `concurrent.futures`, `subprocess`, `requests`/`httpx`, or `contextlib` import in the CLI module** — the usual mechanisms for imposing an outer deadline. Combined with the fact that the CLI delegates to `api`, this suggests the CLI itself almost certainly does **not** wrap the dual pipeline in an outer deadline. Whether `api` does is a separate question the observations do not answer.

## An important caveat: the searches are unreliable

The gathered data contains a self-contradiction:

- `find_dual_references_in_reasons` reports `total_count: 0` for pattern `"dual"`.
- But `read_cli_dual_option_context` — a direct file read of `reasons/cli.py` starting at line 3700 — visibly contains `p.add_argument("--dual", ...)`.
- Likewise, `find_timeout_or_deadline_in_cli` and `find_timeout_or_deadline_in_ask` report `total_count: 0`, yet the same read shows `p.add_argument("--timeout", type=int, default=600, ...)`.

So the automated `timeout|deadline` and `dual` searches **did not actually find the literals that are demonstrably present**. Possible causes: the search scoped to the wrong subtree, was case-sensitive on a differently-cased hit, capped results, or failed silently. Consequence: any *negative* evidence (`find_timeout_or_deadline_config_across_reasons == 0`, `find_dual_timeout_tests == 0`) must be treated as **unconfirmed**, not as proof that no deadline config or deadline tests exist elsewhere in `reasons/`.

The one solid negative is the import list for `reasons/cli.py`, which is a direct read and is independently consistent with "the CLI does not carry a wall-clock deadline mechanism."

## Answer to the question posed

- **Yes, the concern is well-founded at the CLI layer:** the `ask` parser only exposes `--timeout` (per LLM call, default 600 s) and `--dual`. It exposes no `--total-timeout`, `--deadline`, or equivalent.
- **No outer deadline is visible in the CLI module itself** — no `signal`/`asyncio`/`concurrent.futures` imports, and no `deadline` identifier anywhere in the read context.
- **The delegation target (`api`) is the open question.** Since `reasons/cli.py` does `from . import api`, any outer-deadline wrapping would live in that module (or in an `ask`/`dual` implementation it invokes). The observations do not cover that file.

## What is missing

To close the question definitively, we would need:

1. The actual lines around `reasons/cli.py:3754` up to the dispatch point (the `if args.cmd == "ask": ...` branch) to see whether anything wraps the `api` call, e.g. `with timeout(...)`, `signal.alarm(...)`, `asyncio.wait_for(...)`, or a `deadline=` kwarg.
2. A direct read of `reasons/api.py` (or wherever `ask`/dual is implemented via the `api` import), specifically the dual path.
3. A working grep for `timeout|deadline` across the repository, since the reported zero matches are not credible given the visible contradiction.

## Topics to Explore

- [file] `reasons/cli.py` — Read the dispatch code after `args = parser.parse_args()` in the `ask` branch to see how `args.dual` and `args.timeout` are passed into `api`, and whether any outer deadline context is entered.
- [function] `reasons/api.py:ask` — Locate the `ask` entrypoint (or equivalent) exported through `from . import api` and confirm whether the dual path wraps the TMS/FTS/merge calls in a single deadline.
- [general] `dual-mode-llm-call-count` — Determine the exact number of LLM invocations in `--dual` mode (per branch, and with/without `--simple`) so the worst-case wall-clock time under the 600 s per-call default is quantified.
- [general] `timeout-propagation` — Trace how `--timeout` flows from the argparse value into the LLM client (per-call), and whether any layer reinterprets it as a budget across calls.
- [general] `timeout-search-tooling` — Re-run the `timeout|deadline` and `dual` searches with verified tooling, since the provided search results contradict the direct file read.

## Beliefs

- `ask-dual-requires-full-sources` — The `--dual` flag is defined only on the `ask` subparser and its help text states it requires `--full-sources`.
- `ask-timeout-is-per-llm-call` — The `ask` subparser exposes `--timeout` (`type=int`, `default=600`) described as "LLM timeout in seconds", i.e. a per-call timeout rather than a total run budget.
- `cli-has-no-deadline-imports` — `reasons/cli.py` imports only `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`, and `api`; it has no `signal`, `asyncio`, `concurrent.futures`, or `subprocess` import that could impose an outer deadline.
- `cli-delegates-ask-to-api` — `reasons/cli.py` performs `from . import api`, so ask/dual execution (and any outer-deadline wrapping) is delegated out of the CLI module.
- `dual-runs-tms-and-rag-then-merges` — Per the `--dual` help text, dual mode runs TMS and FTS RAG separately and then merges the results, implying at least one call per branch plus a merge.
- `timeout-search-observations-are-inconsistent` — The reported zero-match `timeout|deadline` and `dual` searches contradict a direct read of `reasons/cli.py` showing `--timeout` and `--dual`, so those negative results are unreliable.
