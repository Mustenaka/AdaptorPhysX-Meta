# P1-5 实施计划：渲染网格任意轨迹精切

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-5-render-mesh-cut`
> 前置：P1-3/P1-4 已完成并处于 `review`

## 目标

把遗留 `ObjCut` 的无限平面/临时对象切割路径升级为可测试的确定性 render-mesh
cutter：有限 swept segment 只切真实命中的三角形，在三角形内部生成新顶点和新边，
沿切缝复制拓扑使两侧断开，同时线性插值并保留 normal/UV 接缝。

## 算法与数据

1. 在无 Unity engine 依赖的 `AdaptorPhysX.Runtime` 增加 managed-only
   `RenderMeshCutter`、`RenderMeshData`、`RenderMeshVertex` 与 seam-pair result。
2. 输入 mesh 使用 stable vertex/index order；仅接受 finite position/normal/UV、
   三角形索引和非退化 query。非法输入抛出且不修改输入。
3. 每段轨迹以 `ApxCutQuery` 表示。先固定次序归一化 side normal，再按原 triangle
   ID 升序扫描；仅当 triangle 与 separating plane 的交线到有限 query segment
   距离不大于 radius 才精切，避免无限延长面误切。
4. crossing edge 以 `(minVertexId,maxVertexId)` 为 stable key 缓存。交点参数
   `t=dA/(dA-dB)`，position/UV 用固定 lerp，normal 用固定 lerp 后归一化。
5. 每条命中 edge 生成一对位置、normal、UV 逐位相同但 ID 不同的 seam vertices；
   negative/positive polygon 固定按 negative → positive、原 winding 的 fan 顺序
   triangulate。既有 ID 不变，新 ID 按首次遇到的 triangle/edge 顺序追加。
6. polyline 按 caller segment 顺序逐段提交，支持任意轨迹；不使用随机、wall-clock、
   hash-container iteration order 或并行浮点归约。
7. `ObjCut` 默认走新 precise path，把 blade local segment 转为 target local query，
   原有 legacy path 保留为可关闭的兼容兜底；`IntersectUtil` 增加对同一
   segment-plane primitive 的转接，旧方法不删。

## 测试

- unit：单 triangle/quad 的内部相交、edge cache、有限 segment no-hit、非法/退化
  mesh/query、输入 strong guarantee、原 winding 与 seam pair。
- determinism：同一 mesh/60 段轨迹双跑，逐段完整 vertex/index/seam hash 逐位一致。
- crosscheck：解析 square fixture 精确核对 3 个 seam pairs、6 个输出 triangles、
  插值 position/normal/UV 与离散 IDs；fixture signed-distance/radius margin 前置断言。
- perf：固定 251×201 vertices / 100,000 triangles workload；每个独立 Unity
  batchmode 进程 warmup 后测 5 次取 process median，K≥5 进程取最大 median；
  绝对门为 cut median ≤1500 ms，不修改 native DL-5 workload/baseline。
- native：代码无 native 变更，仍完整复跑 CPU/CUDA × Debug/Release 四配置，
  P0 legacy 源文件零差异。
- Unity：新增测试后 batchmode 必须 0 failed / 0 skipped / 0 compile errors，
  XML 落盘到 `AdaptorPhysX_Native/out/P1-5-unity/`。

## ABI、交付与停止线

- 不改 C ABI，保持 v0.3 与 15-symbol 精确集合；不更新 plugin DLL。
- 新增 `DL-13`，锁定 finite-segment hit、stable edge key、seam duplication、
  属性插值与 polyline 提交顺序。
- 新 Unity `.cs` 资产必须同时提交 `.meta`；不删除或移动 legacy 文件。
- 不修改 P0 legacy tests、DL-4 容差、DL-5 workload 或既有 D/DL；不触碰 P0-L。
- 完成后写 `docs/P1_5_HANDOFF.md`，状态置 `review`，不置 `done`。
