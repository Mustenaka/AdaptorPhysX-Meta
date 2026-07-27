# P1-4 当前交接：DL-11 固定粒子池切割

> 本节为 `feat/P1-4-sim-cut` 的当前权威交接；下方保留此前
> `feat/P1-4-cut-query` 实施快照供审计。

## Task

- 状态：`review`，等待 Claude Code 审核；未置 `done`。
- 分支：superproject / native / Unity 均为 `feat/P1-4-sim-cut`。
- native：`b831cc9` `feat(P1-4): 实现预留粒子池确定性切割`。
- native integration：`9a353f3`。
- Unity managed：`a663e41` `feat(P1-4): 接入固定容量切割与详情查询`。
- Unity plugin：`27ea2b1` `chore(P1-4): 同步 v0.5 Unity 插件`。
- Unity integration：`bf0d6d8`。
- superproject pointer：`fa465ff` `chore(P1-4): 更新 native 与 Unity 指针`。

## What

- 按人类预裁决 DL-11，在 internal `WorldConfig` 增加 immutable
  `maximumParticleCapacity`；构造期一次 reserve CPU particle/collision storage，
  CUDA materialize 时一次分配到 maximum。
- slot active mask 与 maximum 等长；building add 激活前缀，runtime split
  按 source stable ID 升序激活最低 inactive ID，并逐位继承
  pos/prevPos/vel/invMass。active IDs 始终是连续前缀，不压缩、不重排。
- capacity 不足返回 `CAPACITY_EXCEEDED`；cut result、constraint flags、
  endpoints、particle state 与上一次成功 details 均不部分提交。
- 断键仍复用 P1-2 的 cloth `activeFlags`，按 constraint stable ID 只做
  `1→0`；cut 在同步 fixed-substep boundary 提交并确定性重建 cloth/bend
  schedule。新 active prefix 在下一 substep 直接进入 P0-7 spatial hash。
- 一个 `ApxCutQuery` 表示一段 swept segment；轨迹由调用方按稳定顺序连续
  调用 `apxCut`。这保留既有 40-byte POD，并与 P1-6 fixed-tick FIFO 一致。
- 新增 exact last-event details：newly deactivated constraint IDs、affected
  source particle IDs、activated particle IDs；均升序、查询不消费、
  count-only 可用、任一容量不足时三个 caller buffer 全部不写。
- 既有 `apxCreateWorld` 保留 reserve-only 行为；只有 additive
  `apxCreateWorldWithParticleCapacity` 启用 runtime inactive slot，避免破坏
  已发布入口语义。
- Unity 在 fixed-capacity create 时一次准备 maximum 对应的 readback array；
  `Cut()` 不再按首次调用猜测 2× 容量。demo 的单竖向切割精确预留
  `initial + rows`，100k workload 即 100,250。

## Files

- native core：`src/core/world.*`、`src/core/particles.h`、
  `src/core/cutting/cut_query.*`
- CUDA：`src/compute/cuda/cuda_distance_pipeline.*`
- ABI：`include/adaptorphysx/apx_c_api.h`、`src/abi/apx_c_api.*`
- exact exports：`src/abi/apx_c_api.def`、
  `tests/cmake/verify_c_api_exports.cmake`、`tools/sync_unity_plugin.ps1`
- native tests：P1-4 unit / determinism / crosscheck / perf 及 C API barrier
- Unity：`NativeMethods.cs`、`NativeTypes.cs`、`NativeWorld.cs`、
  `NativeWorldEditModeTests.cs`、`PhaseOneDemoEditModeTests.cs`、
  `PhaseOneDemoController.cs`、plugin DLL 与 README

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 96/96 | 8/8 | n/a | n/a | pass |
| CPU Release | 95/95 | 8/8 | n/a | n/a | pass |
| CUDA Debug | 114/114 | 16/16 | 17/17 | 2 pass + 3 Release-only skip | gate pass |
| CUDA Release | 113/113 | 16/16 | 17/17 | 5/5 | pass |

- unit：覆盖 crossing/vertex/coincident/coplanar blade、非法与 no-hit query、
  最低 inactive ID、四字段 bit-copy、active prefix、capacity strong guarantee、
  旧 create reserve-only 回归、add-after-seal 以及 details
  count-only/undersized-no-write/重复不消费。
- determinism：CPU/CUDA 各自对同一两段 literal trajectory 双跑 60 帧；
  hash 包含两段 cut result、positions/previous/velocity/invMass、particle slot
  mask、constraint endpoints/flags、schedule 与三个 exact ID 集合，逐位一致。
- crosscheck：constraint/affected/activated IDs、particle mask、counts、flags、
  endpoint rewrites 均 `EXPECT_EQ`；step 1 为 `1e-5`，第 60 帧为 `1e-4`，
  fixture 以显式前置断言远离 side/radius 临界值。
- P0 legacy：对五个冻结 fixture 执行 `git diff --exit-code` 为 0：
  `fixed_step_determinism_test.cpp`、`cuda_distance_determinism_test.cpp`、
  `distance_cpu_cuda_test.cpp`、`c_api_determinism_test.cpp`、
  `c_api_cpu_cuda_test.cpp`。

### 性能

- 环境：Windows 11 build 26200、Intel Core i9-13900HX、
  RTX 4070 Laptop 8 GiB（driver 596.49）、MSVC 19.44.35226、
  CUDA 12.6.20、`sm_89`；所有数字来自 Release 独立进程窗口。
- 100k cloth+bend+dual-mesh 固定 workload：
  100,000 particles、298,701 cloth、297,405 bend、100,000 render bindings、
  198,702 triangles、2 substeps、8 iterations、120 warmup、600 samples。
  K5 `(cut event / median / p95) ms`：
  - `114.1164 / 4.1586 / 6.1927`
  - `120.4666 / 4.1386 / 5.7260`
  - `119.5091 / 4.2622 / 6.0114`
  - `118.4457 / 4.2399 / 5.8297`
  - `138.3431 / 4.1135 / 5.9974`
- 上述 workload 保守 median `4.2622 ms`、最大 p95 `6.1927 ms`，
  通过 `8 / 16.667 ms` 门；一次性 host classify cut event 最慢
  `138.3431 ms`，未混入 steady-state。
- 100,250 active + collision + 250 runtime splits 的 K5：
  cut event 最慢 `7.4725 ms`、保守 median `2.3853 ms`、最大 p95
  `3.9630 ms`；每窗 `cut_device_reallocation=false`，cut 前后 backend
  live buffer count 与 allocated bytes 精确相等。

### Unity

- Unity 2022.3.54f1 batchmode EditMode：
  `36/36 passed, 0 failed, 0 skipped, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-4-unity/results.xml`。
- 同窗 100k demo：100,250 active，`step + direct NativeArray readback +
  mesh upload` median `6.4008 ms`、p95 `6.8149 ms`、managed allocation
  `0 B`，cut event `136.2507 ms`。
- packaged native baseline：
  `b831cc94f3d5a20a686f3a7a0d74940cb8d39d45`。
- `adaptorphysx.dll` SHA-256：
  `8C491EFD71920FD7761F8620B963FABE4E806ADA2BA482137EC7FBF6603C907B`。

## ABI

- v0.4 → v0.5，纯 additive；所有既有 POD 布局不变，
  `ApxWorldDesc` 仍为 48 bytes，`ApxDistanceConstraintDesc` 仍为 16 bytes。
- 新增 `apxCreateWorldWithParticleCapacity` 与 `apxGetLastCutDetails`；
  exact exports 19 → 21，四处集合已同步。
- 两个入口均使用 `guardExceptions`、fixed-width 参数、不透明 handle、
  caller-owned buffers 与 `ApxResult`；未修改任何既有 symbol 签名。

## Acceptance

- [x] DL-11 maximum/inactive→active 预留池按原裁决实施。
- [x] 最低 inactive ID 激活、四字段 bit-copy、capacity 明确失败且不部分提交。
- [x] 断键与 P1-2 共用 active flag；substep boundary 按 stable ID 提交。
- [x] 新粒子进入 spatial hash，自碰撞 CPU/CUDA 60 帧全绿。
- [x] exact cut details 与累计 broken IDs 均稳定、升序、不消费。
- [x] 四配置、determinism、DL-4 crosscheck、K5 perf、Unity EditMode 全绿。
- [x] ABI 纯增量、四处 exports 同步、旧 create 行为与冻结 P0 fixtures 保持。
- [x] 未删除/移动文件，未触碰 P0-L、D1–D10 或 DL-1–DL-10。

## Open questions

- 无阻塞项。CUDA cut 当前仍是显式 sync + host classify + upload 的一次性
  topology event；100k cloth+bend 的最慢实测 `138.3431 ms` 已如实记录。
  Phase 4 可评估 GPU-side classify/零拷贝，但不影响本任务 steady-state 门禁。

## Decision Log

- `DL-11`：按人类在队列启动时的预先裁决，更新为显式 immutable maximum、
  最低 inactive slot、capacity strong guarantee、无 device reallocation 与
  additive ABI v0.5；未新增其他 DL，未修改 DL-1～DL-10。

---

## 历史实施快照（保留）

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
