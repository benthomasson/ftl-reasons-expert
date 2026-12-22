---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How to safely isolate `Path.home()` and `HF_TOKEN` so tests do not read or modify real credentials

# Isolating `Path.home()` and `HF_TOKEN` in Tests

## Where real credentials enter the test run

Everything funnels through one function: `_resolve_token` in `reasons/hf.py` (lines 14–24). It resolves a token in three layers:

```python
def _resolve_token(token: str | None = None) -> str | None:
    """Resolve HuggingFace token: explicit > HF_TOKEN env > cached file."""
    if token:
        return token                                    # layer 1: explicit arg
    token = os.environ.get("HF_TOKEN")                  # layer 2: env (hf.py:18)
    if token:
        return token
    token_path = Path.home() / ".cache" / "huggingface" / "token"   # layer 3: real creds (hf.py:21)
    if token_path.exists():
        return token_path.read_text().strip()
    return None
```

Layer 3 is the dangerous one on a developer machine: if you've ever run `huggingface-cli login`, tests that reach this line **read your real token**. It then flows into the `Authorization: Bearer …` header built by `download_network`, and from the API layer (`reasons/api.py:2428` docstring confirms `import_hf`/`publish_hf` inherit the same fallback; `reasons/cli.py:3799` advertises it to users).

Two concrete failure modes without isolation:

1. **Leak into output.** `@patch("reasons.hf.urlopen")` captures the `Request` object, so a real token ends up in headers that assertions inspect — and a failed assertion prints it in the pytest diff.
2. **Accidental egress.** Any test that forgets to mock `urlopen` sends your real token to `huggingface.co` — worst case, `publish_hf` creates real repos.

Note: the observed code only *reads* the cache file. No writer was found, so the "modify real credentials" half of your question is currently theoretical — but the isolation pattern below covers it for free if a `login` command is ever added.

## What the suite already does

- **Short-circuiting (most common).** Tests in `TestPublishHf`, `TestPullCommand`, `TestCreateRepo`, and `TestUploadFile` pass `token="tok"` explicitly, so `_resolve_token` returns at layer 1 and never touches env or home. Cheap, but it means those fallback branches are mostly untested.
- **Env isolation per test.** `tests/test_import_hf.py:64,81` use `monkeypatch.setenv("HF_TOKEN", "env-token")`; lines 68 and 76 use `monkeypatch.delenv("HF_TOKEN", raising=False)`. The `raising=False` matters: without it, `delenv` raises `KeyError` on CI where the variable doesn't exist.
- **One fully isolated test — the model to generalize.** `TestPublishHf.test_no_token_raises` (`tests/test_hf_default_org.py:181–183`) is the only test that exercises the entire fallback chain safely:

```python
def test_no_token_raises(self, db, monkeypatch):
    monkeypatch.delenv("HF_TOKEN", raising=False)          # kill layer 2
    with patch("reasons.hf.Path.home",
               return_value=pytest.importorskip("pathlib").Path("/nonexistent")):  # kill layer 3
        with pytest.raises(RuntimeError, match="token required"):
            api.publish_hf("test-eem", db_path=db)
```

One subtlety worth understanding: `patch("reasons.hf.Path.home", ...)` resolves `reasons.hf.Path` — which *is* `pathlib.Path`, since `hf.py` does `from pathlib import Path` — and mutates the **class attribute**. For the duration of that test, *every* module's `Path.home()` returns the mock, not just `reasons.hf`'s. Scoped in time, global in effect. (Minor style note: the inline `pytest.importorskip("pathlib")` to obtain `Path` is awkward; a top-level `from pathlib import Path` would be cleaner.)

## The gap

`tests/conftest.py` (all 71 lines shown) has **no autouse fixture** for credential isolation. Its sessionstart/sessionfinish guard enforces "a test must write into its temporary directory, never into the checkout" — but it only detects *new files in the repo root*. The same hermeticity principle is not extended to `$HOME`: nothing stops a test from reading `~/.cache/huggingface/token`. Isolation today is opt-in and per-test, so a newly written test calling `api.import_hf(repo)` without a token, without `monkeypatch`, and without a mock silently uses real credentials on dev machines — while passing cleanly on token-less CI. That's a local-vs-CI divergence waiting to bite.

## Recommended fix: autouse fixture in `tests/conftest.py`

**Strategy A — redirect `HOME` (my preference; zero patching):**

```python
@pytest.fixture(autouse=True)
def _isolate_hf_credentials(tmp_path, monkeypatch):
    """Tests must never read or write the developer's real HF credentials."""
    monkeypatch.delenv("HF_TOKEN", raising=False)
    monkeypatch.delenv("HUGGING_FACE_HUB_TOKEN", raising=False)
    monkeypatch.setenv("HOME", str(tmp_path))         # POSIX: redirects Path.home()
    monkeypatch.setenv("USERPROFILE", str(tmp_path))  # Windows equivalent
```

`Path.home()` bottoms out in `os.path.expanduser("~")`, which reads `$HOME` on POSIX (and `USERPROFILE` on Windows) — so every `Path.home()` call site is redirected with no monkeypatching of stdlib internals. A test that *wants* a token just calls `monkeypatch.setenv("HF_TOKEN", "env-token")` in its body; since it's the same `monkeypatch` instance, test-body changes apply after the fixture and are all undone at teardown.

**Strategy B — class patch (mirrors the existing test):** `monkeypatch.setattr("pathlib.Path.home", lambda: tmp_path)`. Equivalent effect; slightly more invasive.

Keep the existing defenses regardless: `@patch("reasons.hf.urlopen")` remains the hard guarantee that no bytes leave the process, and `test_no_token_raises`'s explicit patches document intent.

**Longer term, add a real seam** so tests don't patch stdlib at all: extract `def _cached_token_path() -> Path: return Path.home() / ".cache" / "huggingface" / "token"` and have `_resolve_token` call it, or support `HF_TOKEN_PATH`/`HF_HOME` overrides like `huggingface_hub` does — then plain `monkeypatch.setenv` suffices.

## Gaps in the observations

- **Two greps are provably wrong**: `find_path_home_usage` (`Path\.home\(\)|pathlib\.Path\.home`) returned 0 matches even though `reasons/hf.py:21` visibly calls `Path.home()`; `find_existing_isolation_patterns` (`monkeypatch|tmp_path|autouse`) returned 0 despite all three appearing in the shown files. Rely on the file contents, not those two searches.
- `tests/test_import_hf.py` was never read in full — only lines 64/68/76/81. Since `import_hf` funnels into `_resolve_token`, whether those tests also redirect `Path.home()` (and mock `urlopen`) is the highest-priority unknown.
- `reasons/api.py` around line 2428 is visible only as a docstring; the actual token pass-through and the `"token required"` raise (message at `api.py:2440`) aren't shown.
- No code writing the token file was observed; if a `login` command exists, the "modify" risk becomes real — the `HOME`-redirect fixture covers it either way.

## Topics to Explore

- [file] `tests/test_import_hf.py` — Only grep snippets are visible; verify whether its HF_TOKEN setenv/delenv tests also redirect `Path.home()` and mock `urlopen`, since `import_hf` funnels into `_resolve_token`.
- [function] `reasons/hf.py:_resolve_token` — The three-layer fallback that any isolation must cover; the natural seam for an `HF_TOKEN_PATH` env override.
- [function] `reasons/api.py:import_hf` — Docstring at line 2428 promises env/cached fallback; trace how the token parameter propagates to `download_network` and where the `"token required"` error (line 2440) is raised.
- [general] `pathlib-home-patching-mechanics` — Trade-offs between `HOME`/`USERPROFILE` env redirection, class-attribute patching of `Path.home`, and module-attribute swaps like `monkeypatch.setattr("reasons.hf.Path", ...)`.
- [general] `huggingface-hub-token-conventions` — How `huggingface_hub` resolves tokens (`HF_TOKEN`, `HF_TOKEN_PATH`, `HF_HOME`, `HUGGING_FACE_HUB_TOKEN`) so the custom resolver can align with ecosystem behavior.

## Beliefs

- `token-resolution-order-is-explicit-env-cache` — In `reasons/hf.py:_resolve_token`, an explicit token argument wins, then the `HF_TOKEN` env var (line 18), then `~/.cache/huggingface/token` via `Path.home()` (line 21); the first non-empty source is returned.
- `explicit-token-arg-bypasses-env-and-cache` — Tests passing `token="tok"` (all of `TestPublishHf`, `TestPullCommand`, `TestCreateRepo`, `TestUploadFile`) never execute the `HF_TOKEN` lookup or the `Path.home()` cache read, because `_resolve_token` returns at its first branch.
- `conftest-detects-repo-pollution-only` — `tests/conftest.py`'s sessionstart/sessionfinish guard fails the run only when new entries appear in the repository root; it cannot detect or prevent reads of the developer's real `~/.cache/huggingface/token`.
- `urlopen-patching-prevents-network-egress` — Every network-touching test in `test_hf_default_org.py` patches `reasons.hf.urlopen`, so a resolved token can only reach the captured `Request` headers, never the network.
- `path-home-patch-is-global-class-mutation` — `patch("reasons.hf.Path.home", ...)` in `test_no_token_raises` mutates the shared `pathlib.Path` class attribute, so all modules' `Path.home()` return the mock for the duration of that test.
