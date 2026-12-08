---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: parse_repos in reasons/import_beliefs.py

## Purpose

`parse_repos` extracts the `## Repos` section from a `beliefs.md` document and converts its bullet-list entries into a mapping from repository name to repository path.

It exists so `import_into_network` can import repository metadata alongside beliefs:

```python
repos = parse_repos(beliefs_text)
network.repos.update(repos)
```

The parser is intentionally simple and line-oriented. It does not validate that paths exist, that names are unique, or that the markdown is otherwise well-formed.

## Contract

### Preconditions

- `text` is expected to be a string containing markdown content.
- The caller is expected to pass body text, not YAML frontmatter. In practice, `import_into_network` calls `strip_frontmatter` before calling `parse_repos`.
- The `## Repos` section, if present, is expected to use:
  - an H2 heading whose stripped content is exactly `## Repos`
  - top-level bullet entries of the form `- repo-name: path`
- Entries are expected to be after the `## Repos` heading and before the next unindented H2 heading.

### Postconditions

- Returns a new `dict[str, str]`.
- Keys and values are stripped of leading/trailing whitespace.
- Only lines that satisfy all of the following are included:
  - the parser has already seen `## Repos`
  - the section has not yet ended
  - the line starts exactly with `"- "`
  - the remaining text contains at least one `":"`
- Malformed entries are silently ignored.
- Duplicate repo names in the section are accepted; later entries overwrite earlier ones.
- Missing sections, missing entries, or malformed entries produce an empty or partial dictionary rather than an error.

### Not Enforced by Types or Validation

The type signature `dict[str, str]` does not enforce several assumptions:

- Repo names may be empty, e.g. `- : path`.
- Paths may be empty, e.g. `- repo:`.
- Paths are not checked for existence.
- Repo names are not checked for duplicate conflicts beyond “last one wins.”
- Header matching is case-sensitive: `## Repos` matches, `## repos` does not.
- Bullet matching requires the literal prefix `"- "` at column 0.
- Indented bullets are ignored.
- Section termination requires a following line starting exactly with `"## "`, i.e. no leading whitespace.
- If multiple `## Repos` headings appear, the parser does not reset or terminate on the second one; it stays in the same logical parsing mode.

## Parameters

### `text: str`

The markdown text to scan.

Expected values:

- A string containing markdown.
- Usually the body of `beliefs.md` after frontmatter stripping.

Edge cases:

- Empty string → returns `{}`.
- No `## Repos` heading → returns `{}`.
- `## Repos` present but no valid `- name: path` bullets → returns `{}`.
- CRLF line endings generally work because `.strip()` removes `\r` from parsed keys/values and heading matching uses `.strip()`.
- Bullets with leading indentation, e.g. `"  - name: path"`, are ignored.
- Asterisk bullets, e.g. `"* name: path"`, are ignored.
- Entries without a colon, e.g. `"- name path"`, are ignored.
- Entries with additional colons keep everything after the first colon in the value.

## Return Value

Returns `dict[str, str]` mapping repo name to path.

Examples implied by the parser:

```markdown
## Repos

- api: services/api
- web: apps/web
```

Produces:

```python
{
    "api": "services/api",
    "web": "apps/web",
}
```

Return behavior:

- If the `## Repos` heading is missing, returns `{}`.
- If the heading exists but no valid entries are found, returns `{}`.
- If a line has no colon, that line is skipped.
- If duplicate names appear, only the last parsed value remains.
- The caller must handle the empty/partial result if malformed markdown is supplied.

## Algorithm

1. Initialize `repos = {}`.
2. Initialize `in_repos = False`.
3. Split `text` on `"\n"` and iterate over lines.
4. For each line:
   - If `line.strip() == "## Repos"`, set `in_repos = True` and continue.
     - This allows leading/trailing whitespace around the heading line.
   - If currently inside the repos section and the line starts with the exact prefix `"## "`, stop parsing.
     - This is intended to detect the next H2 heading.
     - Because it checks `line.startswith("## ")` rather than `line.strip().startswith("## ")`, an indented H2 does not terminate parsing.
   - If currently inside the repos section and the line starts with `"- "`:
     - Remove the first two characters with `line[2:]`.
     - Split the remaining text at the first colon only using `split(":", 1)`.
     - If that split produced exactly two parts:
       - strip whitespace from the left side and use it as the repo name
       - strip whitespace from the right side and use it as the repo path
       - assign `repos[name] = path`
   - All other lines are ignored.
5. Return `repos`.

## Side Effects

None inside the function.

- It does not mutate `text`.
- It does not perform I/O.
- It does not raise domain-specific errors.
- It returns a fresh dictionary.

The side effect happens in the caller: `import_into_network` merges the result into `network.repos` with `network.repos.update(repos)`. That update can overwrite existing repository mappings in the network.

## Error Handling

There is no explicit error handling.

- Malformed markdown is silently ignored.
- Missing `## Repos` is not an error.
- Missing colon is not an error.
- Empty keys and empty values are accepted.
- If `text` is not actually a string, the function will fail naturally, e.g. `text.split("\n")` might raise `AttributeError`.
- There is no mechanism to report that a `## Repos` section was malformed or partially parsed.

Caller obligations:

- Do not rely on this function to validate repository metadata.
- Do not rely on it to detect typos such as `## repos`, `### Repos`, indented bullets, or missing colons.
- Treat an empty result as “no valid repos parsed,” not necessarily “no repos section present.”

## Usage Patterns

Typical usage inside `import_into_network`:

```python
beliefs_text, frontmatter = strip_frontmatter(beliefs_text)
repos = parse_repos(beliefs_text)
network.repos.update(repos)
```

Recommended markdown shape:

```markdown
## Repos

- api: services/api
- web: apps/web
```

Caller expectations:

- Strip frontmatter first.
- Use top-level `- ` bullets.
- Put the repos section before the next unindented `## ` heading.
- Use the first colon as the separator between repo name and path.
- Do not expect validation or diagnostics for malformed entries.

## Dependencies

- No internal project imports.
- No external libraries.
- Relies only on Python built-ins: `str.split`, `str.strip`, `str.startswith`, `dict`.
- Interacts with `Network.repos` indirectly through the caller.

## Topics to Explore

- [file] `tests/test_import_beliefs.py` — Shows expected behavior and edge cases for importing beliefs, including repository parsing.
- [function] `reasons/import_beliefs.py:import_into_network` — Calls `parse_repos` and merges results into `network.repos`.
- [function] `reasons/import_beliefs.py:strip_frontmatter` — Runs before `parse_repos` in the import flow and affects what text is parsed.
- [function] `reasons/import_beliefs.py:parse_beliefs` — Uses a similar section and line-oriented parsing style for claim metadata.
- [general] `beliefs-markdown-format` — The implicit markdown contract around `## Repos`, top-level bullets, and `name: path` entries.

## Beliefs

- `parse-repos-is-heading-case-sensitive` — The parser recognizes `## Repos` case-sensitively and does not treat `## repos` or `### Repos` as the section heading.
- `parse-repos-splits-on-first-colon` — Each repos bullet is split with `split(":", 1)`, so additional colons remain part of the path value.
- `parse-repos-overwrites-duplicate-names` — If the same repo name appears more than once in the parsed section, the later entry overwrites the earlier one.
- `parse-repos-terminates-on-unindented-h2` — The repos section ends when a subsequent line starts exactly with `"## "`, not when an indented H2-like line appears.
- `parse-repos-silently-ignores-malformed-entries` — Bullets without a colon, indented bullets, and missing sections produce no exception and no explicit diagnostic.
