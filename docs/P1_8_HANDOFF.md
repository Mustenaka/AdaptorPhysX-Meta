# P1-8 交接：Unity Phase 1 demo、确定性回放与 100k 性能

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity feature 分支：`feat/P1-8-unity-demo-replay`
- native feature commit：`ac07d34` `test(P1-8): 复验 demo native 门禁`
- native integration commit：`f48d9c0`
- Unity 主要 commits：
  - `1b350a0` `feat(P1-8): 交付 Unity demo 与确定性回放`
  - `2cb9b49` `test(P1-8): 验证 demo 场景固定步精切`
  - `94305e5` `fix(P1-8): 避开 replay 切割临界形变`
- Unity integration commit：`6bc926e`

## What

- `PhaseOneClothWorkload` 从显式参数确定性生成 row-major particles、warp/weft
  constraints、三点 render bindings 与 triangle indices；顶行固定，IDs/counts/order 可审核。
- `PhaseOneReplayTimeline` 要求连续 sequence ID、非递减 positive fixed tick 和 finite
  `ApxCutQuery`；immutable clone 防 caller 后改，cursor 对 tick 回退/漏帧 fail-fast。
- `PhaseOneReplayHash` 以固定 little-endian byte order 对命令、cut result 与完整 position
  state 做 FNV-1a，不读取 wall-clock、随机数或 render frame。
- `PhaseOneDemoController` 默认创建 400×250 cloth，显式以 `1/60` frame delta 驱动
  `1/120` native fixed step；第 1 fixed tick 提交 scripted cut，live mouse intent 仍由
  `ApxBladeInteractor` 在 fixed tick 采样。`DefaultExecutionOrder(-100)` 固定 blade
  command 在 demo step 前提交。
- native render bindings 每帧回读并更新 100k Unity mesh；同一个 replay/live query
  同时驱动独立 `ObjCut` precision preview，避免把 wall-clock 或渲染对象写回核心状态。
- `PhaseOneDemoSceneBuilder` 可重复生成 `Assets/Scenes/PhaseOneDemo.unity`，场景含
  Camera、Light、100k runtime cloth、precision-cut preview 与 fixed-tick blade。
- 场景门真正进入 PlayMode：固定反射步进 31 次，精确得到 250 stable splits、
  100,250 particles、非零 state hash 与非零 render cut triangles。

## Files

- runtime：
  - `Assets/Plugins/AdaptorPhysX/Runtime/PhaseOneClothWorkload.cs`
  - `Assets/Plugins/AdaptorPhysX/Runtime/PhaseOneReplay.cs`
- Unity adapter：`Assets/Scripts/APEX/Usage/PhaseOneDemoController.cs`
- fixed ordering：`Assets/Scripts/APEX/Usage/ApxBladeInteractor.cs`
- scene/source：`Assets/Scenes/PhaseOneDemo.unity`、
  `Assets/Editor/PhaseOneDemoSceneBuilder.cs`
- tests：`Assets/Plugins/AdaptorPhysX/Tests/EditMode/PhaseOneDemoEditModeTests.cs`
- 所有新 `.cs`、folder、scene 均有对应 `.meta`，GUID 全集无重复。

## Tests

### native 四配置（native 源码相对 P1-7 无变更）

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 88/88 | 8/8 | n/a | n/a | pass |
| CPU Release | 87/87 | 8/8 | n/a | n/a | pass |
| CUDA Debug | 106/106 | 16/16 | 16/16 | 2 pass + 3 Release-only skip | gate pass |
| CUDA Release | 105/105 | 16/16 | 16/16 | 5/5 | pass |

- P0 legacy bit-compatible：指定三个 P0 tests 与 C ABI determinism/crosscheck
  fixtures 相对 `phase/P1-integration` 的 `git diff --exit-code` 为 0。

### P1-8 四类与场景门

- unit：1/1，精确检查 4×3 fixture 的 12 particles、17 constraints、
  12 bindings、36 indices、row-major IDs、direction、固定顶行，以及 invalid
  workload/query、sequence/tick、漏帧和 immutable timeline。
- determinism：1/1；同一 CPU replay 独立运行两次 60 帧，每帧 command/cut、
  full positions 与 broken IDs 的累计 bit hash 全等。
- crosscheck：1/1；CPU/CUDA cut result、broken IDs、particle count 精确相等；
  step 1 使用 `1e-5`、60 帧使用 `1e-4`。
- perf：1/1；见下表，K5 全部通过。
- scene integration：1/1；打开已提交 scene → EnterPlayMode → 固定推进 31 ticks，
  scripted cut 250 splits、native/render 同 query 均实际生效。

### Unity K5 与 100k 性能

- 五个独立 Unity 2022.3.54f1 batchmode 窗口均为：
  `30/30 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-8-unity/results-k1.xml` 至 `results-k4.xml`，
  正式第五窗口为 `results.xml`。
- 固定 workload：100,000 initial particles、250 splits、100,250 active particles、
  199,350 warp/weft constraints、100,000 render bindings、particle radius `0.006`、
  2 iterations、2 substeps/frame、120 warm-up + 600 samples。
- timing scope：`NativeWorld.Step(1/60) + 100k render-position readback`；
  初始化与一次性 cut event 排除在 steady frame budget 之外并单独记录。

| window | median ms | p95 ms | cut event ms |
|---:|---:|---:|---:|
| 1 | 8.1660 | 9.2410 | 162.4459 |
| 2 | 8.1973 | 9.2801 | 160.9359 |
| 3 | 8.2755 | 9.5147 | 155.7852 |
| 4 | 8.2477 | 9.2821 | 155.1477 |
| 5 | 8.2999 | 9.3754 | 158.9951 |

- 保守结果：最大 median `8.2999 ms`、最大 p95 `9.5147 ms`，通过
  median ≤ `16.667 ms`、p95 ≤ `33.334 ms`；最大 cut event `162.4459 ms`。
- 环境：NVIDIA GeForce RTX 4070 Laptop GPU（driver 596.49）；
  Intel Core i9-13900HX；MSVC 19.44.35226、CUDA 12.6、CMake 3.30.2。

## ABI

- 无 C ABI 变更；保持 v0.3、15-symbol 精确集合与所有既有 POD layout。
- 本任务 native 源码无变更，未重建 plugin DLL。
- P1-7 plugin baseline 保持：
  `6c9e22b0aaba3dd58caf7e6a7a1b4e4764c75450`。
- `adaptorphysx.dll` SHA-256 保持：
  `3FA35B658E4632E093CFFFCC7157C6CAAA738DDB2F0A984951D670E2E7ECBD3B`。

## Acceptance

- [x] 可直接打开、可重复生成的 `PhaseOneDemo.unity` 已提交。
- [x] 100k anisotropic cloth、cut/split、self-collision、render bindings/readback、
  precise render cut 与 live blade 组合到同一 fixed-tick 场景。
- [x] replay schema/order/tick 强验证，60 帧 CPU bit determinism 全绿。
- [x] CPU/CUDA 离散量 exact、浮点满足 DL-4。
- [x] 已提交场景实际进入 PlayMode 并完成 scripted native/render cut。
- [x] Unity 100k `step + render readback` K5 达到 60+FPS 绝对门。
- [x] native 四配置、P0 legacy 零差异、Unity K5 30/30 全绿。
- [x] 新资产与 `.meta` 成对，GUID 唯一；无文件删除、移动或遗留 GUID 改动。
- [x] 未修改 ABI、DL-4/DL-5、D1–D10 或 DL-1–DL-15；P0-L 原状态不变。

## Open questions

- 无阻塞项。一次性 100k cut event 最慢 `162.4459 ms`，当前按 DL-11 明确属于
  显式非热路径；若产品要求 cut event 也小于一帧，应在后续任务单独做 GPU-native
  topology classification，而不挪动本任务 steady-frame 性能口径。

## Decision Log

- 新增 `DL-16`：锁定 Phase 1 replay schema、scene fixed-tick ordering 与
  100k Unity `step + render readback` 性能方法学。
- 未修改任何既有 DL。
