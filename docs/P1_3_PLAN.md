# P1-3 实施计划：高精渲染网格到粗仿真网格的确定性双网格映射

> 状态：自我批准（2026-07-27）
> 分支：`feat/P1-3-dual-mesh`
> 前置：P1-0 / P1-0a 已 `done`；在 P1-2 审核复验后的当前集成线上实施
> 依据：`ARCHITECTURE.md` §6、§10；不改变 §6 的双网格意图

## 1. 目标与边界

1. 一次性把 fine render vertices 确定性绑定到 coarse simulation triangles，
   生成三项 stable particle ID + 三项重心权重；结果可通过既有
   `ApxRenderVertexBindingDesc` 查询、序列化并在另一 world 重放。
2. 每个 fixed substep 在仿真求解完成后，GPU resident 地求值 render positions；
   render mesh triangle topology 存在时继续重建 area-weighted vertex normals。
3. Unity 使用预分配 managed scratch + persistent `NativeArray<Vector3>`，
   通过 `Mesh.SetVertices/SetNormals(NativeArray)` 写回，热路径不创建数组、
   List 或临时 Mesh。
4. Phase 1 保留 GPU→CPU→Unity 上传兜底。CUDA output buffers 通过
   `compute/backend.h` 的 `Buffer` 抽象显式暴露；真正 CUDA external-memory ↔
   Unity `GraphicsBuffer` 互操作留到 Phase 4。

不把 fine render vertices/normals 反馈进 XPBD 状态，不改变 simulation topology、
constraint schedule、DL-4 容差或既有 workload 规模。

## 2. 确定性一次性绑定

新增 core reference binder：

```text
for renderVertexId ascending:
    bestTriangle = none
    for simulationTriangleId ascending:
        closestPoint + barycentricWeights
        if squaredDistance < bestSquaredDistance:
            replace best
        if equal:
            keep earlier stable triangle ID
```

- simulation triangle 为 caller order 的三个 particle IDs；任一 ID 越界、重复、
  坐标非有限或 rest triangle 退化时整批拒绝，旧 binding/position/normal/topology
  完全保留。
- closest-point 使用固定分支次序和固定 float 运算顺序；边/角/三角形内部均产生
  非负权重，最终仍按 DL-12 的 `(A+B)+C` 次序归一化。
- fine vertex 非有限、空 triangle set 配非空 vertex、`3*triangleCount` 溢出均拒绝。
- 同距离严格保留较小 stable triangle ID，不使用 hash iteration、wall-clock 或随机。
- runtime binder 是确定性 reference/authoring path；大资产推荐离线生成并序列化
  `ApxRenderVertexBindingDesc[]`，运行时直接调用既有 setter。

## 3. Render topology 与法线

render triangle topology 以 flattened stable render vertex IDs 保存。设置时：

- 校验 ID 范围、三点互异、初始 render triangle 非退化；
- 按 vertex ID 构造 CSR adjacency；每个 vertex 的 incident triangle IDs 保持升序；
- 只在 building phase 整批替换，失败不部分提交。

每个 substep 固定执行：

```text
update velocity
evaluate render positions
rebuild render normals
```

法线由每个 render vertex 的唯一 writer 按 incident triangle ID 升序累加未归一化
face cross，最后归一化一次；无 `atomicAdd`。运行时三角形压平时贡献零向量；
最终和为零则输出确定性 `(0,0,0)`，不产生 NaN/Inf。

CPU reference 与 CUDA 使用相同求值/累加次序。CUDA 新增 normal kernel 和
triangle/CSR buffers；position/normal output buffers 使用 backend `Buffer`，
pipeline 暴露只读 `RenderOutputBuffers` 句柄与 vertex count。

## 4. Additive C ABI v0.4

新增四个符号，不修改任何既有 POD 或 symbol：

```c
apxBindRenderVertices(...)
apxGetRenderVertexBindings(...)
apxSetRenderTriangles(...)
apxGetRenderVertexNormals(...)
```

- binder 输入 fine rest positions 与 flattened simulation triangle particle IDs；
- binding query、position/normal query 均采用 count-only、caller-owned、
  capacity-exceeded 不写、stable order 契约；
- 所有入口继续使用 `guardExceptions`、固定宽度字段、不透明 world handle 与
  `ApxResult`；
- `APX_ABI_VERSION_MINOR` 从 3 增至 4；四处 exact export 集同步。

新增 DL-17，记录 deterministic binder、CSR normal reduction、GPU output buffer、
v0.4 additive ABI 与 Phase 4 zero-copy 边界；不修改既有 DL。

## 5. Unity 路径

- `NativeTypes/NativeMethods/NativeWorld` 增加 binder、binding query、render
  topology、normal query；所有 caller-owned overload 支持预分配数组。
- `PhaseOneDemoController` 初始化时设置 render triangles，并持有：
  - `ApxVec3[]` position/normal readback scratch；
  - persistent `NativeArray<Vector3>` position/normal upload buffers。
- 每帧只填充既有 buffer，调用 `Mesh.SetVertices/SetNormals(NativeArray)` 与
  `RecalculateBounds`；不调用会返回新数组的便捷 overload。
- `OnDestroy` 必须 dispose 两个 `NativeArray`。
- `// TODO(phase4-zerocopy)` 紧邻 blocking readback，说明未来用
  CUDA external memory / Unity `GraphicsBuffer` 消除 GPU→CPU→GPU。

## 6. 测试与性能门禁

### unit

- 角点、边、内部、三角形外 closest-point 权重与映射位置；
- stable triangle tie-break、同输入重复绑定 bit-exact；
- fine position 非有限、simulation/render ID 越界或重复、退化 triangle、
  count overflow、空输入、strong rollback；
- binding query 序列化→新 world setter→相同 positions/normals；
- normal winding、area weighting、当前退化输出有限零向量。

### determinism

CPU/CUDA 各自同输入双跑 60 帧；逐帧 hash simulation state、完整 binding POD、
render topology/CSR、render positions 与 normals，要求逐位一致。

### crosscheck

- step 1 使用 DL-4 `1e-5`，≤60 帧使用 `1e-4`；
- binding particle IDs、triangle IDs/counts 精确相等；
- positions/normals 在 DL-4 内，fixture 以显式 margin 避开 closest-triangle
  tie 与 normal 退化边界。

### perf

- 不修改 Phase 0 historical baseline；
- current 100k simulation / 298,701 cloth / 297,405 bend / 100k render binding
  workload 增加 198,702 fine triangles 与 normal rebuild，固定 2 substeps、
  8 iterations、120 warm-up、600 samples；
- native resident `step+sync` 绝对门仍为 median ≤8 ms、p95 <16.667 ms；
- 另测 100k positions + normals 的 blocking readback，K≥5 独立进程，记录最保守
  median，不混入 resident baseline；
- Unity 测 `step + position/normal readback + NativeArray Mesh upload`，K≥5，
  目标 median ≤16.667 ms、p95 ≤33.334 ms，并记录 per-frame managed allocation。

### Unity EditMode

- 自动绑定/序列化重放、位置随 deformation、法线方向与 finite；
- count/capacity 契约、CPU/CUDA smoke、ABI v0.4 与精确 19 exports；
- persistent NativeArray 写回 60 帧，预热后 managed per-frame GC allocation 为 0；
- 0 failed / 0 skipped / 0 compile errors。

## 7. 溯源与停止线

1. native 完成并提交，四配置与 K≥5 全绿，native clean；
2. Unity managed 提交并 clean；
3. 从 clean native integration 运行 plugin sync；
4. Unity EditMode/XML 与 Unity perf 完成后，单独提交 DLL + README baseline/hash；
5. 更新 `docs/P1_3_HANDOFF.md`、`TASKS.md` 与队列报告，置 `review`，不置 `done`。

不删除文件，不改 P0 legacy tests、D1–D10、任何既有 DL 或 P0-L 状态。

## Open questions

- 无需改变 ARCHITECTURE §6 的意图。Phase 1 的 blocking readback 是 ROADMAP 已允许
  的兜底，不视为架构变更；真正 GraphicsBuffer zero-copy 仍由 Phase 4 裁决。
