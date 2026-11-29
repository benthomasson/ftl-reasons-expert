---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_cli.py (78a78161)

This diff is still relevant: the current `tests/test_cli.py` contains the tightened assertion `assert "0 IN, 2 OUT (2 total)" in out`, so the change is visible in the current test suite.

The commit reinforces that CLI stats output is a user-facing contract with an exact count summary, and it verifies that retracting a premise cascades its dependent derived node to OUT. The old loose check (`"1 IN" or "0 IN"`) could pass even if the OUT count or total was wrong.

## Beliefs

- `stats-cli-output-has-count-summary` — Human-readable `stats` output includes a summary formatted as `<in_count> IN, <out_count> OUT (<total> total)`.
- `retracting-premise-cascades-derived-node-to-out` — When premise `a` supports derived node `b` via `--sl a`, retracting `a` causes both nodes to become OUT.
- `stats-total-counts-all-nodes-including-out` — The `stats` summary total includes OUT nodes; after both nodes are retracted, the output is `0 IN, 2 OUT (2 total)`.
- `stats-test-asserts-exact-count-summary` — The CLI stats test intentionally asserts the exact IN/OUT/total substring to prevent regressions that a loose substring check could mask.

No maintenance signals detected.
