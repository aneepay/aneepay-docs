---
title: SDK development
description: Contribute to the aneepay-x402 package with details on repository layout, local setup, CI, publishing, and coding conventions.
---

# SDK development

How to work on `aneepay-x402` itself. For using the package, start at the
[SDK quickstart](quickstart-sdk.md).

## Layout

```text
aneepay-x402/
├── pyproject.toml            # hatchling, deps, ruff + pytest + pyright + coverage config
├── CHANGELOG.md              # Keep a Changelog, Unreleased section
├── LICENSE                   # MIT
├── README.md
├── .github/workflows/
│   ├── quality.yml           # PR lint, types, coverage, dependency-bounds matrix
│   └── publish.yml           # tag v* → gates → artifact smoke tests → PyPI
├── docs/adr/                 # architecture decision records (0001–0007)
├── scripts/smoke_install.py  # install-from-artifact smoke test (wheel + sdist)
├── src/x402_sdk/
│   ├── __init__.py           # public re-exports, __version__
│   ├── py.typed              # PEP 561 marker
│   ├── config.py             # PaymentConfig, TokenConfig
│   ├── requirements.py       # price → atomic units, builders, header codecs
│   ├── schemas.py            # vendored x402 wire-v2 models
│   ├── client.py             # /x402/merchant, /supported, /verify, /settle
│   ├── merchant.py           # merchant document models + bootstrap validation
│   ├── enforcement.py        # wire checks shared by middleware and facade
│   ├── replay.py             # ReplayStore seam, MemoryReplayStore, payment_id
│   ├── middleware.py         # require_payment(...)
│   ├── fastapi.py            # optional [fastapi] layer: X402, PaymentRoute
│   └── exceptions.py         # X402Error hierarchy
└── tests/
    ├── conftest.py           # shared config and payload fixtures
    ├── test_config.py
    ├── test_requirements.py
    ├── test_client.py
    ├── test_middleware.py
    ├── test_fastapi.py       # ADR 0001 §8 scenarios end to end
    ├── test_merchant.py      # bootstrap document validation
    ├── test_replay.py        # replay-guard semantics
    ├── test_deprecation.py   # deprecation-policy gate (ADR 0006 §5)
    ├── test_package.py
    └── test_wire_contract.py # pins the exact wire dicts
```

The package is typed (`py.typed`, full annotations) and ships type information
to mypy and pyright consumers.

## Local setup

```bash
uv sync --extra dev
uv run ruff check .
uv run ruff format --check .
uv run pyright
uv run pytest
```

`uv run pytest` enforces what CI enforces: the suite is offline, coverage is
reported for `src/x402_sdk` and must stay at or above **90%**, and any
`DeprecationWarning` is an error. A deprecation has to be wrapped in
`pytest.warns(DeprecationWarning)` and documented (ADR 0006 §5) to ship.

## CI

`quality.yml` runs on every PR that touches `src/**`, `tests/**`, `scripts/**`,
`docs/**`, `*.md`, `pyproject.toml`, or `uv.lock`, with three matrix axes:

- **Python 3.11, 3.12, 3.13, and 3.14** — the declared support matrix.
- **The `fastapi` extra** — installed through the dev extra, so the facade is
  tested on every interpreter and every dependency leg.
- **Dependency resolution** — `lowest-direct` (the exact floors in
  `pyproject.toml`, tested on 3.11 because the oldest `pydantic` has no wheels
  for the newest interpreters) and `highest` (the newest versions the declared
  upper bounds allow). Both legs call the interpreter directly instead of
  `uv run`, which would re-resolve.

## Publishing

Publishing happens on `v*` tags via `uv build` and PyPI trusted publishing
(OIDC) — no long-lived token in the repository. Before anything is uploaded,
`publish.yml` installs the built wheel and the sdist into separate clean
environments and runs `scripts/smoke_install.py`, which imports the package
from outside the checkout, checks `py.typed` and runtime metadata, and
exercises the offline offer/header path.

Dependabot updates `github-actions` and `uv` weekly.

## Conventions

- Keep `CHANGELOG.md` current: user-visible changes go under `Unreleased` as
  `Added` / `Changed` / `Fixed` / `Deprecated` (ADR 0006 §9).
- 120-column lines; Google-style docstrings with typed `Args` / `Returns` /
  `Raises`; docstring code blocks are themselves formatted.
- `extra="forbid"`-style explicitness over permissive models. Tests are exempt
  from docstring, annotation, `assert`, and magic-value rules.
- Adding a field to the wire contract means editing `src/x402_sdk/schemas.py`
  **and** `tests/test_wire_contract.py` in the same commit. The contract test is
  the review gate that keeps the SDK aligned with the facilitator.
- Architectural decisions are recorded in `docs/adr/` of the package
  repository (`0001`–`0007`: layers, settlement and replay, bootstrap, wire
  vendoring, errors and observability, versioning, security model).

## Related sections

- [Behavior and caveats](behavior.md) — the contract a change must preserve.
- [Testing](testing.md) — the offline test seams.
- [SDK reference](sdk-reference.md) — the public surface under compatibility.
