---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The parser hardcodes header and field formats, so the authoritative schema and section-boundary rules are worth verifying.

The parser is a hand-written line scanner in `reasons/import_beliefs.py`. It does not load a schema or grammar from `reasons/metadata.py`; instead it hardcodes regexes, exact line prefixes, and section markers. That means the `beliefs.md` / `nogoods.md` format is effectively defined by this parser and its tests, not by a shared schema definition.

## Hardcoded header formats

### Claim headers

`parse_beliefs` (`reasons/import_beliefs.py:67`) recognizes claim headers only with:

```python
re.match(r"^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)", line)
```

at `reasons/import_beliefs.py:74`.

This hardcodes:

- exactly `### ` as the header prefix,
- a non-space claim ID,
- a bracketed status restricted to `IN`, `OUT`, or `STALE`,
- optional whitespace before the free-form type text.

Any `###` line that does not match this exact shape is not treated as a claim header. The fallback `elif line.startswith("### "): pass` at `reasons/import_beliefs.py:123-124` does not close the current claim or start a new one; it simply ignores the line and keeps parsing the previous claim. Unknown statuses such as `[SUPERSEDED]` therefore cause the claim to be skipped entirely.

### Nogood headers

`parse_nogoods` (`reasons/import_beliefs.py:134`) uses:

```python
re.match(r"^### (nogood-\S+?):\s*(.*)", line)
```

at `reasons/import_beliefs.py:140`.

This requires IDs to start with `nogood-` and to be followed by a colon, then an optional label. A `###` header that does not match this shape is ignored, and like claim parsing, there is no section-boundary logic.

### Frontmatter and repos

`strip_frontmatter` (`reasons/import_beliefs.py:20`) expects a document that starts with `---` and finds the next line whose stripped value is exactly `---`. It parses only simple `key: value` pairs; nested YAML is not supported.

`parse_repos` (`reasons/import_beliefs.py:47`) is the only parser with explicit section-boundary logic:

- it starts only on a line whose stripped form is exactly `## Repos` (`reasons/import_beliefs.py:55`),
- it stops at the next line starting with `## ` (`reasons/import_beliefs.py:58`),
- it parses repo entries as `- name: path` by splitting on the first colon.

## Hardcoded field formats

Claim fields are recognized by exact string prefixes in `parse_beliefs`, e.g.:

- `- Source: ` (`reasons/import_beliefs.py:99`)
- `- Source URL: ` (`:101`)
- `- Source hash: ` (`:103`)
- `- Date: ` (`:105`)
- `- Depends on: ` (`:107`)
- `- Unless: ` (`:110`)
- `- Source type: ` (`:113`)
- `- stale reason: ` / `- superseded by: ` via lowercased prefix checks (`:115-118`)
- `- Accepted PR: ` (`:119`)

Most of these are case-sensitive and require the exact bullet/prefix form. `Depends on` and `Unless` are comma-split one-liners; there is no multiline list support. Claim body text is only the first non-empty line that does not match a metadata prefix and is not a `###` header (`reasons/import_beliefs.py:125-126`), so multi-line prose is not preserved.

Nogood fields are similarly limited to `Discovered`, `Resolution`, and `Affects` at `reasons/import_beliefs.py:156-162`. The tests include `- Discovered by:`, but the parser ignores it. Nogoods are imported only if at least two `Affects` nodes exist in the network (`reasons/import_beliefs.py:282-283`).

## Section-boundary risk

The important asymmetry is:

- `parse_repos` explicitly stops at the next `## ` heading.
- `parse_beliefs` and `parse_nogoods` do **not** stop at H2 sections. They scan the entire document and switch state only when they see the next matching `###` header.

That means a claim-like `### id [IN] TYPE` line anywhere in the document will be treated as a claim, regardless of whether it is under `## Claims`. Likewise, a `### nogood-...:` line anywhere will be treated as a nogood. This is fine for the current sample format, but it is a real boundary-rule assumption that should be verified against the canonical generator/docs.

## Authoritative schema question

`reasons/metadata.py` says it is the “single source of truth for field names and the generator string” for JSON export, markdown export, and SQLite/PostgreSQL storage (`reasons/metadata.py:1-4`). It defines `SCHEMA_VERSION = "1.0"` (`reasons/metadata.py:10`) and `build_meta` (`reasons/metadata.py:23`).

But `import_into_network` does not use `build_meta` or validate against `SCHEMA_VERSION`. It copies only three frontmatter keys into `network.meta`:

```python
for key in ("schema_version", "project_name", "created_at"):
```

at `reasons/import_beliefs.py:181-184`.

So there are at least two schemas in play:

1. the export/storage metadata schema in `reasons/metadata.py`,
2. the markdown import grammar hardcoded in `reasons/import_beliefs.py`.

There is no shared schema object that both consume. `reasons_lib/import_beliefs.py:1` is only a wildcard re-export of the same parser, not a second implementation, so the authoritative parser implementation is `reasons/import_beliefs.py`.

The tests in `tests/test_import_beliefs.py` confirm the expected sample header and field forms, but they do not cover section-boundary behavior, malformed headers, unknown statuses, duplicate IDs, multi-line body text, or schema-version mismatch.

> Observation caveat: the automated scans for parser entrypoints and `header|section|field|schema` markers returned zero matches, which contradicts the returned file contents. The conclusions above are based on reading `reasons/import_beliefs.py`, `reasons/metadata.py`, and `tests/test_import_beliefs.py` directly.

## Topics to Explore

- [function] `reasons/import_beliefs.py:parse_beliefs` — Verify the exact claim-header regex, field-prefix rules, one-line text capture, and absence of H2 section boundaries.
- [function] `reasons/import_beliefs.py:parse_nogoods` — Check the `nogood-...:` header grammar, ignored `Discovered by` field, and the “at least two valid affected nodes” import rule.
- [function] `reasons/import_beliefs.py:parse_repos` — Compare its explicit `## Repos` boundary behavior with the global scans used by claim and nogood parsing.
- [file] `reasons/metadata.py` — Confirm what `SCHEMA_VERSION` and `build_meta` actually govern and whether import should validate against them.
- [file] `tests/test_import_beliefs.py` — Identify which format assumptions are tested and which boundary/error cases are currently untested.

## Beliefs

- `claim-parser-requires-exact-status-header` — `parse_beliefs` only recognizes claim headers matching `^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)`; other `###` lines are ignored as claim headers.
- `belief-and-nogood-parsers-scan-whole-document` — `parse_beliefs` and `parse_nogoods` do not stop at `##` section boundaries; they switch only on the next matching `###` header.
- `repos-parser-stops-at-next-h2` — `parse_repos` starts at exact `## Repos` and stops at the next line beginning `## `.
- `import-copies-three-frontmatter-keys` — `import_into_network` copies only `schema_version`, `project_name`, and `created_at` from frontmatter into `network.meta`.
- `import-does-not-validate-schema-version` — The importer stores any frontmatter `schema_version` without comparing it to `reasons/metadata.py` `SCHEMA_VERSION` or `build_meta`.
