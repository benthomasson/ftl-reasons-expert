---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Compare `cmd_migrate_defeaters` with `cmd_classify_defeaters`; both use `dry_run = not args.apply`, but other commands like `cmd_retract` commit immediately — this is an inconsistency worth understanding.

## Comparison

Both `cmd_migrate_defeaters` and `cmd_classify_defeaters` implement an explicit preview/apply contract at the CLI layer:

- `cmd_migrate_defeaters` is defined at `reasons/cli.py:285` and sets `dry_run = not args.apply` at `reasons/cli.py:291`.
- `cmd_classify_defeaters` is defined at `reasons/cli.py:322` and sets the same `dry_run = not args.apply` at `reasons/cli.py:327`.

That means for these two commands, the default behavior is preview-only, and persistence requires `--apply`. The tests confirm the API-level behavior behind that mapping:

- `tests/test_migrate_defeaters.py::test_dry_run` shows `migrate_retract_to_defeaters(dry_run=True, ...)` returns migration candidates without creating a defeater or clearing `retract_reason`.
- `tests/test_migrate_defeaters.py::test_basic_migration` and `test_metadata_cleared` show `dry_run=False` creates the defeater and clears `retract_reason` / `_retracted`.
- `tests/test_classify_defeaters.py::test_dry_run_classifies_without_writing` shows `classify_defeat_reason_types(dry_run=True, ...)` can classify and return results without writing `defeat_reason_type`.
- `tests/test_classify_defeaters.py::test_apply_writes_metadata` shows `dry_run=False` writes `defeat_reason_type` into node metadata.

Importantly, `dry_run` here means “do not persist,” not “do no work.” For `classify-defeaters`, a dry run can still invoke the classifier/LLM and produce proposed classifications; it just does not write metadata.

By contrast, `cmd_retract` is defined at `reasons/cli.py:139`, and the search for `args.apply` finds only two matches in the file: `reasons/cli.py:291` and `reasons/cli.py:327`. So from the observable CLI surface, `cmd_retract` has no `--apply` gate. That is consistent with the stated behavior that `cmd_retract` commits immediately, though the actual body of `cmd_retract` is not included in the observations.

The inconsistency is therefore real at the command-contract level:

- `migrate-defeaters` and `classify-defeaters` are guarded maintenance commands: preview by default, mutate only with `--apply`.
- `retract` appears to be an immediate mutation command with no equivalent `args.apply` safety gate.

A plausible design rationale is that migration and classification are bulk/retroactive maintenance operations with higher blast radius, while `retract` is a core single-node operation expected to take effect immediately. However, the observations do not include the `argparse` setup or the body of `cmd_retract`, so the rationale and whether another safety mechanism exists cannot be fully verified. Missing pieces include the full `reasons/cli.py` command bodies, parser definitions for `--apply`, and the exact API call used by `cmd_retract`.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the full CLI bodies and argparse setup to confirm exactly which commands expose `--apply` and which mutate immediately.
- [function] `reasons/cli.py:cmd_retract` — Verify whether it calls `api.retract_node` directly and whether it has any preview, confirmation, or alternate dry-run mechanism.
- [function] `reasons/cli.py:cmd_migrate_defeaters` — See how `dry_run` is passed into `api.migrate_retract_to_defeaters` and what output is printed in preview vs apply mode.
- [function] `reasons/cli.py:cmd_classify_defeaters` — See how `dry_run` is passed into `api.classify_defeat_reason_types` and whether dry-run still performs LLM calls.
- [general] `cli-safety-semantics` — Audit all mutating CLI commands for a consistent `--apply` / dry-run / confirmation convention.

## Beliefs

- `apply-flag-gates-migrate-defeaters-mutations` — `cmd_migrate_defeaters` sets `dry_run = not args.apply` at `reasons/cli.py:291`, so without `--apply` migration results are not persisted.
- `apply-flag-gates-classify-defeaters-writes` — `cmd_classify_defeaters` sets `dry_run = not args.apply` at `reasons/cli.py:327`, so without `--apply` classification metadata is not written.
- `cmd-retract-lacks-args-apply-usage` — The only `args.apply` matches in `reasons/cli.py` are lines 291 and 327; `cmd_retract` at line 139 has no such gate.
- `migrate-dry-run-preserves-original-metadata` — `tests/test_migrate_defeaters.py::test_dry_run` asserts that `retract_reason` remains and no `defeater_id` is returned after a dry run.
- `classify-dry-run-does-not-write-defeat-reason-type` — `tests/test_classify_defeaters.py::test_dry_run_classifies_without_writing` asserts that `defeat_reason_type` is absent from node metadata after a dry run.
