# Spur App SDK

This directory is the **source of truth** for the open-source Spur App SDK.
On release tags it is mirrored to a public repository (Apache-2.0 license).

## Install

Python installs from the PyPI distribution named `spurlab-sdk`, but the import
package is `spur_app`:

```sh
python -m pip install spurlab-sdk
```

```python
from spur_app import App
```

TypeScript/Deno installs from JSR as `@getspur/spurlab-sdk`:

```sh
deno add jsr:@getspur/spurlab-sdk
```

```ts
import { callTool, display, capture, ports } from "@getspur/spurlab-sdk";
```

For npm-based projects, install the same public package name:

```sh
npm i @getspur/spurlab-sdk
```

Distribution names and import names intentionally differ: `spurlab-sdk`
is the Python package distribution, while `spur_app` is the Python module;
`@getspur/spurlab-sdk` is both the TypeScript package name and import specifier.

The canonical source remains this `sdk/` directory in `spur-notebook`. Release
automation mirrors it to `getspur/spurlab-sdk` and publishes the PyPI and JSR
packages from that mirror; the mirror is a release artifact, not a second source
of truth.

See the design specs for full context (internal monorepo paths; not present in the public mirror):
- `docs/superpowers/specs/2026-06-10-app-platform-contract-design.ipynb` — App Platform Contract
- `docs/superpowers/specs/2026-06-10-spur-app-sdk-design.ipynb` — Spur App SDK design

## Directory layout

| Path | Status | Description |
|---|---|---|
| `typescript/` | exists | `@getspur/spurlab-sdk` TypeScript/Deno SDK |
| `python/` | exists | `spur_app` Python SDK |
| `skill/` | exists | Bundled Claude skill for SDK consumers (`SKILL.md`) |
| `docs/` | exists | Concept documentation (7 pages: dev-loop, manifest, port-store, python-sdk, typescript-sdk, versioning) |
| `schema/` | exists | `spur-app.schema.json` — canonical JSON schema for the app manifest |
| `fixtures/` | exists | Golden conformance fixtures (see below) |
| `llms.txt` | exists | LLM-readable SDK summary for agents building Spur Apps |
| `examples/` | planned | Example Spur Apps |

## Fixture lockstep rule

`sdk/fixtures/port-store/` is a byte-for-byte copy of
`fixtures/port-store/`.  These golden files pin the
wire format that the Rust `PortStore` writer produces and that SDK language
readers must parse.

**The two directories must always be identical.**  CI enforces this via
`scripts/check-sdk-fixture-lockstep.sh` (INV-SDK-F1 in `.github/workflows/lint-invariants.yml`)
(internal monorepo paths; not present in the public mirror).

If you change the Rust port-store wire format, regenerate the SDK copy and
update any SDK reader tests before committing:

```sh
cp -R fixtures/port-store/. sdk/fixtures/port-store/
```

If you change the SDK copy directly, sync it back to the Rust side and update
the Rust round-trip test in `tests/`.
