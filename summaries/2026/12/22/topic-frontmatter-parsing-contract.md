---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Decide and document expected behavior for unclosed frontmatter, BOM, CRLF, and duplicate keys

# Deciding Expected Behavior: Unclosed Frontmatter, BOM, CRLF, and Duplicate Keys

## The headline: this is a design decision, not a documentation task

None of these four behaviors exists in the codebase today. All four targeted searches came back empty:

| Search | Pattern | Matches |
|---|---|---|
| Frontmatter in code | `frontmatter\|front_matter\|front-matter` | 0 |
| Frontmatter in docs | `frontmatter\|front matter` | 0 |
| BOM / encoding | `utf-8-sig\|ufeff\|BOM\|encoding=` | 0 |
| Newlines / YAML / duplicates | `splitlines\|CRLF\|yaml\|safe_load\|duplicate` | 0 |

**Scope caveat:** the fourth search clearly excluded `tests/` — `tests/test_import_agent.py` visibly contains `test_import_agent_skip_duplicates` (≈ line 131). So "zero matches" means "zero in `reasons/` and docs," not "zero anywhere in the repo." The absence claims are still valid for source code.

(Line numbers below are 1-based, counted from the observation dumps; treat ±1 as noise.)

## What the observations do establish

1. **The beliefs.md format has no frontmatter — as far as fixtures show.** `SAMPLE_BELIEFS` (tests/test_import_agent.py ≈ lines 11–29) starts directly with `## Beliefs`. Claims are `### id [STATUS] TYPE` headers followed by `- Key: value` metadata lines (`Source`, `Date`, `Depends on`, `Unless`, `Stale reason`). Nogoods (`SAMPLE_NOGOODS`, ≈ lines 32–36) use `### id: description` with `Discovered`/`Affects`. Multi-value metadata is comma-separated on a single line (`- Affects: alpha-fact, gamma-stale`). No `---` delimiters anywhere. This is inferred from fixtures — the real grammar lives in `reasons/import_beliefs.py` ("Parse beliefs.md into network" per CLAUDE.md ≈ line 30), which **was not read**. Only the `reasons_lib/` shims were read, and each is a 3-line docstring plus a star-import.

2. **No `encoding=` anywhere means platform-default I/O.** This includes the test fixtures: the `beliefs_file` fixture (≈ lines 46–52) calls `p.write_text(SAMPLE_BELIEFS)` with no encoding argument, so fixture bytes depend on the platform locale. Before deciding BOM behavior, every read/write should pin `encoding="utf-8"`; BOM handling is a layer on top of that, not a substitute for it.

3. **Duplicate handling exists at exactly one level: re-import.** `test_import_agent_skip_duplicates` (≈ line 131) shows a second `api.import_agent` call returns `claims_imported == 0`, `claims_skipped == 3`, `created_premise is False`. That's the house precedent: **lenient, idempotent, with counts in the result dict**. It says nothing about duplicates *within* one file.

4. **Misparse cost is unusually high in this system.** Parsed values feed hash- and reference-sensitive machinery: `check_stale.py` resolves `- Source:` paths against the filesystem, `merkle.py` hashes justifications, and `import_agent` remaps `Depends on: alpha-fact` → `test-agent:alpha-fact` (`test_import_agent_remaps_dependencies`, ≈ lines 84–95). A stray `\r` in a parsed value (`Source: alphabet.md\r`) or an ambiguous duplicate ID doesn't just misparse — it silently changes cascade results. Tests assert exact counts (`total_affected == 3`, `len(result["changed"]) == 4`), so a corrupted graph fails loudly downstream but confusingly.

5. **Inputs are heterogeneous by design.** The `import_agent` pipeline exists to ingest *other agents'* belief snapshots — you don't control the producer's OS or editor. BOM and CRLF are precisely what Windows-produced snapshots deliver.

## The decisions I'd make

Guiding principle, given (1)–(5): **normalize cosmetic variance (BOM, CRLF); fail fast on structural ambiguity (unclosed blocks, conflicting duplicate IDs).** A silent misparse corrupts a belief graph; a hard error costs the author one line fix.

| Case | Failure mode if unhandled | Recommended behavior |
|---|---|---|
| Unclosed frontmatter | Rest of file ambiguously frontmatter vs. content → silent misparse → wrong truth values | **Hard parse error** citing the opening `---` line number |
| BOM | `\ufeff` prefix defeats first-line matching (`\ufeff## Beliefs`) → section missed, 0 claims | **Strip on read** via `encoding="utf-8-sig"` (no-op when absent) |
| CRLF | `\r` contaminates the last token of every line (`OBSERVATION\r`, `alphabet.md\r`) → status mismatches, broken `Source:` paths → false staleness | **Normalize to LF on read; export writes LF** |
| Duplicate claim ID in one file | Two `### alpha-fact` entries overwrite/fork justifications; breaks `import_agent` remapping | **Hard parse error** — IDs are the graph's primary keys |
| Duplicate metadata key in one claim | e.g., two `- Date:` lines; silent last-wins hides authoring mistakes | **Last-wins with a warning count** (mirroring `claims_skipped`), or error — pick one and document it |

Two nuances worth flagging to the team:

- **Decision zero gates the rest: does beliefs.md have frontmatter at all?** Current evidence says no. If you're *not* adding it, document explicitly that `---` is not a delimiter — Jekyll/Hugo/Obsidian muscle memory guarantees users will write it anyway, and the unclosed-frontmatter case becomes moot. If you *are* adding it (e.g., agent metadata for `import_agent`), then "unclosed = error" is the rule.
- **The CRLF decision may be "verify, then document" rather than "implement."** Python text-mode `open()`/`Path.read_text()` with default `newline=None` already translates `\r\n` → `\n` via universal newlines. CRLF only bites if the parser reads bytes or passes `newline=""`. We can't tell which case we're in without the parser source — that's the single most important missing observation.

## Where to document

- **CLAUDE.md's Design Decisions section** (≈ lines 90–97) — one bullet per rule. Note that beliefs.md currently has *no written spec anywhere* (docs grep = 0); these four rules are the seed of one.
- **`tests/test_import_beliefs.py`** (exists per CLAUDE.md's inventory, not read) — one test per rule: BOM fixture, CRLF fixture, truncated frontmatter fixture, duplicate-ID fixture.
- **Round-trip contract with `reasons/export_markdown.py`:** whatever import tolerates, export must emit canonically (UTF-8, no BOM, LF) so `export-markdown` → `import-beliefs` is lossless by construction.

## What's missing from the observations

Honest assessment: the observations prove *absence of handling*, not *current de-facto behavior*. Missing:

- **`reasons/import_beliefs.py` source** — the actual reader/tokenizer. Determines whether universal newlines already neutralizes CRLF, how strictly headers are matched (`==` vs `startswith` vs `strip()`), and where errors would be raised.
- **`reasons/import_agent.py` source** — only its `reasons_lib/` shim was read.
- **`tests/test_import_beliefs.py`** — existing malformed-input coverage.
- **`reasons/export_markdown.py` and `reasons/cli.py`** — the write side of the round trip, and where parse errors would surface to users (exit codes, messages).

---

## Topics to Explore

- [file] `reasons/import_beliefs.py` — The actual beliefs.md parser where these four decisions must land; only the `reasons_lib/` shim was observed, so how files are opened and lines matched — which determines real BOM/CRLF sensitivity — is unknown.
- [file] `reasons/export_markdown.py` — Emits beliefs.md; its output encoding and newline choices define the round-trip contract that import's normalization rules must complement.
- [file] `tests/test_import_beliefs.py` — Listed in CLAUDE.md's test inventory but not read; reveals current malformed-input coverage and where the four new edge-case tests belong.
- [function] `tests/test_import_agent.py:test_import_agent_skip_duplicates` — The only existing duplicate-handling precedent: re-import returns `claims_skipped` counts, establishing the lenient-with-reporting house style that within-file duplicate-key rules should either follow or deliberately diverge from.
- [general] `beliefs-md-format-spec` — A written grammar for beliefs.md (section headers, claim headers, status/type tokens, metadata keys, comma-separated multi-values) that these edge-case rules plug into; today the format exists only implicitly in fixtures and export output.

## Beliefs

- `importer-lacks-bom-crlf-frontmatter-handling` — Pattern searches for frontmatter, BOM (`utf-8-sig`/`ufeff`), `splitlines`/CRLF/yaml, and duplicate handling returned zero matches in source and docs, so none of the four behaviors is implemented in the searched scope.
- `re-import-agent-is-idempotent-and-reports-skips` — A second `api.import_agent` call with the same agent and file returns `claims_imported == 0`, `claims_skipped == 3`, and `created_premise is False` (tests/test_import_agent.py ≈ line 131).
- `metadata-multivalue-is-comma-separated` — SAMPLE_NOGOODS encodes multiple values on a single line (`- Affects: alpha-fact, gamma-stale`, tests/test_import_agent.py ≈ line 35), so the format already has a multi-value syntax that a repeated key would shadow.
- `test-fixture-write-text-omits-encoding` — The `beliefs_file` fixture writes fixtures via `Path.write_text` with no `encoding=` argument (tests/test_import_agent.py ≈ line 49), making fixture bytes platform-locale-dependent.
- `reasons-lib-import-modules-are-shims` — `reasons_lib/import_agent.py` and `reasons_lib/import_beliefs.py` contain no logic; each is a 3-line docstring plus a star-import from the `reasons` package.
