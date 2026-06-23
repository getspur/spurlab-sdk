# Dev Loop — init / dev / doctor / pack / publish

This page documents the Spur app development loop. Some tools are already
available; others are planned for upcoming tasks. The table in each section
shows the real path to use today vs the planned front door.

## Status summary

| Step | Today (agents) | Planned | Task |
|------|----------------|---------|------|
| Init / scaffold | `notebook_app_init` (EXISTS) | `spur app init` | U5 |
| Dev (hot-reload) | N/A | `spur app dev` | U5 |
| Doctor | `notebook_app_doctor` (EXISTS) | same | — |
| Pack to .spurapp | `notebook_app_pack` (EXISTS) | `spur app pack` | U5 |
| Install / test | `notebook_import_spur_app` (EXISTS) | same | — |
| Publish | `notebook_app_pack` + manual | `spur app publish` | U5 |

## 1. Init / scaffold

### Today: notebook_app_init

```json
{ "app_root": "/abs/path/to/new-app", "name": "my-app", "template": "minimal" }
```

Scaffolds a doctor-green app structure from a template. Only `app_root` is
required; `name` defaults to the `app_root` directory name and `template` to
`"minimal"`. Returns `{ ok, app_root, name, template, files[], next_steps[] }`
and refuses to overwrite existing app files.

Templates (one per app model type — the registry lives in
`src/spur_app/scaffold.rs`; adding a new model type is one
new registry entry):

| Template | What you get |
|----------|--------------|
| `minimal` | Python MCP server on the `spur_app` SDK (`server/main.py`, `server/requirements.txt`), a TypeScript frontend cell on the vendored TS SDK (`sdk/call_tool.ts`, `sdk/wire.ts` — byte-identical to `sdk/typescript/src/`), `skill/SKILL.md`, and pytest tests via `spur_app.testing`. |
| `frontend-only` | No MCP server: entry notebook with an HTML-output frontend cell plus `skill/SKILL.md`. Add a server later by editing `spur-app.json`. |

The generated structure for `minimal`:

```text
my-app/
  spur-app.json         # manifest (see docs/manifest.md)
  app.ipynb             # entry notebook
  server/
    main.py             # Python MCP server using spur_app
    requirements.txt    # mcp + spur_app (monorepo-relative path or TODO(U7))
  skill/
    SKILL.md            # app-specific agent skill
  sdk/
    call_tool.ts        # vendored TS SDK (declared in manifest "sdk")
    wire.ts
  conftest.py           # re-exports spur_app.testing.fake_port_store
  tests/
    test_app.py         # pytest tests, zero hand-written protocol code
```

When the app root is inside a spur checkout, `server/requirements.txt` gets the
monorepo-relative `sdk/python` path (the `app_gallery/html_video` pattern);
elsewhere it falls back to `mcp>=1.0.0` plus a `TODO(U7)` comment until
`spurlab-sdk` is on PyPI.

The reference app `app_gallery/html_video/` remains the worked example of the
same structure at full scale.

### Planned: spur app init (U5 CLI)

```sh
spur app init my-app --template minimal
```

Talks to a running daemon when available; otherwise invokes the same Rust core
directly. Not yet shipped.

## 2. Dev (hot-reload)

### Today

No hot-reload tooling. To iterate:
1. Edit server files.
2. In the notebook daemon: close and reopen the app in app mode.

### Planned: spur app dev (U5 CLI)

Opens the app against a live daemon with plugin hot-restart on server-file change.

## 3. Doctor

`notebook_app_doctor` exists today. Pass the app root path or entry notebook path:

```json
{ "path": "/abs/path/to/my-app" }
```

Returns `{ "ok": bool, "level_reached": number | null, "findings": [...] }`:

```json
{
  "ok": false,
  "level_reached": 0,
  "findings": [
    { "check": "manifest", "level": "pass", "ladder_level": 0, "message": "...", "location": "spur-app.json" },
    { "check": "skill:tool:phantom_tool", "level": "fail", "ladder_level": 2, "message": "HARD-GATE tool \"phantom_tool\" is referenced in skill but absent from both the notebook MCP tool registry and the plugin's tools/list", "location": "skill/SKILL.md" }
  ]
}
```

`ok` is `true` only when no finding has `level: "fail"`. `level` is severity
(`"pass"` | `"warn"` | `"fail"`); `ladder_level` is the validation ladder level
for that finding. `level_reached` is `null` when Level 0 fails, `0` when static
checks pass but a doctor-level check fails, and `2` when doctor is green.

**Run doctor before every pack.** A `fail`-level finding must be resolved before
packing. The doctor gate is the primary mechanism that prevents skills drifting
to phantom tools.

### What doctor checks (v1)

1. Manifest parses and `schema` is `"spur.app/v1"`; `entry_notebook` exists.
2. Every declared capability is known and grantable on this host.
3. Declared `capabilities.ports.read` names exist as DAG sources in the entry notebook.
4. Plugin spawns and `tools/list` succeeds.
5. Skill file at `manifest.skill` path exists; every tool name in its HARD-GATE block is in the live tool surface (plugin tools + notebook MCP tools).
6. Port store reachable at `SPUR_PORTS_ROOT`; fixtures version compatible.
7. `runtime.features` present → warn deprecated.
8. `archetype` absent → warn for legacy manifests; when present, shape must match:
   `headless` has no frontend cells, `react-widget` has anywidget, and
   `interactive-decoupled` has DAG source cells for declared `capabilities.ports.read`.

## 4. Pack

### Today: notebook_app_pack

```json
{
  "notebook_path": "/abs/path/to/my-app/app.ipynb",
  "output_path": "/abs/path/to/my-app.spurapp",
  "name": "my-app",
  "widget_assets": [],
  "include_port_snapshots": false
}
```

Only `notebook_path` and `output_path` are required. Optional: `name` (app name
override), `widget_assets` (list of widget JS/CSS paths), `include_port_snapshots`
(bool; bundles the current port store snapshot). There is no `dependency_roots`
parameter — the packer discovers lock files from the notebook's parent directory.

`notebook_app_pack` runs `notebook_app_doctor` first and refuses to pack when any
finding has `level: "fail"`. When doctor is green, it delegates to the canonical
`notebook_export_spur_app` packer, which:
- Bundles `app.ipynb` as `app.ipynb` in the archive.
- Collects widget assets (JS/CSS) into `widgets/<hash>.<ext>`.
- Discovers and bundles dependency lock files (`uv.lock`, `requirements.txt`,
  `deno.lock`, etc.) from the notebook's parent directory into `env/`.
- Generates `spur-app.json` from the notebook's metadata.
- Writes a zip archive with the `.spurapp` extension.

**Never simulate the packer yourself.** The fixture-lockstep invariant
(`INV-SDK-F1`) ensures only the canonical Rust packer (`spur_app::archive`)
produces a valid archive. App tests that hand-roll a `.spurapp` are wrong.

`notebook_export_spur_app` remains available as the lower-level canonical exporter
for code that intentionally needs the primitive directly.

### Planned: spur app pack (U5)

Will provide the CLI front door for the same gated pack flow.

## 5. Install / test the pack

```json
{ "path": "/abs/path/to/my-app.spurapp" }
```

`notebook_import_spur_app` extracts the bundle into a content-addressed cache
(`~/.spur/apps/sha256-<hash>/`) and returns the extracted root and notebook path.
The extracted app can then be opened in app mode.

## 6. Publish

### Today

1. Pack: `notebook_app_pack` as above. It runs doctor first and requires green status.
2. Distribute the `.spurapp` file manually.

### Planned: spur app publish (U5)

Pack + checksums + doctor gate in one command. Will integrate with a future app
registry (not in scope for v1).
