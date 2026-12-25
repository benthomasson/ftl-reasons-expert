---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: README documents `REASONS_EMBED_URL`; check whether an `RMS_*` prefix ever existed and if it survived.

# `REASONS_EMBED_URL` and the question of an `RMS_*` prefix

## Short answer

`REASONS_EMBED_URL` is the only name this variable has ever had in anything we can see, and **nothing `RMS_*` survives in the repo** — a repo-wide search for the pattern `RMS_` returns zero matches. The project *did* have an `rms` identity once, but that rename (v0.3.0, 2026-03-23) predates the embeddings feature entirely, so there was never an `RMS_EMBED_URL` ancestor to survive or to be missed.

## Where `REASONS_EMBED_URL` lives today

There is exactly one definition and five dependent references, all in agreement:

| Location | Role |
|---|---|
| `reasons/embeddings.py:39` | `ENV_URL = "REASONS_EMBED_URL"` — the single definition |
| `reasons/embeddings.py:69` | `resolve_url()` docstring: "Return url, or $REASONS_EMBED_URL; raise EmbeddingError if neither is set" |
| `reasons/cli.py:3949`, `cli.py:3976` | Subcommand help strings: "Endpoint base URL; POSTs to {url}/v1/embeddings (or set REASONS_EMBED_URL)" |
| `reasons/api.py:3422` | API docstring: "url: endpoint base URL (default: $REASONS_EMBED_URL)" |
| `tests/test_embeddings.py:691` | `assert "REASONS_EMBED_URL" in err` — pins the name into the error message |
| `README.md:201` | `export REASONS_EMBED_URL=http://localhost:8080` |

It isn't alone: `reasons/embeddings.py:39–42` defines the whole family — `ENV_MODEL` (`REASONS_EMBED_MODEL`), `ENV_QUERY_PREFIX` (`REASONS_EMBED_QUERY_PREFIX`), `ENV_API_KEY` (`REASONS_EMBED_API_KEY`) — all under the same `REASONS_EMBED_` prefix. `resolve_url()` is the only reader of `ENV_URL` (`url or os.environ.get(ENV_URL, "")`), and its `EmbeddingError` interpolates the constant into the message, which is exactly what the test at line 691 asserts. README, CLI help, API docs, error messages, and tests all name the same variable. No drift, no alias, no fallback.

## The `rms` → `reasons` rename

From `CHANGELOG.md`, entry `[0.3.0] - 2026-03-23`:

> Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study
> Published to PyPI as `ftl-reasons`

So an `rms` identity existed through v0.2.x, and the rename was a deliberate, measured rebrand (the changelog cites an ablation study). Two things follow:

1. **Nothing `RMS_*` survives.** Zero matches for `RMS_` anywhere — no env var, no compat shim, no comment. One caveat on the search itself: the pattern is case-sensitive, so the lowercase token `rms` in the changelog's own 0.3.0 entry wouldn't be caught by it. That's the only remnant visible in the observations, and it's a historical note, not a live identifier.

2. **The rename predates the embeddings feature.** The 0.1.0 entry enumerates the original CLI (`add`, `retract`, `assert`, `status`, `show`, `explain`, `trace`, `search`, `list`, `nogood`, `propagate`, `log`, ...) — no `embed`/`similar`. No entry from 0.2.0 through 0.18.0 (2026-04-25) adds them either, despite the README documenting both commands and `tests/test_embeddings.py` running 709 lines. Even the README's own test summary ("2,149 tests covering propagation, ..., search, and list") omits embeddings. Conclusion: embeddings are the newest work, landing well after the rename — `REASONS_EMBED_URL` was *born* with the `REASONS_` prefix.

## What the observations cannot prove

- "**Ever** existed" is a claim about history, and we only searched the current tree. The changelog never enumerates environment variables, so if some unrelated `RMS_*` var existed in 0.1.0–0.2.0, no document here records it. Git history (`git log -S 'RMS_'`, or a diff of the pre-rename tags) is the definitive check.
- The changelog has **no entry at all** for the embeddings feature — a documentation gap worth fixing regardless of this question.

## Topics to Explore

- [diff] `v0.2.0..v0.3.0` — The rename commits; confirm what "Renamed from rms to reasons" actually touched and whether any `RMS_*` env vars existed before it.
- [function] `reasons/embeddings.py:resolve_url` — The sole reader of `REASONS_EMBED_URL`; understand `--url` flag vs. env precedence and the exact error wording users see.
- [file] `reasons/embeddings.py` — The `ENV_*` constant block (lines 39–42) and module docstring: the full `REASONS_EMBED_*` family and the one-text-per-request fidelity-check design.
- [general] `embeddings-changelog-gap` — `embed`/`similar` appear in README and tests but in no changelog entry through 0.18.0; establish when the feature landed and add the missing entry.
- [file] `tests/test_embeddings.py` — The `clean_env` autouse fixture enumerates all four `REASONS_EMBED_*` vars, and line 691 ties the documented name to the runtime error message.

## Beliefs

- `reasons-prefix-replaces-rms-prefix` — The 0.3.0 rename replaced the `rms` identity (CLI, library, package, PyPI name `ftl-reasons`) with `reasons`, and a repo-wide search for `RMS_` returns zero matches in the current tree.
- `rms-rename-predates-embeddings` — CHANGELOG.md dates the `rms`→`reasons` rename at 0.3.0 (2026-03-23) and records no embeddings feature in any entry through 0.18.0, so the embedding env var was born after the rename.
- `resolve-url-is-sole-env-url-reader` — `resolve_url` in reasons/embeddings.py is the only code that reads `REASONS_EMBED_URL`, using it as the fallback when the `--url` argument is absent and raising an `EmbeddingError` that names the variable.
- `embed-env-family-shares-reasons-embed-prefix` — All four embedding environment variables (`REASONS_EMBED_URL`, `REASONS_EMBED_MODEL`, `REASONS_EMBED_QUERY_PREFIX`, `REASONS_EMBED_API_KEY`) are defined at reasons/embeddings.py:39–42 under a single prefix.
- `error-message-contains-env-var-name` — The unconfigured-endpoint error interpolates `ENV_URL` into its message, so the literal string "REASONS_EMBED_URL" reaches the user, as asserted at tests/test_embeddings.py:691.
