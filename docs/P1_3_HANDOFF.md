# P1-3 当前交接：自动绑定、GPU 法线与 Unity NativeArray 通路

> 本节是 `feat/P1-3-dual-mesh` 的当前权威交接。文件后半保留的
> `dual-grid-mapping` 内容是早期 P1-3 快照，已由本节与 DL-17 取代，
> 仅用于历史审计。

## Task

- 状态：`review`，等待 Claude Code 审核；未置 `done`。
- 分支：superproject / native / Unity 均为 `feat/P1-3-dual-mesh`。
- native feature commits：`5771d39`、`8a65294`、`81fde7e`。
- Unity feature head：`6caa77f`；native feature head：`81fde7e`。

## What

- 新增 deterministic closest-triangle binder：simulation triangles 按 stable ID
  升序遍历，只有距离严格变小时替换候选，等距固定选择较小 ID；输出重心权重
  可由 `apxGetRenderVertexBindings` 序列化。
- 非有限顶点、重复/越界 particle ID、退化 triangle 或非法 topology 采用
  strong rollback，不部分替换既有 mapping。
- render positions 与 area-weighted normals 每个 fixed substep 在 GPU 求值；
  triangle/CSR 邻接固定升序，每个 render vertex 唯一写者，无浮点 atomic、
  compaction 或 ID 重排。运行时表面压平时输出有限零法线。
- `compute/backend.h` 新增 `RenderOutputBuffers`；CUDA 实现仅位于
  `src/compute/cuda/*`，core 未 include CUDA/CUB/Unity 头。
- Unity 直接把 position/normal readback 写入 persistent
  `NativeArray<Vector3>`，再用不触发 bounds/validation 的 Mesh flags 上传；
  steady-state managed allocation 为 0 B。
- 当前仍是 blocking readback fallback，源码保留
  `TODO(phase4-zerocopy)`；两次 100k 下载的 native K=5 保守代价为
  `0.8831 ms`。

## Files

- native core：`src/core/cutting/dual_grid_mapping.*`、`src/core/world.*`
- backend/CUDA：`src/compute/backend.h`、
  `src/compute/render_mapping_kernel_args.h`、
  `src/compute/cuda/{cuda_backend.cu,cuda_distance_pipeline.*}`
- ABI：`include/adaptorphysx/apx_c_api.h`、`src/abi/apx_c_api.*`、
  `src/abi/apx_c_api.def`
- native tests：dual-grid unit/determinism/crosscheck、C ABI/export/layout、
  `cuda_cloth_bend_100k_benchmark_test.cpp`
- perf artifact：`tests/perf/p1_3_dual_mesh_rtx4070_laptop.json`
- Unity：`NativeMethods.cs`、`NativeWorld.cs`、`PhaseOneDemoController.cs`、
  EditMode tests、plugin DLL、README 与 `ProjectSettings.asset`

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf |
|---|---:|---:|---:|---:|
| CPU Debug | 94/94 | 8/8 | n/a | n/a |
| CPU Release | 93/93 | 8/8 | n/a | n/a |
| CUDA Debug | 112/112 | 16/16 | 17/17 | 2 pass + 3 Release-only skip |
| CUDA Release | 111/111 | 16/16 | 17/17 | 5/5 |

- unit：角点/边/内部/外部绑定、stable tie-break、退化 triangle、重复/越界
  ID、NaN/Inf、strong rollback、CSR 法线与 runtime collapse。
- determinism：CPU/CUDA 分别双跑 60 帧，对 simulation state、完整 bindings、
  render positions/normals 做逐帧位级 hash。
- crosscheck：step 1 为 `1e-5`、第 60 帧为 `1e-4`；IDs/counts 精确
  `EXPECT_EQ`，fixture 以前置 margin 断言避开绑定临界面。
- legacy proof：相对 native `d56bc7e`，五个指定 P0 determinism/crosscheck
  fixtures 执行 `git diff --exit-code`，退出码 `0`；未修改 P0 测试源。

### native 性能

- workload：100,000 particles、298,701 cloth constraints、297,405 bend
  constraints、100,000 render vertices、198,702 render triangles；
  2 substeps、8 iterations、120 warmup、600 samples、K=5 独立进程。
- RTX 4070 Laptop（driver 596.49，CUDA 12.6.20，MSVC 19.44）：

| window | resident median ms | p95 ms | 两次 readback median ms |
|---:|---:|---:|---:|
| 1 | 3.8519 | 5.4815 | 0.8122 |
| 2 | 3.9178 | 5.6061 | 0.8234 |
| 3 | 4.2326 | 5.7084 | 0.8295 |
| 4 | 4.4312 | 5.8276 | 0.8831 |
| 5 | 4.0594 | 5.4286 | 0.8691 |

- 保守结果：resident median `4.4312 ms`、paired p95 `5.8276 ms`，
  通过 `≤8 ms` / `<16.667 ms`。

### Unity

- Unity 2022.3.54f1 batchmode EditMode，五个独立窗口均
  `34/34 passed, 0 failed, 0 skipped, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-3-unity/results-final5-k1.xml` ～
  `results-final5-k5.xml`。
- workload：100,000 initial particles、250 splits、199,350 cloth
  constraints、100,000 render bindings、198,702 render triangles；
  120 warmup + 600 samples；计时为
  `Step + direct NativeArray position/normal readback + Mesh upload`。

| window | median ms | p95 ms | GC bytes |
|---:|---:|---:|---:|
| 1 | 7.0138 | 8.2741 | 0 |
| 2 | 7.0262 | 8.4177 | 0 |
| 3 | 6.9092 | 8.3782 | 0 |
| 4 | 7.0066 | 8.4119 | 0 |
| 5 | 6.8692 | 8.3953 | 0 |

- 保守结果：median `7.0262 ms`、最大 p95 `8.4177 ms`，通过
  `≤16.667 ms` / `≤33.334 ms`。
- packaged native baseline：`81fde7ecef9e588b9a670cf2ce42d71aefb93afc`。
- `adaptorphysx.dll` SHA-256：
  `EBFF37B5EAD3F7BC066B2F84E208F2CA76B6F92BB9571253A54268A126A07EF8`。

## ABI

- 后向兼容 bump：v0.3 → v0.4；不修改既有 POD。
- 新增四个 exports：`apxBindRenderVertices`、
  `apxGetRenderVertexBindings`、`apxSetRenderTriangles`、
  `apxGetRenderVertexNormals`。
- 精确 export 集为 19，已同步 `.def`、CMake verifier、plugin sync
  `$expected` 与 Unity reflection 四处。
- 九个 v0.0 frozen symbols、后续既有 additive symbols 及 16-byte
  `ApxDistanceConstraintDesc` 均未改动。

## Acceptance

- [x] 一次性 deterministic binding，binding 可序列化。
- [x] CPU/CUDA position 与 normal 求值均为固定顺序、唯一写者。
- [x] unit、60 帧 bit determinism、DL-4 crosscheck、K=5 perf 全绿。
- [x] Unity Mesh 跟随形变、normal 有限、direct NativeArray、每帧 0 B GC。
- [x] v0.4 纯 additive，19-symbol 四处集合一致。
- [x] native clean 后同步插件；正式 XML 与 SHA-256 已落盘。
- [x] 未删除文件、未修改 D1–D10 或 DL-1–DL-10、未触碰 P0-L。

## Open questions

- 非阻塞：Phase 4 将两次 blocking readback 替换为 CUDA external-memory /
  Unity `GraphicsBuffer` interop；当前实测成本与 TODO 已留痕。
- 未改变 ARCHITECTURE §6 的意图；本次只补齐其 deterministic binding、
  GPU output 与 normal 实现选择，无需人类裁决架构偏移。

## Decision Log

- 新增 `DL-17`；既有 `DL-12` 保留早期 caller-provided mapping 决策，
  未修改任何既有 DL。

---

# 历史快照：早期确定性双网格映射

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity 分支：`feat/P1-3-dual-grid-mapping`
- native commits：
  - `ea5251c` `feat: 实现确定性双网格映射 [P1-3]`
  - `b5be283` `perf: 记录双网格映射 K5 基线 [P1-3]`
- Unity commits：
  - `0a36509` `feat: 接入双网格映射 Unity 查询 [P1-3]`
  - `5698244` `build: 同步双网格映射 Unity 插件 [P1-3]`

## What

- render vertex 以三个互异 stable simulation particle ID 与三项非负权重绑定；
  caller order 即 stable render vertex ID。
- native 以固定 `(A+B)+C` 次序归一化权重；非法批次保留全部旧 binding 与
  render positions，不发生部分替换。
- 每个 fixed substep 在 velocity update 后求值；CPU 按 ID 升序，CUDA
  每线程唯一写一个输出，无 atomic、compaction 或 ID 重排。
- GPU 常驻 binding SoA 与 render position；常规 step 不做 host readback，
  查询只同步并下载 render position buffer。
- Unity 暴露 count-only、caller-owned buffer 和 managed allocation 三种同步
  查询，并验证容量不足不写。

## Files

- native core：`src/core/cutting/dual_grid_mapping.*`、`src/core/world.*`
- compute：`src/compute/render_mapping_kernel_args.h`、`src/compute/backend.h`、
  `src/compute/cuda/{cuda_backend.cu,cuda_distance_pipeline.*}`
- ABI：`include/adaptorphysx/apx_c_api.h`、`src/abi/apx_c_api.*`
- tests：新增 mapping unit、CPU/CUDA determinism、CPU/CUDA crosscheck，
  并扩展 C API/layout/export 与固定 100k perf workload
- perf：`tests/perf/phase1_dual_grid_rtx4070_laptop.json`
- Unity：`NativeTypes.cs`、`NativeMethods.cs`、`NativeWorld.cs`、
  `NativeWorldEditModeTests.cs`、plugin DLL 与 README

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 80/80 | 6/6 | n/a | n/a | pass |
| CPU Release | 79/79 | 6/6 | n/a | n/a | pass |
| CUDA Debug | 97/97 | 12/12 | 14/14 | 2 pass + 2 Release-only skip | gate pass |
| CUDA Release | 96/96 | 12/12 | 14/14 | 4/4 | pass |

- unit：覆盖角点/边/内部权重、固定次序归一化、空替换、非法/重复/越界 ID、
  负权、零和、NaN/Inf、和溢出、strong guarantee、C ABI count/capacity
  契约以及 24-byte POD layout。
- determinism：CPU 与 CUDA 各自双跑 60 帧，对 simulation state、binding
  IDs/weights 与 render positions 做逐帧完整状态 hash，结果逐位一致。
- crosscheck：step 1 使用 `1e-5`，第 60 帧使用 `1e-4`；binding
  IDs/count/weights 精确相等。fixture 权重均 `≥1`、总和 `≥4`，避开零权重与
  归一化非法临界面，并以前置断言锁定 margin。
- P0 legacy bit-compatible：相对 native `phase/P1-integration` 对指定三个
  P0 源文件及既有 C ABI determinism/crosscheck fixtures 执行
  `git diff --exit-code`，结果为 0。仅 C ABI 版本/layout/export 单测与 Unity
  reflection 精确集合因 ABI v0.2 做了机械同步。

### 性能

- 固定 workload：100,000 particles、298,701 cloth constraints、297,405 bend
  constraints，再增加 100,000 render bindings；2 substeps、8 iterations、
  120 warmup、600 samples；mapping kernel 与同步包含在计时内，不含 readback。
- RTX 4070 Laptop 的五个独立进程窗口（median / p95 ms）：
  - `4.3249 / 5.9438`
  - `4.2147 / 6.0709`
  - `4.0349 / 5.8063`
  - `4.5977 / 6.2712`
  - `4.5914 / 5.9316`
- 保守结果：最大 median `4.5977 ms`，paired p95 `6.2712 ms`；
  满足 median ≤ 8 ms、p95 < 16.667 ms。

### Unity

- Unity 2022.3.54f1 batchmode EditMode：
  `12/12 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-3-unity/results.xml`
- packaged native baseline：
  `b5be283549b663b84099845814e87a2ae9d620c0`
- `adaptorphysx.dll` SHA-256：
  `DAF7C0292DDE41E4757956E5134E898E637DD07F1045C3F343EDBBFC2C433DF0`

## ABI

- 后向兼容 bump：v0.1 → v0.2。
- 新增 24-byte `ApxRenderVertexBindingDesc` 与两个 exports：
  `apxSetRenderVertexBindings`、`apxGetRenderVertexPositions`。
- 精确 export 集从 12 增至 14，已在 `.def`、CMake verifier、plugin sync
  `$expected` 与 Unity EditMode reflection 四处同步。
- 已冻结九个 v0.0 symbols、v0.1 的三个 additive symbols 与所有既有 POD
  （尤其 16-byte `ApxDistanceConstraintDesc`）均未改动。

## Acceptance

- [x] render vertex 绑定使用 stable particle IDs 与 stable caller-order ID。
- [x] 权重固定次序归一化，非法批次 strong guarantee。
- [x] CPU/CUDA 每输出唯一写者，并只在 fixed substep 末尾求值。
- [x] 60 帧 determinism 与未放宽的 DL-4 crosscheck 全绿。
- [x] count-only、caller-owned、容量不足不写及 allocation 查询在
  native/Unity 均覆盖。
- [x] 固定 100k cloth+bend + 100k mapping workload 的 K5 绝对性能门通过。
- [x] ABI v0.2 为纯 additive；四处符号集合一致。
- [x] 未删除文件；未修改 D1–D10 或 DL-1–DL-10；P0-L 保持原状态。

## Open questions

- 无阻塞项。P1-5 可消费 stable render vertex ID 与 positions 扩展渲染拓扑。

## Decision Log

- 新增 `DL-12`：锁定三点 stable-ID mapping、固定次序权重归一化、substep
  求值边界、唯一写者规则与 additive ABI v0.2。
- 未修改任何既有 DL；`DL-11` 保留给 P1-4。
