---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Query PyPI release metadata and inspect `requires_dist` entries for normalized `ftl-reasons`.

## Summary

The observations show **no code in this codebase that queries PyPI or inspects `requires_dist`.** The tasks described — HTTP fetch of `https://pypi.org/pypi/ftl-reasons/json`, reading `info.requires_dist`, and filtering entries by normalized name — are **not implemented** in the searched files. All three of the relevant search probes returned zero matches:

- `find_pypi_references` (`pypi|PyPI`) → 0 matches
- `find_requires_dist` (`requires_dist`) → 0 matches
- `find_normalize_pkg_code` (`normalize.*(name|pkg|package)|canonical.*name`) → 0 matches

So this explanation covers **what exists in the repo that touches package metadata**, and **what would need to be added** to actually answer the question "query PyPI and inspect `requires_dist` for normalized `ftl-reasons`."

---

## What the codebase actually does with `ftl-reasons`

### Local version lookup (not PyPI)

`reasons/metadata.py:14-21` defines `_get_generator()`, the only place that touches package metadata:

```python
def _get_generator() -> str:
    """Return the generator string, e.g. 'ftl-reasons/0.40.0'."""
    try:
        from importlib.metadata import version
        v = version("ftl-reasons")
    except Exception:
        v = "unknown"
    return f"ftl-reasons/{v}"
```

Key points:

- It calls `importlib.metadata.version("ftl-reasons")`, which reads **the installed distribution's `METADATA` on disk** — not the PyPI JSON API.
- It uses the **PEP 503–normalized name `ftl-reasons`** as the lookup key. This is the same key you would use in `https://pypi.org/pypi/ftl-reasons/json` and the same key against which `requires_dist` entries would be matched. (Note: PEP 503 normalization lowercases and collapses runs of `[-_.]+` to a single `-`; `ftl-reasons` is already in normalized form.)
- It swallows any exception (e.g., `PackageNotFoundError`) and falls back to `"unknown"`, so callers see `ftl-reasons/unknown` rather than a hard failure.
- It only surfaces the **version**, never `requires_dist`, extras, or markers.

### How `requires_dist` semantics leak into errors

While the code never parses `requires_dist`, the **contents of that field are effectively hard-coded as strings in ImportError hints**:

- `reasons/cluster.py:6` — `Requires: pip install 'ftl-reasons[cluster]'`
- `reasons/cluster.py:30` — `"Install them with: pip install 'ftl-reasons[cluster]'"`
- `reasons/llm.py:210` — `'ftl-reasons[api]'`
- `reasons/llm.py:217` — `'ftl-reasons[vertex]'`
- `reasons/llm.py:254` — `'ftl-reasons[openai]'`
- `reasons/mcp_server.py:20` — `'ftl-reasons[mcp]'`

Each of these corresponds to an entry in `requires_dist` of the published wheel of the form:

```
"<dependency>; extra == 'cluster'"
```

…produced from `[project.optional-dependencies]` in the build config. The repo hardcodes the *install command*, but does not read the *marker* from PyPI.

### Test coverage that confirms the scope

`tests/test_cluster.py:28` asserts the error message matches the literal extra name:

```python
with pytest.raises(ImportError, match="ftl-reasons\\[cluster\\]"):
```

This confirms that `ftl-reasons[cluster]` is treated as a plain string, not a value derived from `requires_dist`. Similarly, `tests/test_metadata.py` (e.g., lines 22, 45, 115) checks `"ftl-reasons/"` appears in generator strings — again a local-version check, never a PyPI round-trip.

---

## What's missing to actually answer the question

To implement "query PyPI release metadata and inspect `requires_dist` for normalized `ftl-reasons`" you would need to add:

| Concern | Missing piece |
|---|---|
| HTTP fetch | No client for `https://pypi.org/pypi/{name}/json` (or a library like `requests` / `httpx` / `urllib.request`) |
| Version selection | No logic to pick `info.version` (latest) vs `releases[<version>]` |
| Name normalization | No helper implementing PEP 503 (`re.sub(r"[-_.]+", "-", name).lower()`) |
| `requires_dist` parsing | No code that iterates `info.requires_dist`, splits requirement strings, or evaluates `extra == '...'` markers |
| Error handling | No handling for 404 (package doesn't exist on PyPI), network errors, or non-JSON responses |

The closest existing primitive is `_get_generator()` at `reasons/metadata.py:14-21`, and it's the wrong primitive for this job — it reads **installed** metadata, not **published** metadata. Extending it to do PyPI lookups would be a behavioral change and a new dependency (HTTP client), so it should be a new module/function rather than a tweak to `_get_generator`.

What I cannot tell from the observations: whether a `pyproject.toml` (or similar) actually declares the `cluster`, `api`, `vertex`, `openai`, `mcp` extras that would appear in `requires_dist`, and what the distribution name is on PyPI. That file was not returned by any probe.

---

## Topics to Explore

- [file] `reasons/metadata.py` — The only module in the repo that touches package metadata; understand `_get_generator` before deciding where a PyPI client should live.
- [function] `reasons/metadata.py:_get_generator` — Shows that local `importlib.metadata` is used, not a network call; the natural seam for a `_get_published_generator()` counterpart.
- [file] `reasons/llm.py` — The `[api]`, `[vertex]`, `[openai]` extras that would appear as `"; extra == '...'"` entries in `requires_dist` are referenced here as string hints.
- [file] `pyproject.toml` — **Not present in observations**; this is where `[project.optional-dependencies]` and `[project.name]` are declared and become `requires_dist` on PyPI.
- [general] `pep-503-project-name-normalization` — Defines how `ftl_reasons` / `ftl.reasons` / `ftl-reasons` all normalize to `ftl-reasons`; required to correctly match `requires_dist` keys.

## Beliefs

- `generator-lookup-is-local-not-pypi` — `_get_generator` at `reasons/metadata.py:14-21` reads installed metadata via `importlib.metadata.version`, never the PyPI JSON API.
- `no-pypi-or-requires-dist-code-in-repo` — Searches for `pypi|PyPI` and `requires_dist` both return 0 matches across the searched files.
- `no-name-normalization-helper` — Search for `normalize.*(name|pkg|package)|canonical.*name` returns 0 matches; the literal `"ftl-reasons"` is used directly as the lookup key.
- `generator-format-is-ftl-reasons-slash-version` — `_get_generator` returns `f"ftl-reasons/{v}"`, falling back to `"ftl-reasons/unknown"` on any exception.
- `extras-are-string-literals-in-error-hints` — Extras `cluster`, `api`, `vertex`, `openai`, `mcp` appear only as hard-coded `pip install 'ftl-reasons[...]'` strings in `reasons/cluster.py`, `reasons/llm.py`, and `reasons/mcp_server.py`; they are not derived from `requires_dist`.
