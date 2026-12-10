---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Determine whether `network` is a real module and whether `README.md:183` is a meaningful reference or just the English noun.

## Assessment

`network` **is a real module** in this codebase, but `README.md:183` is **not a meaningful reference to that module**.

### Is `network` a real module?

Yes. The canonical module is:

- `reasons/network.py` — 1002 lines, defines `class Network`, the core TMS dependency network data structure.
- `Network.__init__` contains `self.nodes`, `self.nogoods`, `self.repos`, `self.log`, and `self.meta`.
- The module imports `Node`, `Justification`, and `Nogood` via a relative package import: `from . import Node, Justification, Nogood`.
- Tests import it directly, e.g. `tests/test_network.py:6`:
  - `from reasons.network import Network`
- The import search found 27 matching references, including many test files and the compatibility shim.
- `reasons_lib/network.py:1-2` explicitly says:
  - `"""Backwards-compatibility shim — use ``from reasons.network`` instead."""`
  - `from reasons.network import *`
  
So the real import path is `reasons.network`, and `reasons_lib.network` is only a compatibility shim.

### Is `README.md:183` a reference to `network`?

No. The direct search for `network` in `README.md` found only three occurrences:

- `README.md:3` — “Tracks beliefs as nodes in a dependency network...”
- `README.md:186` — “| `reasons export` | Export network as JSON |”
- `README.md:231` — “the network's own justifications and nogoods.”

`README.md:183` is not among them. The surrounding context shows line 183 is inside a CLI command table, so it is meaningful README documentation for a command, but it is **not a `network` module reference**. If someone intended the nearby `network` mention, the actual line is `README.md:186`, and there `network` is the English/domain noun meaning the TMS dependency network, not the Python module.

In short:

- `reasons.network` is a real Python module.
- The README’s uses of “network” are domain-language uses of the noun.
- `README.md:183` is likely a line-number mismatch if it was cited as evidence for a `network` module reference.

## Topics to Explore

- [file] `reasons/network.py` — Core TMS implementation; contains `Network`, propagation, retraction, and dependency handling.
- [function] `reasons/network.py:Network.add_node` — Shows how nodes are created and how antecedents/outlist members become dependents.
- [file] `reasons_lib/network.py` — Backwards-compatibility shim proving `reasons.network` is the canonical import path.
- [file] `tests/test_network.py` — Exercises `Network` behavior directly and confirms the module’s public API.
- [general] `README-line-number-verification` — Check whether references to README lines 183 vs. 186 are off by a line or two.

## Beliefs

- `reasons-network-module-exists` — `reasons/network.py` exists and defines `Network`; `tests/test_network.py:6` imports it via `from reasons.network import Network`.
- `reasons-lib-network-is-shim` — `reasons_lib/network.py` re-exports `reasons.network` for backwards compatibility.
- `readme-line-183-is-not-network-mention` — The README `network` search returns only lines 3, 186, and 231, not line 183.
- `readme-network-uses-are-domain-nouns` — The README occurrences at lines 3, 186, and 231 refer to the TMS dependency network, not a Python module import.
- `network-module-imported-across-tests` — The import search found 27 matches, including the shim and 25 test files importing `from reasons.network import Network`.
