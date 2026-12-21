---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Explore the broader design pattern of writing analysis results incrementally to a plan file.

# The Plan-File Pattern in `reasons`

The codebase implements a recurring architecture for analyses that are **expensive to run, fallible, and destructive to apply**: instead of acting on results directly, the analysis writes them to a durable, human-readable "plan file," which is then reviewed (and possibly edited) before being parsed back and applied. On top of that, contradiction detection adds an **incremental** write strategy — flushing results to disk as they're produced rather than at the end.

## The write → review → parse → apply pipeline

The core triad lives in `reasons/api.py`:

| Stage | Contradictions | Dedup |
|---|---|---|
| Write | `write_contradiction_plan` (api.py:5652) | `write_dedup_plan` (api.py:5895) |
| Parse | `parse_contradiction_plan` (api.py:5683) | `parse_dedup_plan` (api.py:5923) |
| Apply | `apply_contradiction_plan` (api.py:5713) | not shown in observations |

The docstrings make the contract explicit:

- `write_contradiction_plan` — "Write (or append to) a contradiction plan file **for human review**" (api.py:5654)
- "Format is **parseable by** `parse_contradiction_plan()`" (api.py:5656; same promise for dedup at api.py:5898)
- `apply_contradiction_plan` — "Apply a **reviewed** contradiction plan: record nogoods and backtrack" (api.py:5717)

So every writer guarantees round-trippability with its paired parser. The plan file is simultaneously (a) a human review artifact, (b) a machine-actionable input, and (c) a checkpoint that outlives the process that wrote it. `write_proposals_file` in `reasons/derive.py:673` is a third instance of the same writer family.

## The incremental twist

The incremental variant appears in `reasons/contradictions.py:114-118`:

```python
"""Write results to plan file incrementally."""
...
from .api import write_contradiction_plan
write_contradiction_plan(results, output_path, append=header_written)
```

The mechanics, as far as the observations show: `header_written` gates append mode — the first batch writes the header plus records (creating the file), and once the flag flips, every subsequent batch appends. The analysis loop flushes each batch to disk as it's produced. This behavior is documented in three places: contradictions.py:134 and :197 ("output_path: If set, write results incrementally to this file" — note this appears in *two* functions, so at least two entry points use the pattern), and at the API level at api.py:5588.

(The function-level import at line 117 is also telling — `contradictions.py` importing from `api` lazily, likely to sidestep a circular dependency between the two layers.)

## Why incrementality pays off here

1. **Crash tolerance.** Contradiction detection presumably iterates over node pairs, possibly with LLM calls per pair. If the run dies at 80%, the first 80% of results are already on disk. This is the human-editable cousin of a write-ahead log.
2. **Progress visibility.** A reviewer can watch results accumulate instead of waiting for an end-of-run dump.
3. **Session-death recovery.** The repo ships `.claude/skills/reasons/SKILL.md` — agents drive this CLI. A plan file survives the agent session that created it, so review and apply can happen in a fresh session.

Notably, `write_dedup_plan(clusters, output_path) -> str` (api.py:5895) has **no append parameter** — it's single-shot. Incrementality costs complexity (header flag, append semantics), and it's paid only where run length justifies it: contradiction detection, the longest-running analysis.

## Format choices that make appends safe

`parse_contradiction_plan` iterates `plan_text.splitlines()` (api.py:5693) — the format is **line-oriented records under a one-time header**, not a single JSON document. That's what makes the pattern work: appends are trivially valid, and a truncated file still parses up to the last complete line. A JSON blob would be unparseable when truncated or hand-edited.

## Blast radius determines the posture

Contrast with `reasons/repair.py`: triage produces a structured verdict (`{"pattern": "search_and_link" | "soften" | "abandon" | "research", ...}`, repair.py:106, 127) and the chosen pattern **executes immediately** (repair.py:366, 473-483). So the codebase has two postures: low-stakes mutations (soften, metadata flags) run inline; contradiction resolution — which records nogoods and retracts premises, triggering network-wide retraction cascades — goes through plan-file review. The plan file is the boundary between autonomous analysis and human judgment, sized to the destructiveness of the action.

## Gaps in the observations

The observations don't show: the body of `write_contradiction_plan` (actual file format, append mechanics), the calling loop in `contradictions.py` (batching, where `header_written` flips), whether the parsers tolerate a truncated final line, whether an `apply_dedup_plan` exists, or the CLI wiring. Also notable: the docs grep for "plan" returned **zero** matches, and CLAUDE.md's project structure and command list don't mention `contradictions.py`, `repair.py`, or `derive.py` at all — the analysis layer is documented only in docstrings, and CLAUDE.md appears to predate it.

## Topics to Explore

- [function] `reasons/api.py:write_contradiction_plan` — Read the actual file format and append mechanics that the incremental loop in contradictions.py depends on
- [file] `reasons/contradictions.py` — The batching loop and the `header_written` lifecycle: how analysis batches map to disk writes
- [function] `reasons/api.py:apply_contradiction_plan` — How a reviewed plan mutates the network: recording nogoods and triggering dependency-directed backtracking
- [file] `.claude/skills/reasons/SKILL.md` — Whether the agent-facing skill documents the plan-file review workflow (the likeliest place this pattern is described for LLM callers)
- [general] `plan-vs-inline-execution` — Why contradiction resolution goes through plan review while `repair.py` executes triage results inline; what determines the threshold

## Beliefs

- `contradiction-plan-writes-are-incremental` — `reasons/contradictions.py:118` calls `write_contradiction_plan(results, output_path, append=header_written)`, so every batch after the first appends rather than overwrites.
- `dedup-plan-write-is-single-shot` — `write_dedup_plan` (api.py:5895) accepts only `clusters` and `output_path` in its signature, with no append parameter.
- `plan-parsing-is-line-oriented` — `parse_contradiction_plan` processes the file via `plan_text.splitlines()` (api.py:5693), parsing one record per line.
- `plan-writers-pair-with-parsers` — Both plan writers explicitly guarantee their output format is parseable by their matching parse function (api.py:5656, api.py:5898).
- `apply-contradiction-plan-performs-backtracking` — Per its docstring (api.py:5717), applying a reviewed contradiction plan records nogoods and triggers backtracking in the belief network.
