# P1-3 交接：确定性双网格映射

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
