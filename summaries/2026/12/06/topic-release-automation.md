---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: No `publish|release|twine|upload|build` workflow exists; a full release pipeline is a prerequisite for "before publishing" enforcement.

## Explanation

**The claim breaks into two parts**: (1) there is no automated publish/release/upload/build workflow in this repo, and (2) therefore any instruction that wants to enforce behavior "before publishing" has nothing to hook into yet — the publishing step itself doesn't exist.

### Part 1 — No release workflow exists

The `.github/workflows` directory contains exactly one entry:

```
.github/workflows/tests.yml
```

A keyword sweep of that directory for `publish|release|twine|upload|build` returned **zero matches** (`search_workflow_release_keywords.total_count == 0`). Contrast that with the packaging side, where the project *is* explicitly designed to ship: `pyproject.toml` declares:

- `[build-system]` with `build-backend = "setuptools.build_meta"` (line ~3)
- `[project] name = "ftl-reasons"`, `version = "0.59.0"`, `license = "MIT"`
- `[project.scripts]` exposing the `reasons` and `reasons-mcp` entry points

So the artifacts of a distributable package are present, but the CI machinery to build, tag, and upload them is not. There is no `twine upload`, no `python -m build`, no `softprops/action-gh-release`, and no release-triggered job — just a single test workflow.

### Part 2 — "Before publishing" is currently a dead phrase

The only occurrence of the literal string "before publishing" in the tree is:

```
.git/hooks/pre-rebase.sample:118
"clean up before publishing, and things that have not been"
```

Two important details make this a **false positive**:

1. It lives under `.git/hooks/` with a `.sample` suffix. Git ships these files in every repository untouched and does not execute them until they are renamed (e.g., `pre-rebase` without `.sample`) and made executable.
2. The text is part of the sample hook's *comment block*, not enforcement logic.

The broader search for `publish|release|twine|upload|build|enforce` turned up only:
- `SKILL.md:14` — the word "build" appearing in prose ("Conclusions build on premises …")
- `CODE_OF_CONDUCT.md:122` — "enforcement ladder" referring to community conduct, unrelated to releases

So there is no CI check, no `SKILL.md` instruction, and no `CLAUDE.md` note that gates anything on the act of publishing.

### Part 3 — Why the claim's causal framing is correct

"Before publishing" is a *relative* constraint: it describes a check that must run at a boundary. To enforce it you need that boundary to exist as a real, observable event in an automated pipeline. Today:

- The only automated boundary in CI is `tests.yml` (test execution).
- `pyproject.toml` shows the project *can* be built, but nothing *does* build it.
- The phrase "before publishing" is only present as dead text in a Git sample file.

Therefore, adding "before publishing" enforcement (e.g., "run `pytest` and `check-integrity` before `twine upload`") is not currently possible as a pipeline change — it would first require **creating** a release pipeline. That is exactly the prerequisite relation the claim states.

### What the observations don't tell us (gaps)

- Whether publishing is done **manually** (e.g., a maintainer running `uv build && twine upload` locally). `CLAUDE.md` documents commands up to `uv run --extra test pytest tests/ -v` (line ~86 in body) but stops there — no release step is documented.
- Whether a `Makefile`, `justfile`, or `scripts/` directory contains release helpers. These weren't in the observed file list.
- Whether `SKILL.md` contains a longer paragraph further down describing a release procedure — only one matching line was surfaced.

Those are the checks to run before treating the "no pipeline" claim as *complete* rather than *true-so-far*.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The sole CI workflow; inspect how tests are invoked so a release job can be modeled on the same checkout/setup steps.
- [file] `pyproject.toml` — Packaging metadata that any release job would consume (`version`, `[project.scripts]`, `[build-system]`); the natural place to add build/publish configuration.
- [general] `release-pipeline-design` — What a minimal Twine/PyPI workflow needs: tag trigger, `python -m build`, `twine check`, `twine upload`, and attestation steps.
- [file] `.claude/skills/reasons/SKILL.md` — The agent-facing skill doc; if "before publishing" enforcement is meant to be an agent instruction rather than a CI gate, this is where it belongs.
- [general] `git-hooks-vs-ci` — Understanding that `.git/hooks/*.sample` files are inert and local-only clarifies why the phrase search there is a false positive and why CI is the right enforcement layer.

## Beliefs

- `release-workflow-absent` — `.github/workflows` contains exactly one file (`tests.yml`), and a `publish|release|twine|upload|build` search of that directory returns zero matches.
- `before-publishing-phrase-is-inactive` — The only occurrence of "before publishing" is at `.git/hooks/pre-rebase.sample:118`, an unexecuted Git sample hook, so the phrase has no runtime effect.
- `packaging-metadata-present` — `pyproject.toml` declares a setuptools backend and package `ftl-reasons` version `0.59.0`, meaning the project is packaged but not automatically released.
- `release-enforcement-requires-release-workflow` — Enforcing any "before publishing" gate requires an existing release workflow to attach the gate to; without one, the constraint has no execution surface.
- `cli-entrypoints-declared` — `pyproject.toml [project.scripts]` defines `reasons` and `reasons-mcp`, confirming PyPI-style distribution is intended even though no upload job exists.
