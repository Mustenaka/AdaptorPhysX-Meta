# P1-1 交接：布料距离、弯曲与各向异性

## Task

- 状态：`review`（保留给 Claude Code 统一审核，不置 `done`）
- 任务分支：superproject / native / Unity 均为
  `feat/P1-1-cloth-anisotropy`
- native commits：
  - `0c1957d` `feat: 实现确定性布料与弯曲约束 [P1-1]`
  - `8f540fd` `perf: 固化布料弯曲 K5 基线 [P1-1]`
  - `6d00c2a` `fix: 隔离插件提交态构建并回归旧碰撞 [P1-1]`
- Unity commits：
  - `97489dd` `feat: 接入布料与弯曲 C ABI [P1-1]`
  - `083ae0e` `build: 更新布料弯曲 Unity 插件 [P1-1]`

## What

- 新增 warp / weft / shear 三类 cloth distance constraint，分别保存
  compliance、break threshold、stable ID、lambda 与单向 active flag。
- 新增四粒子 isometric bend constraint；rest 几何退化时永久 deterministic
  no-op，运行时退化不写入非有限状态。
- 把 graph coloring 泛化为 participant-based stable greedy schedule；所有 family
  均按 stable constraint ID 建表并保持固定执行次序：
  legacy distance → cloth distance → bend → collision。
- CPU 与 CUDA 均实现 cloth/bend；每个 color 内每粒子唯一写者，无浮点
  `atomicAdd`，无 `--use_fast_math`。
- Unity 增加 v0.1 POD、P/Invoke、managed wrapper 与 CPU/CUDA EditMode 覆盖。
- 插件同步改用 commit-keyed build 目录，并校验 Ninja project-header
  dependency database，避免私有 C++ 布局跨提交混编。

## Files

- native core：`src/core/constraints/{cloth_constraint,bend_constraint,constraint_graph}.*`、
  `src/core/world.*`
- CUDA：`src/compute/bend_kernel_args.h`、
  `src/compute/cuda/{cuda_backend,cuda_distance_pipeline}.*`
- ABI：`include/adaptorphysx/apx_c_api.h`、`src/abi/apx_c_api.*`
- 测试：`tests/{unit,determinism,crosscheck,perf}/` 下的 P1-1 fixtures
- Unity：`Assets/Plugins/AdaptorPhysX/Runtime/*.cs`、
  `Tests/EditMode/NativeWorldEditModeTests.cs`、插件 DLL 与 README
- 构建溯源：`tools/sync_unity_plugin.ps1`

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 71/71 | 4/4 | n/a | n/a | pass |
| CPU Release | 70/70 | 4/4 | n/a | n/a | pass |
| CUDA Debug | 86/86 | 8/8 | 12/12 | 2 pass + 2 Release-only skip | gate pass |
| CUDA Release | 85/85 | 8/8 | 12/12 | 4/4 | pass |

- P1-1 unit：storage、非法批次、stable coloring、literal bend stencil、
  rest/current degenerate、fixed bit preservation、各向异性量化与旧碰撞回归。
- determinism：CPU 与 CUDA 各自重复运行 60 帧，每帧完整 state / metadata /
  schedule hash bit-exact。
- crosscheck：step 1 使用 `1e-5`，60 帧使用 `1e-4`；fixed state 与
  IDs/directions/active flags 精确相等。
- P0 legacy 证明：相对 native 基线 `ec1ec95` 对
  `fixed_step_determinism_test.cpp`、
  `cuda_distance_determinism_test.cpp`、
  `distance_cpu_cuda_test.cpp`、
  C ABI determinism/crosscheck fixtures 执行 `git diff --exit-code`，结果为 0。
  仅机械更新 ABI header/unit export 期望与 Unity reflection 集合。

### 性能

- 固定 workload：100,000 particles、298,701 cloth constraints、
  297,405 bend constraints、2 substeps、8 iterations、120 warmup、
  600 samples、construction/upload excluded。
- RTX 4070 Laptop，五个独立进程窗口：
  - `4.8092 / 6.7590 ms`
  - `4.9704 / 6.5086 ms`
  - `5.0415 / 6.5881 ms`
  - `4.4079 / 5.8720 ms`
  - `4.6406 / 6.0665 ms`
- 保守结果（最大 median 所在窗口）：median `5.0415 ms`，
  paired p95 `6.5881 ms`；满足 median ≤ 8 ms、p95 < 16.667 ms。
- 原始记录：`AdaptorPhysX_Native/tests/perf/phase1_cloth_bend_rtx4070_laptop.json`。

### Unity

- Unity 2022.3.54f1 batchmode EditMode：
  `8/8 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-1-unity/results.xml`
- packaged native baseline：`6d00c2aafc8cfeac6b377cad3113a4cc5d586960`
- `adaptorphysx.dll` SHA-256：
  `2FABC81F4467BAA52B3D2F027AC672B10A22C78D8E90B19B3AFA8E0E4E7D3BA0`

## ABI

- `APX_ABI_VERSION_MINOR`：`0 → 1`，major 保持 0。
- 既有九个 v0.0 exports 与所有既有 POD（含 16-byte
  `ApxDistanceConstraintDesc`）未改。
- 新增 24-byte `ApxClothDistanceConstraintDesc`、24-byte
  `ApxBendConstraintDesc`。
- 新增三个 additive exports：
  `apxAddClothDistanceConstraints`、`apxAddBendConstraints`、
  `apxGetBrokenClothDistanceConstraintIds`。
- 四处符号集合已同步：`.def`、CMake export verifier、plugin sync
  `$expected`、Unity reflection expectation。

## Acceptance

- [x] 距离 + isometric bend 同时在 CPU/CUDA 工作。
- [x] 经向硬约束 mean strain ≤ 0.02，纬向柔约束 mean strain ≥ 0.10，
  且前者 < 后者的 25%，证明各向异性可量化调节。
- [x] fixed dt / fixed iteration / fixed family order / stable coloring。
- [x] 60 帧双跑 bit-exact；CPU/CUDA 满足未放宽的 DL-4。
- [x] 十万粒子 cloth+bend Release 性能通过绝对硬门。
- [x] Unity v0.1 layout、精确 12 exports、CPU/CUDA 60 帧 smoke 全绿。
- [x] 未删除文件；未更改 D1–D10 或 DL-1–DL-9；P0-L 保持原状态。

## Open questions

- 本任务没有阻塞项。break threshold 的实际提交语义在 P1-2 实现；P1-1
  只建立稳定 active/query 数据通路。
- P1-1 的首次插件增量构建暴露旧 Ninja dependency database 缺头依赖；
  该中间 DLL 未提交，已由 commit-keyed clean build 替换并新增回归门。

## Decision Log

- 新增 `DL-10`：Phase 1 cloth/bend 公式、family 调度顺序与 additive ABI v0.1。

