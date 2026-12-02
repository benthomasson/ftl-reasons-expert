---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: If client-side version data is required, design an opt-in version ping/check with privacy considerations.

## Short answer

The codebase already knows its own version locally: `reasons/metadata.py:17-21` calls `importlib.metadata.version("ftl-reasons")`, and `pyproject.toml` currently declares `version = "0.59.0"`. The CLI also imports `version as _pkg_version` in `reasons/cli.py`.

However, there is **no telemetry/version-ping implementation** in the observations. The `find_telemetry_privacy_optin_references` search returns only incidental matches such as LLM `usage` token fields, path mappings, and help text. There is no privacy module, consent store, or analytics endpoint.

So if client-side version data is required, treat it as a **new, opt-in feature**. Do not repurpose existing metadata or network helpers blindly: `build_meta` in `reasons/metadata.py:32-55` includes `project_name`, `node_count`, and `generator`; `Network.meta` in `reasons/network.py:25` is explicitly for `schema_version`, `project_name`, etc. Those must not become telemetry payloads.

## Proposed design: opt-in version ping/check

### 1. Data minimization

Send only what is needed to answer “what versions are installed?”:

| Field | Send? | Notes |
|---|---:|---|
| package name, e.g. `ftl-reasons` | yes | Constant. |
| package version, e.g. `0.59.0` | yes | From `importlib.metadata.version("ftl-reasons")`, already used in `reasons/metadata.py:17-21`. |
| schema version, e.g. `1.0` | yes | From `SCHEMA_VERSION` in `reasons/metadata.py:11`. |
| Python major/minor | only if explicitly justified | Prefer omit; if needed, coarse only. |
| OS/arch | only if explicitly justified | Prefer omit. |
| project name | no | Exists in `build_meta` and `Network.meta`; do not send. |
| node count, repo paths, source URLs, hashes, belief text | no | Local project data. |
| LLM usage/cost/tokens | no | Existing `usage` fields are unrelated to package telemetry. |
| API keys/tokens | never | `reasons/mind_service.py:35-37` uses bearer auth for a different service; version ping must be unauthenticated. |
| persistent machine/user/install ID | no | Turns version counting into user tracking. |

Payload example:

```json
{
  "event": "version_ping",
  "package": "ftl-reasons",
  "version": "0.59.0",
  "schema_version": "1.0"
}
```

For an update check, the server can return:

```json
{
  "latest_version": "0.59.1",
  "min_schema_version": "1.0"
}
```

### 2. Explicit opt-in consent

Recommended UX:

- Default: **off**. No network call unless the user explicitly enables it or runs an explicit one-shot check.
- Commands:
  - `reasons privacy status`
  - `reasons privacy enable-version-ping`
  - `reasons privacy disable-version-ping`
  - `reasons version --check` for an explicit one-shot check
- On enable, print the exact payload, endpoint, retention policy, and how to disable. This is a real consent step, not a hidden config flag.
- Store consent locally, e.g. `~/.config/ftl-reasons/privacy.json`, with consent version and timestamp. Do not send the consent record.
- Support CI/non-interactive use via an explicit env var, e.g. `REASONS_VERSION_PING=1`.
- Respect `DO_NOT_TRACK=1` as an override that disables all pings even if consent exists.
- Do not prompt repeatedly in non-interactive contexts. If you prompt at all, default to “no” and only on a TTY.

### 3. Network behavior

Use a minimal HTTPS POST, similar in mechanics to the existing `urllib.request.Request` / `urlopen` usage in `reasons/hf.py:71-77`, but **without** authorization headers or project data.

Implementation sketch:

```python
# reasons/version_ping.py
from urllib.request import Request, urlopen
import json
from .metadata import get_version, SCHEMA_VERSION

PING_URL = "https://example.com/v1/version-ping"

def ping_version():
    version = get_version()
    if version == "unknown":
        return  # do not send unknown/invalid versions

    payload = {
        "event": "version_ping",
        "package": "ftl-reasons",
        "version": version,
        "schema_version": SCHEMA_VERSION,
    }
    req = Request(
        PING_URL,
        data=json.dumps(payload).encode("utf-8"),
        headers={
            "Content-Type": "application/json",
            "User-Agent": f"ftl-reasons/{version}",
        },
        method="POST",
    )
    with urlopen(req, timeout=3) as resp:
        return json.loads(resp.read().decode("utf-8"))
```

Operational rules:

- Timeout: small, e.g. 3 seconds.
- Fail silently or print only in verbose/debug mode.
- At most once per day when enabled; jitter the timing.
- No cookies, no auth, no redirects to third parties.
- Cache the last check result locally for `version --check`.
- If the endpoint is unavailable, do not retry aggressively.

### 4. Server-side privacy

- Do not retain raw IP addresses. If rate limiting needs an IP, use it transiently and discard it.
- Do not log full User-Agent strings; the client should send only `ftl-reasons/<version>`.
- Aggregate counts by day/version/schema version.
- Keep raw request logs for a short period, or do not keep them at all.
- Do not use third-party analytics scripts or CDNs for the ping.
- Document retention and the exact fields collected.

### 5. Integration points

- Refactor `_get_generator` in `reasons/metadata.py:17-21` to expose a reusable `get_version()` function. Then `_get_generator()` can return `f"ftl-reasons/{get_version()}"`, and the ping can use the same source.
- Use `SCHEMA_VERSION` from `reasons/metadata.py:11`, not project-level metadata.
- Add CLI commands near the existing argument parsing in `reasons/cli.py`. The exact `main()` hook is not in the observations, so verify where to call `maybe_ping_version()` after successful commands if automatic pinging is enabled.
- Add tests that mock `urlopen`, following the pattern in `tests/test_hf_default_org.py:71-73` where `reasons.hf.urlopen` is patched.
- Test that no payload contains `project_name`, `repos`, node text, source URLs, hashes, or LLM usage fields.

## What is missing from the observations

- No existing privacy/consent/config module.
- No CLI `main()` implementation showing where an automatic opt-in hook would go.
- No version-check endpoint or server-side code.
- No existing `__version__` in `reasons/__init__.py`; version comes from package metadata and `pyproject.toml`.

The design above is therefore a proposal, not a description of existing behavior.

## Topics to Explore

- [file] `reasons/metadata.py` — Central place for `SCHEMA_VERSION` and `_get_generator`; refactor it to expose a reusable `get_version()`.
- [function] `reasons/cli.py:main` — Likely integration point for `privacy` and `version --check` subcommands; not included in the observations, so verify.
- [file] `reasons/hf.py` — Existing `urllib.request.Request`/`urlopen` pattern to mimic for a minimal HTTPS POST without auth.
- [general] `privacy-consent-storage` — Design the local consent file, `DO_NOT_TRACK` handling, and “no persistent install ID” rule.
- [file] `tests/test_hf_default_org.py` — Shows how outbound `urlopen` calls are mocked; reuse for version-ping privacy tests.

## Beliefs

- `version-data-source-is-importlib-metadata` — `_get_generator` computes the package version via `importlib.metadata.version("ftl-reasons")` and falls back to `"unknown"` on failure, per `reasons/metadata.py:17-21`.
- `schema-version-is-global-constant` — `SCHEMA_VERSION` is a module-level constant set to `"1.0"` in `reasons/metadata.py:11`.
- `network-meta-contains-project-data` — `Network.meta` is documented as carrying `schema_version`, `project_name`, etc., so it must not be used as a telemetry payload (`reasons/network.py:25`).
- `no-telemetry-implementation-exists` — The telemetry/privacy search found no actual ping, opt-in, analytics, or privacy implementation; matches are incidental.
- `outbound-http-uses-urllib` — Existing outbound HTTP uses `urllib.request.Request` and `urlopen` in `reasons/hf.py` and `reasons/mind_service.py`; a version ping can follow that transport pattern but must not use bearer tokens.
