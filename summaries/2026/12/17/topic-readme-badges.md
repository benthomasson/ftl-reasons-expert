---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Whether to embed a live pepy badge in `README.md` (currently has none) or generate a periodic report in CI

# Live pepy badge vs. periodic CI report

## Recommendation

**Embed a live pepy badge in `README.md` first; skip the CI report unless you specifically need historical trend data.** The observations show a project with one CI workflow, no badge infrastructure at all, and zero code or docs referencing downloads. A markdown badge is a one-line, zero-maintenance change; a scheduled reporting workflow is new CI surface area that nothing else in the repo currently justifies.

## What the observations actually show

- `README.md` is 244 lines and contains **no badge markup anywhere** — the only search hits for `pepy|badge|downloads|PyPI|pypi` outside the README are `CHANGELOG.md` lines 110 and 115 (`Published to PyPI as ftl-reasons`, `PyPI packaging with readme and license`). So this would be the project's *first* badge, not an addition to an existing badge row.
- `pyproject.toml` sets `readme = "README.md"`, which means **whatever you put in the README also renders on the PyPI project page**. A live badge therefore pays off in two places (GitHub repo + PyPI listing), whereas a CI-generated report pays off in exactly one (the Actions tab/artifact).
- `.github/workflows/` contains **only `tests.yml`**, and the workflow search for `schedule:|cron:|pepy|badge|download|report|workflow_dispatch` returned **0 matches**. There is no existing scheduled-job pattern, no reporting convention, and no `workflow_dispatch` entry point to extend.
- `reasons/cli.py` and the rest of the codebase have **no pepy, badge, or download logic** (the code search returned empty). Nothing in the product depends on download counts, so neither option is a code change — both are pure meta/ops.

## Option A — live pepy badge in `README.md`

**Pros**
- One line of markdown near the top (e.g., after the summary sentence on line 2). No new files, no secrets, no CI minutes.
- Renders on both GitHub and PyPI because `pyproject.toml` points `readme` at `README.md`.
- Always current; pepy handles the aggregation.

**Cons**
- Depends on a third-party image host being reachable at render time; if pepy is down or renames its endpoint, you get a broken image.
- Shows only the current cumulative number — no trend, no per-release breakdown, no historical artifact.
- Adds an external image request to every GitHub/PyPI page view (minor privacy/perf consideration).
- It is the *only* badge, so it may look slightly orphaned; consider pairing with a PyPI version badge if you add one.

## Option B — periodic report in CI

**Pros**
- Can capture **trends over time** (week-over-week, per-version), which a static badge cannot.
- Output can be stored as a workflow artifact or committed to a `docs/` file, giving an auditable history.
- Fits naturally into `tests.yml`-style Actions if you later want other scheduled health checks (e.g., `check-stale` against upstream sources).

**Cons**
- Requires a **new workflow file** with a `schedule:` cron — a pattern that currently does not exist in `.github/workflows/` at all, so you're introducing a new maintenance contract.
- Requires a decision about where the report lives (artifact vs. commit vs. issue) and who reads it; otherwise it becomes silent CI noise.
- Consumes CI minutes forever for information that, for a library this size, is unlikely to change decisions.
- Does not surface on PyPI at all.

## Decision guidance

Choose the **live badge** if the goal is social proof / a quick signal on the README and PyPI page — which is the common case, and matches the fact that the README is the PyPI description.

Choose the **CI report** only if you have a concrete consumer for trend data (e.g., a release checklist, a dashboard, or an interest in correlating downloads with `CHANGELOG.md` entries around lines 110–115). Even then, the badge and the report are not mutually exclusive: add the badge now, and add a `workflow_dispatch`-triggered report later under `.github/workflows/` when a real need appears.

## What's missing from the observations

- The **contents of `.github/workflows/tests.yml`** — triggers, permissions, and whether it already has a `workflow_dispatch` or reusable-job structure that a report could reuse. The search only proves those keywords are absent, not what *is* present.
- Whether the GitHub repository is **public** (badges on a private repo are only visible to authenticated viewers, and PyPI rendering is unaffected either way).
- Whether `ftl-reasons` is actually **indexed by pepy** — being on PyPI (per `CHANGELOG.md`) is necessary but not sufficient; pepy may lag or omit low-volume packages.
- Any existing **release automation** (e.g., a publish workflow) that a report could hook into instead of a cron.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only existing workflow; inspect its triggers and permissions to judge whether a scheduled report belongs here or in a new file
- [file] `pyproject.toml` — Confirms `readme = "README.md"`, so any badge you add is also the PyPI project-page description; check for other packaging metadata worth surfacing as badges
- [general] `pepy-badge-endpoint` — Verify the exact pepy image URL/API shape and whether `ftl-reasons` is tracked before committing to it
- [general] `pypi-readme-image-rendering` — PyPI sanitizes and proxies images; confirm external badges render correctly in the project description
- [general] `download-metrics-alternatives` — Compare pepy with pypistats/ClickHouse-based BigQuery data for richer per-version reporting if trends become important

## Beliefs

- `readme-has-no-badges` — `README.md` (244 lines) contains no badge markup and no `pepy`, `PyPI`, or `downloads` references.
- `pyproject-readme-is-pypi-description` — `pyproject.toml` sets `readme = "README.md"`, so README content renders on the PyPI project page.
- `no-scheduled-ci-workflow-exists` — `.github/workflows/` contains only `tests.yml`, and no `schedule:`, `cron:`, or `workflow_dispatch` matches exist in any workflow.
- `package-is-published-to-pypi` — `CHANGELOG.md` lines 110 and 115 record publishing to PyPI as `ftl-reasons`.
- `no-code-references-download-metrics` — No source or config file references `pepy`, `badge`, or download logic; the only PyPI-related hits are the two changelog lines.
