# HANDOFF — 3D 全场景可破坏模拟器 & 多建筑真实街景重建系统

> 项目代号：Destructible 3D Street Offline  
> 当前基线：V2 · No Flight Smoke（V2 的第 1 次修订）  
> 交接日期：2026-12-29（Asia/Kuala_Lumpur）  
> 目标环境：Windows 本地 Chrome / Edge  
> 本文供 Codex 接手后继续开发、排查、测试与维护。

---

## 1. 项目目标与不可更改的原则

开发一个纯前端、零外部依赖、可直接双击运行的 3D 全场景可破坏游戏 Demo。它同时具备一个基于四面建筑照片的轻量级多建筑真实街景编辑器。

### 技术限制（必须保留）

- **最终交付必须是一个独立 HTML 文件，100% 离线运行。**
- 使用原生 WebGL2 API，而不是 Three.js、Babylon.js 或依赖第三方 CDN。
- 使用内部 CSS、JavaScript、GLSL Shader、Canvas 生成纹理及 Web Audio API 合成音效。
- 不依赖服务器、XAMPP、Node.js、Python、npm、在线 API 或远程字体才能运行。
- 可以使用 Node.js / Python / Playwright 等作为开发和本地测试工具，但不能成为玩家运行游戏的必需依赖。不要把工程转换为必须启动开发服务器的框架。
- 本地选择图片或 JSON 时，浏览器仅读取用户提供的文件；图片可随 JSON 内嵌，不能改成需要远程下载的资源。
- 保留用户现有的中文 UI、既有操作、建筑参数、JSON 格式及 Villa / Street 双模式。新增功能采用增量维护方式。
- 不重写无关模块，不删除已完成功能，不用伪造的场景或静态截图替代真正的 3D WebGL2 渲染。

### 视觉与游戏需求

- 不追求 Minecraft 式纯体素外观。需要墙面、门窗、阳台、楼板、瓦顶、圆柱、家具及更自然的街道设施。
- 命中后以局部破坏为主；破坏可累积，形成玩家可以穿过的开洞，而不是整面墙瞬间消失。
- 承重失效时，利用结构连通性模拟楼板、屋顶、阳台的坍塌。碎块应为不规则多面体，并继承材质或原照片纹理。
- **最新强制要求：发射器及弹体飞行过程中不产生任何黑烟。允许尾焰；命中后的爆炸火焰、黑烟、碎块、音效全部保留。** 这是用户在 V2 完成后提出的要求，后续增强粒子系统不得将其改回去。

---

## 2. 交接文件与当前版本

将以下两个文件放到 Codex 的同一个工作目录：

```text
destructible_3d_street/
├── Handoff.md
└── destructible_3d_street_offline_V2.html
```

| 文件 / 属性 | 说明 |
|---|---|
| Handoff.md | 本交接文档 |
| destructible_3d_street_offline_V2.html | 当前唯一推荐的代码基线 |
| 最新 HTML 大小 | 78,231 bytes（约 76.4 KiB） |
| 行数 | 1,716 |
| SHA-256 | `07979d556c081349942a2dd4829cbd7946875c0ae6d874d928ef487121c93911` |
| 编码 | UTF-8 |
| 配置 JSON 版本 | `2.0` |
| 初始场景 | Villa |

原始文件 `destructible_3d_street_offline.html` 和早期修订 `destructible_3d_street_offline(1).html` 曾存在严重代码缺损，**不要使用它们覆盖 V2**。

如果 Codex 工作区有用户后来修改过的版本，先检查 git diff、文件大小、SHA-256 和功能差异；以用户明确提供的最新代码为准，不能因哈希不一致而直接覆盖用户修改。

建议下一轮开发另存为 `destructible_3d_street_offline_V2_1.html` 或使用 Git 分支保存历史。当前版本的文件名仍是 V2，黑烟修订不改变 JSON schema。

---

## 3. 版本历史与原始问题

### V1：初始损坏版

用户首次打开 HTML 无反应，调查发现：

1. HTML 被重复拼接三次，多个 `<!DOCTYPE html>` 和 `<script>` 出现在同一文件。
2. 没有正常的 `</script>`、`</body>`、`</html>` 结束标签。
3. 大量乘号丢失，例如 `up[1]zz`、`cw0.98`、`(ix+0.5)cw`。
4. 大量数组和默认参数缺失，例如 `this.vel =;`、`rot =,`、`uvRect =)`。
5. Template Literal 反引号丢失，导致建筑名称、按钮标签和 JSON 导出无法解析。
6. Node.js syntax check 最先报错 `SyntaxError: Unexpected identifier 'zz'`。在 JavaScript 解析阶段已经失败，不能据此归因于显卡或 WebGL2。

### V1 更新文件

用户重新上传单个 HTML，重复问题已经消除，文件约 57 KB / 1,414 行，但 JavaScript 运算符、数组、字符串及结束标签仍存在损坏。

### V2：根据原始 Handoff 重建

恢复完整 HTML 结构和脚本，修复数学库、Shader 状态、模型几何、结构单元初始化、照片立面生成、视角及文件管理。保留原有设计，并扩充以下功能：

- 改善空间网格索引（Spatial Grid）与 BFS 连通性算法，避免大量全局两两检测。
- 加入更完整的侧向墙壁碰撞、地面/楼板接触、跳跃、台阶攀爬、旋转结构包围盒射线检测；玩家可穿过清除的墙洞。
- 改善下坠构件和碎块之间的近似动态碰撞、速度阻尼、角速度及地面接触。
- 默认别墅加入内部支柱和屋顶支撑，修复桌子无支撑的问题。
- 增加城市街道、人行道、路面标线、可破坏汽车、路灯、消防栓、行道树。
- 建筑名称重命名、建筑列表选择/删除、摄影机聚焦和传送。
- 四面图片导入、拖放图片或 JSON；参数限制、图片解码错误及 JSON 事务式导入保护。
- 增加爆炸火焰、黑烟、飞行尾焰和 Web Audio API 合成的发射、爆炸、玻璃破碎音效。
- 增加启动错误面板、WebGL context lost 提示、FPS、碎块、结构单元、坍塌和粒子统计，以及 `window.streetDiagnostics()`。

### V2 最近修订：No Flight Smoke

用户要求：“发射器不要加入黑烟效果”。

实际只删除了 renderLoop 飞行更新中的一条调用：

```js
emitParticle('smoke',r.pos,[0,.45,0]);
```

目前飞行粒子逻辑（约第 1577–1578 行）：

```js
r.trail+=dt;
while(r.trail>.026){
  r.trail-=.026;
  emitParticle('flame',r.pos,[-r.dir[0]*1.2,0,-r.dir[2]*1.2]);
}
```

`burst(pos)` 内的烟雾仍然保留。不要删除整个 `smoke` 粒子类型或爆炸模块，不要重新在 `fireRocket()` 或飞行循环添加黑烟。此修订后的语法检测通过；其他代码保持不变。

---

## 4. 使用方法和功能清单

### 游戏控制

| 操作 | 功能 |
|---|---|
| 点击 3D Canvas | Pointer Lock 锁定鼠标，首次点击启动/恢复音频 |
| WASD | 移动 |
| Shift | 奔跑 |
| Space | 跳跃 |
| 鼠标移动 | 改变水平与垂直视角 |
| 左键 | 发射虚拟游戏弹体 |
| V | 第一 / 第三人称切换 |
| R | 修复、重建当前场景 |
| Esc | 退出 Pointer Lock，回到建筑管理界面 |

### Villa 模式

启动后自动生成约 12m × 10m 的两层别墅（代码中的两层高度分别为 3.6m / 3.4m），包括细分墙体、玻璃窗、木门、楼板、圆柱、阳台、人字瓦顶、屋顶支撑、室内楼梯、简化家具，以及外部道路和街道设施。

测试初始化数值：全部结构单元约 986，包括 583 个别墅构件和 403 个街道设施构件。该数值是现有版本测试记录，不是未来版本必须恒定的指标。

### Street 模式

- 点击街景模式、增加建筑位或上传照片进入街景编辑。
- 正面、左侧面、右侧面、背面分别绑定到选中建筑。
- 允许新建多个建筑、选择、重命名、删除、聚焦。
- 可调整建筑尺寸、楼层、立面凹凸程度、位置及 Y 轴朝向。
- 重建时按配置重新生成该建筑的结构单元；参数调整可能清除该建筑此前的破坏状态。
- 目前最多 24 栋的限制；自动 X 排列是便捷起点，不保证布局不重叠，必要时手动调整。
- 切回 Villa 不应删除 Street 配置；用户可导出后保存或再次进入街景。

### 建筑参数（与 `PARAM_SPEC` 一致）

| JSON key | 含义 | 范围 | 默认值 |
|---|---|---:|---:|
| width | 宽度（m） | 8–40 | 18 |
| length | 进深（m） | 8–40 | 15 |
| height | 总高度（m） | 6–32 | 14 |
| floors | 楼层 | 1–8 | 3 |
| relief | 立面凹凸深度 | 0.5–4.0 | 1.8 |
| posX | 世界 X 坐标（m） | -80–80 | 0 |
| posZ | 世界 Z 坐标（m） | -80–80 | 0 |
| rotY | Y 轴朝向（度） | -180–180 | 0 |

`sanitizeParams()` 对参数进行数值转换、范围限制和缺失值处理；floors 四舍五入为整数。UI 旋转滑块步长为 15°，不能误把配置里的角度当弧度。

---

## 5. 内部代码架构

HTML 中包含两个内联 script：前者为错误监听，后者为主引擎。不要假定只能有一个 script；最终产物是一个 HTML 文件即可。

### 引擎启动

```text
HTML/CSS 与 DOM 创建
        ↓
错误监听、获取 WebGL2 context
        ↓
GLSL 300 es 编译、Program link、Uniform location
        ↓
Mat4 / 几何 VAO / Canvas 程序纹理
        ↓
全局状态、事件绑定、建筑与场景模块
        ↓
resizeCanvas() → buildVillaScene() → renderBuildingListUI()
        ↓
requestAnimationFrame(renderLoop)
```

### 功能定位表（V2 当前版本，重构后以函数名为准）

| 代码位置（约） | 函数 / 模块 | 作用 |
|---:|---|---|
| 1–260 | UI/CSS、错误监听、Mat4 | HTML、HUD、错误反馈、矩阵数学 |
| 278–369 | rotateVecByEuler、VS_SRC、FS_SRC、compileShader | 坐标与着色器 |
| 370–519 | createMeshVAO、buildBoxGeometry、buildCylinderGeometry、buildRockDebrisGeometry、buildSphereGeometry、createGLTextureFromCanvas | 几何及程序纹理 |
| 520–622 | StructureCell、spawnDebris | 可破坏结构与碎块 |
| 623–698 | gridKeys、nearby、buildConnectivityGraph、evaluateStructuralIntegrity | 空间索引及支撑遍历 |
| 699–802 | buildVillaScene | 默认别墅 |
| 803–990 | PARAM_SPEC、createBuildingRecord、instantiateSingleBuilding、buildConcreteSide、rebuildEntireStreet | 街景建筑 |
| 991–1091 | addStreetEnvironment、initAudio、playEffect、emitParticle、burst、updateParticles | 环境、音效和粒子 |
| 1092–1185 | player、fireRocket、rayAABBIntersect、rayCellIntersect、triggerExplosion | 玩家、虚拟弹体和命中处理 |
| 1186–1311 | toggleCameraView、resetCurrentScene、focusBuilding、sliderMap、syncUIFromBuilding、renderBuildingListUI | 建筑及视角管理 |
| 1312–1424 | compressImageToDataUrl、loadFaceFromDataUrl、uploadPhoto、downloadJson、importConfigFile | 图片与配置读写 |
| 1425–1542 | updateStats、drawMesh、horizontalStep、playerPhysics、rigidContact、resolveDynamicContacts | 渲染辅助及碰撞物理 |
| 1543–1695 | renderLoop | 游戏主循环 |
| 1696–1716 | resizeCanvas、streetDiagnostics、启动 | 初始化与诊断 |

### Mat4 与绘制

- `Mat4.create()` 返回 16 元素的 Float32Array；使用列主序。
- 核心方法：`identity`、`perspective`、`multiply`、`fromTRS`、`lookAt`。
- 世界坐标 Y 向上；无旋转的建筑正面朝 +Z；道路中心约 Z=20。
- 玩家相机使用 yaw/pitch；建筑 rotY 以度保存，生成几何时转换为弧度。
- Geometry 通过 VAO 存储 position/normal/UV，支持 Box、Cylinder、Rock、Sphere。
- 顶点 Shader 使用 `uProjView`、`uModel`、`uUvRect` 做变换与子纹理映射；法线使用逆转置矩阵。
- 片元 Shader 包含半球光、太阳方向光、颜色、贴图和相机距离雾。透明对象及粒子排序后绘制，关闭深度写入，最后恢复。
- 使用内部 Canvas 生成砖、瓦、地面等纹理；不使用 CDN 纹理。

### 数据结构：StructureCell

```js
{
  pos, size, rot, color, tex, uvRect, shape,
  hp, maxHp,
  buildingId, isGround, neighbors,
  destroyed, collapsed, bounds,
  vel, angVel, modelMat
}
```

- `pos / size / rot / vel / angVel / bounds`：三维数组；size 为完整边长，bounds 为世界 AABB 半尺寸。
- `color`：RGBA 四元素；`uvRect` 为 [u0,v0,u1,v1]。
- `tex`：WebGLTexture 或 null，JSON 中不直接序列化纹理句柄。
- `shape`：box、cylinder、sphere 或 rock。
- `neighbors`：结构构件引用数组，不是可直接序列化的 JSON 数据。
- `buildingId` 区分不同建筑和设施；默认别墅为 villa，街道设施为 prop: 前缀。
- `updateMatrix()` 同步 modelMat 及 bounds；位置或旋转变更后要同步。
- `damage()` 累积损伤；`shatter()` 标记 destroyed、创建不规则碎块。
- `convertToDynamic()` 标记 collapsed，并为失去支撑的构件建立动态状态。

### 数据结构：Street Building Record

```js
{
  id: "bldg_...",
  name: "街区建筑 #1",
  params: {
    width: 18, length: 15, height: 14, floors: 3,
    relief: 1.8, posX: 0, posZ: 0, rotY: 0
  },
  faces: { front: null, left: null, right: null, back: null },
  faceDataUrls: { front: null, left: null, right: null, back: null }
}
```

faces 存储浏览器 Image 对象；faceDataUrls 存储可导出、重新解码的压缩 data URL。重要全局状态：structureCells、activeDebris、streetBuildings、selectedBuildingId、sceneMode、rockets、explosions、particles、staticDecor、solidGrid。

### 结构连通性与物理

```text
静态构件 → Spatial Grid / 相邻构件图 → 初始接地节点
            ↓
      BFS 标记已支撑的构件
            ↓
      未能连接至地面的构件转动态状态
            ↓
      自定义重力、角速度、近似刚体接触与阻尼
```

- GRID=3，使用空间 bucket 进行 broadphase 检索；建图时相同 buildingId 才能相互连接。
- 结构图使用近似 AABB 接触、间隙容差和接地判定，不是严格的受力分析。
- `evaluateStructuralIntegrity()` 跳过已销毁及动态构件，检查地面连通性；当命中造成构件销毁时执行并刷新 solidGrid。
- 玩家碰撞由 `horizontalStep()` 和 `playerPhysics()` 处理静态构件、地面与楼板。
- `rayAABBIntersect()` 为 Slab 射线包围盒算法；`rayCellIntersect()` 将射线变换到构件局部坐标，支持旋转状态。
- `rigidContact()` 处理碎块/坍塌构件与静态表面接触；`resolveDynamicContacts()` 处理近似动态物体之间的 AABB 接触与质量加权冲量。
- 这些函数只用于虚拟游戏场景的视觉和交互模拟，不是结构工程求解器。

---

## 6. Photo-to-3D 模块（当前能力与边界）

当前技术是**图片驱动的近似 2.5D / 3D 立面生成**，不是 AI photogrammetry、NeRF、Gaussian Splatting 或真实深度估计。

```text
本地图像上传 / 配置内嵌 data URL
     ↓
FileReader → Image 解码 → Canvas 压缩（最大边约 1024 px）
     ↓
像素统计 + 顶部连通天空颜色启发式
     ↓
按立面网格生成结构单元，映射 UV 子区域
     ↓
亮度 / 对比度近似凹凸及暗窗弱材质
     ↓
为内部附加楼板和柱体网格
     ↓
生成该建筑 → 刷新连接图、碰撞与 HUD
```

- 缺省无照片时生成程序建筑；若只上传部分照片，正面使用正面或任一已有照片，其他缺失面用混凝土结构补齐。
- 天际线算法从顶部采样天空颜色、逐列分析连续天空区域，局部网格满足天空比例条件时跳过。它可能误判白墙、玻璃反光、复杂天空，且裁边以网格为单位。
- 几何深度由像素亮度与对比度启发式计算；暗色窗户只被标记为较弱结构，不保证生成真实透明玻璃或窗洞。
- 建筑照片纹理保持并在碎块中传递，但目前不等于真实纹理投影重建。
- 对损坏或过大的图像给出错误反馈；照片读取限制约 28 MiB，配置 120 MiB，data URL 有长度限制。内嵌图片通过固定的 image data URL 类型校验，不允许任意远程 URL。
- `imageTextures` 使用 WeakMap缓存 Image→WebGLTexture；后续应检验纹理显式释放、显存和反复重建时的占用。

---

## 7. JSON 兼容与导入导出协议

### 单栋配置

```json
{
  "version": "2.0",
  "type": "single-street-building",
  "name": "Kota Raya Shop 01",
  "params": {
    "width": 18,
    "length": 15,
    "height": 14,
    "floors": 3,
    "relief": 1.8,
    "posX": 0,
    "posZ": 0,
    "rotY": 0
  },
  "faces": {
    "front": null,
    "left": null,
    "right": null,
    "back": null
  }
}
```

真实文件中的 faces 可以为浏览器可解码的 `data:image/jpeg;base64,...` 等完整图片 data URL；没有照片时 null 合法。

### 整条街道布局

```json
{
  "version": "2.0",
  "type": "multi-building-street-layout",
  "timestamp": "2026-12-29T00:00:00.000Z",
  "buildings": [
    {
      "name": "Shop 01",
      "params": {
        "width": 18,
        "length": 15,
        "height": 14,
        "floors": 3,
        "relief": 1.8,
        "posX": 0,
        "posZ": 0,
        "rotY": 0
      },
      "faces": {
        "front": null,
        "left": null,
        "right": null,
        "back": null
      }
    }
  ]
}
```

导出记录建筑 name、params、faces；不保存游戏中的实时损伤、碎块和动态刚体状态。如果将来要保存破坏进度，需要另加版本化的状态字段，不能破坏当前格式。

- `downloadJson()` 生成本地 Blob 和临时 Object URL 下载。
- 单栋导入追加；已有建筑时，为它计算一个初始 X 坐标。
- Multi-building 导入先解码并验证全部图片，再确认是否替换现有街道，保留配置坐标。
- 尽量保持旧格式的可读性，未来兼容性变更需要迁移策略和测试。

---

## 8. 爆炸粒子、音效与性能限制

- `emitParticle()` 创建带 pos、vel、age、life、size、modelMat 的粒子。
- `burst()` 生成命中爆炸的火焰与黑烟。
- `updateParticles()` 更新生命期、移动、尺寸和透明度相关状态。
- 飞行尾焰仅使用 flame；**不允许发射器或飞行轨迹生成 smoke**。
- `playEffect()` 通过离线白噪声、滤波、音量包络、振荡器生成 launch、boom、glass 音效，无外部音频文件。
- Web Audio 受浏览器用户手势限制，需点击页面后启动/恢复 AudioContext；提供音效开关，不能因音频不可用而阻止游戏启动。
- MAX_DEBRIS=420，MAX_PARTICLES=650；renderLoop 限制单帧 dt；dynamic contacts 限制检查次数；DPR cap=1.5。
- 当前主要为逐物体 GL 绘制，尚未真正做到 WebGL instanced batching。较大街道需要性能实测和进一步优化。

---

## 9. 已有测试与可信度（必须如实保留）

### 已通过的检查

| 项目 | 验证手段 | 结果 |
|---|---|---|
| HTML 完整性 | 解析结构、重复 DOM id、外部资源引用 | 通过 |
| JavaScript 语法 | Node.js --check，对两个内联 script 分别检查 | 通过 |
| Shader 编译/链接 | 实际 Mesa OpenGL ES 3.2 / EGL 软件环境 | 顶点、片段 compile + link 通过 |
| 初始化及渲染调用 | Node VM + 模拟 DOM/WebGL2 | 默认 986 个结构单元，构件矩阵有限值，绘制调用执行 |
| 初始连通性 | Node VM / BFS 图检查 | 默认场景无初始孤立别墅单元，设施无初始孤立 |
| 局部破坏与粒子 | 模拟游戏命中 | 可生成碎块、粒子，清除损伤状态 |
| 玩家与墙壁 | 模拟移动碰撞 | 完整墙阻挡，清除的墙洞可通行 |
| 失去支撑 | 测试中人为将接地别墅单元标记为 destroyed，再 BFS | 530 个未销毁构件转动态坍塌状态，模拟继续保持有限值 |
| 旋转 AABB 射线 | 数值测试 | 通过 |
| 汽车破坏 | 模拟命中设施构件 | 通过 |
| 多栋、摄影机聚焦 | 模拟 API/UI 状态 | 通过 |
| 图片路径和纹理构件 | 使用模拟 Image 和 Canvas | 通过模拟，不代表真实照片视觉验收 |
| 单栋/整街 JSON 导入 | 模拟文件与异步解码 | 追加/替换路径通过 |
| 最新移除黑烟 | 仅删除飞行 smoke 调用；再次 Node --check | 通过，命中烟雾调用仍存在 |

### 未完成实机验收（重要）

原测试环境缺少可运行的 Chromium，因此**没有完成真实浏览器的画面、鼠标锁定、贴图、实际声音、用户真实街景照片、FPS 及视觉艺术质量测试**。Shader 的 OpenGL ES 软件编译是真实检查，但不能替代浏览器 WebGL2 运行验证；Node VM 模拟也不能证明真实 GPU 行为。

本文件不包含先前临时 mock 测试脚本；Codex 应在本地自行建立新的可重复测试，不能假定临时文件仍然存在。

---

## 10. Codex 接手后的第一阶段：Baseline Verification

### Step A — 保留基线与快速语法核验

1. 打开 Handoff.md 和现有 V2 HTML，确认不存在重复文档或未闭合 script。
2. 保留原版，创建新分支 / 新版本文件，避免重新生成全部 HTML。
3. 在项目目录运行以下可选的开发验证脚本，Node.js 只用于开发检查，不是运行依赖。

```js
// 在项目根目录临时建立 validate.cjs
const fs = require('node:fs');
const os = require('node:os');
const path = require('node:path');
const { execFileSync } = require('node:child_process');

const file = process.argv[2] || 'destructible_3d_street_offline_V2.html';
const html = fs.readFileSync(file, 'utf8');
const scripts = [...html.matchAll(/<script\b[^>]*>([\s\S]*?)<\/script\s*>/gi)];
if ((html.match(/<!doctype html>/gi) || []).length !== 1 ||
    scripts.length === 0 ||
    (html.match(/<script\b/gi) || []).length !== scripts.length ||
    !/<\/body>\s*<\/html>\s*$/i.test(html)) {
  throw new Error('HTML/script structure incomplete');
}
const temp = fs.mkdtempSync(path.join(os.tmpdir(), 'street-check-'));
try {
  for (let i = 0; i < scripts.length; i++) {
    const f = path.join(temp, 'script-' + i + '.js');
    fs.writeFileSync(f, scripts[i][1], 'utf8');
    execFileSync(process.execPath, ['--check', f], { stdio: 'inherit' });
  }
  console.log('PASS: ' + scripts.length + ' inline scripts');
} finally {
  fs.rmSync(temp, { recursive: true, force: true });
}
```

在 PowerShell：

```powershell
node .\validate.cjs .\destructible_3d_street_offline_V2.html
Start-Process .\destructible_3d_street_offline_V2.html
```

无需运行 HTTP Server。若无法锁定鼠标或图形初始化失败，先在实际 Chrome/Edge 独立页面验证，而不是在聊天附件预览器内操作。

### Step B — 浏览器诊断

打开 F12 → Console，执行当前版本已内置的只读诊断：

```js
window.streetDiagnostics()
```

返回对象字段：

```text
mode, buildings, structureCells, destroyed, collapsed,
debris, particles, webgl2, glError, shaderLinked, finite, fps
```

初始检查：mode= villa；webgl2、shaderLinked、finite 为 true；glError=0；FPS 在渲染开始后更新。注意 gl.getError() 读取时会清除当前错误标志，不是历史日志。

若失败，应记录 Console 第一条错误、浏览器版本、GPU/驱动、页面打开方式、诊断结果及复现步骤。不要默认归因显卡，更不要未经验证就删除引擎模块。

### Step C — 第一轮浏览器验收矩阵

- [ ] 断网时双击 HTML，无外部请求、无 CORS/CDN 依赖，初始别墅可见。
- [ ] Shader 正常，窗口缩放后无黑屏；F12 Console 无持续异常。
- [ ] WASD、奔跑、跳跃、Esc 和鼠标 Pointer Lock；V/R 不因按键 repeat 不断触发。
- [ ] 发射虚拟弹体时只有火焰尾迹，无任何发射/飞行黑烟；命中爆炸黑烟保留。
- [ ] 局部破坏逐次累积；完整墙阻挡，足够大的开洞可通行。
- [ ] 虚拟结构失去支撑时动态下坠，碎片保留原材质，并逐渐稳定，无 NaN/无限旋转。
- [ ] 第一/第三人称摄像机切换；楼梯、门窗、地面/楼板碰撞。
- [ ] 四面真实照片分别上传，不改变其他面；检查文字朝向、UV、天空裁切、错误图片提示。
- [ ] Street 模式连续创建三个或更多建筑，滑块重建、重命名、删除、聚焦均正确。
- [ ] 汽车、路灯、消防栓、行道树可破坏；重置后恢复。
- [ ] JSON 单栋追加；整街导出后再导入，布局和照片一致；取消替换不改变原配置。
- [ ] 音效首次用户手势后正确播放；开关无失控音量、持续音源或异常。
- [ ] 记录 1、3、10、24 栋时的实际 FPS、帧时间、内存及重建耗时，确认动画不卡死。

---

## 11. 后续开发路线（建议，不是用户已经批准的额外需求）

### Priority 0 — 真实运行验证

完成上面的浏览器回归，解决真实运行才会出现的 bug。必要时加入开发模式的 console 诊断和绘制计数，但不要修改用户现有控制。

### Priority 1 — 碰撞、结构稳定性

- 固定时间步或物理 substeps，减少低 FPS 下的穿墙、跳跃与碎块不稳定。
- 细化玩家碰撞及楼梯、门、旋转墙、第三人称摄影机遮挡；避免近似 AABB 导致斜面无形碰撞。
- 将装饰连接与主要承重连接区分，增强 BFS 支撑图合理性；检查孤立屋顶、悬臂结构和跨层坍塌。
- 动态刚体加入稳定睡眠判定；提高堆叠稳定性，限制解算量。
- 以上均为游戏中的视觉物理改进，不要求真实建筑工程精度。

### Priority 2 — 画面及 Photo-to-3D

- 更自然的建筑形体、细节、门窗框、街道材质及光照；保持自主生成资产。
- 更准确的天际线与照片裁切，可考虑手动裁切/遮罩作为启发式的辅助，支持不同透视比例。
- 增强纹理只有外侧映射、窗户与门的实际几何及破坏后的内部边缘表现。
- 优化不规则破坏边缘、碎块多样性、火焰衰减与命中烟雾。
- **绝不能在优化效果时重新加入发射器/飞行烟雾。**

### Priority 3 — 大街区性能

- 按材质、几何体、纹理批次管理，考虑 WebGL2 instancing / 分组渲染。
- Frustum culling、LOD、静态区域分块、细粒度数据更新。
- 在结构修改后增量更新 spatial grid 和 connectivity graph，避免每帧全局重建。
- 显式释放不再使用的纹理及 VAO/Buffer；确保碎块持有的材质有效。
- 优化照片解码和缓存，评估防止多个异步导入/滑块重建时的状态竞争。
- 评估道路摆放冲突、建筑 X 环绕及超过范围时的布局策略；避免超过项目容量造成死机。

### Priority 4 — 编辑器友好度

- 增强建筑列表预览、聚焦、批量管理、撤销等功能（先沟通需求）。
- 可选保存到本地、恢复/导入前确认、显示错误和进度，不隐式覆盖当前街道。
- 长期考虑项目格式迁移；始终保留旧版 2.0 JSON 读取能力。
- 仍只交付一个离线 HTML；开发阶段可拆分内部模块，但如采用构建方式，必须另外提供可独立双击运行的最终成品，并获得用户认可。

---

## 12. 可直接提交给 Codex 的接手 Prompt

```text
请完整阅读 Handoff.md 和 destructible_3d_street_offline_V2.html。

你的任务是继续维护这个原创的纯离线 WebGL2 3D 可破坏街景 Demo，而不是使用 Three.js 等方式重新编写一个不兼容的项目。

第一步：
- 核对实际代码和当前版本，保护用户原始 HTML。
- 执行两个内联 JavaScript 的完整 syntax check。
- 在真实 Chrome/Edge 中通过 file:// 双击启动，不依赖任何外部资源。
- 检查 Console、Shader、window.streetDiagnostics()，按 Handoff 的测试矩阵建立基线。
- 专门验证发射器和弹体飞行没有黑烟，保留尾焰、命中爆炸黑烟及其他效果。
- 验证 Villa/Street、结构坍塌、照片纹理、单栋与整条街道 JSON 导入导出。
- 将未通过的项目、日志和修复方案列出，不得把模拟测试冒充真实浏览器测试。

第二步：
- 仅修改已经定位的问题或我明确要求的功能。
- 每次修改后执行语法和实际可执行测试，记录改动。
- 保持现有 UI、数据模型、参数和 JSON 2.0 格式的兼容性。
- 继续保持原生 WebGL2、Mat4、BFS、Spatial Grid、自定义轻量物理引擎。
- 保持零 CDN、零外部运行时依赖、一个 HTML 文件最终交付。
- 不要覆盖我的最新原件；另存为下一版本，并更新 Handoff.md。

如果发现真实需求与当前实现不一致，请先说明原因，再采取最小可验证的修复。
未经我授权，不要改变项目技术方向或删除已有功能。
```

---

## 13. 每次升级后的交付清单

建议 Codex 每轮交付：

1. 新版本完整 HTML（可离线双击运行）。
2. 更新后的 Handoff.md，记录日期、版本、SHA-256、修改点与下一步。
3. 测试记录：语法、浏览器运行、回归情况、未完成或失败的项目。
4. 如新增开发测试脚本，注明它只用于测试，不是运行依赖。

当前交接只更新文档，不再修改 V2 HTML。核心优先级是确保已完成的功能在真实浏览器稳定运行，再按用户后续需求迭代。
