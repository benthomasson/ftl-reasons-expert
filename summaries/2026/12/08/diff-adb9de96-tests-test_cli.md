---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_cli.py (adb9de96)

## Relevance

The diff is still relevant. The current `tests/test_cli.py` shows `test_propose_update_store` and `test_propose_update_no_store` still take `tmp_path`, define `report_path = str(tmp_path / "proposed-updates.md")`, and pass `--output report_path` to `run_cli`. The production behavior at `reasons/cli.py:3173` (`output_file = args.output or "proposed-updates.md"`) is what the tests are working around, and it is unchanged.

## Explanation

The change fixes a test-hygiene issue: the `propose-update` CLI command, in its non-JSON mode, writes a proposals markdown file to `args.output or "proposed-updates.md"` — i.e. it defaults to a file in the *current working directory*. Since the two lifecycle tests invoked `propose-update` without `--output`, running the suite produced a `proposed-updates.md` artifact in the repo root.

Notably, the tests **already passed `--no-report`** and still produced this file. That tells us `--no-report` does not suppress the proposals *output file*; it controls a separate report concern, so the only way to keep the artifact out of the repo is to redirect it with `--output`. The fix therefore adds the pytest `tmp_path` fixture and passes an explicit `--output` path inside `tmp_path` for both tests, preserving the original behavioral assertions (`Stored`/`prop-a-retract-1` vs. `Stored not in out` / `No proposals found`).

The production default is also mode-dependent: markdown defaults to `proposed-updates.md`, JSON defaults to `proposed-updates.json` (`reasons/cli.py:3178`).

## Beliefs

- `propose-update-defaults-report-to-cwd` — Without `--output`, the `propose-update` command writes the proposals report to `proposed-updates.md` (or `proposed-updates.json` in JSON mode) in the current working directory, which is why unqualified CLI tests pollute the repo root.
- `no-report-does-not-suppress-output-file` — Passing `--no-report` to `propose-update` is not sufficient to prevent the proposals output file from being written; callers must use `--output` to redirect it.
- `cli-file-output-tests-use-tmp-path` — Tests that exercise CLI commands producing files pass an explicit `--output` under pytest's `tmp_path` fixture to keep generated artifacts out of the working tree.
- `propose-update-output-does-not-affect-store-behavior` — Redirecting the `--output` report path does not change whether proposals are stored: the `--store` test still asserts `Stored 1 proposal(s)` and `prop-a-retract-1`, while the no-store test asserts no proposals exist.

No maintenance signals detected — there are no pre-existing beliefs recorded about `--no-report` suppressing report output or about these specific tests, though any belief asserting "`--no-report` prevents all report writing" would need to be narrowed to the specific report it governs.
