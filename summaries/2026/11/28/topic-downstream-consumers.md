---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Search PyPI reverse dependencies and any sibling repos for `ftl-reasons` consumers importing `reasons_lib`.

# Search PyPI reverse dependencies and sibling repos for `ftl-reasons` consumers importing `reasons_lib`

## Verdict first

**The observations are insufficient to complete this search.** Everything gathered is from *inside this single repository* — there is no PyPI API response, no Libraries.io data, and no listing of sibling repos. What the observations *do* establish is why this search matters (the `reasons_lib` compat shim) and where the local evidence stops.

## What the local evidence actually shows

### `ftl-reasons` mentions — all 146 are `.git/` metadata
Every single match is in the `.git` directory:

- `.git/config:7` — `url = git@github.com:benthomasson/ftl-reasons.git` (the canonical origin)
- `.git/logs/HEAD`, `.git/logs/refs/...` — reflog entries
- `.git/FETCH_HEAD:1-26` — dozens of fetched branch refs (feature branches like `add-reasons-ask`, `export-card`, `feat/sync-agent`)

None of these are consumers or dependents — they describe *this* repo, not anything that imports it.

### `reasons_lib` mentions — all 17 are internal
| File | Line(s) | Meaning |
|------|---------|---------|
| `pyproject.toml` | 31 | `packages = ["reasons", "reasons_lib"]` — the shim is *shipped* |
| `CLAUDE.md` | 24 | "`import reasons` (also aliased as `reasons_lib` for backwards compat)" |
| `CLAUDE.md` | 35 | "`reasons_lib/` — backwards-compat shim — re-exports from `reasons/`" |
| `CHANGELOG.md` | 136 | Historical: "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers" |
| `.forge/proposed-entries.json` | 2–14 | Generated diary entries for the *shim* modules (`reasons_lib-cli`, `reasons_lib-api`, `reasons_lib-network`, …) |

This is the key architectural fact: **`reasons_lib` is a shim**, and the canonical module is `reasons`. `CHANGELOG.md:136` also names the *only* known in-repo consumers: the CLI and "tool-call consumers" (i.e., `reasons.cli:main` and `reasons.mcp_server:main`, both declared in `pyproject.toml:36-37`).

### PyPI / reverse-dependency mentions — 2, both announcements
- `CHANGELOG.md:110` — "Published to PyPI as `ftl-reasons`"
- `CHANGELOG.md:115` — "PyPI packaging with readme and license"

These confirm *publishing*, not consumption. They tell you the search is even possible; they don't tell you the answer.

### Sibling repos — 0 matches
The regex `sibling|sibling repo|sibling_repo` returns nothing. The only external-repo hint is in `README.md` usage, where `reasons import-beliefs ~/git/physics-pi-meta/beliefs.md` references a *sibling data source* (`physics-pi-meta`). That consumer uses the **CLI**, not `import reasons_lib`, so it wouldn't show up in a `reasons_lib` import search anyway.

## What is missing to actually answer the question

To run the requested search you need data the observations do not contain:

1. **PyPI reverse dependencies** — the canonical endpoint is Libraries.io (`https://libraries.io/api/pypi/ftl-reasons/dependents`) or the PyPI "required-by" view; PyPI's JSON API does not expose reverse deps.
2. **GitHub code search** for `import reasons_lib` / `from reasons_lib` (requires auth).
3. **Org listing** of `github.com/benthomasson` (plus any forks) to enumerate sibling repos, then grep each checkout for `reasons_lib`.
4. **Local sibling checkouts** (the `~/git/...` paths implied by `README.md`'s `physics-pi-meta` example) — walk `~/git/*/` for `import reasons_lib`.

## Interim conclusion

From the codebase alone you can say: *`reasons_lib` exists solely as a backwards-compat re-export layer (`CLAUDE.md:24,35`), was originally the primary API (`CHANGELOG.md:136`), and the package `ftl-reasons` is published (`CHANGELOG.md:110,115`). No external consumer is referenced anywhere in the repo.* Whether the shim can be safely removed depends entirely on the PyPI/GitHub searches above — which the observations do not include.

## Topics to Explore

- [general] `pypi-reverse-deps-query` — Run `libraries.io/api/pypi/ftl-reasons/dependents` and cross-reference with a GitHub code search for `reasons_lib`, since the local evidence cannot answer the consumer question
- [file] `CLAUDE.md` — Lines 24 and 35 document the `reasons_lib` compat-shim contract; useful before deciding whether the shim can be deprecated
- [file] `CHANGELOG.md` — Line 136 is the only historical record of the *original* `reasons_lib.api` surface and its in-repo consumers (CLI + tool-calls)
- [file] `README.md` — The `import-beliefs ~/git/physics-pi-meta/beliefs.md` example points at a likely sibling repo worth grepping for `reasons_lib`
- [general] `sibling-repo-inventory` — Enumerate `github.com/benthomasson/*` and `~/git/*` checkouts, then `rg 'from reasons_lib|import reasons_lib'`; the `.git/FETCH_HEAD` branch list suggests many sibling experiments may exist

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/` re-exports from `reasons/` and exists only for backwards compatibility, per `CLAUDE.md:24` and `CLAUDE.md:35`
- `reasons-lib-shipped-as-package` — Both `reasons` and `reasons_lib` are declared in `packages` in `pyproject.toml:31`, so the shim is installed alongside the canonical module
- `ftl-reasons-published-to-pypi` — The distribution is published to PyPI under the name `ftl-reasons`, evidenced by `CHANGELOG.md:110` and `CHANGELOG.md:115`
- `reasons-lib-has-no-in-repo-consumers` — The only historical consumers named in the changelog are the CLI and tool-call layer (`CHANGELOG.md:136`); no other repo-local import of `reasons_lib` appears in the match set
- `observations-contain-no-external-consumer-data` — All 146 `ftl-reasons` matches are `.git` metadata, and `sibling` has zero matches, so no external dependency evidence exists in the provided observations
