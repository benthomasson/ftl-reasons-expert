---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Query the PyPI JSON API for `ftl-reasons` and inspect whether `0.58.0` exists in `releases`.

# Querying the PyPI JSON API for `ftl-reasons`

## Short answer

**The codebase does not currently do this.** Every search that would reveal a PyPI JSON API client returned zero hits:

| Search pattern | Matches |
|---|---|
| `pypi` | 0 |
| `["releases"]` / `.get("releases"` | 0 matches |
| `0.58.0` | 1 (only in the test fixture at `tests/test_research.py:262`, unrelated) |

So there is no existing function, module, or helper to explain. Whatever does the query described in the request has yet to be written, or lives outside this tree.

## What *is* present, and where

Two places in the tree reach for the *installed* version of `ftl-reasons`, which is the nearest thing to this feature and useful to know so you don't duplicate logic:

- `reasons/metadata.py:18` — `v = version("ftl-reasons")`. This uses `importlib.metadata.version` (or `pkg_resources` — the import line is off-page but that call signature is the standard one) to read the version of the *currently installed* distribution. It never talks to PyPI.
- `reasons/cli.py:3204` — `parser.add_argument("--version", action="version", version=f"%(prog)s {_pkg_version('ftl-reasons')}")`. Same idea: local install lookup, no network.

There are 23 references to the string `ftl-reasons` across `reasons/` and `tests/`, but every one is either an install hint in an error message (`reasons/cluster.py:6`, `reasons/llm.py:210`, etc.) or a generator-string assertion. None of them query any API.

## What the query would look like (for whoever writes it)

The PyPI JSON API is a plain HTTPS GET returning JSON:

```
GET https://pypi.org/pypi/ftl-reasons/json
```

The relevant fields in the response body are:

```json
{
  "info":    { "version": "0.58.0", "name": "ftl-reasons", ... },
  "releases": {
    "0.57.0": [ /* file objects */ ],
    "0.58.0": [ /* file objects */ ]
  },
  "urls": [ /* files for info.version only */ ]
}
```

The check would be:

```python
import urllib.request, json

with urllib.request.urlopen(
    "https://pypi.org/pypi/ftl-reasons/json", timeout=10
) as r:
    data = json.load(r)

exists = "0.58.0" in data.get("releases", {})
```

### Gotchas worth knowing before writing this

1. **`releases` includes empty lists.** When a release is deleted from a project, PyPI often leaves the key present with `[]` as its value. A robust check is `bool(data["releases"].get("0.58.0"))`, not just key presence — otherwise you'll report "exists" for a version that has no files.
2. **`releases` is slated for removal** in favour of per-file metadata; it still works today but is considered legacy. If you want to future-proof, the `simple` index or the `urls`/file list is the more durable source.
3. **No auth, but a `User-Agent` is polite.** PyPI rate-limits aggressively; if this runs in CI on every push, put it behind a cache or use the `simple` index instead, which is cheaper and also returns the file list.
4. **`info.version` is the latest**, not necessarily what you want. If the goal is "does 0.58.0 exist", don't check `info["version"] == "0.58.0"` — check `releases` directly.

## Relation to `metadata.py`

Note that the existing `reasons/metadata.py:18` call is a *local* version read. If you were to extend this feature, the natural home is a new function next to it (e.g. `reasons/metadata.py:remote_release_exists(version)`) so the local/remote version concepts live together, rather than in `cli.py` where `_pkg_version` currently sits.

## Topics to Explore

- [file] `reasons/metadata.py` — Home of the existing local version lookup (`version("ftl-reasons")` at line 18); natural place for a remote existence check
- [function] `reasons/cli.py:_pkg_version` — The helper used for `--version`; contrast its local-only behaviour with what a PyPI API lookup would need
- [general] `pypi-json-api-response-shape` — The `info` / `releases` / `urls` keys and how deleted-release empty-list entries affect existence checks
- [general] `release-existence-check-semantics` — Whether to treat `"0.58.0" in releases` or `bool(releases["0.58.0"])` as the canonical test
- [file] `tests/test_metadata.py` — Shows the current test style for metadata; a PyPI client would likely mirror this pattern with a mocked `urlopen`

## Beliefs

- `pypi-api-client-absent` — No module, function, or import in the tree performs a PyPI JSON API HTTP request; searches for `pypi` return zero matches.
- `releases-key-unreferenced` — The strings `["releases"]` and `.get("releases"` appear nowhere in the codebase.
- `version-058-absent` — The literal `0.58.0` appears zero times in any source or test file; the only `0.5x.x` style fixture is unrelated.
- `metadata-version-is-local-only` — `reasons/metadata.py:18` reads the installed distribution version via `version("ftl-reasons")`, not a remote release.
- `cli-version-is-local-only` — `reasons/cli.py:3204` wires `--version` to `_pkg_version('ftl-reasons')`, which also reads the local install only.
