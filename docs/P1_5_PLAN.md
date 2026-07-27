# P1-5 实施计划：渲染网格任意轨迹精切

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-5-render-cut`
> 前置：P1-3/P1-4 已完成并处于 `review`

## 目标

在不改变遗留 `ObjCut` 平面切割入口、`CutTest` 场景引用与 `IntersectUtil`
既有几何 API 的前提下，补齐可测试的确定性 render-mesh cutter：有限 swept
segment 只切真实命中的三角形，在三角形内部生成新顶点和新边，沿切缝复制拓扑使
两侧断开，更新索引，并重建 normal/UV 接缝。同一个 `ApxCutQuery` 必须以固定顺序
同时提交给 P1-4 仿真断键和 render cutter。

## 遗留基线与兼容策略

- 开工基线：`ObjCut.cs` 1071 行，SHA-256
  `23EA62311817A54BB6A40BE7F19137DEAD3710E7FCE2902E2EF4C3BDA3C9FA30`，
  GUID `14ff20beb35d4474883ef8a2d59846e0`；`IntersectUtil.cs` 662 行，
  SHA-256 `2DB9E32A37D6E64A3146FF16BC64AF7D1E648331940CFE3019BC562EC2061CE2`，
  GUID `0d3079fb2e7743ac92d6fb0eac43b21e`。
- 两个文件不删除、不移动、不改 GUID；既有方法不删除或改签名。新增 Unity
  协调层放在 `Assets/Scripts/APEX/Cutting/`，并随 `.meta` 提交。
- `ObjCut.Cut()` 的默认行为保持为原有平面切割；finite-segment/polyline 精切走
  显式入口。现存 `CutTest.unity` 不修改，场景中的旧字段与引用保持原值。
- 当前历史实现把 `usePreciseRenderMeshCut` 默认设为 `true`，与上述兼容目标冲突；
  本任务把默认值恢复为 `false`，并以 EditMode 回归锁定。

## 算法与数据

1. 复用无 Unity engine 依赖的 `AdaptorPhysX.Runtime.RenderMeshCutter`、
   `RenderMeshData`、`RenderMeshVertex` 与 seam-pair result；不把 Unity/engine
   类型引入 native core 或 runtime geometry 层。
2. 输入 mesh 使用 stable vertex/index order；仅接受 finite position/normal/UV、
   三角形索引和非退化 query。非法输入抛出且不修改输入。
3. 每段轨迹以 `ApxCutQuery` 表示。先固定次序归一化 side normal，再按原 triangle
   ID 升序扫描；仅当 triangle 与 separating plane 的交线到有限 query segment
   距离不大于 radius 才精切，避免无限延长面误切。
4. crossing edge 以 `(minVertexId,maxVertexId)` 为 stable key 缓存。交点参数
   `t=dA/(dA-dB)`，position/UV 用固定 lerp，normal 用固定 lerp 后归一化。
5. 每条命中 edge 生成一对位置、normal、UV 逐位相同但 ID 不同的 seam vertices；
   negative/positive polygon 固定按 negative → positive、原 winding 的 fan 顺序
   triangulate。既有 ID 不变，新 ID 按首次遇到的 triangle/edge 顺序追加。切割后
   以 stable triangle/index order 重建 area-weighted vertex normal；seam 两侧独立
   累积，零面积只输出有限零向量。
6. polyline 按 caller segment 顺序逐段提交，支持任意轨迹；不使用随机、wall-clock、
   hash-container iteration order 或并行浮点归约。
7. 新增 `APEX.Cutting` Unity 协调层负责 Mesh ↔ `RenderMeshData`、动态
   index buffer、MeshFilter/MeshCollider 更新，以及同一 query 的
   native-first-visible/render commit。单段先计算 render 候选，再调用
   `NativeWorld.Cut`，只有 native 成功后才发布 render mesh，避免当前段半提交。
8. `ObjCut` 增加向后兼容的显式单段/polyline 精切入口并委托协调层；原
   `CutMesh()` 及旧 `Cut()` 调用保持不变。`IntersectUtil` 继续复用同一
   segment-plane primitive，既有方法不删。

## 测试

- unit：单 triangle/quad 的内部相交、edge cache、有限 segment no-hit、非法/退化
  mesh/query、越界、输入 strong guarantee、穿过顶点与沿边退化 no-op、原 winding
  与 seam pair。
- determinism：同一 mesh/60 段轨迹双跑，逐段完整 vertex/index/seam hash 逐位一致。
- crosscheck：解析 square fixture 精确核对 3 个 seam pairs、6 个输出 triangles、
  插值 position/normal/UV 与离散 IDs；fixture signed-distance/radius margin 前置断言；
  切口两侧三角形数、总面积守恒、无孤立顶点、无退化三角形。
- 双网格一致性：构造 P1-4 CPU world，对同一 literal query 校验 native 断键/激活
  详情与 render seam 同一次返回；native 失败时 render MeshFilter 不发布候选结果。
- legacy 回归：数值锁定旧平面相交 primitive，确认 `ObjCut` 默认仍走
  `CutMesh()`，并确认 `CutTest.unity` 的 GUID/旧序列化字段不变。
- perf：固定 251×201 vertices / 100,000 triangles workload；每个独立 Unity
  batchmode 进程 warmup 后测 5 次取 process median，K≥5 进程取最大 median；
  沿用已落盘绝对门 cut median ≤1500 ms；用 Unity `GC.Alloc` recorder 记录同线程
  分配 block，门为 median ≤5000，同时按结果数组元素布局记录 retained payload，
  门为 ≤8 MiB。如实记录 K5 最保守数字，不修改 native DL-5 workload/baseline。
- native：代码无 native 变更，仍完整复跑 CPU/CUDA × Debug/Release 四配置，
  P0 legacy 源文件零差异。
- Unity：新增测试后 batchmode 必须 0 failed / 0 skipped / 0 compile errors，
  XML 落盘到 `AdaptorPhysX_Native/out/P1-5-unity/`。

## ABI、交付与停止线

- 不改 C ABI，保持当前 v0.5 与 21-symbol 精确集合；不更新 plugin DLL。
- 复用既有 `DL-13` 的 finite-segment hit、stable edge key、seam duplication、
  属性插值与 polyline 顺序；本任务不重写任何既有 DL。若实现产生新的架构裁决，
  才按当前下一可用编号追加留痕。
- 新 Unity `.cs` 资产必须同时提交 `.meta`；不删除或移动 legacy 文件。
- 不修改 P0 legacy tests、DL-4 容差、DL-5 workload 或既有 D/DL；不触碰 P0-L。
- 完成后写 `docs/P1_5_HANDOFF.md`，状态置 `review`，不置 `done`。
