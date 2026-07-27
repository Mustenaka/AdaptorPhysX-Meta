# P1-5 交接：确定性渲染网格任意轨迹精切

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity 分支：`feat/P1-5-render-cut`
- superproject commits：
  - `cc2efef` `docs(P1-5): 自批准任意轨迹精切实施计划`
  - `0edda9c` `chore(P1-5): 更新子模块实现与性能方法`
  - `6f1bee2` `chore(P1-5): 指向子模块集成交付`
  - integration `0f82952` `merge(P1-5): 合入任意轨迹渲染精切`
- native commit：
  - `5b32b61` `test(P1-5): 复验渲染精切原生门禁`
  - integration `fe707cc` `merge(P1-5): 合入渲染精切原生门禁`
- Unity commit：
  - `68516ef` `feat(P1-5): 联动任意轨迹渲染精切`
  - `29a8fe7` `test(P1-5): 补齐精切数值与遗留回归门禁`
  - `60a5d25` `test(P1-5): 稳定记录精切托管分配`
  - integration `2efe945` `merge(P1-5): 合入联动任意轨迹渲染精切`

## What

- 加固 managed-only `RenderMeshCutter`：按 stable triangle ID 与 stable edge key
  对有限 swept segment 命中的 render triangles 做精确 clipping；拒绝非有限输入、
  越界索引、退化三角形及孤立顶点。
- crossing edge 只计算一次；交点按固定参数插值 position/UV，normal 插值后
  重建为确定性的 area-weighted normals，并为 negative/positive 两侧生成属性一致
  但 ID 不同的 seam pair。
- existing vertex ID 保持不变；新 ID 按 triangle/edge 首次 encounter order 追加，
  polygon 固定 negative → positive、原 winding fan 顺序 triangulate。
- `CutPolyline` 按 caller segment 顺序提交任意轨迹；非法 mesh/query 抛出且输入
  数组不变，不依赖随机、wall-clock 或 hash-container iteration order。
- 新增 `CoupledMeshCutter` 与 `PreciseMeshCutCoordinator`；同一 cut query 先取得
  render candidate，再提交 native `ApxWorld.Cut`，仅在 native 成功后发布
  MeshFilter/MeshCollider，保证 P1-4 仿真断键与渲染切口成对发生。
- `ObjCut.Cut()` 默认仍走原有 plane cut；新 finite/polyline/coupled API 均为
  additive opt-in。原 937 行平面切割实现及调用点未删除。
- `IntersectUtil` 的既有 shared deterministic segment-plane primitive 保持不变，
  并由数值回归测试覆盖。

## Files

- 扩展：`Assets/Plugins/AdaptorPhysX/Runtime/RenderMeshCutter.cs`
- 新增：`Assets/Plugins/AdaptorPhysX/Runtime/CoupledMeshCutter.cs` 与 `.meta`
- 新增：`Assets/Scripts/APEX/Cutting/PreciseMeshCutCoordinator.cs` 与 `.meta`
- 扩展：`Assets/Scripts/APEX/Usage/ObjCut.cs`
- 联动：`Assets/Plugins/AdaptorPhysX/Runtime/ApxBladeInteractor.cs`
- 联动：`Assets/Plugins/AdaptorPhysX/Runtime/PhaseOneDemoController.cs`
- tests：`Assets/Plugins/AdaptorPhysX/Tests/EditMode/NativeWorldEditModeTests.cs`

## Tests

### native 四配置（native 源码相对 P1-4 无变更）

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 96/96 | 8/8 | n/a | n/a | pass |
| CPU Release | 95/95 | 8/8 | n/a | n/a | pass |
| CUDA Debug | 114/114 | 16/16 | 17/17 | 2 pass + 3 Release-only skip | gate pass |
| CUDA Release | 113/113 | 16/16 | 17/17 | 5/5 | pass |

- P0 legacy bit-compatible：指定三个 P0 测试源与既有 C ABI
  determinism/crosscheck fixtures 均相对 P1-4 native integration
  `9a353f36` 执行 `git diff --exit-code`，结果为 0。
- 四配置日志：`AdaptorPhysX_Native/out/P1-5-native/` 下的
  `cpu-debug.log`、`cpu-release.log`、`cuda-debug.log`、`cuda-release.log`。

### render cutter 四类

- unit：triangle/square 内部单段、多段折线、exact vertex、along-edge、
  finite segment no-hit、非法/零面积/孤立输入、越界 index、输入 strong guarantee、
  segment-plane primitive 全绿。
- determinism：同一 mesh 与同一 60-segment trajectory 双跑，完整
  position/normal/UV/index/seam/count hash 逐位一致；polyline segment 顺序固定。
- crosscheck：square fixture 精确得到 3 seam pairs、两侧 triangles 各 3；
  输出面积精确保持 `1.0`，vertex IDs/indices 离散量精确一致；无孤立顶点、无退化
  triangle；normal/UV seam 属性正确。
- coupling：literal native/render query 得到 exact native cut IDs/details 与
  render seam 集合；Unity MeshFilter 与 MeshCollider 同步更新。
- legacy：`ObjCut.Cut()` 默认 plane cut、平面交点/分类数值、`ObjCut` 与
  `CutTest.unity` GUID 均通过回归；`IntersectUtil` shared primitive 通过反射数值验证。
- perf：固定 251×201 vertices / 100,000 triangles；每个独立 Unity 进程在
  warmup 后取 5 次 cut median。K5 process medians：
  - `59.2089 ms`
  - `60.6285 ms`
  - `61.2039 ms`
  - `59.4971 ms`
  - `58.7654 ms`
- 保守结果：最大 median `61.2039 ms`，满足 managed cut event median
  ≤ `1500 ms`；每窗 `GC.Alloc` median `3641` blocks，确定性 retained result
  payload `2,852,904 bytes`（≤ 8 MiB）。native DL-5 workload、阈值与历史
  baseline 均未修改。

### Unity

- Unity 2022.3.54f1 的五个独立 batchmode 窗口均为：
  `42/42 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- 正式 XML：`AdaptorPhysX_Native/out/P1-5-unity/results-final-review-k1.xml`
  至 `results-final-review-k5.xml`；同目录保留对应五份 `final-review-k*.log`。
- 环境：Windows 11 Pro 26200、Intel Core i9-13900HX、RTX 4070 Laptop
  8188 MiB（driver 596.49）、CUDA 12.6.20、MSVC 19.44.35226。

## ABI

- 无 ABI 变更；保持 v0.5、21-symbol 精确集合与所有既有 POD layout。
- ABI header、四处 symbol expectation、Unity `NativeMethods`/`NativeTypes` 均未改。
- 未重建或提交 plugin DLL；P1-4 SHA-256 保持
  `8C491EFD71920FD7761F8620B963FABE4E806ADA2BA482137EC7FBF6603C907B`。

## Acceptance

- [x] 三角形内部生成稳定新顶点与新边，有限 segment 不误切延长平面。
- [x] 相邻三角形共享 edge intersection 计算，seam 两侧使用不同 vertex ID。
- [x] normal/UV seam 正确；切后 normal 按稳定 triangle/index 顺序重建。
- [x] 任意 polyline 按输入 segment 顺序确定性提交，60 段完整 hash 全绿。
- [x] 同一 query 联动 P1-4 native cut 与 render cut；native 失败不发布 render candidate。
- [x] `ObjCut` plane cut 默认与 `CutTest` 行为不变；`IntersectUtil` 未改且数值回归全绿。
- [x] render cutter unit/determinism/crosscheck/perf 与 native 四配置全绿。
- [x] 新 `.cs` 与 `.meta` 同步提交；无文件删除或 GUID 变更。
- [x] 未修改 ABI、P0 legacy tests、DL-4/DL-5、D1–D10 或 DL-1–DL-12；
  P0-L 保持原状态。

## Open questions

- 无阻塞项，无需改变 `ARCHITECTURE §6` 的意图。

## Decision Log

- 本任务复用已锁定的 `DL-13`；未新增或修改任何 DL。
