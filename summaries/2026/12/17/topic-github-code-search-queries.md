---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Run authenticated GitHub code search for `"from reasons_lib import"` and `"import reasons_lib"` to find real external imports.

# Running Authenticated GitHub Code Search for `reasons_lib` Imports

## What this action is asking for

The task is to query **GitHub's code search** (via `gh search code` or the REST `GET /search/code` endpoint) using two literal patterns:

- `from reasons_lib import` — catches `from reasons_lib import X` style imports
- `import reasons_lib` — catches plain module imports and `import reasons_lib as ...` aliases

Both queries must be **authenticated** (a `GITHUB_TOKEN` / `gh auth login` session), because GitHub's code-search API rejects anonymous requests and applies much higher rate limits to authenticated callers. The goal is not to find references *inside this repo* — it is to discover **external consumers** of the `reasons_lib` package name, which would tell us whether the backwards-compatibility shim should be kept or removed.

## Why the local evidence alone is insufficient

The observations give us three concrete facts that make an external search necessary:

1. **The package is still published under both names.** `pyproject.toml` (line ~31, in the `[tool.setuptools]` table) declares:
   ```toml
   [tool.setuptools]
   packages = ["reasons", "reasons_lib"]
   ```
   So every wheel/sdist of `ftl-reasons` 0.59.0 physically ships a `reasons_lib/` directory.

2. **Nothing *in this repo* imports it.** Both scans came back empty:
   - `local_python_reasons_lib_references` — `total_count: 0`
   - `markdown_reasons_lib_references` — `total_count: 0`
   
   The only mentions of `reasons_lib` anywhere local are in *metadata*: the `packages = [...]` list in `pyproject.toml` and a single prose line in `CLAUDE.md` (`reasons_lib/  # backwards-compat shim — re-exports from reasons/`).

3. **The shim exists purely for external compatibility.** `CLAUDE.md` (Project Structure section) says "reasons_lib/ — backwards-compat shim — re-exports from reasons/". That is a claim about *other people's* code, which cannot be falsified by scanning this repo alone. Local search returning 0 is therefore **consistent with the shim being useless** — or with it being critical to downstream users. Only GitHub's index of external repositories can distinguish those cases.

## What "authenticated" implies here

- The repo currently has **no search/auth infrastructure**: `existing_github_search_or_auth_usage` searched for `gh search code|search/code|GITHUB_TOKEN|gh auth|github.*search` and returned `total_count: 0`.
- There is exactly one workflow: `.github/workflows/tests.yml`. It presumably does not use `secrets.GITHUB_TOKEN` for search, because the pattern scan above would have matched `GITHUB_TOKEN`.
- So the search would be run **out of band** — a developer's authenticated `gh` session, or a one-off REST call — rather than wired into CI.

Concrete commands (both forms are quoted to avoid operator interpretation, which matters for `from` / `import` tokens):

```bash
# gh CLI (uses stored auth automatically)
gh search code --filename '*.py' 'from reasons_lib import'
gh search code --filename '*.py' 'import reasons_lib'

# REST equivalent (requires Authorization: Bearer $GITHUB_TOKEN)
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
     -H "Accept: application/vnd.github+json" \
     "https://api.github.com/search/code?q=%22from+reasons_lib+import%22"
```

## What the search can and cannot prove

Answering the "real external imports" question depends on knowing the search's blind spots:

- GitHub code search only indexes the **default branch** of repos that include a code-search-eligible file tree; it skips forks by default and ignores very large files.
- It won't see private repos the token doesn't have access to — so a "0 results" result for a public search means "no *public, default-branch, indexed* usages," not "no users exist."
- It also won't see internal-only usage in downstream monorepos if those repos opt out of search indexing.
- A positive hit is strong evidence; a negative hit is **weak** evidence. That asymmetry should drive the decision about whether to drop the shim.

## What's missing to finish the analysis

The observations **do not include the outputs of these two searches**. Everything above is inferred from the repo state. To conclude "the shim is genuinely unused" or "N external projects import it," we still need:

- The result count and top repositories returned by each query.
- The `gh auth status` / token scopes used (public-only vs. `repo` scope changes the answer).
- A judgment about the shim's own code — i.e., does `reasons_lib/__init__.py` just re-export, or does it contain something the new package doesn't? `CLAUDE.md` implies pure re-export, but the file itself isn't in the observations.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms whether the shim is a pure re-export or carries behavior the `reasons` package does not
- [repotext] `ftl-reasons` — Checking published PyPI versions and download stats would corroborate whether external `reasons_lib` importers are plausible
- [file] `.github/workflows/tests.yml` — The only existing workflow; a natural place to add a scheduled `gh search code` job if the check should be automated
- [file] `pyproject.toml` — The `[tool.setuptools] packages` entry (line ~31) is exactly what would change if the shim is retired
- [general] `authenticated-github-search` — Design of a reusable query runner (`gh auth` scopes, rate-limit handling, quoting) if this check is to be repeated

## Beliefs

- `reasons-lib-ships-as-package` — `pyproject.toml` lists `reasons_lib` in `[tool.setuptools] packages`, so every distribution includes it
- `reasons-lib-is-backwards-compat-shim` — `CLAUDE.md` states `reasons_lib/` re-exports from `reasons/` for backwards compatibility
- `repo-has-no-internal-reasons-lib-imports` — Scans of local Python and markdown files for the string `reasons_lib` returned `total_count: 0`
- `repo-has-no-existing-github-search-tooling` — Searching for `gh search code`, `search/code`, `GITHUB_TOKEN`, `gh auth`, and `github.*search` found no matches in the repo
- `github-code-search-requires-auth` — The task specifies authenticated search because GitHub's code search API rejects unauthenticated requests and rate-limits them aggressively
