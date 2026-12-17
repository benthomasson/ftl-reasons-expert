---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Verify whether `ftl-reasons` is actually on PyPI; both Libraries.io and deps.dev cannot return consumers without a published release.

# Is `ftl-reasons` on PyPI?

## Short answer

**The observations cannot prove it either way — but they strongly suggest the repo has no automated path to PyPI, and the authoritative check (PyPI's own JSON API) is missing.**

Libraries.io and deps.dev are *downstream consumers of published release metadata*. Their inability to return consumers is **consistent with** `ftl-reasons` not existing on PyPI, but also consistent with indexing lag or an outage on those services. They are not authoritative. To answer the question, you must query PyPI directly (see below).

## What the repo evidence shows

### 1. Packaging metadata exists — a necessary but not sufficient condition

`pyproject.toml` declares a real project:

- `[project].name = "ftl-reasons"` (`pyproject.toml:6`)
- `[project].version = "0.59.0"` (`pyproject.toml:7`)
- `[project.scripts]` defines `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"` (lines 26–28)
- `[tool.setuptools].packages = ["reasons", "reasons_lib"]` (line 31)

So the package is **buildable and named consistently** with the `ftl-reasons` distribution name. That is expected for *any* repo that could be published, not evidence that it *was*.

### 2. There is no publishing configuration anywhere in the repo

The scan `publishing_config_references` searched the tree for:

```
PyPI|pypi|twine|publish|id-token|trusted publishing|uv publish|poetry publish
```

and returned **`total_count: 0`**. Combined with `workflow_files`, which lists exactly one file — `.github/workflows/tests.yml` — there is:

- no `release` / `publish` GitHub Actions workflow,
- no `id-token: write` permission block (the required setup for **PyPI Trusted Publishing**),
- no `twine` invocation, no `uv publish`, no `poetry publish`,
- no `.github/workflows/*publish*` or `*release*` file.

This means **there is no in-repo automation that could have pushed a release to PyPI**. It rules out an automated publish path. It does *not* rule out a maintainer manually running `twine upload dist/*` from a laptop — the observations simply can't see that.

### 3. The README advertises PyPI installation, but that is a claim, not proof

`README.md` (in its **Install** section, within the first ~50 of its 244 lines) documents three install paths:

```bash
pip install ftl-reasons
uv tool install ftl-reasons
uvx ftl-reasons <command>
```

All three require a published PyPI package to succeed. A README describing intended installation is **aspirational metadata** — it is written before first publish just as often as after. It is not evidence of publication.

### 4. Git history contains no release tag hints

`ftl_reasons_references` (149 matches) shows the origin is `git@github.com:benthomasson/ftl-reasons.git` and lists many feature branches, but **no tag refs** appear. A `refs/tags/v0.59.0` entry would have been a useful signal; its absence is weak evidence against a tagged release, though tags might simply not be fetched into this checkout.

## Why Libraries.io / deps.dev say "no consumers"

Both services derive consumers from **published release artifacts and their declared dependency metadata**. If no release with a `0.59.0` artifact exists on PyPI:

- PyPI has no `ftl-reasons` project → no metadata JSON to crawl,
- Libraries.io / deps.dev have nothing to index → no dependents/consumers can exist,
- "cannot return consumers without a published release" therefore means **exactly what it says**: the absence of results is a downstream symptom, not a diagnosis.

If the package *were* published, these services would still return zero consumers for a small/young package until some other project depends on it — so "0 consumers" is not itself proof of "not on PyPI."

## The missing observation: PyPI itself

The observations do not include any direct query against PyPI. That is the decisive check. Any one of these resolves it:

```bash
# Authoritative: 200 with JSON = exists; 404 = does not exist
curl -sS -o /dev/null -w '%{http_code}\n' https://pypi.org/pypi/ftl-reasons/json

# Also authoritative (requires network):
pip index versions ftl-reasons
pip download ftl-reasons==0.59.0 --no-deps -d /tmp/check

# Or via the simple index:
curl -sS -o /dev/null -w '%{http_code}\n' https://pypi.org/simple/ftl-reasons/
```

Also worth adding to the snapshot:

- `git tag -l 'v*'` — would show whether a release tag exists locally,
- `git log --oneline --grep='publish\|release\|bump version' -- .github/ pyproject.toml` — would show whether publishing was ever attempted,
- the actual list of files in `.github/workflows/` if more than `tests.yml` exists remotely (the snapshot only shows one entry, but confirms it via `entries` count).

## Verdict from available evidence

| Claim | Supported? |
|---|---|
| Repo declares a package named `ftl-reasons` at `0.59.0` | ✅ (`pyproject.toml:6-7`) |
| Repo has *no* automated PyPI publishing | ✅ (`publishing_config_references.total_count = 0`, single `tests.yml` workflow) |
| Repo has no release tags visible in this checkout | ✅ (no tag entries in `ftl_reasons_references`) |
| `ftl-reasons` is on PyPI | ❌ **not determinable from observations** |
| `ftl-reasons` is *not* on PyPI | ❌ **not determinable** — a manual `twine upload` would leave no trace in this repo |

So: **the repo evidence rules out automation, not publication.** To answer the question with confidence, run the PyPI JSON check above. If it returns 404, the answer is "no, it is not published" and Libraries.io/deps.dev are behaving correctly. If it returns 200, they are simply lagging on indexing.

## Topics to Explore

- [file] `pyproject.toml` — Declares `name = "ftl-reasons"` (line 6) and `version = "0.59.0"` (line 7); the single source of truth for the distribution metadata libraries/service crawlers read.
- [file] `.github/workflows/tests.yml` — The only CI workflow present; confirms there is no `publish`/`release` job that could have uploaded to PyPI.
- [general] `pypi-json-api-check` — The authoritative verification (`curl https://pypi.org/pypi/ftl-reasons/json` or `pip index versions ftl-reasons`); everything else is inference.
- [general] `trusted-publishing-setup` — The `id-token: write` + `pypi-publish` GitHub Action config that *would* be needed to actually publish; its absence here is what rules out automated release.
- [general] `git-tags` — `git tag -l 'v*'` / `git ls-remote --tags origin` to see whether any release tags exist outside this checkout.

## Beliefs

- `pyproject-declares-ftl-reasons-package` — `pyproject.toml` `[project]` names the distribution `ftl-reasons` at version `0.59.0` with console scripts `reasons` and `reasons-mcp`.
- `repo-lacks-publishing-pipeline` — The repository contains zero references to PyPI/twine/publish/trusted-publishing and only one workflow (`.github/workflows/tests.yml`), so no automated release to PyPI is possible from this tree.
- `readme-claims-pypi-installability` — `README.md` documents `pip install ftl-reasons`, `uv tool install ftl-reasons`, and `uvx ftl-reasons`, which are valid only if the package is published on PyPI.
- `libraries-io-consumers-require-published-release` — Libraries.io and deps.dev can only return consumers for packages that have published release metadata to crawl.
- `pypi-presence-requires-direct-index-check` — Whether `ftl-reasons` is on PyPI must be confirmed via the PyPI JSON/simple API or `pip index versions`, because absence of downstream consumer data is not conclusive.
