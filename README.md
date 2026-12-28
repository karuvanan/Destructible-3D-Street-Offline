# Destructible 3D Street Offline

**A zero-dependency, single-file WebGL2 destruction sandbox and photo-based street builder.**

纯离线 3D 全场景可破坏模拟器与多建筑街景重建系统

[English](#overview) · [简体中文](#中文说明) · [Developer handoff](Handoff2.md) · [HTML source](destructible_3d_street_offline_V2.html)

**Current version:** V2 — No Flight Smoke  
**Project status:** Prototype / active development  
**Runtime dependencies:** None

---

## Overview

Destructible 3D Street Offline is an experimental browser-based 3D game and street-building tool. It combines an original lightweight rendering and physics engine with a photo-driven building editor.

The entire playable application is contained in one HTML file. It uses native **WebGL2**, JavaScript, GLSL, Canvas and the Web Audio API, without Three.js, Babylon.js, external CDNs, a backend server or a build step.

Explore a procedural two-storey villa, interact with destructible structures and street furniture, or construct a custom street by mapping photographs onto the four sides of multiple buildings.

> **Design goal:** A self-contained, editable 3D environment in which damage accumulates, openings remain traversable and unsupported structures can collapse — rather than a static scene or simple voxel demo.

## Features

| Module | Description |
|---|---|
| Native rendering | Handwritten WebGL2 rendering pipeline, matrix math, geometry, textures, lighting and distance fog |
| Destructible structures | Localized damage, cumulative destruction, irregular debris and approximate structural collapse |
| Structural support | Breadth-first search (BFS) over a connectivity graph, with a spatial grid for nearby-object queries |
| Player movement | First-person and third-person cameras, mouse aiming, walking, running, jumping and approximate collision handling |
| Villa mode | Procedural two-storey villa with walls, windows, doors, columns, balcony, pitched roof, stairs and simplified furniture |
| Street mode | Multiple configurable buildings, four independent photo uploads, procedural floors and supporting columns |
| Street environment | Destructible cars, streetlights, fire hydrants and trees, plus roads and sidewalks |
| Building editor | Rename, select, remove, reposition, rotate, resize and focus the camera on buildings |
| Visual effects | Projectile flame trails, impact fire and smoke, and debris retaining source material or texture |
| Offline audio | Synthesized launch, explosion and glass-breaking effects with optional sound toggle |
| Configuration | Import/export individual buildings and complete street layouts as JSON with embedded photo data |

**V2 visual-effects rule:** The launcher and projectile flight do not generate black smoke. Flame trails and impact smoke remain enabled.

## Quick start

### Requirements

- A desktop browser with WebGL2, Pointer Lock and Web Audio support.
- Chrome or Edge recommended; graphics acceleration should be enabled if available.
- Keyboard and mouse.

### Run locally

1. Download [`destructible_3d_street_offline_V2.html`](destructible_3d_street_offline_V2.html) from this repository. On GitHub, download the actual HTML file rather than copying the rendered source view.
2. Save it to your computer.
3. Double-click the file to open it in your browser.
4. Click the 3D canvas to start controlling the scene.

No internet connection, installation, package manager, API key, local web server or compilation is required at runtime.

> For development or troubleshooting, open the HTML in a code editor. The GitHub source view itself is not the playable application.

## Controls

| Input | Action |
|---|---|
| W / A / S / D | Move |
| Shift | Run |
| Space | Jump |
| Mouse | Look around |
| Left mouse button | Launch a virtual projectile |
| V | Toggle first-person / third-person view |
| R | Restore the current scene |
| Esc | Release mouse lock and return to the editor |
| Sound toggle | Enable or disable synthesized effects |

The first click on the canvas requests mouse lock and initializes audio, subject to browser permissions.

## Scene modes

### 1. Villa

The default scene loads automatically and contains a two-storey procedural villa, street facilities and a road.

Its wall segments, floors, support columns, roof and furniture are represented by independent structure cells. Damage is accumulated by individual cells; cleared openings can be traversed, and unsupported sections can become dynamic bodies.

### 2. Street Builder

Create a custom streetscape by adding and configuring multiple buildings.

1. Select **街景模式** (Street Mode) or add a building.
2. Upload front, left, right and rear façade photographs as needed.
3. Adjust the building dimensions, floor count, relief depth, coordinates and rotation.
4. Add more buildings and use the focus button to navigate between them.
5. Export the selected building or the complete street layout as JSON.

Buildings without photographs use procedural façades. Missing sides can use simplified geometry. For better results, use clear, approximately front-facing photographs with limited perspective distortion.

#### Building parameters

| Parameter | Range | Default |
|---|---:|---:|
| Width | 8–40 m | 18 m |
| Depth | 8–40 m | 15 m |
| Height | 6–32 m | 14 m |
| Floors | 1–8 | 3 |
| Façade relief | 0.5–4.0 | 1.8 |
| X / Z position | −80 to +80 m | 0 m |
| Y-axis rotation | −180° to +180° | 0° |

The current editor allows up to 24 buildings. Actual interactive performance depends on scene complexity and hardware.

## Technical architecture

```mermaid
flowchart TD
    UI[HTML / CSS and Editor UI] --> Scene[Villa and Street Scene]
    Photo[Local Façade Photos] --> Analyze[Canvas Pixel Analysis]
    Analyze --> Scene
    Config[JSON Import / Export] <--> Scene
    Scene --> Cells[StructureCell Geometry and Materials]
    Cells --> Grid[Spatial Grid and Connectivity Graph]
    Player[Player Input and Camera] --> Interact[Game Interaction and Collision]
    Interact --> Cells
    Grid --> BFS[BFS Support Evaluation]
    BFS --> Physics[Approximate Rigid Body Simulation]
    Physics --> Render[Native WebGL2 Rendering]
    Cells --> Render
    Interact --> FX[Particles and Web Audio Effects]
    FX --> Render
    Player --> Render
```

### Core components

| Component | Main implementation |
|---|---|
| Matrix library | `Mat4`, `rotateVecByEuler()` |
| Rendering | GLSL ES 3.00 shaders, VAO geometry and `drawMesh()` |
| Scene data | `StructureCell`, `streetBuildings` |
| Structure graph | `buildConnectivityGraph()`, `evaluateStructuralIntegrity()` |
| Scene generation | `buildVillaScene()`, `instantiateSingleBuilding()`, `addStreetEnvironment()` |
| Player and collisions | `playerPhysics()`, `horizontalStep()`, `rayAABBIntersect()`, `rayCellIntersect()` |
| Dynamic contacts | `rigidContact()`, `resolveDynamicContacts()` |
| Photo processing | `compressImageToDataUrl()`, `loadFaceFromDataUrl()` |
| Configuration | `importConfigFile()`, `downloadJson()` |
| Main loop | `renderLoop()`, `requestAnimationFrame()` |
| Diagnostics | `window.streetDiagnostics()` |

### Photo-based reconstruction

The current implementation uses an **approximate 2.5D / 3D façade reconstruction technique**, not full photogrammetry or learned 3D reconstruction.

```text
Local façade photograph
          |
          v
Image decoding + Canvas resizing
          |
          v
Top-connected sky detection
          |
          v
Brightness / contrast analysis
          |
          v
Façade mesh cells + cropped UV texture segments
          |
          v
Procedural internal floors and columns
          |
          v
Editable, destructible building
```

The image is divided into façade regions. Texture coordinates preserve the appearance of the source photograph, while brightness and contrast provide approximate relief. A sky-color heuristic removes some sky regions along the upper boundary.

This approach runs entirely on the client, but it cannot infer accurate real-world depth, reconstruct hidden geometry or guarantee correct sky segmentation.

## Project structure

```text
destructible-3d-street-offline/
├── README.md
├── Handoff.md
└── destructible_3d_street_offline_V2.html
```

- [README.md](README.md) — project overview and user instructions.
- [Handoff.md](Handoff2.md) — detailed development history, architecture, JSON examples, known limitations, verification plan and Codex continuation prompt.
- [destructible_3d_street_offline_V2.html](destructible_3d_street_offline_V2.html) — the complete application, including the rendering engine, physics, UI, textures and audio.

The final distributable remains a single HTML file. Additional documentation or optional development tests are not required to play.

## Save and share street layouts

The editor supports JSON format version `2.0`.

| Format | Use |
|---|---|
| `single-street-building` | Export a selected building or import and append a building |
| `multi-building-street-layout` | Export all buildings or restore a street layout after confirmation |

The JSON contains building names, dimensions and placement, plus local photo data encoded as data URLs. This makes layouts portable without a separate texture directory. Current exports store building configuration, not live destruction progress or ongoing physics state.

## Development and validation

Press F12 in the running application and enter:

```js
window.streetDiagnostics()
```

The diagnostic object includes scene mode, building and structure counts, destroyed and collapsed counts, debris, particles, WebGL2 context status, shader-link status, finite-value checks and FPS.

If the scene does not start:

- Open the downloaded file directly in Chrome or Edge, outside an embedded preview.
- Check the browser console for the first JavaScript or WebGL error.
- Verify that WebGL2 and graphics acceleration are available.
- If sound is unavailable, click the canvas and check whether the audio context is allowed to resume.

### Test status

| Test | Status |
|---|---|
| HTML structure and JavaScript syntax | Passed |
| Vertex / fragment shader compilation and linking | Passed in Mesa OpenGL ES software testing |
| Default-scene initialization | Passed in JavaScript runtime simulation |
| Structure connectivity and collapse | Passed in runtime simulation |
| Wall collision and traversable openings | Passed in runtime simulation |
| Debris, particles, and destructible street facilities | Passed in runtime simulation |
| Multi-building creation and JSON import paths | Passed in runtime simulation |
| No-flight-smoke source check | Passed |
| Full live Chrome / Edge visual, audio and FPS assessment | Pending real-browser validation |

The previous verification used native shader compilation and a Node.js mock DOM/WebGL environment. It did **not** constitute full end-to-end testing in a real browser. See [Handoff.md](Handoff2.md) for the complete test history and acceptance checklist.

## Roadmap

- [ ] Complete interactive browser verification and collect real GPU performance results.
- [ ] Improve player collision, camera clipping and stair traversal.
- [ ] Refine support connectivity, dynamic contact resolution and debris stability.
- [ ] Improve façade masking, texture mapping, and building detail.
- [ ] Optimize large streets through culling, geometry batching and resource management.
- [ ] Improve editor usability while preserving the offline single-file distribution.
- [ ] Extend repeatable regression tests and maintain backward-compatible JSON files.

These are planned improvements, not features already verified or released.

## Limitations and scope

This is a lightweight experimental game engine, not a structural engineering simulator, production physics engine or professional 3D scanning system.

- Structural support is approximated through connectivity, not engineering-grade load or stress analysis.
- Collisions and dynamic rigid-body behavior are simplified.
- Image-based geometry relies on heuristics rather than actual 3D depth measurements.
- Complex scenes may require further performance optimization; 24 buildings is an editor limit, not an FPS guarantee.
- Desktop keyboard-and-mouse use is the primary target.

## License

A license has not yet been specified. The repository owner should add an explicit `LICENSE` file before granting reuse, modification or redistribution rights.

## 中文说明

### 项目介绍

这是一个基于原生 WebGL2 编写的原创 3D 全场景可破坏游戏 Demo，同时也是一个多建筑照片街景重建及布置工具。

项目的核心特色不是引入现有游戏引擎，而是在**单一 HTML 文件内自行实现 3D 数学库、渲染管线、结构连通性、轻量物理、建筑编辑和音效系统**。无需服务器、第三方 CDN、Three.js 或任何外部运行时依赖，下载后即可在支持 WebGL2 的浏览器中离线启动。

### 主要功能

- 两层可破坏别墅：墙、窗、门、承重柱、楼板、阳台、斜瓦顶、楼梯及家具。
- 基于 BFS 的结构支撑与坍塌算法、空间网格索引及不规则碎块。
- 第一／第三人称切换，WASD 移动、奔跑、跳跃、鼠标控制及游戏内发射。
- 四面建筑照片独立上传，顶部天空识别，基于像素亮度与对比度的近似立面凹凸生成。
- 多栋街道建筑拼接；支持名称、尺寸、楼层、位置、旋转及摄像机聚焦。
- 可破坏汽车、路灯、消防栓、行道树。
- 命中火焰、黑烟、碎块及 Web Audio API 合成音效。
- 单栋建筑及整条街道 JSON 导入导出。

**最新 V2 修改：发射器与飞行过程中不产生黑烟；保留尾焰及命中爆炸效果。**

### 启动与操作

下载 [`destructible_3d_street_offline_V2.html`](destructible_3d_street_offline_V2.html)，直接双击使用 Chrome 或 Edge 打开，点击 3D 场景锁定鼠标。

- WASD：移动；Shift：奔跑；Space：跳跃。
- 鼠标：控制视角；左键：发射游戏内弹体。
- V：切换视角；R：重置及修复；Esc：释放鼠标。
- 使用街景建筑面板上传照片、添加建筑、调整参数、保存或导入 JSON。

### 开发说明

项目已通过 JavaScript 语法检测、真实 OpenGL ES 着色器编译与链接测试，并完成模拟运行环境中的初始化、破坏、坍塌及多建筑配置测试。

真实浏览器下的完整画面、声效、帧率及照片效果仍需进一步验证。Photo-to-3D 属于照片纹理和像素分析的近似重建，并不等同于摄影测量或真实 AI 深度重建。

更多开发细节、原始问题、最新修改记录和 Codex 接手说明，请阅读 [Handoff.md](Handoff2.md)。

---

**Destructible 3D Street Offline · V2**  
Native WebGL2 · Custom lightweight game physics · Single-file offline architecture
