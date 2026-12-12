---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: The `PROPOSALS_SCHEMA` in `reasons/storage.py` strongly suggests a shared propose/accept pipeline; confirming whether dedup and nogood both traverse it redefines the whole comparison.

The `PROPOSALS_SCHEMA` does look like a generic propose/accept queue, but the observations do **not** confirm that dedup and nogood both traverse it. At most, dedup’s apply path touches the schema; the nogood path does not show any such connection.

## What the schema suggests

`reasons/storage.py:118` defines `PROPOSALS_SCHEMA`, which creates a `proposals` table with:

- `action` constrained to `retract`, `supersede`, `add`, or `nogood`
- `status` lifecycle: `pending`, `accepted`, `rejected`, `withdrawn`, `stale`
- fields for `target_id`, `new_id`, `proposed_text`, `reason`, `failure_mode`, `basis`, `evidence`, `snapshot_json`, `impact_json`, `result_json`

That is exactly the shape of a shared proposal-review-accept pipeline. The `action='nogood'` enum value is especially suggestive.

However, the only observed usages of the constant are:

- import at `reasons/api.py:26`
- definition at `reasons/storage.py:118`
- execution at `reasons/api.py:5996`

No other observed file imports or executes `PROPOSALS_SCHEMA`.

## Dedup path: partially adjacent, not clearly the same pipeline

The dedup code is around:

- `reasons/api.py:5792` `deduplicate(...)`
- `reasons/api.py:5895` `write_dedup_plan(...)`
- `reasons/api.py:5923` `parse_dedup_plan(...)`
- `reasons/api.py:5955` `apply_dedup_plan(...)`
- `reasons/api.py:5996` `conn.executescript(PROPOSALS_SCHEMA)`

So `apply_dedup_plan` is the only observed place that initializes the proposals schema. That is evidence that dedup’s acceptance path may use or at least prepare the proposals table.

But the rest of the dedup path looks like a separate markdown-plan workflow:

- `write_dedup_plan` writes a human-reviewable `proposed-dedup.md`
- CLI `cmd_deduplicate` at `reasons/cli.py:1625` parses an `--accept` plan and calls `api.apply_dedup_plan`
- `tests/test_deduplication.py` tests `mark_duplicate` and `mark_superseded` directly, asserting direct node mutations like `truth_value == "OUT"` and metadata such as `duplicate_of` / `superseded_by`

Those tests do not assert proposal rows, proposal statuses, or proposal lifecycle transitions. So dedup appears to be a bespoke “detect clusters → write markdown plan → apply plan” flow, with only a possible schema initialization in `apply_dedup_plan`.

## Nogood path: no observed traversal of `PROPOSALS_SCHEMA`

The nogood observations are broad: 667 matches across `compact.py`, `contradictions.py`, `export_card.py`, `export_markdown.py`, `import_agent.py`, tests, etc.

But none of the observed nogood-related files import or execute `PROPOSALS_SCHEMA`.

Relevant nogood behavior shown:

- `reasons/contradictions.py:63-104` parses `### NOGOOD ...` sections from LLM responses into proposal-like dicts
- `reasons/import_agent.py:23` imports `parse_nogoods`, and `reasons/import_agent.py:167-174` normalizes markdown nogoods
- `tests/test_nogood_id.py` exercises `Network.add_nogood`, `Storage.save/load`, and content-derived IDs such as `nogood-a-b`

Nothing there writes a row into the `proposals` table. The only connection between nogoods and `PROPOSALS_SCHEMA` is the enum value `action='nogood'` in the schema, which is a weak signal unless there is an unseen `INSERT INTO proposals` path.

## Conclusion

The schema is a generic propose/accept structure, but the observed code does not establish that dedup and nogood share that pipeline.

- Dedup: has its own markdown plan workflow; `apply_dedup_plan` is the only observed place that executes `PROPOSALS_SCHEMA`, but whether it inserts proposal rows is not shown.
- Nogood: no observed import/execution of `PROPOSALS_SCHEMA`; tests and modules point to direct `Nogood` creation and storage.
- Therefore, treating dedup and nogood as two implementations of the same `proposals` table pipeline is currently unsupported. The comparison should distinguish “has proposal-shaped concepts” from “writes to the shared proposals table.”

What is missing: the body of `apply_dedup_plan` around `reasons/api.py:5955-6010`, the body of `add_nogood`, and searches for literal `INSERT INTO proposals`, `SELECT ... FROM proposals`, or proposal status updates. Those would confirm whether either path actually inserts/reads the table.

## Topics to Explore

- [file] `reasons/api.py` — Inspect lines around `5955-6010` to see whether `apply_dedup_plan` only initializes `PROPOSALS_SCHEMA` or also inserts/reads proposal rows.
- [function] `reasons/api.py:add_nogood` — Determine whether nogood creation writes to the `proposals` table or only mutates `Network.nogoods` and persists to the `nogoods` table.
- [general] `proposals-table-usage` — Search for literal `INSERT INTO proposals`, `FROM proposals`, and proposal status updates across `api.py` and `cli.py` to map the real propose/accept pipeline.
- [function] `reasons/contradictions.py:parse_nogood_proposals` — Check whether parsed NOGOOD proposals are fed into the proposals table or passed directly into `add_nogood`.
- [file] `tests/test_deduplication.py` — Shows dedup acceptance semantics via direct `mark_duplicate`/`mark_superseded` mutations rather than proposal lifecycle assertions.

## Beliefs

- `proposals-schema-is-generic-proposal-queue` — `PROPOSALS_SCHEMA` creates a `proposals` table with actions `retract`, `supersede`, `add`, `nogood` and statuses `pending`, `accepted`, `rejected`, `withdrawn`, `stale`.
- `proposals-schema-executed-only-at-api-5996` — The only observed `executescript(PROPOSALS_SCHEMA)` call is at `reasons/api.py:5996`.
- `apply-dedup-plan-initializes-proposals-schema` — `apply_dedup_plan` begins at `reasons/api.py:5955`, and `PROPOSALS_SCHEMA` is executed nearby at `reasons/api.py:5996`.
- `nogood-path-does-not-import-proposals-schema` — No observed nogood-related module imports or executes `PROPOSALS_SCHEMA`.
- `dedup-cli-uses-markdown-plan-file` — `cmd_deduplicate` at `reasons/cli.py:1625` uses `parse_dedup_plan` / `apply_dedup_plan` and writes `proposed-dedup.md`, rather than exposing a proposals-table lifecycle.
