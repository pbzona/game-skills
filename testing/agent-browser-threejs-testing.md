# agent-browser CLI for Web and Three.js Testing

**Source skill:** `cmumlsr6m08zl07adnacecmi9`  
**Focus:** Browser automation for web apps and opaque WebGL/WebGPU canvases, using Vercel Labs' `agent-browser` CLI.

## Core workflow

The standard loop is open → snapshot/ref lookup → act → inspect errors/screenshot. CLI examples:

```sh
agent-browser open http://localhost:5173
agent-browser snapshot -i
agent-browser click @e2
agent-browser get text @e1
agent-browser screenshot page.png
agent-browser errors
agent-browser close
```

Use isolated named sessions for parallel sites, and supply launch flags on the initial launch (a running daemon may ignore new launch flags). Prefer waits tied to a meaningful state (`--fn`, text, URL, selector) over `networkidle` for apps with polling or sockets.

## Canvas and editor interaction

DOM locators cannot directly describe objects in a Three.js canvas. Evaluate app state or project a world-space point through the live camera to screen pixels, then use raw mouse movement/down/up. For drag interactions, use a sequence of move → down → stepped move → up; DOM click synthesis is insufficient for many canvas tools. Add a URL/debug hook for deterministic stepping, readiness, render counts and state inspection when you control the app.

Registered helpers:

- [`../tools/testing/canvas-drag.py`](../tools/testing/canvas-drag.py) converts canvas-relative drag coordinates to page coordinates and sends raw mouse events.
- [`../tools/testing/canvas-eval.py`](../tools/testing/canvas-eval.py) supports JSON checks for frame counts, WebGPU backend, world-to-screen coordinates, pixels and arbitrary JS expressions.

## WebGPU validation

Use `agent-browser --webgpu` for a WebGPU launch preset and verify an actual rendered frame/backend; `WebGPURenderer` can silently fall back to WebGL2. WebGPU requires a secure origin (`https`, `localhost`, or `file`). Software SwiftShader helps in Linux CI but has throughput/capture limits. Some headless platform/browser combinations render successfully but capture black canvas screenshots; in-page readback or a headed capture may be needed.

## Evidence and diagnostics

- Check uncaught exceptions after navigation and important actions.
- Capture screenshots only after a readiness/rendered-frame condition.
- Prefer app-specific readback or screenshot comparison for WebGPU; `drawImage` cannot reliably inspect a WebGPU canvas.
- Use `--if-changed` and a tolerance threshold for animated scenes, and record console/network details when failures reproduce.

## Environment notes

The `agent-browser` install downloads a compatible Chrome build; use `doctor` for setup diagnostics. Supply an alternate Chromium via `--executable-path` if installation/network policy prevents fetching its browser. On Linux, missing Vulkan/Mesa components can prevent software WebGPU; use the CLI's own diagnostics before changing the environment.

## Generated-world tests

Before rendering, run the placement model over fixed seeds covering a steep bank, dense junction, flat site and a site with no feasible route. Record preset, seed, gesture, failed invariant and coordinates. Compare canonical geometry and adjacency, not generated IDs or insertion order. Keep a failing seed as a regression.

- Replay each seed twice and again with an extra cosmetic draw. Compare sorted footprints, door coordinates and graph links; allow visual trim to vary. Assert a minimum occupied count on feasible sites so an empty world cannot pass. Bound retries on impossible sites.
- From each occupied entrance, traverse legal edges to the public destination. Check edge endpoints, landing clearances and finite travel samples. A door coincident with a landing may produce a zero-length trip: treat it as arrival before normalizing a direction.
- Try both orders of building and path placement. Reject a blocked branch after a provisional split; compare the pre/post graph, save bytes and history depth. Preview a legal drag, then an illegal tick: retain the legal preview until release, or cancel the whole gesture on Escape.
- Edit ground beneath overlapping cuts, save, reload and remove the cuts in both orders. Example: base 6, caps 4 and 3, raise base to 7. Removing the deeper cut should reveal 4, removing both should reveal 7. Rebuild the derived surface on load.
- In the browser, frame the same entrance at street height and overhead. Compare ghost and committed landing, then undo/redo and reload. Check that a real pointer can select the visible owner. Match the camera, clock, viewport and rendering backend for each pair.
