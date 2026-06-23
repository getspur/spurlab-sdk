# Port & State Patterns — reactive and decoupled apps

Load this at **Step 3** when the archetype is `interactive-decoupled` (or any app with
long-lived widget state, repeated interactions, or a frontend that reacts to data
changing over time). Skip it for simple `headless` / `vanilla-widget` render apps.

SpurLab already has the primitives the ChatGPT-Apps "interactive state sync" guidance
reaches for — the **reactive DAG** (`src/dag/`) and **versioned ports**. These patterns
say how to use them deliberately.

## 1. The port `version` is your monotonic event token

Every port frame carries a `version` counter (`frame.version` in Python,
`data.version` in TS). Use it the way ChatGPT apps use `stateVersion` / `resetCount`:
to detect "same shape, new event" updates reliably, including refresh/retry/reset where
other fields may not change. Compare the version you last rendered against the current
one instead of diffing payloads.

```ts
import { ports } from "@getspur/spurlab-sdk";

const data = await ports.read("my-port");
// data.bytes / data.mime / data.version / data.kind / data.durationSec
if (data.version !== lastRenderedVersion) {
  lastRenderedVersion = data.version;
  // re-render from the new frame
}
```

## 2. Decouple data cells from the render cell

Keep computation and presentation in separate cells:

- **data cells** fetch/compute/mutate and **write ports** — these can be **polyglot**:
  Python (`python3`), Rust (`evcxr`), Go (`gonb`), or Deno. A Python data cell can write
  a port a Deno render cell reads (cross-language is supported and tested).
- **the render cell** reads ports and focuses on presentation. The reactive DAG re-runs
  it when an upstream port changes — so the widget updates without you re-issuing a tool
  call, and without a full remount.

This is the SpurLab form of "separate data tools from render tools": data lives in the
DAG, render reacts to it.

## 3. Idempotent, retry-safe handlers

Repeated calls with the same input must not corrupt state. Reads and pure transforms
should be idempotent; a mutating tool should make its side effect explicit in its
description (see `tool-design.md`). The reactive DAG may re-run a downstream cell more
than once — design for it.

## 4. Host-less fallback for fast iteration

Where feasible, let a frontend cell degrade gracefully when host APIs are absent so you
can iterate it in a plain browser/Deno-Jupyter context: if `callTool` / `ports` are
unavailable, render from local placeholder state instead of throwing. This removes the
connector round-trip from the inner loop for pure-UI tweaks.

## Anti-patterns

- Stuffing large blobs into a tool's model-visible return instead of a port.
- Treating hidden client-side state as the source of truth for a critical action — the
  DAG/port store is the source of truth.
- Re-running compute on every render instead of letting the DAG react to a port version
  change.
