---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Check whether the installed version uses `LANGFUSE_SAMPLE_RATE`, an OTEL `Sampler`, or both

## Short Answer: Neither — the repo contains no sampling configuration at all

Three independent searches came back empty, and together they settle the question at the application-code level:

1. **`LANGFUSE_SAMPLE_RATE`** → 0 matches anywhere in the repo.
2. **`Sampler | TraceIdRatioBased | ParentBased | opentelemetry`** → 0 matches anywhere in the repo.
3. **`[Ss]ampl`** → 0 matches — the repo doesn't contain the word "sample" or "sampling" in *any* form, which rules out sampling logic implemented under a different name.

So this codebase uses **neither** `LANGFUSE_SAMPLE_RATE` **nor** an OTEL `Sampler`. Langfuse tracing here is all-or-nothing: when the handler exists, every traced call is exported; when it doesn't, none are.

## How Langfuse is actually wired up

All Langfuse usage is concentrated in `reasons/llm.py`:

- **Optional import** (lines 35–38): `from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler`, with a fallback assignment `LangfuseCallbackHandler = None` (line 38, presumably in an `except ImportError`). Environments without the package silently get no tracing.
- **Lazy singleton** (lines 54–55, 157–167): module globals `_langfuse_handler` and `_langfuse_checked` back `_get_langfuse_handler()`, which constructs the handler once and caches it. Critically, line 166 reads `_langfuse_handler = LangfuseCallbackHandler()` — constructed **with no arguments**. No sampler, no sample rate, no masking config is passed from application code.
- **Single call site** (line 234): `handler = _get_langfuse_handler()` — presumably attached as a LangChain callback when invoking models.

## Which knob would even apply, given the SDK version?

Useful background for interpreting this:

- `LANGFUSE_SAMPLE_RATE` is the **v2-era** Langfuse Python SDK's client-side sampling env var.
- The import path here (`langfuse.langchain.CallbackHandler`) is the **v3, OTEL-based** SDK style. In v3, sampling is configured through OpenTelemetry (e.g., `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG`), which the SDK reads internally.
- Since the repo has zero references to `opentelemetry`, any OTEL sampler config would have to come from deployment environment variables — and per the doc and CI greps (0 matches each), nothing documents or sets one.

## What the observations can't tell us

1. **The installed version is unknown.** The attempt to read `repo/pyproject.toml` failed ("File not found"). Without a lockfile, requirements file, or `pip show langfuse`, we can't confirm whether the installed SDK would even honor `LANGFUSE_SAMPLE_RATE` (v2 behavior) or expects OTEL env vars (v3 behavior).
2. **Lines 162–165 of `_get_langfuse_handler` are a blind spot.** The grep only captured lines containing "langfuse," so the logic between `_langfuse_checked = True` (line 161) and the bare constructor call (line 166) is unseen — it could contain credential checks or other configuration.
3. **The installed package's own source wasn't searched.** The env-var reading (`LANGFUSE_SAMPLE_RATE` or OTEL sampler variables) lives inside `site-packages/langfuse`, not in this repo.
4. **Tests sidestep the question entirely.** `tests/test_llm.py` (lines 190–191, 206–207, 226–227, 258–259, 269–270) disables Langfuse by patching `_langfuse_checked = True` and `_langfuse_handler = None` rather than exercising any sampling behavior.

## Conclusion

- **Repo code:** uses neither mechanism. Tracing is unsampled (effectively always-on) whenever the handler is available.
- **Installed SDK:** undetermined. If it's v3 (as the import path suggests), `LANGFUSE_SAMPLE_RATE` would be a no-op and OTEL env vars would be the only sampling lever — and nothing sets those either.

## Topics to Explore

- [function] `reasons/llm.py:_get_langfuse_handler` — Read the full body (lines 157–167), especially the unseen lines 162–165, to confirm whether any config (credentials, sampler, masking) is applied before the bare `LangfuseCallbackHandler()` at line 166.
- [general] `langfuse-version-pinning` — Locate the real dependency manifest (requirements.txt, poetry.lock, uv.lock) or run `pip show langfuse`; v2 vs v3 determines whether `LANGFUSE_SAMPLE_RATE` is even a valid knob for this install.
- [general] `otel-sampler-env-vars` — How the OTEL-based Langfuse v3 SDK responds to `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG`; the only way to add sampling without changing this repo's code.
- [file] `tests/test_llm.py` — The global-patching pattern (lines 190–191, 279–292) shows how the suite neutralizes tracing; useful precedent if sampling is ever added and needs test coverage.
- [file] `reasons/llm.py` — The call site at line 234 where `handler = _get_langfuse_handler()` is consumed; determine how the handler is passed to LangChain invocations and what happens when it's `None`.

## Beliefs

- `repo-contains-no-sampling-configuration` — No occurrence of `LANGFUSE_SAMPLE_RATE`, any OTEL sampler type, or any string matching "sampl" exists in the repo, so Langfuse tracing is always-on (never sampled) in application code.
- `langfuse-handler-is-cached-singleton` — `reasons/llm.py:_get_langfuse_handler` memoizes a single `LangfuseCallbackHandler` in the module global `_langfuse_handler`, guarded by the `_langfuse_checked` flag set on first call.
- `langfuse-handler-constructed-without-sampler` — `reasons/llm.py:166` instantiates `LangfuseCallbackHandler()` with no arguments, delegating any sampling behavior entirely to SDK defaults and environment variables.
- `langfuse-import-fallback-disables-tracing` — When the `langfuse.langchain` import fails, `reasons/llm.py:38` sets `LangfuseCallbackHandler = None`, so environments without the package get no tracing and no error.
- `tests-disable-langfuse-via-global-patching` — `tests/test_llm.py` suppresses Langfuse by patching `_langfuse_checked=True` and `_langfuse_handler=None`, not by configuring a sample rate or sampler.
