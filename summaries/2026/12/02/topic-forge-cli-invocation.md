---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Check how `accept-beliefs` is actually invoked (a CLI flag such as `--auto-accept` would be the pipeline-level wiring being asked about)

## What the observations actually show

**Short answer: `accept-beliefs` is not invoked anywhere — it does not exist in this codebase, and neither does an `--auto-accept` / `--accept-all` / `--auto_accept` flag.**

### Evidence

1. `find_accept_beliefs_references` searched the whole repo for `accept[-_]beliefs|accept beliefs|accept_belief` and returned **0 matches**. There is no `accept-beliefs` subcommand, no `accept_beliefs` function, and no `auto_accept` keyword argument.
2. `find_accept_beliefs_in_docs` searched docs for `accept[-_]beliefs|auto[-_]accept|accept-all` and also returned **0 matches** — so this isn't a documented-but-unimplemented flag either.
3. `find_auto_accept_flag_references` matched exactly one line in the entire repository: `tests/test_cli.py:1511`, `def test_accept_all_skipped(self, db_path, tmp_path):`. That is a **test method name**, not a CLI flag. It matched only because the regex `accept[-_]all` happens to hit the underscore in `accept_all_skipped`.

So the "pipeline-level wiring" the question asks about — a flag that turns on bulk acceptance during the import pipeline — has no implementation to trace.

### What the import pipeline *does* have

The nearest thing to "accepting beliefs" is the import path, which is wired as follows:

- **`cmd_import_beliefs`** in `reasons/cli.py` — the command handler. It calls `api.import_beliefs(beliefs_file=..., nogoods_file=..., **_backend_kwargs(args))` and prints `claims_imported`, `claims_retracted`, `claims_skipped`, `nogoods_imported`. Note it reads only `args.beliefs_file` and `args.nogoods_file` — **no acceptance-related argument is read or forwarded**.
- The API layer (`reasons/api.import_beliefs`) is not in the observations, but its consumer is: **`import_into_network`** in `reasons/import_beliefs.py`.
- **`parse_beliefs`** (`reasons/import_beliefs.py`) parses headers of the form `### <id> [IN|OUT|STALE] <type>`. The *acceptance decision is baked into the markdown source itself*, not into a CLI flag.
- **`import_into_network`** then applies that decision: every parsed claim is added via `network.add_node(...)`, and claims whose status is `STALE` or `OUT` are immediately passed to `network.retract(...)`. Claims with no `depends_on`/`unless` become premises (no `Justification` object is created).
- **Idempotency / "already accepted" check** lives there too: `if claim["id"] in network.nodes: skipped += 1; continue`. That `skipped` counter is what surfaces as `claims_skipped`.

This strongly suggests `test_accept_all_skipped` (the sole match) is asserting that when every belief in the file is already in the network, all of them are skipped (`claims_imported == 0`, `claims_skipped == N`) — i.e. it is about **re-import idempotency**, not about an accept-all mode. That reading is an inference; I did not see the test body.

### The one candidate for "acceptance filtering" wiring

`cmd_import_agent` and `cmd_sync_agent` in `reasons/cli.py` both forward an `only_in=args.only_in` parameter to `api.import_agent` / `api.sync_agent`. If you were looking for pipeline-level control over *which* beliefs get accepted into the network, `--only-in` is the plausible flag — it presumably restricts import to claims whose source status is `IN`. I cannot confirm its semantics from the observations: the argparse definitions live in the un-returned portion of `reasons/cli.py` (lines 1201–4192 of 4192) and the `api.import_agent` implementation was not read.

### What's missing to be fully certain

- `reasons/cli.py` lines 1201–4192 were not returned, so the **argparse subparser/flag definitions are unread**. The repo-wide grep found zero matches for the accept patterns, which is strong evidence of absence, but it does not rule out an oddly-named flag (e.g. `--yes`, `--batch`, `--non-interactive`) that means the same thing.
- `reasons/api.py` was not read, so the `import_beliefs` / `import_agent` implementations (and any confirmation prompt suppressed by a flag) are unverified.
- `tests/test_cli.py` was not read; only the one line matching the regex was surfaced.

## Topics to Explore

- [file] `reasons/cli.py` — Lines 1201–4192 were not returned; this is where `build_parser`/`add_argument` calls define every flag, including whether `--only-in` exists on `import-agent` and whether any non-obvious accept-style flag is present
- [function] `reasons/api.py:import_beliefs` — The layer between `cmd_import_beliefs` and `import_into_network`; confirms exactly which arguments are accepted and whether any confirmation/auto-accept logic lives here
- [file] `tests/test_cli.py` — Read around line 1511 to see what `test_accept_all_skipped` actually asserts, which determines whether "accept all" is about idempotent re-import or something else
- [function] `reasons/import_beliefs.py:import_into_network` — The real decision point for what gets added, retracted, and skipped; this is where an "accept everything" mode would have to be implemented
- [general] `import-idempotency-contract` — Trace how `claims_skipped` is computed and whether re-running an import is safe; this is likely the behavior the `accept-all` test name refers to

## Beliefs

- `accept-beliefs-is-not-implemented` — No source or doc reference to `accept-beliefs`, `accept_beliefs`, or `accept_belief` exists in the repository; the repo-wide grep returned zero matches.
- `auto-accept-flag-does-not-exist` — The only match for `auto[-_]accept|accept[-_]all|accept-all|auto_accept` is the test method name at `tests/test_cli.py:1511`, not a CLI flag or keyword argument.
- `acceptance-status-comes-from-markdown-not-cli` — `parse_beliefs` in `reasons/import_beliefs.py` derives each claim's acceptance from the `[IN|OUT|STALE]` token in the `### <id> [STATUS]` header; no CLI flag overrides it.
- `import-into-network-produces-retractions` — `import_into_network` calls `network.retract(...)` for every claim whose parsed status is `STALE` or `OUT`, and reports the count as `claims_retracted`.
- `import-into-network-enables-idempotent-reimport` — Claims whose id already exists in `network.nodes` are skipped via a `continue` and counted in `claims_skipped`, making repeated imports non-destructive.
- `import-beliefs-requires-beliefs-file` — `cmd_import_beliefs` reads only `args.beliefs_file` and `args.nogoods_file` from the parsed args, so no accept/auto-accept parameter is threaded into `api.import_beliefs`.
