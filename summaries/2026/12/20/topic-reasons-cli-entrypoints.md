---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: What command actually invokes `review_beliefs` / `review_justifications` / `review_premises`, and whether it aggregates verdicts into any ranking or number

# What invokes the review functions, and is there any aggregation?

## The invocation chain

Everything user-facing goes through the **`reasons` console script**. `pyproject.toml` maps it in `[project.scripts]`:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

And `reasons/cli.py`'s own docstring (lines 1–5) states the architecture: *"Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output."*

For `review_beliefs` we can confirm the full three-layer chain, because the symbol search found **two definitions**:

```
reasons <review-subcommand>          ← exact name NOT visible (see caveat)
  └─ cmd_review_*(args)              reasons/cli.py          [handler not in excerpt]
      └─ api.review_beliefs(...)     reasons/api.py:4875     [wrapper; body not read]
          └─ review.review_beliefs(...)  reasons/review.py:216  [the batched LLM loop]
              └─ invoke_model(...)   reasons/llm.py
```

**Caveat on the exact command name:** the observations only captured cli.py lines 0–400 of 4,468 — the argparse subparser registration and the review handlers live further down, so I cannot confirm whether the subcommand is `reasons review`, `reasons review-beliefs`, etc. What we *can* confirm is the pattern from the visible analogue, `cmd_classify_defeaters`, which calls `api.classify_defeat_reason_types(model=..., timeout=..., dry_run=...)`, which in turn uses `classify_defeat_reason` from `review.py`. The review commands almost certainly follow this exact CLI → api → module pattern, with flags mirroring the engine defaults (`model="claude"`, `timeout=300`, `--batch-size`, `--parallel`).

For `review_justifications` and `review_premises`, the engines live in `reasons/review_justifications.py` and `reasons/review_premises.py` (both read in full). The symbol search only targeted `review_beliefs`, so whether api.py exposes same-named wrappers for the other two is unverified — though the architecture strongly implies it. Note also the second entry point, `reasons-mcp`, which may expose the same functions as MCP tools.

## Aggregation: **No** — at every layer we can actually read

All three engines were read completely, and each returns a **flat `list[dict]`, one entry per reviewed item**, appended batch by batch:

| Engine | Per-item verdict fields | Default scope |
|---|---|---|
| `review_beliefs` (review.py:216) | `valid`, `sufficient`, `necessary` (booleans); `unnecessary_antecedents`; `comment`; when invalid: `scope_findings`, `missing_property`, `defeat_reason_type` | all IN beliefs with ≥1 justification |
| `review_justifications` (review_justifications.py) | `classification` ∈ {ALL, ANY, MIXED}; `required_antecedents`; `independent_antecedents`; `comment` | IN beliefs with SL justifications having ≥2 antecedents |
| `review_premises` (review_premises.py) | `accurate`, `well_scoped` (booleans); `error_type` ∈ {misread_source, overgeneralized, fabricated, unsupported, null} | **no default** — caller must pass explicit `premise_ids` and `source_contents` |

Nothing in these modules computes a score, weight, rank, or cross-item rollup. The only numbers produced are batch-progress lines written to **stderr** ("Reviewing batch 2/5 (20 beliefs)..."). There is no "N of M valid" summary inside the engines — and a failed batch is simply skipped with a `WARN`, so even *counts* aren't guaranteed complete.

One data-quality note: the grep for `verdict|aggregate|score|ranking` returned zero matches, but that's internally inconsistent — "verdict" literally appears in `review.py`'s `CLASSIFY_DEFEAT_REASON_PROMPT` ("...the logical failure mode of a defeat verdict..."). Treat that grep as unreliable or scoped; the full module reads are the better evidence.

The design intent is **per-item verdicts feeding structural actions, not ranked triage**:

- An invalid verdict from `review_beliefs` *must* populate `scope_findings`, `missing_property`, and one of seven `defeat_reason_type` values (prompt contract in `REVIEW_PROMPT`). The downstream consumer is `cmd_defeat_with_scope` in cli.py, which reads exactly those fields from a JSON file to create a structured defeater.
- `review_justifications`' module docstring says it "Reports candidates for conversion but does not modify the database" — ALL/ANY/MIXED classifications are suggestions, again per-item.
- `review_premises` returns categorical error types for premise repair.

## Where a number *could* still hide (unread code)

1. **`api.review_beliefs` body** (api.py:4875) — only the signature was located. It might persist verdicts to the DB, use the `on_batch` callback for checkpointing, or compute a summary.
2. **CLI formatters beyond cli.py line 400** — other commands do print counts (e.g., `cmd_migrate_defeaters` prints `Migrated: 3`). But any such count would be terminal formatting layered over the flat list, not a ranking stored or returned by the engines.

## Topics to Explore

- [function] `reasons/cli.py:main` — The argparse subparser registration holds the actual review subcommand names and flags; the 400-line excerpt stops far short of it in this 4,468-line file
- [function] `reasons/api.py:review_beliefs` — The wrapper at line 4875; check whether it persists verdicts to the DB, checkpoints via `on_batch`, or computes summary counts the engines don't
- [file] `reasons/llm.py` — `invoke_model` is the single LLM entry point for all three review loops; determines how the default `model="claude"` is routed
- [file] `reasons/mcp_server.py` — The second console script (`reasons-mcp`); may expose the review functions as MCP tools, an alternate invocation path worth confirming
- [general] `review-to-defeat-pipeline` — How invalid verdicts (`scope_findings` / `missing_property` / `defeat_reason_type`) flow from review output into `reasons defeat-with-scope` as structured, auditable defeaters

## Beliefs

- `reasons-cli-wraps-api` — The `reasons` console script maps to `reasons.cli:main` (pyproject.toml `[project.scripts]`), and every cli.py handler is a thin wrapper that calls a reasons.api function and formats its result dict for terminal output.
- `review-beliefs-has-engine-and-api-layer` — `review_beliefs` is defined twice: the batched LLM engine at `reasons/review.py:216` and an API-layer wrapper at `reasons/api.py:4875` that the CLI calls.
- `review-engines-produce-flat-verdict-lists` — All three review functions return flat lists of per-item dicts with boolean/categorical verdicts; none computes a score, ranking, or cross-item aggregate number.
- `invalid-verdict-requires-defeat-payload` — `review_beliefs`' prompt contract forces every invalid verdict to populate `scope_findings`, `missing_property`, and one of seven `defeat_reason_type` values, which `cmd_defeat_with_scope` consumes to build structured defeaters.
- `failed-review-batches-are-skipped` — A failed LLM batch in any review loop logs a WARN to stderr and its items are silently absent from the returned results, so verdict lists can be incomplete without raising an error.
