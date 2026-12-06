---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Check the PyPI JSON for `ftl-reasons` to see if 0.2.x was ever published under a different distribution name (the changelog claims 0.2.0: "PyPI packaging" but doesn't name it).

## What the request is actually asking

The task is to verify, against PyPI's public JSON API, whether any `0.2.x` release of the project later known as `ftl-reasons` exists on PyPI—either under `ftl-reasons` itself or under a predecessor distribution name.

The hypothesis worth testing: the changelog entry for 0.2.0 (`PyPI packaging with readme and license`) may describe *packaging work* rather than an actual PyPI upload, and the first real publish may have happened at 0.3.0 (or earlier under a different name such as `rms` / `ftl-rms`).

## What the codebase evidence says

The observations give us strong hints but **do not include the actual PyPI JSON response**, so the query itself must still be executed. What the data we do have tells us:

### The changelog names the distribution at 0.3.0, not 0.2.0

- `CHANGELOG.md:109` — `- Renamed from `rms` to `reasons` (CLI, library, package)...` (under `## [0.3.0] - 2026-03-23`).
- `CHANGELOG.md:110` — `- Published to PyPI as `ftl-reasons`` (still under 0.3.0).
- `CHANGELOG.md:115` — `- PyPI packaging with readme and license` (under `## [0.2.0] - 2026-03-23`).

Walking the release order: 0.1.0 shipped the TMS core; 0.2.0 added pyproject/readme/license scaffolding but the changelog says nothing about *uploading*; 0.3.0's entry pairs the rename `rms → reasons` with the first explicit "Published to PyPI as `ftl-reasons`" claim. That strongly implies:

1. Prior to 0.3.0 the local package/CLI/module was called `rms`.
2. The first PyPI publish happened *after* the rename (i.e., at 0.3.0 as `ftl-reasons`), which means 0.2.x was most likely **never uploaded at all**, under any name.

But "most likely" is not "verified." The changelog author could have uploaded under `rms` or `ftl-rms` between 0.2.0 and 0.3.0 without documenting it. Only PyPI can confirm.

### The current distribution name

- `pyproject.toml:4` — `name = "ftl-reasons"` (current, version `0.59.0` at `pyproject.toml:5`).
- `pyproject.toml:27` — console script `reasons` maps to `reasons.cli:main`.
- `.git/config:7` — `url = git@github.com:benthomasson/ftl-reasons.git`, so the upstream repo name matches the modern PyPI name.

### There is no automated publishing path

- `.github/workflows/` contains only `tests.yml`.
- The grep for `pypi|twine|publish|name:` against workflows returned `total_count: 0`.

So publishing was done by hand. That means there is no CI artifact (e.g., a `twine upload` step with a `--repository` flag or a package name variable) that would pin down the historical distribution name. The PyPI JSON is the only authoritative source.

### What "different distribution name" could mean here

Two distinct renames historically occurred, and they are easy to conflate:

- **Distribution name at publish time** — what `pip install <name>` would have hit. The changelog's evidence points to `rms` before 0.3.0 and `ftl-reasons` after.
- **Importable module name** — `reasons` today, with `reasons_lib` retained as a shim (`reasons_lib/__init__.py:1` — `from reasons import *`), matching the ref `refs/remotes/origin/rename-reasons-lib-to-reasons` in `.git/packed-refs:100`.

The `reasons_lib` shim is a *module* alias, not a *distribution* alias; it does not by itself prove a distribution ever existed under `reasons-lib` on PyPI.

## The missing piece: the actual PyPI JSON

The observations contain file contents, greps, workflow listings, and package `__init__` files—but **not** the response from `https://pypi.org/pypi/ftl-reasons/json`. Without that JSON (and the equivalent queries for candidate aliases), we cannot definitively answer the question. Everything above is inference from changelog ordering.

### What to run

The PyPI JSON API exposes a `releases` mapping keyed by version; absence of `0.2.0`/`0.2.1` under `ftl-reasons`, combined with an `upload_time_iso_8601` on the oldest file that postdates 2026-03-23, would confirm 0.2.x was either never uploaded or uploaded under another name.

```bash
# 1. What versions of ftl-reasons exist on PyPI, and when was each file uploaded?
curl -s https://pypi.org/pypi/ftl-reasons/json \
  | jq '{info: .info.name,
         first_version: (.releases | keys | sort | .[0]),
         has_02x: (.releases | map_values(keys) | with_entries(select(.key|startswith("0.2")))),
         first_upload: ([.releases[][] | .upload_time_iso_8601] | sort | .[0])}'

# 2. Does a pre-rename distribution exist under the old name?
for name in rms ftl-rms reasons ftl-reasons-lib reasons-lib; do
  echo "=== $name ==="
  curl -s -o /dev/null -w "%{http_code}\n" https://pypi.org/pypi/$name/json
  curl -s https://pypi.org/pypi/$name/json | jq -r '.info.name // "not found"' 2>/dev/null
  curl -s https://pypi.org/pypi/$name/json | jq -r '.releases | keys[]?' 2>/dev/null
done
```

### How to interpret the result

| Observation | Conclusion |
|---|---|
| `ftl-reasons` has `0.3.0` as its lowest version, and none of `rms`/`ftl-rms`/`reasons` exist on PyPI | 0.2.x was **never published anywhere** — "PyPI packaging" at 0.2.0 only added the pyproject/readme/license and the actual first upload was 0.3.0. |
| `ftl-reasons` has a `0.2.x` release | 0.2.x was published under the current name, and the changelog at line 115 is simply under-describing a real upload. |
| A different distribution (e.g., `ftl-rms` or `rms`) exists with versions `0.1.x–0.2.x` and then stops, at a date before the `ftl-reasons` 0.3.0 upload | The project was published under the predecessor name, later yanked/renamed, and the changelog's 0.2.0 line refers to that predecessor upload. |
| A different distribution exists and continues past 0.3.0 | That is a fork/squatter, not the origin; still need to check the `author`/`maintainer` fields in the JSON to see if the uploader matches the current maintainer. |

Checking file `upload_time_iso_8601` values, not just version keys, is essential—a re-upload or rename at PyPI (via PEP 541) preserves history in the JSON under a `releases` key but may not patch the changelog.

## Bottom line

From the repository alone we can say with high confidence that the *first documented publish* was at `0.3.0` as `ftl-reasons`, and that `0.2.0`'s "PyPI packaging" entry is consistent with only build-configuration work. Confirming whether anything was ever uploaded under `rms`-style aliases requires the live PyPI JSON for `ftl-reasons` and those candidate names—**that call was not included in the observations and must be run.**

## Topics to Explore

- [general] `pypi-json-ftl-reasons` — Fetch `https://pypi.org/pypi/ftl-reasons/json` and diff `releases` keys against the changelog version list to see whether any `0.2.x` was ever uploaded.
- [general] `pypi-alias-scan` — Probe `rms`, `ftl-rms`, `reasons`, `reasons-lib`, `ftl-reasons-lib` on PyPI's JSON API and compare `author`/`maintainers` fields against the current `ftl-reasons` record to identify a predecessor distribution, if any.
- [file] `pyproject.toml` — Current distribution name `ftl-reasons` and version `0.59.0`; the `[project.scripts]` entry `reasons = "reasons.cli:main"` shows the CLI name diverged from the distribution name.
- [file] `reasons_lib/__init__.py` — 3-line shim `from reasons import *`; combined with `.git/packed-refs:100` (`rename-reasons-lib-to-reasons`), this documents a *module* rename, not necessarily a *distribution* rename.
- [general] `pep-541-renames` — PyPI's PEP 541 process for transferring/yanking packages; useful for interpreting pre-rename distributions that persist in the JSON with a redirect or delete marker.

## Beliefs

- `changelog-names-ftl-reasons-at-0-3-0` — `CHANGELOG.md:110` explicitly records "Published to PyPI as `ftl-reasons`" under `## [0.3.0]`, making 0.3.0 the first documented PyPI publish event.
- `changelog-0-2-0-omits-distribution-name` — `CHANGELOG.md:115` documents 0.2.0 only as "PyPI packaging with readme and license," with no distribution name or publish claim.
- `changelog-0-2-0-precedes-0-3-0-publish` — The changelog orders 0.2.0 ("PyPI packaging") immediately before 0.3.0 ("Published to PyPI as `ftl-reasons`"), implying the actual upload happened at 0.3.0, not 0.2.0.
- `pyproject-declares-ftl-reasons` — `pyproject.toml:4` declares `name = "ftl-reasons"` (version `0.59.0` at line 5), and `.git/config:7` uses the same name for the GitHub repo.
- `no-ci-publish-workflow-exists` — `.github/workflows/` contains only `tests.yml`, and grepping that directory for `pypi|twine|publish|name:` returns zero matches, so PyPI uploads have always been manual and leave no CI breadcrumb for the historical distribution name.
- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/__init__.py:1` re-exports via `from reasons import *`, and `.git/packed-refs:100` contains a `rename-reasons-lib-to-reasons` branch, confirming `reasons_lib` was a historical module alias rather than proof of a historical PyPI distribution name.
