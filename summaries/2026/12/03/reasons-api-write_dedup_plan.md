---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: write_dedup_plan in reasons/api.py

# `write_dedup_plan`

## Purpose

`write_dedup_plan` serializes deduplication clusters into a human-reviewable Markdown file. It is the “proposal” half of the dedup workflow:

1. `deduplicate()` detects clusters of likely duplicate beliefs.
2. `write_dedup_plan()` writes those clusters to a file.
3. A human edits the file, choosing which belief to keep in each cluster.
4. `parse_dedup_plan()` parses the edited file.
5. `apply_dedup_plan()` rewrites dependents and retracts the duplicates.

The function exists so destructive deduplication is not automatic by default. It only writes a file; it does not load or mutate the belief network.

## Contract

### Preconditions

- `clusters` is expected to be the `clusters` value returned by `deduplicate()`, with this shape:

  ```python
  {
      "size": int,
      "kept": str,              # optional to this function, but expected by the workflow
      "beliefs": [
          {
              "id": str,
              "text": str,
              "dependents": int,
          },
          ...
      ],
  }
  ```

  The function does not validate this shape. Missing keys raise `KeyError`.

- `output_path` is writable, and its parent directory already exists. The function does not create parent directories.

- If `output_path` already exists, it is overwritten/truncated immediately.

### Postconditions

On success:

- The file at `output_path` contains a Markdown dedup plan with:
  - A fixed header and instructions.
  - One `## Cluster N (size beliefs)` section per cluster.
  - One `- [KEEP]` or `- [RETRACT]` line per belief.
  - An indented text line under each belief.
- The file is closed.
- The function returns `str(Path(output_path))`.

### Dreid invariants / hidden assumptions

- It assumes each cluster has exactly one `kept` belief whose `id` matches a member of `cluster["beliefs"]`.
- It assumes each cluster has at least one non-kept belief to retract. If not, `parse_dedup_plan()` will not produce an actionable cluster entry for it because parsing only emits entries where both a KEEP and at least one RETRACT were found.
- It assumes belief text is “safe enough” not to contain newlines followed by plan-like Markdown such as `- [KEEP] \`other-id\``. The function does not escape text.
- It assumes belief IDs do not contain backticks or whitespace, because `parse_dedup_plan()` uses a regex that extracts IDs from inside backticks with `\S+?`.
- It assumes `cluster["size"]` is consistent with `len(cluster["beliefs"])`; it does not verify this.

## Parameters

### `clusters: list[dict]`

A list of cluster dictionaries produced by `deduplicate()` or a compatible caller.

Expected per-cluster keys:

- `"size"`: used directly in the cluster heading.
- `"beliefs"`: iterated to write each belief line.
- `"kept"`: read with `cluster.get("kept")`. If missing or `None`, every belief is written as `RETRACT`.

Expected per-belief keys:

- `"id"`: compared against `kept` to decide KEEP vs RETRACT.
- `"text"`: written raw on the following indented line.
- `"dependents"`: used only for a truthiness check. If truthy, writes `  (N dependents)`.

Edge cases:

- Empty `clusters`: writes only the header/instructions.
- Missing `"kept"`: all rows become `RETRACT`; the resulting cluster may not be actionable by `parse_dedup_plan`.
- Duplicate IDs: if multiple beliefs share the same ID as `kept`, multiple rows can be marked `KEEP`.
- `"dependents"` is not type-checked. A truthy non-integer value would be interpolated into the file.

### `output_path: str`

Path to write. Although typed as `str`, `Path(output_path)` accepts `os.PathLike` values too.

Behavior and edge cases:

- Opens with mode `"w"`, so an existing file is truncated before cluster iteration begins.
- Does not create missing parent directories.
- Does not expand `~` or environment variables.
- Does not convert to an absolute path.
- If `output_path` is a directory, `open()` raises `IsADirectoryError`.
- If the parent directory is missing, `open()` raises `FileNotFoundError`.
- Uses the platform default text encoding and newline behavior because `encoding=` and `newline=` are not specified.

## Return Value

Returns:

```python
str(path)
```

where `path = Path(output_path)`.

It does not return a status dict, bool, or file contents. On file I/O or data-shape errors, it raises instead of returning an error object. The caller must handle exceptions and must read/parse the generated file separately if needed.

## Algorithm

1. Convert `output_path` to a `Path`.
2. Open the path in write mode, truncating any existing content.
3. Write the fixed Markdown header:
   - `# Deduplication Plan`
   - Review instructions
   - The example command:
     ```text
       reasons deduplicate --accept proposed-dedup.md
     ```
   - A `---` separator.
4. Iterate over `clusters` with one-based indexing using `enumerate(clusters, 1)`.
5. For each cluster:
   - Write `## Cluster {i} ({cluster['size']} beliefs)`.
   - Read `kept = cluster.get("kept")`.
6. For each belief in `cluster["beliefs"]`:
   - Set `action = "KEEP"` if `b["id"] == kept`, otherwise `"RETRACT"`.
   - Build an optional dependency suffix:
     - `f"  ({b['dependents']} dependents)"` if `b["dependents"]` is truthy.
     - Otherwise `""`.
   - Write the action row:
     ```text
     - [{action}] `{b["id"]}`{deps}
     ```
   - Write the belief text on the next line with two leading spaces:
     ```text
       {b["text"]}
     ```
7. Write a blank line after each cluster.
8. Exit the `with open(...)` block, closing the file.
9. Return the path as a string.

## Side Effects

- Creates or truncates the file at `output_path`.
- Writes text to the local filesystem.
- Does not mutate the input `clusters` list or dicts.
- Does not open the SQLite database.
- Does not load or mutate the `Network`.
- Does not publish pubsub events.
- Does not create parent directories.
- Does not guarantee atomic writes. If an error occurs after the file is opened, a partially written plan file may remain.

## Error Handling

There is no `try/except` and no validation layer. Errors propagate to the caller.

Common exceptions:

- `FileNotFoundError`: parent directory does not exist, or path resolution fails.
- `PermissionError`: process cannot write the file.
- `IsADirectoryError`: `output_path` points at a directory.
- `OSError`: other filesystem-level failures.
- `KeyError`: missing required keys such as `"size"`, `"beliefs"`, belief `"id"`, `"text"`, or `"dependents"`.
- `TypeError`: `clusters` is not iterable, a cluster is not a mapping, `output_path` is not path-like, etc.
- `UnicodeEncodeError`: possible if default encoding cannot encode belief text, though typical Python environments default to UTF-8.

Notable failure behavior:

- The file is opened and the header is written before cluster iteration. So if `clusters` has an invalid cluster shape, the function may leave a header-only or partially written file.
- It does not validate that the output is actually parseable by `parse_dedup_plan()`. The docstring’s “parseable” claim holds only when the expected cluster shape and text-safety assumptions hold.
- Raw interpolation of text and IDs means plan-like content inside belief text can inject extra lines that `parse_dedup_plan()` later sees.

## Usage Patterns

Typical flow:

```python
dedup = deduplicate(threshold=0.5, db_path="reasons.db")
write_dedup_plan(dedup["clusters"], "proposed-dedup.md")

# Human edits proposed-dedup.md:
# - delete unwanted clusters
# - change KEEP/RETRACT markers

plan_text = Path("proposed-dedup.md").read_text()
plan = parse_dedup_plan(plan_text)
apply_dedup_plan(plan, db_path="reasons.db")
```

Caller obligations:

- Ensure the output directory exists and is writable.
- Pass clusters shaped correctly, usually from `deduplicate()`.
- If automatic parsing is used, ensure belief text/IDs are trusted or sanitize/escape them.
- If atomicity matters, write to a temporary path and rename afterward.
- Treat the generated file as a proposal, not an authoritative state change. No database mutation occurs until `apply_dedup_plan()` is called.

## Dependencies

- `pathlib.Path` from the standard library.
- Built-in `open()`.
- Implicitly depends on the cluster shape produced by `deduplicate()` in the same module.
- Implicitly depends on the Markdown parsing expectations of `parse_dedup_plan()` and the application logic of `apply_dedup_plan()`.

## Assumptions Not Enforced by the Type System

- `clusters` is not `None` and contains dictionaries with the expected keys.
- Every belief has string-like `id` and `text` values.
- `dependents` is an integer-like count.
- Each cluster has a valid `kept` ID that matches exactly one belief.
- Each cluster has at least one retractable belief.
- Belief text does not contain newlines that produce plan-like lines.
- Belief IDs do not contain backticks or whitespace.
- The output path’s parent directory exists.
- The caller does not require atomic writes or parent-directory creation.
- The caller does not require escaping of Markdown or plan syntax.

## Topics to Explore

- [function] `reasons/api.py:parse_dedup_plan` — Parses the exact Markdown emitted by this function and only emits clusters that contain both a KEEP and at least one RETRACT entry.
- [function] `reasons/api.py:apply_dedup_plan` — Applies a reviewed plan by rewriting dependents and retracting duplicate beliefs.
- [function] `reasons/api.py:deduplicate` — Produces the cluster dictionaries this function expects, including `kept`, `size`, and `dependents`.
- [file] `tests/test_api.py` — Shows expected round-trip and format behavior for the dedup plan APIs.
- [general] `dedup-plan-format-injection` — Investigates raw-text escaping and parse ambiguity when belief text contains plan-like Markdown.

## Beliefs

- `write-dedup-plan-overwrites-existing-file` — Opens `output_path` with mode `"w"`, truncating any existing file before cluster iteration begins.
- `write-dedup-plan-requires-deduplicate-cluster-shape` — Reads `cluster["size"]`, `cluster["beliefs"]`, and each belief’s `id`/`text`/`dependents`; missing keys raise `KeyError`.
- `write-dedup-plan-marks-kept-by-id-equality` — Only beliefs whose `id` equals `cluster.get("kept")` are written as `KEEP`; all others are written as `RETRACT`.
- `write-dedup-plan-does-not-escape-text-or-ids` — Belief text and IDs are interpolated raw, so newlines or backticks can alter what `parse_dedup_plan` sees.
- `write-dedup-plan-has-no-database-side-effects` — The function only writes the plan file and returns its path; it does not load or mutate the belief network.
