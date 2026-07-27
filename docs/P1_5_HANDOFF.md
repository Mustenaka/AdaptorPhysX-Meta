# P1-5 交接：确定性渲染网格任意轨迹精切

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity 分支：`feat/P1-5-render-mesh-cut`
- native commit：
  - `30b16fa` `test: 复验渲染网格精切 native 门禁 [P1-5]`
- Unity commit：
  - `607f0a1` `feat: 实现确定性渲染网格精切 [P1-5]`

## What

- 新增 managed-only `RenderMeshCutter`，按 stable triangle ID 与 stable edge key
  对有限 swept segment 命中的 render triangles 做精确 clipping。
- crossing edge 只计算一次；交点按固定参数插值 position/UV，normal 插值后
  归一化，并为 negative/positive 两侧生成属性逐位相同但 ID 不同的 seam pair。
- existing vertex ID 保持不变；新 ID 按 triangle/edge 首次 encounter order 追加，
  polygon 固定 negative → positive、原 winding fan 顺序 triangulate。
- `CutPolyline` 按 caller segment 顺序提交任意轨迹；非法 mesh/query 抛出且输入
  数组不变，不依赖随机、wall-clock 或 hash-container iteration order。
- `ObjCut` 默认走新的 finite precise path，更新原 MeshFilter/MeshCollider；
  原有实体切割代码完整保留为兼容开关。
- `IntersectUtil` 暴露同一 deterministic segment-plane primitive，避免另写
  不一致的交点公式。

## Files

- 新增：`Assets/Plugins/AdaptorPhysX/Runtime/RenderMeshCutter.cs` 与 `.meta`
- 扩展：`Assets/Scripts/APEX/Usage/ObjCut.cs`
- 扩展：`Assets/Scripts/APEX/Math/Graphics/IntersectUtil.cs`
- tests：`Assets/Plugins/AdaptorPhysX/Tests/EditMode/NativeWorldEditModeTests.cs`

## Tests

### native 四配置（native 源码相对 P1-4 无变更）

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 85/85 | 7/7 | n/a | n/a | pass |
| CPU Release | 84/84 | 7/7 | n/a | n/a | pass |
| CUDA Debug | 103/103 | 14/14 | 15/15 | 2 pass + 2 Release-only skip | gate pass |
| CUDA Release | 102/102 | 14/14 | 15/15 | 4/4 | pass |

- P0 legacy bit-compatible：指定三个 P0 测试源、既有 C ABI determinism/crosscheck
  fixtures，以及 ABI header/export verifier/sync expected 均相对
  `phase/P1-integration` 执行 `git diff --exit-code`，结果为 0。

### render cutter 四类

- unit：square/triangle 内部交点、edge cache、finite segment no-hit、非法/退化
  query、越界 index、输入 strong guarantee、segment-plane primitive 全绿。
- determinism：同一 square mesh 与同一 60-segment trajectory 双跑，完整
  position/normal/UV/index/seam/count hash 逐位一致。
- crosscheck：解析 square fixture 的 signed-distance margin 为 `0.5`，
  radius² margin `>0.0024`；精确得到 3 seam pairs、6 output triangles，
  vertex IDs/indices `EXPECT_EQ` 级完全一致，属性逐位一致。
- perf：固定 251×201 vertices / 100,000 triangles；每个独立 Unity 进程在
  warmup 后取 5 次 cut median。K5 process medians：
  - `31.1842 ms`
  - `32.3352 ms`
  - `31.2034 ms`
  - `33.1249 ms`
  - `32.2221 ms`
- 保守结果：最大 median `33.1249 ms`，满足 managed cut event
  median ≤ `1500 ms`；native DL-5 workload、阈值与历史 baseline 均未修改。

### Unity

- Unity 2022.3.54f1 的五个独立 batchmode 窗口均为：
  `19/19 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- 正式 XML：`AdaptorPhysX_Native/out/P1-5-unity/results.xml`
- 其余 K5 XML：同目录 `results-k1.xml` 至 `results-k4.xml`

## ABI

- 无 ABI 变更；保持 v0.3、15-symbol 精确集合与所有既有 POD layout。
- 未重建或提交 plugin DLL；P1-4 baseline/SHA-256 保持不变。

## Acceptance

- [x] 三角形内部生成稳定新顶点与新边，有限 segment 不误切延长平面。
- [x] 相邻三角形共享 edge intersection 计算，seam 两侧使用不同 vertex ID。
- [x] normal/UV 固定插值且 seam pair 属性逐位一致。
- [x] 任意 polyline 按输入 segment 顺序确定性提交，60 段完整 hash 全绿。
- [x] `ObjCut` 与 `IntersectUtil` 接入新 primitive，遗留路径未删除。
- [x] render cutter unit/determinism/crosscheck/perf 与 native 四配置全绿。
- [x] 新 `.cs` 与 `.meta` 同步提交；无文件删除或 GUID 变更。
- [x] 未修改 ABI、P0 legacy tests、DL-4/DL-5、D1–D10 或 DL-1–DL-12；
  P0-L 保持原状态。

## Open questions

- 无阻塞项。P1-6 可把剪刀采样点归并为有序 `ApxCutQuery[]`，同一序列同时驱动
  native `Cut` 与 `RenderMeshCutter.CutPolyline`。

## Decision Log

- 新增 `DL-13`：锁定 finite-segment triangle hit、stable edge cache、双份 seam
  vertex、normal/UV 插值、固定 triangulation 与 polyline 提交顺序。
- 未修改任何既有 DL。
