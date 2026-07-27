# P1-7 交接：裂口两侧确定性自碰撞

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity feature 分支：`feat/P1-7-seam-self-collision`
- native feature commit：`6c9e22b` `fix(P1-7): 接通运行时分裂粒子自碰撞`
- native integration commit：`63cd295`
- Unity managed commit：`91ad058` `test(P1-7): 覆盖 Unity 裂口自碰撞`
- Unity plugin commit：`0ec6ec8` `build(P1-7): 同步 Unity 自碰撞插件`
- Unity integration commit：`755d2fe`

## What

- 修复 CPU `World::cut` 的 runtime split 容量不变量：启用 particle collision 时，
  在提交新增 particle 前先准备等长的 collision position scratch 与 spatial-hash entries。
- 分配、stable cloth/bend schedule 重建全部成功后才统一提交；非法 query 与分配失败保持
  原 world，不把部分 topology 或 scratch 暴露给后续 substep。
- CUDA 延续 topology seal 时的 2× particle capacity；新增验证证明 cut 追加的 stable ID
  立即进入现有 stable spatial hash、canonical contact IDs 与 Jacobi solve。
- seam fixture 的 source/split 初始重合；`(sourceId, splitId)` 接触精确可见，后续固定子步
  中两侧分开并受各自 cloth constraint 约束，不压缩数组、不重排 ID、不增加浮点 atomic。

## Files

- native 实现：`src/core/cutting/cut_query.cpp`
- unit：`tests/unit/seam_self_collision_test.cpp`
- determinism：
  `tests/determinism/seam_self_collision_determinism_test.cpp`、
  `tests/determinism/cuda_seam_self_collision_determinism_test.cpp`
- crosscheck：`tests/crosscheck/seam_self_collision_cpu_cuda_test.cpp`
- perf：`tests/perf/cuda_seam_self_collision_100k_benchmark_test.cpp`
- Unity：`Assets/Plugins/AdaptorPhysX/Tests/EditMode/NativeWorldEditModeTests.cs`
- plugin baseline：`Assets/Plugins/AdaptorPhysX/README.md` 与
  `Assets/Plugins/AdaptorPhysX/x86_64/adaptorphysx.dll`

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 88/88 | 8/8 | n/a | n/a | pass |
| CPU Release | 87/87 | 8/8 | n/a | n/a | pass |
| CUDA Debug | 106/106 | 16/16 | 16/16 | 2 pass + 3 Release-only skip | gate pass |
| CUDA Release | 105/105 | 16/16 | 16/16 | 5/5 | pass |

- unit：3/3，覆盖 collision-enabled runtime split、collision-disabled path、
  invalid query strong guarantee、canonical seam pair、首步与 60 帧分离/finite。
- determinism：CPU 1/1、CUDA 1/1；两次独立运行逐帧比较完整 particle state、
  cloth endpoints/flags/lambdas/order 与 contact IDs，60 帧 bit hash 全等。
- crosscheck：1/1；cut result、particle count、constraint endpoints/flags 与所有
  contact IDs 精确相等；step 1 为 `1e-5`、其后至 60 帧为 `1e-4`，固定粒子逐位相等。
- P0 legacy bit-compatible：指定三个 P0 test sources 与 C ABI determinism/crosscheck
  fixtures 相对 `phase/P1-integration` 的 `git diff --exit-code` 为 0；ABI/export 集合未改。

### perf

- 固定 workload：400×250 = 100,000 initial particles、250 stable seam splits、
  100,250 active particles、500 cloth constraints、collision radius `0.01`、
  fixed dt `1/120 s`、每帧 2 substeps、每子步 1 iteration、120 warm-up + 600 samples。
- timing scope：CUDA Release `step + sync`；K=5 独立进程：

| window | median ms | p95 ms | cut event ms |
|---:|---:|---:|---:|
| 1 | 2.7883 | 4.8479 | 7.9494 |
| 2 | 2.7982 | 4.6212 | 8.9717 |
| 3 | 2.7815 | 4.6065 | 9.6536 |
| 4 | 3.1066 | 5.0950 | 9.7096 |
| 5 | 2.9028 | 4.3868 | 11.2736 |

- 保守结果：最大 median `3.1066 ms`、最大 p95 `5.0950 ms`，通过
  median ≤ `16.667 ms`、p95 ≤ `33.334 ms`；未触发 `blocked:perf` / P1-9。
- 环境：NVIDIA GeForce RTX 4070 Laptop GPU（driver 596.49）；
  Intel Core i9-13900HX；MSVC 19.44.35226、CUDA 12.6、CMake 3.30.2。

### Unity

- Unity 2022.3.54f1 formal batchmode：
  `25/25 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-7-unity/results.xml`。
- 首轮 fixture 诊断为 23/25：两个新增 case 漏了 C ABI topology materialization
  前置，均被正确拒绝为 `InvalidState`；补入既有 `Step(0.5 * fixedDt)` 契约后，
  clean managed commit → 重新 sync → formal run 全绿。

## ABI

- 无 C ABI 变更；保持 v0.3、15-symbol 精确集合与所有既有 POD layout。
- plugin native baseline：
  `6c9e22b0aaba3dd58caf7e6a7a1b4e4764c75450`。
- `adaptorphysx.dll` SHA-256：
  `3FA35B658E4632E093CFFFCC7157C6CAAA738DDB2F0A984951D670E2E7ECBD3B`。
- `cudart64_12.dll` 未变：
  `3DF50CF48718712F17B8C77AD72C45A1F43FF94781E302A4BE7F1D7A9B66C746`。
- 两个 Unity DLL `.meta` 相对 integration branch 零差异。

## Acceptance

- [x] runtime split particle 在下一固定子步进入 CPU/CUDA self-collision。
- [x] stable particle ID 只追加；topology 只在显式 cut 边界提交。
- [x] canonical source/split contact ID 在 CPU/CUDA 精确一致。
- [x] 裂口两侧首步分开并在 60 帧约束演化中保持 finite 与可分离。
- [x] unit / determinism / crosscheck / perf 四类新增测试齐备并通过。
- [x] native 四配置、P0 legacy 零差异与 Unity 25/25 全绿。
- [x] 100k 级 K5 绝对性能门通过；未降低 workload 或容差。
- [x] native clean → managed commit/clean → plugin sync → EditMode → DLL/README
  独立提交；无文件删除、移动或 GUID 改动。
- [x] 未修改 ABI、DL-4/DL-5、D1–D10 或 DL-1–DL-14；P0-L 原状态不变。

## Open questions

- 无阻塞项。P1-8 可直接把该 seam fixture 与 fixed-tick command replay 接入 demo；
  当前性能 fixture 专注 collision hot path，不把一次性 cut event 计入 steady frame budget。

## Decision Log

- 新增 `DL-15`：锁定 runtime split collision scratch 容量、canonical seam contact 与
  CPU/CUDA 固定提交/求解顺序。
- 未修改任何既有 DL。
