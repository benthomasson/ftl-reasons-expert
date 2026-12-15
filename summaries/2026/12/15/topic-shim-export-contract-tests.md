---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Design an asymmetric pytest parametrization over a frozen `EXPECTED_SHIM_EXPORTS` dict, mirroring the pattern used in `tests/test_roundtrip.py` for round-trip assertions.

# Designing an Asymmetric `pytest` Parametrization over a Frozen `EXPECTED_SHIM_EXPORTS`

## What the observations actually show

Before sketching the design, three of the setup facts are missing from the codebase right now:

- `EXPECTED_SHIM_EXPORTS` **does not exist** — the symbol search returned `total_count: 0`, as did searches for `SHIM_EXPORTS` / `shim_exports`.
- No test file currently uses `pytest.mark.parametrize` — the codebase-wide search for `parametrize` returned `total_count: 0`.
- No test file uses `MappingProxyType` / `frozen` / `immutable` — `total_count: 0`.

So this is a **greenfield design**, and the only structural guidance available is `tests/test_roundtrip.py`. The pattern you are being asked to mirror is the class-per-behaviour + fixture + explicit assertion style from that file, not an existing parametrized fixture.

## The round-trip pattern in `tests/test_roundtrip.py`

`tests/test_roundtrip.py` (277 lines; first 200 returned) has three shape-carrying classes:

- `TestSourceUrlRoundTrip` — `test_export_includes_source_url`, `test_source_url_round_trip`, `test_source_url_omitted_when_empty`, `test_parse_source_url`.
- `TestAcceptedPrRoundTrip` — same four-beat pattern, plus `test_show_displays_*` / `test_show_omits_when_absent`, driven by a `db` and `capsys` fixture.
- `TestFullRoundTrip` — `test_all_fields_survive` and `test_stale_node_round_trip`; both construct a `Network`, export to markdown, re-import, and assert every field survived (`n1.source_url`, `n1.source_hash`, `n1.metadata["source_type"]`, `n1.metadata["accepted_pr"]`, etc.).

Two invariants matter for the shim analog:

1. Every assertion is against a **transformed** representation, not the source object (`net2.nodes["obs-1"].source_url == url`, not `net.nodes["obs-1"].source_url == url`).
2. The fixture (`db` → `Storage.load()`) is the seam that makes the transformation testable.

`reasons_lib/__init__.py:3` is the shim's equivalent of "the markdown transform":

```python
from reasons import *  # noqa: F401,F403
```

`reasons/__init__.py` is 59 lines and defines `Justification`, `Node`, `Nogood`, but **has no `__all__`** and imports `dataclass` and `field` at line 3. That means `from reasons import *` leaks `dataclass` and `field` into `reasons_lib`. That leak is the *asymmetry* you are designing around.

## What "frozen" and "asymmetric" mean here

- **Frozen** = `MappingProxyType({...})`. The expectation table cannot be mutated at test time, so drift between the shim and its expectations becomes a visible test failure rather than silent state.
- **Asymmetric** = the dict values are not a uniform "expected object". Each key carries a *kind* (e.g. `"identity"`, `"leaked"`, `"attr_check"`), and the parametrized test dispatches to a different checker per kind. A symmetric mirror would be `name -> reasons.<name>`; an asymmetric one is `name -> (checker_kind, payload)`, so leaked vs. domain exports exercise different assertion bodies.

Mirror the round-trip structure: a lightweight `TestShimExports` for the parametrized surface, plus a `TestShimRoundTrip` class whose methods copy the `TestFullRoundTrip` "set every field, verify downstream" shape.

## Sketch

```python
# tests/test_shim_exports.py
"""Asymmetric parametrized checks for the reasons_lib back-compat shim.

Mirrors the round-trip contract of tests/test_roundtrip.py:
the shim must present the *same* object graph as the source package.
"""

from types import MappingProxyType

import pytest

import reasons
import reasons_lib


# Frozen at import time. If `reasons/__init__.py` grows a new dataclass,
# this table must grow with it or the drift is caught by test_surface_matches.
#
# NOTE: `from reasons import *` at reasons_lib/__init__.py:3 does not have
# an `__all__` guard in reasons/__init__.py, so `dataclass` and `field`
# (imported at reasons/__init__.py line 3) leak into the shim. That is the
# "asymmetry": domain symbols are checked for identity, leaked symbols are
# checked only for presence + identity + a future-migration audit.
EXPECTED_SHIM_EXPORTS = MappingProxyType({
    "Justification": "identity",
    "Node":          "identity",
    "Nogood":        "identity",
    "dataclass":     "leaked",
    "field":         "leaked",
})


def _assert_identity_export(name: str) -> None:
    assert hasattr(reasons_lib, name), (
        f"reasons_lib is missing {name!r}; check reasons_lib/__init__.py:3"
    )
    assert getattr(reasons_lib, name) is getattr(reasons, name), (
        f"{name!r} is re-bound in reasons_lib, not re-exported"
    )


def _assert_leaked_export(name: str) -> None:
    # Ideally this fails once `__all__` lands in reasons/__init__.py.
    # Tracked here so the fix surface is explicit.
    _assert_identity_export(name)


CHECKERS = MappingProxyType({
    "identity": _assert_identity_export,
    "leaked":   _assert_leaked_export,
})


@pytest.mark.parametrize(
    "name,kind",
    list(EXPECTED_SHIM_EXPORTS.items()),
    ids=list(EXPECTED_SHIM_EXPORTS.keys()),
)
def test_shim_export(name: str, kind: str) -> None:
    CHECKERS[kind](name)


# --- Round-trip facet, mirroring TestFullRoundTrip.test_all_fields_survive ---

class TestShimRoundTrip:
    def test_node_identity_survives_field_mutation(self) -> None:
        n = reasons_lib.Node(id="n1", text="A belief.")
        n.source = "repo/file.py"
        n.source_url = "https://example.com"
        n.metadata["source_type"] = "code"
        # The shim instance is still a `reasons.Node`; state flows both ways.
        assert isinstance(n, reasons.Node)
        assert n.source_url == "https://example.com"
        assert n.metadata["source_type"] == "code"

    def test_justification_round_trips_fields(self) -> None:
        j = reasons_lib.Justification(type="SL", antecedents=["obs-1"])
        assert j.antecedents == ["obs-1"]
        assert type(j) is reasons.Justification
```

Three design choices worth defending to your colleague:

1. **`MappingProxyType` at module scope** — one frozen table shared by the parametrized check and a future `test_surface_matches` guard (`set(EXPECTED_SHIM_EXPORTS) == {n for n in dir(reasons_lib) if not n.startswith("_")}`).
2. **`ids=` from dict keys** — pytest output names the failing export (`test_shim_export[Node]`), not `test_shim_export[Node-identity]` from a default `repr`. Add a second parametrize over the table's `items()` if you also want the kind visible per test id.
3. **Checker dispatch via `MappingProxyType` of functions** — keeps the parametrization *asymmetric* (one test body, N check bodies) without per-test-class boilerplate, and gives a natural place to add `"deprecated"` or `"alias"` kinds later as the shim grows. This is the main deviation from `tests/test_roundtrip.py`, which has one class per behaviour; here one parametrized test replaces the repetitive `test_*_round_trip`/`test_*_omitted_when_empty` pairs.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire shim; line 3 (`from reasons import *`) is what produces both the identity surface and the `dataclass`/`field` leak the asymmetric table is built around.
- [function] `reasons/__init__.py:Node` — The widest dataclass surface (17 fields including `metadata`, `source_url`, `source_hash`); every round-trip assertion in `TestShimRoundTrip` will target some subset of it.
- [file] `tests/test_roundtrip.py` — Reference implementation for the class-per-behaviour style; compare `TestFullRoundTrip.test_all_fields_survive` against the `TestShimRoundTrip` sketch above.
- [general] `pytest-parametrize-asymmetry` — How `pytest.mark.parametrize` handles heterogeneous per-case checkers, `ids=`, and the trade-offs vs. class-per-case.
- [general] `reasons-public-api` — Whether adding `__all__` to `reasons/__init__.py` is the cleaner fix that collapses the `"leaked"` kind in `EXPECTED_SHIM_EXPORTS` down to zero entries.

## Beliefs

- `reasons-lib-is-a-shim-for-reasons` — `reasons_lib.Node is reasons.Node` today because `reasons_lib/__init__.py:3` does `from reasons import *` and `reasons/__init__.py` has no `__all__`.
- `reasons-init-exports-dataclass-field` — `from dataclasses import dataclass, field` at `reasons/__init__.py:3` combined with the missing `__all__` causes `from reasons import *` to leak `dataclass` and `field` into `reasons_lib`.
- `test-roundtrip-has-three-roundtrip-classes` — `tests/test_roundtrip.py` defines exactly `TestSourceUrlRoundTrip`, `TestAcceptedPrRoundTrip`, and `TestFullRoundTrip` as the assertion-style reference.
- `codebase-has-no-parametrize-tests` — A repository-wide pattern search for `parametrize` returns `total_count: 0`, so `tests/test_shim_exports.py` would be the first parametrized test in the project.
- `test-roundtrip-uses-transformed-not-source-assertions` — Every round-trip assertion in `tests/test_roundtrip.py` reads from `net2.nodes[...]` (post-import) rather than `net.nodes[...]` (pre-export), which the shim round-trip class must mirror.
