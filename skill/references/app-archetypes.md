# App Archetypes — classify before you scaffold

Load this at **Step 0**, before declaring capabilities or scaffolding. Pick **one
primary archetype** and state it. The archetype decides the scaffold template, the
typical capability set, and what validation matters most. Capabilities are a *separate*
composable axis (see `capability-recipes.md`) — they are never archetypes.

## The decision rubric

```dot
digraph archetype {
  "Does it need a UI in the app pane?" [shape=diamond];
  "headless" [shape=box];
  "Simple HTML, no components?" [shape=diamond];
  "vanilla-widget" [shape=box];
  "Reacts to port/DAG changes over time, or polyglot data cells?" [shape=diamond];
  "react-widget" [shape=box];
  "interactive-decoupled" [shape=box];

  "Does it need a UI in the app pane?" -> "headless" [label="no — agent uses its MCP tools"];
  "Does it need a UI in the app pane?" -> "Simple HTML, no components?" [label="yes"];
  "Simple HTML, no components?" -> "vanilla-widget" [label="yes"];
  "Simple HTML, no components?" -> "Reacts to port/DAG changes over time, or polyglot data cells?" [label="no, component UI"];
  "Reacts to port/DAG changes over time, or polyglot data cells?" -> "interactive-decoupled" [label="yes"];
  "Reacts to port/DAG changes over time, or polyglot data cells?" -> "react-widget" [label="no, request→render"];
}
```

## The four archetypes

| Archetype | Shape | Frontend tech | Kernels | Scaffold template |
|---|---|---|---|---|
| **`headless`** | MCP server only; the agent/user drives it via chat, no rendered UI | none | Python server | *planned* (no server-only template yet — scaffold `minimal`, then delete the frontend cell) |
| **`vanilla-widget`** | App-mode HTML output; optional thin server | plain HTML/TS on **Deno** (`deno` kernelspec) | Deno (+ optional Python) | `frontend-only` (no server) · `minimal` (with server) |
| **`react-widget`** | Polished component UI calling server tools, request→render | **anywidget + React** on Deno (`runtime.features: "anywidget-afm"`) | Python server + Deno | *planned* (scaffold `minimal`, convert the cell to anywidget) |
| **`interactive-decoupled`** | Decoupled data/render; the frontend reacts to port versions via the reactive DAG | React on Deno + **reactive DAG** | **polyglot** — Python (`python3`), Rust (`evcxr`), Go (`gonb`) data cells write ports | *planned* (scaffold `minimal`, add data cells + port-reactive render) |

`headless` is still `open_mode: "app"` — app mode is what spawns the MCP plugin. It just
has no frontend cells.

## Boundary rules

- **`vanilla-widget` absorbs the old "pure render" shape.** A no-server render app is just
  `vanilla-widget` without an `mcp_server` (the existing `frontend-only` template). There
  is no separate `render-only` archetype.
- **`react-widget` vs `interactive-decoupled`:** react-widget is single-language
  (Python) request→render through `callTool`. interactive-decoupled adds **polyglot data
  cells feeding the reactive DAG**, with render decoupled from compute. The line is "does
  the frontend react to port changes over time" — see `port-state-patterns.md`.

## Capability overlays are orthogonal

`ports`, `canvas_capture` (+`active_output_scripts`), and `artifacts_dir` ride on top of
*any* archetype. They are not archetypes. Declare them per `capability-recipes.md`.

## Worked examples (illustrative — confirm against each app's manifest)

| App | Reads as | Signal | Overlays |
|---|---|---|---|
| `app_gallery/open_design` | `vanilla-widget` (no server) | `mcp_server` absent | canvas_capture, artifacts_dir |
| `app_gallery/html_video` | `react-widget` | server + `anywidget-afm` + `ports-arrow` | ports, canvas_capture, artifacts_dir |
| `app_gallery/code-graph-workbench` | `react-widget` | server + `active_output_scripts` | — |
| `app_gallery/hello-world-data` | `react-widget` / `interactive-decoupled` | server + `anywidget-afm` + all four caps | ports, all four |

## Validation emphasis by archetype

- **`headless`** — `tools/list` succeeds; tool annotations accurate; *no* frontend cells.
- **`vanilla-widget`** — the frontend cell's last expression renders; no undeclared caps.
- **`react-widget`** — `callTool` round-trips; anywidget render ESM loads; returns
  partitioned (model-visible vs widget-only).
- **`interactive-decoupled`** — declared `ports.read` exist as DAG sources; port `version`
  discipline; render re-runs on upstream change without remount.

See `validation-ladder.md` for the full ladder.
