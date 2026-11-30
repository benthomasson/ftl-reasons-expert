---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: parse_dedup_plan in reasons/api.py

# `parse_dedup_plan` — Explanation

## Purpose

`parse_dedup_plan` is the **inbound half of the deduplication review loop**. It parses a human-editable markdown plan file into a machine-actionable list of cluster dicts that `apply_dedup_plan` can consume.

The round-trip is:

1. `deduplicate()` finds groups of likely-duplicate IN beliefs.
2. `write_dedup_plan(clusters, path)` renders a `## Cluster N (...)` markdown file where each belief is tagged `[KEEP]` or `[RETRACT]`.
3. A human reviews/edits that file (changing KEEP/RETRACT marks, removing whole clusters).
4. `parse_dedup_plan(text)` (this function) turns the edited markdown back into `[{"keep": ..., "retract": [...]}]`.
5. `apply_dedup_plan(plan, db_path)` rewrites dependents and retracts the duplicates.

Without this parser, the CLI would only accept generated plans; humans could not veto individual retracts safely.

## Contract

**Preconditions** (not enforced by types):
- `plan_text` is the contents of a file written by `write_dedup_plan`, or hand-edited in that style.
- Cluster headers are lines beginning with `## Cluster` at column 0.
- KEEP/RETRACT lines begin at column 0 with `- [KEEP] \`<id>\`` or `- [RETRACT] \`<id>\`` where `<id>` contains no whitespace.
- Conceptually each cluster has **at most one** KEEP (the parser silently allows more, last-wins).

**Postconditions:**
- Returns a `list[dict]`, each with keys `"keep"` (str) and `"retract"` (list[str]).
- Only **complete** clusters are returned: a cluster must have both a KEEP and ≥1 RETRACT.
- Incomplete clusters (no KEEP, no RETRACT, or both empty) are silently dropped.
- Unrecognized lines are ignored.
- Input is not modified; return is a new list.

**Invariants:**
- No side effects: this is a pure function.
- No exceptions on malformed input — it degrades to fewer parsed clusters.

## Parameters

| Name | Type | Meaning |
|------|------|---------|
| `plan_text` | `str` | Full markdown text of the plan file. Typically `Path(...).read_text()`. Can be empty; can contain unrelated headings and prose without breaking parsing. |

No length, encoding, or validation contract — a garbage string simply returns `[]`.

## Return Value

`list[dict]`, e.g.:

```python
[
    {"keep": "belief-alpha", "retract": ["belief-alpha-v2", "belief-alpha-old"]},
    {"keep": "belief-beta",  "retract": ["belief-beta-dup"]},
]
```

Edge results:
- Empty input → `[]`
- A file with only headers and prose → `[]`
- A cluster with a KEEP but no RETRACT → that cluster is omitted
- A cluster with a RETRACT but no KEEP → omitted
- Duplicate IDs across clusters are preserved as-is (consumers like `apply_dedup_plan` may report "already OUT" silently)

Callers should be prepared for a **subset** of what's in the file — nothing in the return value signals which clusters were dropped.

## Algorithm

```text
clusters = []
current_keep = None
current_retract = []

for line in plan_text.splitlines():
    if line.startswith("## Cluster"):
        if current_keep and current_retract:       # flush previous cluster
            clusters.append({"keep": current_keep, "retract": current_retract})
        current_keep = None
        current_retract = []                       # NEW list (not .clear())
        continue

    m = re.match(r"- \[(KEEP|RETRACT)\] `(\S+?)`", line)
    if m:
        action, node_id = m.group(1), m.group(2)
        if action == "KEEP":
            current_keep = node_id                 # last KEEP wins
        else:
            current_retract.append(node_id)

if current_keep and current_retract:               # flush final cluster
    clusters.append({"keep": current_keep, "retract": current_retract})

return clusters
```

Key details:

- **`## Cluster` is a flush trigger, not a "start":** parsing is line-oriented and stateful. The state is flushed **before** being reset, so if the file begins with a KEEP/RETRACT line before any `## Cluster` header, that content is still accumulated and emitted at end-of-file.
- **`startswith("## Cluster")` is loose:** any line beginning with those 10 chars triggers a flush/reset — e.g. `## Cluster notes:` would also reset state. The writer never produces this, but a hand-edit could.
- **`re.match` anchors at line start:** a KEEP/RETRACT line with leading whitespace will **not** be parsed. This is a real limitation for hand-edited files.
- **`\S+?` with a trailing backtick:** the non-greedy part still requires a closing backtick, so it captures the full ID up to the first backtick. IDs containing whitespace will fail to match at all (silently skipped).
- **`current_retract = []` uses reassignment, not `.clear()`** — this avoids aliasing a previously-appended list into `clusters`.
- **Final flush is duplicated** (loop body + post-loop) because the last cluster isn't followed by another `## Cluster` line.

## Side Effects

None. The function does a local `import re`, but `re` is already imported at module scope — this local import is redundant/vestigial.

It does **not** touch the database, does not read any file, does not log.

## Error Handling

No `try/except`, no explicit raises.

- Malformed lines: silently ignored.
- Missing KEEP or RETRACT in a cluster: silently dropped.
- Missing closing backtick / space inside ID: line simply doesn't match.
- Multiple KEEP lines: later one silently overwrites earlier.
- Empty `plan_text`: returns `[]`.
- Never raises `re.error` because the pattern is a fixed literal.
- Never raises `TypeError` for the normal `str` input; passing `bytes` or `None` would raise from `splitlines()`, but the annotation says `str`.

The **error surface is silent acceptance of bad input**, so downstream `apply_dedup_plan` does the "node not found" / "already OUT" reporting. This parser is deliberately forgiving.

## Usage Patterns

Typically invoked via a CLI verb like `reasons deduplicate --accept proposed-dedup.md`:

```python
text = Path(argv.accept).read_text()
plan = parse_dedup_plan(text)
if not plan:
    print("No actionable clusters found", file=sys.stderr)
    return 1
result = apply_dedup_plan(plan, db_path=db_path)
```

Also commonly written in tests as round-trip validation against `write_dedup_plan`:

```python
clusters = deduplicate(...)["clusters"]
md = Path(write_dedup_plan(clusters, tmp)).read_text()
plan = parse_dedup_plan(md)
assert plan[0]["keep"] == clusters[0]["kept"]
```

**Caller obligations:**
- Verify `plan` is non-empty before calling `apply_dedup_plan` — otherwise the apply is a no-op and silently succeeds.
- Do not assume "all clusters present in the file are echoed back"; incomplete clusters are dropped.

## Dependencies

- `re` from stdlib (function-local import; module-level `import re` already exists at the top of `reasons/api.py`).

No internal dependencies — this makes it easy to unit test in isolation.

## Assumptions Not Enforced by the Type System

1. **Format conformance** — nothing checks that the input came from `write_dedup_plan`; the parser relies on exact prefixes `/^## Cluster/` and `- [KEEP|RETRACT] \`<id>\``.
2. **Column-0 anchoring** — an indented `- [KEEP] ...` line is silently ignored due to `re.match`.
3. **Backtick delimiters are mandatory** — a plan file without backticks around IDs parses to nothing.
4. **IDs are whitespace-free** — `\S+?` means `"node id with spaces"` fails silently.
5. **Singleton KEEP per cluster** — multiple KEEPs are legal at the regex level; the parser chooses last-wins with no warning.
6. **`keep` ∉ `retract`** — nothing prevents a cluster where the KEEP id also appears in RETRACT; `apply_dedup_plan` would then retract the node it thought it was keeping.
7. **Keys `"keep"` / `"retract"` are literals other consumers depend on** — `apply_dedup_plan` indexes them directly; no schema is enforced anywhere.

## Topics to Explore

- [function] `reasons/api.py:write_dedup_plan` — The companion writer that produces the format this parser expects; examine together for round-trip correctness.
- [function] `reasons/api.py:apply_dedup_plan` — The consumer; shows how `keep`/`retract` ids are validated against the live network and how `_rewrite_dependents` prevents dependents from going OUT.
- [function] `reasons/api.py:deduplicate` — Produces the `clusters` list that feeds `write_dedup_plan`; look at the `kept` selection heuristic (max dependents).
- [function] `reasons/api.py:parse_contradiction_plan` — Sibling parser with a nearly identical state-machine shape; useful for spotting the shared pattern and its shared limitations.
- [file] `tests/test_api.py` — Where round-trip behavior (`write_dedup_plan` → `parse_dedup_plan` → `apply_dedup_plan`) is most likely covered.

## Beliefs

- `parse-dedup-plan-produces-clusters` — Returns `list[dict]` where each dict has keys `"keep"` (str) and `"retract"` (`list[str]`), matching the shape `apply_dedup_plan` expects.
- `parse-dedup-plan-requires-write-dedup-plan-format` — Assumes input markdown with `## Cluster …` headers and `- [KEEP|RETRACT] \`<id>\`` lines; any other format silently yields fewer clusters.
- `parse-dedup-plan-omits-incomplete-clusters` — A cluster that lacks a KEEP or has zero RETRACT lines is dropped from the returned list without any error or warning.
- `parse-dedup-plan-last-keep-wins` — If a cluster contains multiple KEEP lines, only the last one encountered is stored in `current_keep`.
- `parse-dedup-plan-is-pure` — The function has no side effects: it does not read files, mutate its argument, or touch the database.
