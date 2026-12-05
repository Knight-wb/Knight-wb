# Hi, I'm Knight

Building engineering software and developer tools at the intersection of **AI agents**, **chemical process simulation**, and **computational geometry**.

## Open-Source Engineering Tools

### [`aspen-cad-bridge`](https://github.com/Knight-wb/aspen-cad-bridge) — Aspen Plus × AutoCAD Agent Tooling
- **`aspen-bridge`** (`Python`): Persistent Windows STA COM daemon, 15-tool MCP server, and 17-command CLI (`aspen-ctl`) for Aspen Plus (`V8.8`–`V15+`, verified on `V14.0`), sensitivity sweeps, convergence recovery diagnostics, NSGA-II process optimization, and Dynamics/EDR COM bridging.
- **`autocad-bridge`** (`C# .NET 4.5` + `Node.js`): 4-tier CAD execution router (Live ObjectARX HTTP bridge -> `accoreconsole.exe` -> standalone `.NET` engine -> pure Node.js DXF fallback), 8 MCP tools, spatial overlap auditing, clean DXF/PNG rendering, and an in-AutoCAD DPAPI-encrypted AI studio (`CPSTUDIO`) supporting OpenAI-compatible endpoints including xAI Grok (`https://api.x.ai/v1`).
- *(A separate closed-source orchestration layer integrates both bridges for end-to-end chemical flowsheet synthesis and multi-sheet drafting workflows.)*

### [`tpmsstudio`](https://github.com/Knight-wb/tpmsstudio) — Parametric TPMS Lattice CAD & WebGL2 Workbench
- Analytical implicit distance fields and exact gradients across 9 lattice topologies (`Gyroid`, `I-WP`, `Diamond`, `Primitive`, `Neovius`, `F-RD`, `Split P`, `Lidinoid`, `BCC`).
- 14-step iso-density bisection solver, watertight Snap Marching Cubes + Taubin smoothing, directed half-edge manifold audit (`0` open edges), and 1:1 millimeter binary STL export.
- Three-layer zero-DOM Three.js (`r147`) WebGL2 viewport with Web Worker buffer transfers, stencil solid cross-section caps, surface probe raycasting, and an optional PyWebView2 desktop wrapper.
- *(Built on top of an open geometry core; specialized multi-physics homogenization and Abaqus research modules remain in a private repository.)*

## Stack

`Python` · `C# (.NET ObjectARX)` · `Node.js` · `Three.js / WebGL2` · `Windows COM` · `MCP Servers` · `Aspen Plus` · `AutoCAD`

## Elsewhere

- X: [@DrWang0908](https://x.com/DrWang0908)
- YouTube: Knight-AIMASTER
