---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Audit every writer (`storage.py`, `network.py`, `export_markdown.py`, `propose_update.py`, `review*.py`) to confirm its default output path matches a rule here, so generated data cannot leak.

## Audit: default output paths of the writers

### TL;DR

The premise of the audit ("confirm its default output path matches a rule here") is **partially unanswerable from the observations**. `CLAUDE.md` (lines 1–98) never states an explicit rule about *where* generated data must be written. The only hints are `uv run reasons init # create reasons.db` (line 68) and "SQLite (not markdown) for ACID transactions" (line 91) — neither is a leakage rule about output paths.

What the code *does* tell us is more useful: **almost none of these modules write to disk at all.** Only `storage.py` opens a file, and it does so with a **caller-supplied, required path**. The rest return strings/lists and push progress to `stderr`.

Below is the per-file finding.

---

### `reasons/storage.py` — the only real disk writer

- `Storage.__init__(self, db_path: str | Path, project_name: str = "")` (around line 137). `db_path` is **required** — there is no default argument. `self.db_path = Path(db_path)` and `sqlite3.connect(str(self.db_path))` is the sole filesystem contact point.
- Side effects all funnel through that path: `_init_schema()` executes `SCHEMA` / `PROPOSALS_SCHEMA`, `save()` rewrites `nodes`, `justifications`, `nodes_fts`, `node_tags`, `node_sources`, `nogoods`, `repos`, `propagation_log`, `network_meta`.
- Default metadata is derived from the path itself (`self._project_name or self.db_path.stem`), so there's no hidden fallback location.
- **Conclusion:** `storage.py` cannot leak because it never *chooses* a path — the path is injected. The leakage risk lives entirely in the caller/CLI, which is not in the observations.

### `reasons/network.py` — no I/O

- The entire `Network` class (lines ~13 onward) mutates `self.nodes`, `self.nogoods`, `self.repos`, `self.log`, `self.meta`. Methods like `add_node` (line ~70), `retract` (line ~140), `supersede` (line ~330) only touch in-memory structures.
- `self._log(...)` appends dicts to an in-memory list — no `open()`, no `Path.write_text`.
- **Conclusion:** `network.py` cannot leak to disk; persistence is entirely the responsibility of `Storage.save()`.

### `reasons/export_markdown.py` — produces a string, does not write

- `export_markdown(network: Network, repos: dict[str, str] | None = None) -> str` returns a joined string (`return "\n".join(lines)` at the end, line ~129).
- All "output" is assembled in the `lines` list — YAML frontmatter, `## Claims`, `## Nogoods`, per-node sections.
- **Conclusion:** no default path exists; the caller decides whether and where to write. Leakage risk sits with whoever consumes the return value.

### `reasons/propose_update.py` — returns data, logs to stderr

- `propose_updates(...)` (line ~223) returns `list[dict]` of proposals; nothing is written.
- `format_proposal_markdown(...)` and `format_proposals_file(...)` return strings — markdown rendering only, no `open()`/`write_text()`.
- The only output side-effects are `print(..., file=sys.stderr)` progress messages (batch counters, warnings) at lines ~245, ~253.
- `PROPOSE_UPDATE_BATCH_SIZE = 10` is a batching knob, not a path.
- **Conclusion:** no default output path. The proposal files produced by `format_proposals_file` are the caller's responsibility.

### `reasons/review.py` — returns data, logs to stderr

- `review_beliefs(...)` (line ~180) returns `list[dict]`; no file writes.
- `classify_defeat_reason(...)` uses `invoke_model` and returns a string.
- `print(..., file=sys.stderr)` at lines ~215, ~240 is the only output.
- **Conclusion:** no default path.

### `reasons/review_justifications.py` — returns data, logs to stderr

- `review_justifications(...)` (line ~120) returns `list[dict]`.
- Progress goes through `print(..., file=sys.stderr)` at ~171, ~178, plus the `_process_batch` helper.
- Parallel path (`parallel > 0`) uses a `ThreadPoolExecutor` but only to *compute* — still no disk writes.
- **Conclusion:** no default path.

### `reasons/review_premises.py` — returns data, reads sources from caller

- `review_premises(...)` (line ~115) accepts `source_contents: dict[str, str]` — the caller is responsible for loading source documents, so that path is external.
- Progress `print(..., file=sys.stderr)` only.
- **Conclusion:** no default write path; reads `source_contents` passed in, doesn't touch the filesystem itself.

---

### What's missing

To actually "confirm the default output path matches the rule," you need the code where a **path is chosen**:

1. **The rule text itself** — `CLAUDE.md` (lines 1–98) does not contain a leakage rule about output paths. It only implies `reasons.db` in the working directory (line 68). Confirm what rule is actually being referenced.
2. **`reasons/cli.py`** — not in the observations. This is almost certainly where `Storage(db_path=...)` is instantiated with a default (e.g. `reasons.db` in cwd, or `--db` flag). Any leakage would originate here, not in the modules audited.
3. **The consumer of `export_markdown(...)` and `format_proposals_file(...)`** — the default target file (e.g. `beliefs.md`, `proposals.md`) is chosen by the CLI, not these modules.
4. **`reasons/import_beliefs.py` / `check_stale.py` / `merkle.py`** — not audited; `check_stale.hash_sources` in particular likely writes back to `source_hash` columns via `Storage`.

So the honest audit result is: **the audited writers are inert with respect to file paths — they return in-memory artifacts** (`storage.py` excepted, and its path is required). The "default output path" rule, if it exists, is enforced or violated in `cli.py`, which is not shown.

## Topics to Explore

- [file] `reasons/cli.py` — This is where `Storage(db_path=...)` and the markdown/proposal file destinations are actually chosen; the leakage audit must be completed there.
- [function] `reasons/storage.py:Storage.__init__` — The only function in the audited set that opens a filesystem handle (`sqlite3.connect(self.db_path)`).
- [function] `reasons/export_markdown.py:export_markdown` — Returns a string; verify who in the CLI decides its destination filename.
- [file] `reasons/check_stale.py` — Not audited, but `hash_sources` writes `source_hash` back into the DB through `Storage.save()`; it participates in the persistence path.
- [general] `output-path-leakage-rule` — Clarify whether the rule is "everything lands in `reasons.db`", "no writes outside `.reasons/`", or something else — the observations don't state it.

## Beliefs

- `storage-path-is-required-not-defaulted` — `Storage.__init__` takes `db_path` as a required positional argument; there is no baked-in default location in `storage.py`.
- `network-is-in-memory-only` — `network.py` performs no filesystem I/O; its only persistence-adjacent side effect is appending to the in-memory `self.log` list.
- `export-markdown-returns-string` — `export_markdown` returns a joined markdown string and never calls `open()`/`write_text()`; the caller owns the destination path.
- `review-and-propose-modules-produce-in-memory-results` — `propose_update.py`, `review.py`, `review_justifications.py`, and `review_premises.py` return `list[dict]`; their only output side-effect is `print(..., file=sys.stderr)` progress logging.
- `cli-layer-owns-default-output-path` — Any default output path (for `reasons.db`, `beliefs.md`, proposal files) must be decided by the CLI wiring, which is absent from the observations.
