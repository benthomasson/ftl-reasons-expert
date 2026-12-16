---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: `logging.warning` has 0 matches but CHANGELOG 0.17.0 promises a "3+ premise warning"; find the real channel (`warnings.warn`, `rich.print`, `print(file=sys.stderr)`) so future warnings use the same path.

## Explanation

The promised 0.17.0 warning is **not** emitted through Python’s warning/logging infrastructure. The evidence points to a **CLI-level stderr tip**.

Key evidence:

- `CHANGELOG.md:26` says:  
  `- 3+ premise warning with --any tip when AND-mode might not be intended`
- `reasons/cli.py:36` contains the matching implementation clue:  
  `"""Print a tip when an SL has 3+ premises and --any was not used."""`
- `tests/test_any_mode.py:1` is the test module for `--any`, the 3+ premise warning, and restoration hints.
- `tests/test_any_mode.py:112` says:  
  `"""#19 — premise_count in return value enables CLI warning."""`  
  This strongly implies the core/library returns `premise_count`, and the **CLI decides whether to print the warning**.
- There are **0** `warnings.warn` usages and **0** `rich.print` usages.
- The repo already uses `print(..., file=sys.stderr)` heavily for non-result diagnostics: `380` stderr-related matches, with examples in `reasons/ask.py:407`, `reasons/contradictions.py:178`, `reasons/propose_update.py:329`, and `reasons/repair.py:557`.

So the real channel is most likely:

```python
print(..., file=sys.stderr)
```

inside the CLI helper documented at `reasons/cli.py:36`, rather than:

```python
logging.warning(...)
warnings.warn(...)
rich.print(...)
```

Future warnings should follow the same path: keep them in the CLI layer, emit them through the existing `print(..., file=sys.stderr)` helper/convention, and avoid mixing diagnostics into stdout. If the warning originates in core logic, return structured data such as `premise_count` and let the CLI print the tip.

One caveat: the observations show the docstring and tests but **do not show the exact function name or exact print call** in `reasons/cli.py`. To confirm the precise mechanism, inspect `reasons/cli.py` around line 36 and the assertions around `tests/test_any_mode.py:112`.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect around line 36 to find the exact helper name and confirm whether it uses `print(..., file=sys.stderr)` or another stderr sink.
- [file] `tests/test_any_mode.py` — Read around line 112 and the test assertions to see the expected warning text and how `premise_count` flows from core to CLI.
- [general] `stderr-output-convention` — Audit whether all diagnostics, progress messages, and warnings consistently use `print(..., file=sys.stderr)` rather than stdout.
- [file] `CHANGELOG.md` — Compare the 0.17.0 promise against the implementation and tests to verify release-note accuracy.
- [general] `cli-vs-core-output-boundary` — Confirm the architectural rule that core logic returns data while CLI code owns user-facing warning rendering.

## Beliefs

- `3plus-premise-warning-is-cli-tip` — The 3+ premise warning is implemented as a CLI tip documented at `reasons/cli.py:36`, not as a core-engine warning.
- `cli-warning-enabled-by-premise-count` — Core returns `premise_count`, and the CLI uses that value to decide whether to show the 3+ premise warning (`tests/test_any_mode.py:112`).
- `stderr-print-is-repo-warning-channel` — Non-result diagnostics use `print(..., file=sys.stderr)` throughout modules such as `reasons/ask.py`, `reasons/contradictions.py`, and `reasons/repair.py`.
- `no-warnings-warn-or-rich` — There are zero `warnings.warn` and zero `rich.print` usages, so future warnings should not introduce those channels without a migration.
- `logging-warning-absent` — `logging.warning` has 0 matches; the promised warning is not implemented through Python logging.
