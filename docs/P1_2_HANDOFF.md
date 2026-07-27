# P1-2 交接：确定性撕裂与邻域应力传播

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity 分支：`feat/P1-2-tearing`
- native commits：
  - `f0fbe6e` `feat: 实现确定性布料撕裂与传播 [P1-2]`
  - `77452f7` `perf: 记录撕裂分类 K5 基线 [P1-2]`
- Unity commits：
  - `245069b` `feat: 暴露稳定撕裂 ID 查询 [P1-2]`
  - `1dec428` `build: 更新撕裂插件与校验基线 [P1-2]`

## What

- 每个 fixed substep 在 integration 后、solver iteration 前统一分类撕裂。
- CPU 按 stable cloth constraint ID 升序分类；CUDA 每线程只写自身
  `activeFlag`，均只允许 `1 → 0`，不压缩数组、不重排 ID、不重建 schedule。
- 使用平方距离；等于 break threshold 时断裂，压缩侧不触发；非有限平方距离进入
  sticky numerical failure。
- supporting cloth edge 在同一 substep 断裂后，关联 bend 立即成为 no-op。
- broken-ID 查询保持累计、升序、non-consuming；Unity 新增 count-only 与
  caller-owned buffer API，并保留原分配式便捷 API。
- P1-1 各向异性专用夹具的 warp break threshold 从 `1.1` 提高到 `10.0`，
  仅用于继续隔离各向异性刚度，不改断言、容差、workload 或任何 P0 测试。

## Files

- native core：`src/core/constraints/cloth_constraint.cpp`、`src/core/world.*`
- compute：`src/compute/tear_kernel_args.h`、`src/compute/backend.h`、
  `src/compute/cuda/{cuda_backend.cu,cuda_distance_pipeline.cpp}`
- tests：`tests/unit/tear_classification_test.cpp`、
  `tests/determinism/{tear_determinism,cuda_tear_determinism}_test.cpp`、
  `tests/crosscheck/tear_cpu_cuda_test.cpp`、C ABI query tests 与 CMake 注册
- perf：`tests/perf/phase1_tearing_rtx4070_laptop.json`
- Unity：`NativeWorld.cs`、`NativeWorldEditModeTests.cs`、plugin DLL 与 README

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 76/76 | 5/5 | n/a | n/a | pass |
| CPU Release | 75/75 | 5/5 | n/a | n/a | pass |
| CUDA Debug | 92/92 | 10/10 | 13/13 | 2 pass + 2 Release-only skip | gate pass |
| CUDA Release | 91/91 | 10/10 | 13/13 | 4/4 | pass |

- unit：覆盖 equality、below-threshold、完全压缩、重复稳定查询、broken lambda
  `+0`、supporting bend 同 substep no-op、平方溢出 poison，以及 CPU/CUDA C ABI
  count/capacity 契约。
- determinism：CPU 与 CUDA 各自双跑 60 帧，完整连续状态、metadata、active
  flags、broken IDs 与 schedule hash 逐位一致；literal 首断帧为 ID 0/第 1 帧、
  ID 1/第 2 帧。
- crosscheck：step 1 使用 `1e-5`，第 2 帧至第 60 帧使用 `1e-4`；IDs、flags
  精确相等。fixture 前置断言必断侧 `≥1.21×breakSquared`、必不断侧
  `≤0.81×breakSquared`。
- P0 legacy bit-compatible：相对 native `phase/P1-integration` 对指定三个 P0
  源文件及既有 C ABI determinism/crosscheck fixtures 执行
  `git diff --exit-code`，结果为 0。

### 性能

- 固定 workload：100,000 particles、298,701 cloth constraints、297,405 bend
  constraints、2 substeps、8 iterations、120 warmup、600 samples；threshold
  固定为 100，预期 0 次断裂，分类成本包含在计时内。
- RTX 4070 Laptop 的五个独立进程窗口（median / p95 ms）：
  - `4.2380 / 5.7051`
  - `4.4420 / 6.0152`
  - `4.5829 / 6.0099`
  - `4.4182 / 5.7323`
  - `4.5282 / 6.0449`
- 保守结果：最大 median `4.5829 ms`，paired p95 `6.0099 ms`；
  满足 median ≤ 8 ms、p95 < 16.667 ms。

### Unity

- Unity 2022.3.54f1 batchmode EditMode：
  `10/10 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-2-unity/results.xml`
- packaged native baseline：
  `77452f71f6789b378d6b1d7c64c5579fb12c7b39`
- `adaptorphysx.dll` SHA-256：
  `EA7394E277794D15B0D284F789770DC657B10D90ACE35602A2CF2CE7E7C2CFFD`

## ABI

- 仍为 v0.1；本任务不 bump ABI、不新增 POD、不新增 export。
- 已冻结九个 v0.0 symbols、既有 POD（含 16-byte
  `ApxDistanceConstraintDesc`）以及 P1-1 的三个 additive symbols 均未改动。
- 精确 export 集仍为 12 个，四处期望集合无须机械更新。

## Acceptance

- [x] 超阈值 cloth edge 只在 substep 边界按 stable ID 提交断裂。
- [x] 断裂只翻转 active flag；无 compaction、ID 重排或 schedule rebuild。
- [x] supporting bend 同 substep 停止求解。
- [x] literal notch 在第 1 帧断裂，共享端点邻边在第 2 帧断裂。
- [x] CPU/CUDA 60 帧 determinism 与未放宽的 DL-4 crosscheck 全绿。
- [x] broken-ID count-only、容量不足不写、升序累计和重复查询在 native/Unity
  均覆盖。
- [x] 固定 100k workload 的 K5 绝对性能门通过。
- [x] 未删除文件；未修改 D1–D10 或 DL-1–DL-10；P0-L 保持原状态。

## Open questions

- 无阻塞项。P1-7 可在裂口两侧自碰撞场景继续验证拓扑分离后的接触行为。

## Decision Log

- 本任务未新增或修改 DL；实现遵循既有 DL-4、DL-5、DL-10。
