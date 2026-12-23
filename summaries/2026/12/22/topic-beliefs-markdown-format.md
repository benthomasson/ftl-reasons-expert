---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: The implicit markdown contract around `## Repos`, top-level bullets, and `name: path` entries.

# The implicit `## Repos` contract

## The short version

A `beliefs.md` file can carry a `## Repos` section that maps repo names to filesystem roots. That mapping is written by the exporter, parsed by the importer into `Network.repos`, and consumed by staleness checking to turn node `source` strings (which look like `repo-name/path/to/file.md`) into real paths for hashing. The contract is *implicit* because nothing documents it: the docs grep for `## Repos` returns **zero matches** — CLAUDE.md describes ~25 CLI commands including `check-stale` and `import-beliefs` but never mentions the section. The format exists only as behavior shared between one writer, one reader, and two tests.

## The three parties

| Role | Location | Evidence |
|---|---|---|
| Writer | `reasons/export_markdown.py:38` | `lines.append("## Repos")` |
| Reader | `reasons/import_beliefs.py:49–56` | docstring `"Parse the ## Repos section from a beliefs.md file."`; the check `if line.strip() == "## Repos":` |
| Pinned by tests | `tests/test_import_beliefs.py:14`, `tests/test_roundtrip.py:264` | fixture includes the heading; `assert "## Repos" in md` |

## Syntax: what's pinned vs. what's inferred

**The heading match is exact and case-sensitive.** `import_beliefs.py:56` compares the stripped line against the literal string `"## Repos"`. Variants like `## repos`, `##Repos`, or `## Repos:` do not flip the parser into repo-section mode. Based on the visible `if` structure, a hand-edited file with the wrong heading doesn't error — the section is simply never recognized, and repo resolution silently falls back to defaults.

**Entry format is positional, not patterned.** The grep for the literal `name: path` returns zero matches across the codebase — meaning the format is enforced by split logic, not by any literal pattern or schema. The section-scoped semantics are the key idea: beliefs.md reuses bullet syntax everywhere, and the heading check at line 56 is the state switch that gives identical `- ...` lines different meanings per section. Under other headings, top-level bullets are beliefs; under `## Repos`, they are repo entries.

**The roundtrip is the real spec.** Export emits the heading, import reads it, and `test_roundtrip.py:264` asserts it survives a full import→export cycle. Note that the *visible* assertion pins only the heading string — whether any test pins the entry-level format is not shown.

## Semantics: the name is a join key, not a label

The parsed entries land in `network.repos` (inferred wiring — `check_stale` reads it, import parses the section, but the assignment itself wasn't captured). In `check_stale()`:

```python
if repos is None and network.repos:
    repos = {k: Path(v) for k, v in network.repos.items()}
```

Values are stored as strings — consistent with markdown-text provenance — and converted to `Path` at use time. An explicit `repos` argument takes precedence over `network.repos`.

`resolve_source_path()` is the only observed consumer, and it defines what a "name" is *for*, via a four-branch priority chain:

1. **Agent branch** — if node metadata carries `agent` and that agent is a repos key, try `repos[agent] / source`: the **whole** source is treated as relative to the agent's repo root.
2. **db_dir** — sources living next to `reasons.db`.
3. **Repos branch** — `source.split("/", 1)`; the first component is looked up in repos.
4. **Convention fallback** — `~/git/<first-component>/<rest>`.

Two consequences worth internalizing:

- **Dead entries are silent.** A `name: path` entry whose name matches neither a source's first path component nor an agent name does nothing — resolution falls back to `~/git` with no warning.
- **The agent branch is asymmetric.** Agent-imported sources are repo-*relative* (no prefix); local sources are repo-*prefixed*. The same section serves two different source shapes depending on node metadata. Also note: sources without a `/` never consult the repos mapping at all — they're tried as literal paths.

## The agent-import gap

`reasons/import_agent.py:_normalize_markdown` calls `parse_beliefs(...)` and emits claims shaped `{id, text, is_out, source, source_hash, date, metadata, raw_justifications}` — **no repos field**. Whatever `parse_beliefs` does with the `## Repos` section, agent-import normalization drops it. Yet `resolve_source_path`'s agent branch *requires* `repos[agent]` to exist. Either the unseen back half of `import_agent.py` (only 250 of 600 lines were captured) registers the agent's repo, or the importing network must declare it in its own `## Repos` section. The observations can't tell us which.

## A caveat on the observations themselves

Two greps returned zero and should be treated cautiously. The `name: path` → 0 result is plausible (no literal string in code). But `[Rr]epos` → 0 is **provably inconsistent** with the other observations — `network.repos` appears verbatim in the `check_stale.py` excerpt, and `## Repos` has five code matches. Those searches were evidently scoped more narrowly than their names suggest (or failed). Don't conclude anything from the empty results beyond the literal-string point.

## What's missing

To know the contract fully, you'd need: the parser body below `import_beliefs.py:56` (bullet detection, colon splitting, `~` expansion, malformed-line handling, section termination), the serializer around `export_markdown.py:38`, the fixture entries below `test_import_beliefs.py:14`, the `Network.repos` definition/persistence in `network.py`/`storage.py`, and `import_agent.py` lines 250–600.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — The loop body below line 56 is the unseen heart of the contract: how top-level bullets are detected, how `name: path` is split (first colon vs. last, `~` expansion), and how malformed lines are handled.
- [file] `reasons/export_markdown.py` — The writer half of the roundtrip; the lines following line 38 show the exact serialization (bullet style, path form) and whether paths roundtrip losslessly.
- [function] `reasons/check_stale.py:resolve_source_path` — The only observed consumer of the mapping; read it to internalize the four-branch priority chain and what makes a `name` key live versus dead weight.
- [file] `tests/test_roundtrip.py` — Check whether any assertion beyond line 264 pins entry-level format, i.e., whether format drift in the serializer would actually be caught.
- [general] `agent-repo-registration` — How an agent name becomes a key in `network.repos`, given that `_normalize_markdown` drops the `## Repos` section; the agent branch of source resolution depends on it.

## Beliefs

- `repos-heading-match-is-exact` — The import parser at `reasons/import_beliefs.py:56` recognizes the section only when `line.strip() == "## Repos"`, so case or spacing variants such as `## repos` are not treated as the section heading.
- `repos-format-is-undocumented` — No documentation file (including CLAUDE.md) mentions `## Repos`; the format is enforced only by the export/import code pair and tests.
- `repos-name-matches-source-first-component` — `resolve_source_path()` splits a node's `source` on its first `/` and uses the leading component as a key into the repos mapping; when absent, it falls back to `~/git/<component>/...`.
- `agent-source-resolves-against-repo-root` — For nodes with agent metadata whose agent name is a repos key, `resolve_source_path()` joins the entire source string to the repo root (`repos[agent] / source`), unlike the generic branch which strips the first component.
- `agent-import-normalization-drops-repos` — `_normalize_markdown()` in `reasons/import_agent.py` produces claim dicts containing no repos field, so an imported agent's `## Repos` section does not propagate through the normalization path.
