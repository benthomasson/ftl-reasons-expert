---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: How GitHub/Licensee compares `LICENSE` text against known templates and why unmodified templates matter.

## How GitHub/Licensee compares `LICENSE` text against known templates

The observations do **not** include Licensee’s implementation. This repository has **zero** matches for `Licensee|licensee`, and the `template` matches are prompt-related, e.g. `reasons/derive.py:539` uses `prompt_template or DERIVE_PROMPT`, and `tests/test_derive.py:1073` tests a custom prompt template. The text-comparison helpers found are also unrelated to license detection: `reasons/derive.py:599` computes Jaccard similarity for belief IDs, and `reasons/import_agent.py:95` normalizes imported markdown claims.

So the actual comparison happens outside this repository, in GitHub’s Licensee service/gem. The observations do let us confirm that this repo ships a standard MIT license: `LICENSE:1` is `MIT License`, `LICENSE:8` contains the standard MIT grant language, and the file is a 22-line MIT template with a project-specific copyright line. `pyproject.toml:10` also declares `license = "MIT"`.

In general, Licensee works like this:

1. **Find the license file** — typically `LICENSE`, `LICENSE.md`, `COPYING`, etc. Here that is `LICENSE`.
2. **Normalize the text** — line endings, whitespace, encoding, and formatting differences are reduced so cosmetic variation does not prevent matching.
3. **Compare against known templates** — Licensee ships with canonical license templates such as MIT, Apache-2.0, BSD-3-Clause, etc.
4. **Use multiple matchers**:
   - **Exact match** after normalization.
   - **Copyright-aware match** — replaces or ignores the copyright notice so lines like `Copyright (c) 2026 Ben Thomasson` do not prevent an MIT match.
   - **Similarity/fuzzy match** — computes how close the submitted text is to each known template and accepts a high-confidence match.
5. **Choose the best match** — GitHub then reports the SPDX-style license, e.g. `MIT`.

### Why unmodified templates matter

Unmodified templates matter because automated license detection depends on matching canonical text. For MIT, the copyright line is expected to vary; the rest of the template should remain standard. If the substantive body of `LICENSE` is edited, Licensee may:

- fail to recognize it as MIT,
- classify it as “Other” or unknown,
- reduce confidence below its matching threshold,
- disagree with declared metadata such as `pyproject.toml:10`’s `license = "MIT"`,
- confuse dependency scanners, SBOM tools, or compliance workflows.

In this repo, the license metadata and file currently agree: `pyproject.toml:10` declares MIT, and `LICENSE:1` begins with `MIT License`. The `license` fields in `reasons/export_card.py:33` and `reasons/api.py:2416` are domain-model defaults for exported cards, not Licensee comparison logic. There is also no license-checking workflow in `.github/workflows`; the only listed workflow is `tests.yml`.

## Topics to Explore

- [file] `LICENSE` — Compare the repo’s MIT text against the canonical choosealicense MIT template; only the copyright line should differ.
- [file] `pyproject.toml` — Verify that the declared `license = "MIT"` metadata stays consistent with the actual `LICENSE` file.
- [general] `licensee-matching` — Explore GitHub Licensee’s exact, copyright-aware, and similarity matchers and their confidence thresholds.
- [general] `choosealicense-templates` — Understand the canonical license template corpus Licensee compares against and which fields are allowed to vary.
- [file] `.github/workflows/tests.yml` — Check whether CI has any license validation step; observations show only a tests workflow.

## Beliefs

- `licensee-not-implemented-here` — The repository contains zero matches for `Licensee|licensee`, so license-template comparison is not implemented in this codebase.
- `license-file-is-mit-template` — `LICENSE` is a standard MIT template whose only project-specific variation is the copyright line.
- `pyproject-declares-mit` — `pyproject.toml:10` declares `license = "MIT"`, matching the `MIT License` heading at `LICENSE:1`.
- `template-mentions-are-prompt-templates` — The `template` matches in this repo refer to prompt templates, e.g. `reasons/derive.py:539`, not license templates.
- `no-license-workflow-present` — `.github/workflows` contains only `tests.yml`, so no GitHub Actions license-detection or license-consistency workflow is present.
