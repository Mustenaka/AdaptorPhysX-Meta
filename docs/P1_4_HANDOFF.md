# P1-4 交接：确定性断键切割与运行时粒子分裂

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity 分支：`feat/P1-4-cut-query`
- native commits：
  - `9560d27` `feat: 实现确定性断键切割与粒子分裂 [P1-4]`
  - `71e9829` `perf: 记录断键切割 K5 基线 [P1-4]`
- Unity commits：
  - `9a8c977` `feat: 接入运行时断键切割查询 [P1-4]`
  - `f53c477` `build: 同步断键切割 Unity 插件 [P1-4]`

## What

- 新增 swept-segment `apxCut`；start/end/side normal/radius 全量校验后，
  CPU 与 CUDA 共用固定 FP32 顺序的 host 几何分类。
- cloth constraint 以 stable ID 升序命中，只做 `active flag 1 → 0`；
  constraint 数组和 ID 永不压缩、删除或重排。
- 切缝经过共享粒子且仍有两侧 active 邻接时，按 source particle stable ID
  复制完整状态；正侧约束改绑新 ID，负侧保留原 ID，每个初始粒子最多 split 一次。
- cloth 与 bend schedule 在 topology boundary 使用同一 stable greedy 算法重建；
  bend 与 render bindings 按固定 side-sum 规则改绑。
- CUDA 在 materialize 时为 particle/collision buffers 预分配 2× capacity；
  cut 是显式 sync/readback/host classify/upload 非热路径，常规 step 继续 GPU resident。
- Unity managed wrapper 暴露 `Cut`，同步更新 particle count 与复用 readback 容量。

## Files

- native core：`src/core/cutting/cut_query.*`、`src/core/world.h`、
  `src/core/constraints/constraint_graph.h`
- CUDA：`src/compute/cuda/cuda_distance_pipeline.*`
- ABI：`include/adaptorphysx/apx_c_api.h`、`src/abi/apx_c_api.*`
- tests：新增 cut unit、CPU/CUDA determinism、CPU/CUDA crosscheck，
  并扩展 C API/layout/export 与固定 100k perf workload
- perf：`tests/perf/phase1_cut_rtx4070_laptop.json`
- Unity：`NativeTypes.cs`、`NativeMethods.cs`、`NativeWorld.cs`、
  `NativeWorldEditModeTests.cs`、plugin DLL 与 README

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 85/85 | 7/7 | n/a | n/a | pass |
| CPU Release | 84/84 | 7/7 | n/a | n/a | pass |
| CUDA Debug | 103/103 | 14/14 | 15/15 | 2 pass + 2 Release-only skip | gate pass |
| CUDA Release | 102/102 | 14/14 | 15/15 | 4/4 | pass |

- unit：覆盖非法/退化/no-hit query、stable cut ID、单向 active flag、
  coincident bond、state bit-copy、每初始粒子一次 split、正负侧改绑、bend/render
  改绑、schedule conflict-free、两侧独立运动及失败 strong guarantee。
- determinism：CPU 与 CUDA 各自双跑 60 帧，对 particle state、constraint
  endpoints/active flags、schedule 与 cut results 做逐帧完整 hash，结果逐位一致。
- crosscheck：step 1 使用 `1e-5`、第 60 帧使用 `1e-4`；particle/constraint
  IDs、counts、active flags、endpoint rewrites 与 cut results 精确相等。fixture
  的命中/未命中距离均以显式前置断言远离 radius 临界值。
- P0 legacy bit-compatible：相对 native `phase/P1-integration` 对指定三个
  P0 源文件及既有 C ABI determinism/crosscheck fixtures 执行
  `git diff --exit-code`，结果为 0。仅 C ABI 版本/layout/export 单测与 Unity
  reflection 精确集合因 ABI v0.3 做了机械同步。

### 性能

- 固定 workload：100,000 particles、298,701 cloth constraints、297,405 bend
  constraints、100,000 render bindings；warmup 前执行一次固定 no-hit cut，
  之后仍为 2 substeps、8 iterations、120 warmup、600 samples，未降低 workload。
- RTX 4070 Laptop 的五个独立进程窗口（cut event / median / p95 ms）：
  - `135.3015 / 4.4506 / 6.1211`
  - `130.5220 / 4.8055 / 6.6855`
  - `132.6136 / 5.2034 / 7.6805`
  - `168.8161 / 4.5129 / 6.1239`
  - `167.1864 / 4.6297 / 6.0717`
- 保守结果：最大 median `5.2034 ms`，paired p95 `7.6805 ms`，
  同窗一次性 cut latency `132.6136 ms`；满足 median ≤ 8 ms、
  p95 < 16.667 ms。

### Unity

- Unity 2022.3.54f1 batchmode EditMode：
  `14/14 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-4-unity/results.xml`
- packaged native baseline：
  `71e9829d143c11b783761c2999800519b6d10aaf`
- `adaptorphysx.dll` SHA-256：
  `E3C4060C5D5664028DECBF928B22D16641F6B45A481E1D90CF3F5E32C48F248E`

## ABI

- 后向兼容 bump：v0.2 → v0.3。
- 新增 40-byte `ApxCutQuery`、16-byte `ApxCutResult` 与 `apxCut`。
- 精确 export 集从 14 增至 15，已在 `.def`、CMake verifier、plugin sync
  `$expected` 与 Unity EditMode reflection 四处同步。
- 新入口沿用 `guardExceptions`、fixed-width POD、不透明句柄与 `ApxResult`；
  失败不写 caller result。
- 已冻结九个 v0.0 symbols、既有 additive symbols 与所有既有 POD
  （尤其 16-byte `ApxDistanceConstraintDesc`）均未改动。

## Acceptance

- [x] swept trajectory 沿 stable constraint ID 顺序断键，active flag 只单向翻转。
- [x] shared particle split 后两侧独立运动；stable ID 不压缩、不重排。
- [x] topology 只在同步 substep boundary 提交，schedule 确定性重建。
- [x] CPU/CUDA 60 帧 determinism 与未放宽的 DL-4 crosscheck 全绿。
- [x] fixed particle/state bit-copy、非法输入与容量失败 strong guarantee 已覆盖。
- [x] 固定 100k workload 的 K5 绝对性能门通过，cut latency 如实单独记录。
- [x] ABI v0.3 为纯 additive；四处精确符号集合一致。
- [x] Unity CPU/CUDA exact cut result、particle count、broken IDs 与两侧运动全绿。
- [x] 未删除文件；未修改 D1–D10 或 DL-1–DL-10；P0-L 保持原状态。

## Open questions

- 无阻塞项。P1-5 可消费 stable split particle ID 与改绑后的 render binding，
  在 managed mesh 层生成精切顶点/边。

## Decision Log

- 新增预分配的 `DL-11`：锁定 topology seal 的 runtime cut 例外、stable-ID
  单次 particle split、active-flag-only 断键、确定性 schedule rebuild、
  CUDA 2× capacity 与 additive ABI v0.3。
- 未修改任何既有 DL。
