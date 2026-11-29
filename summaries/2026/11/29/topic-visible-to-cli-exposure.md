---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: confirm whether any CLI entrypoint wires `visible_to` to an argparse flag; observations show none

# Does any CLI entrypoint wire `visible_to` to an argparse flag?

**Yes — the hypothesis "observations show none" is contradicted by the observations themselves.** At minimum, the `status`, `show`, `explain`, and `trace` subcommands wire `visible_to` to an argparse flag. The evidence comes from both the handler code path and the CLI tests.

## Direct evidence

### 1. `cmd_status` passes `visible_to` from `args` into the API

In the `read_reasons_cli` excerpt (`reasons/cli.py`, the visible `cmd_status` body around lines ~445–466):

```python
result = api.get_status(
    visible_to=_parse_visible_to(args),
    namespace=namespace,
    status_filter=status_filter,
    premises_only=premises_only,
    limit=limit,
    offset=offset,
    **_backend_kwargs(args),
)
```

The unconditional call to `_parse_visible_to(args)` is the smoking gun: `args` must carry a `visible_to` field populated by argparse (otherwise `_parse_visible_to` has nothing to parse). The existence of a dedicated helper named `_parse_visible_to` only makes sense if a `--visible-to` flag is defined on the subparser(s) that reach `cmd_status`.

### 2. The CLI tests exercise `--visible-to` directly

`tests/test_cli.py` (from `read_cli_tests`) contains four tests that pass `--visible-to` on the command line and assert filtering behavior:

- `TestStatus::test_status_visible_to` — `run_cli("status", "--all", "--visible-to", "public", ...)` asserts `"pub"` is present and `"fin"` (finance-tagged) is filtered out.
- `TestShow::test_show_access_denied` — `run_cli("show", "fin", "--visible-to", "hr", ...)` asserts `"Access denied"` in stderr and exit code 1.
- `TestExplain::test_explain_access_denied` — same pattern.
- `TestTrace::test_trace_access_denied` — same pattern.

If `--visible-to` were not a registered argparse flag on these subparsers, `main()` would raise `SystemExit(2)` with "unrecognized arguments" before any handler ran — so these tests can only pass when the wiring exists.

### 3. Many `pg.py` methods accept `visible_to`, implying CLI surface

From `grep_visible_to_python`, `reasons/pg.py` exposes `visible_to=None` on:

`get_status` (649), `show_node` (678), `search` (736), `lookup` (940), `list_negative` (1082), `list_gated` (1258), `export_network` (1342), `compact` (1830), `explain_node` (2125), `trace_assumptions` (2132), and `trace_access_tags` (2142).

Each corresponds to a CLI subcommand. Tests confirm the flag on four of them (`status`, `show`, `explain`, `trace`); the rest are likely wired similarly but can't be confirmed from the observations alone.

## Where the observations fall short

There is a direct internal contradiction in the observations, which is worth flagging:

- `grep_visible_to_tests` reports `total_count: 0` for `visible[_-]to` in tests.
- But `read_cli_tests` visibly contains `--visible-to` in four tests (`test_status_visible_to`, `test_show_access_denied`, `test_explain_access_denied`, `test_trace_access_denied`).

The grep scope or working tree was stale/mis-scoped. **Trust the `read_cli_tests` content over the empty grep result.**

Additionally:

- `grep_cli_argparse_definitions` returns only **30 of 423 matches** for `add_argument|ArgumentParser`. The `--visible-to` `add_argument` lines are not among the sampled 30 — this is truncation, not absence.
- The body of `_parse_visible_to` is not in the observations; we only see it being called. Its exact parsing behavior (comma-split? single tag? JSON?) is unverified.
- `grep_visible_to_python` returns 231 matches but only shows the first 30 (all in `pg.py`). The expected `_parse_visible_to` occurrences in `reasons/cli.py` should also match this pattern; they are absent only from the truncated sample.

## Conclusion

The claim that no CLI entrypoint wires `visible_to` to an argparse flag is **false**. At least `status`, `show`, `explain`, and `trace` do — demonstrated by the `_parse_visible_to(args)` call inside `cmd_status` and by four pytest cases that invoke `--visible-to` and assert access-controlled filtering. Whether *every* `pg.py` method taking `visible_to` has a matching CLI flag (e.g., `search`, `lookup`, `list-negative`, `list-gated`, `export-network`, `compact`, `trace-access-tags`) cannot be established from the truncated observations and would require a full-file grep of `reasons/cli.py` for `--visible-to`.

## Topics to Explore

- [file] `reasons/cli.py` — Full argparse subparser definitions; only 30 of 423 `add_argument` matches are shown, so the complete set of `--visible-to` registrations (and which subcommands have them) is not enumerated.
- [function] `reasons/cli.py:_parse_visible_to` — The helper invoked by `cmd_status`; its body is not in the observations and it determines how a raw `--visible-to` string becomes the value passed to `api.get_status`, `api.show_node`, etc.
- [function] `reasons/cli.py:cmd_status` — Concrete wired example: `visible_to=_parse_visible_to(args)` is passed straight into `api.get_status` (visible at lines ~445–466 of the excerpt).
- [file] `tests/test_cli.py` — Contains the four authoritative tests proving the flag exists and filters correctly: `test_status_visible_to`, `test_show_access_denied`, `test_explain_access_denied`, `test_trace_access_denied`.
- [general] `visible-to-flag-coverage` — Verify whether `search`, `lookup`, `list-negative`, `list-gated`, `export-network`, `compact`, and `trace-access-tags` also expose `--visible-to`, matching the `visible_to=None` signature each backend method already carries in `reasons/pg.py`.

## Beliefs

- `cli-status-wires-visible-to` — `cmd_status` in `reasons/cli.py` calls `api.get_status(visible_to=_parse_visible_to(args), ...)`, proving the `status` subcommand wires `visible_to` to an argparse-derived value.
- `visible-to-flag-exists-on-status-show-explain-trace` — Tests in `tests/test_cli.py` (`test_status_visible_to`, `test_show_access_denied`, `test_explain_access_denied`, `test_trace_access_denied`) invoke `--visible-to` and assert filtering/access-denied behavior on `status`, `show`, `explain`, and `trace`.
- `pg-methods-accept-visible-to` — `reasons/pg.py` exposes `visible_to=None` on `get_status`, `show_node`, `search`, `lookup`, `list_negative`, `list_gated`, `export_network`, `compact`, `explain_node`, `trace_assumptions`, and `trace_access_tags`.
- `cli-argparse-grep-is-truncated` — The `grep_cli_argparse_definitions` observation returns only 30 of 423 matches, so it cannot be used to conclude that `--visible-to` is absent from any subparser.
- `visible-to-test-grep-contradicts-test-file` — `grep_visible_to_tests` reports 0 matches while `tests/test_cli.py` visibly contains `--visible-to` in at least four tests; the grep scope is stale or mis-scoped, and the file content is the stronger signal.
