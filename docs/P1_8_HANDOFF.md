# P1-8 交接：Unity demo、确定性回放与 Phase 1 性能收官

> 本节是 `feat/P1-8-demo-and-gates` 在当前 v0.6/P1-7 集成线上的正式交付；
> 文末旧记录是早期 v0.3 基线，仅保留溯源，已被本节取代。

## Task

- 状态：`review`（等待 Claude Code 统一审核，不置 `done`）
- 三仓 feature 分支：`feat/P1-8-demo-and-gates`
- native feature / integration：`7978658` / `763cf04`
- Unity feature / integration：`e724ccf` / `529c4ff`
- superproject 计划 commit：`63bf734`；最终 docs/pointer 与 integration commit
  见队列报告。

## What

- 复用独立 `PhaseOneDemo.unity` 与既有附加组件，不修改
  `CutTest.unity`、`ClothSim.unity` 或其 `.meta`。
- 100k scene 继续使用 row-major stable IDs、不同 warp/weft compliance、
  fixed dt `1/120`、fixed-tick input/replay、同 query native strong commit +
  precise render cut、P1-7 active cloth-neighbor self-collision，以及 persistent
  `NativeArray` position/normal readback 与 `Mesh` upload。
- 收官门新增精确断言：serialized 400×250/2 iterations/radius 0.006/anisotropy
  参数、249 个升序 cut-broken IDs、250 stable splits、100,250 active particles、
  nonzero render cut triangles 与 finite position/normal。
- benchmark 独立命名为 `phase1_exit_unity_100k`；五个原始窗口、provenance 与
  conservative 选择规则落入 native `tests/perf`，未改变 DL-5 或 P1-1 baseline。
- Unity-MCP 本线程无可用连接；按 `unity-mcp-orchestrator` 技能的安全回退使用
  Unity 2022.3.54f1 batchmode 完成编译、数值、PlayMode scene 与 K5 验证。

## Files

- Unity 数值/scene/perf 门：
  `Assets/Plugins/AdaptorPhysX/Tests/EditMode/PhaseOneDemoEditModeTests.cs`
- 复用且未改：
  `Assets/Scenes/PhaseOneDemo.unity`、
  `Assets/Scripts/APEX/Usage/PhaseOneDemoController.cs`、
  `Assets/Plugins/AdaptorPhysX/Runtime/PhaseOneReplay.cs`、
  `Assets/Plugins/AdaptorPhysX/Runtime/PhaseOneClothWorkload.cs`
- perf 记录：
  `AdaptorPhysX_Native/tests/perf/phase1_exit_unity_rtx4070_laptop.json`、
  `AdaptorPhysX_Native/tests/perf/README.md`
- 文档：`docs/P1_8_PLAN.md`、本 HANDOFF、`docs/ROADMAP.md`、
  `docs/TASKS.md`、`docs/PHASE1_QUEUE_REPORT.md`

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 104/104 | 10/10 | n/a | n/a | pass |
| CPU Release | 103/103 | 10/10 | n/a | n/a | pass |
| CUDA Debug | 123/123 | 20/20 | 20/20 | 2 pass + 4 Release-only skip | gate pass |
| CUDA Release | 122/122 | 20/20 | 20/20 | 6/6 | pass |

- P0 frozen 三个 native sources 与两个 legacy C ABI determinism/crosscheck fixtures
  相对 P1-7 起点零差异。
- ABI header/`.def`/export verifier/sync expected 零差异；无 native 计算源码变更。
- P1-2 literal propagation 仍为 ID 0/substep 1、共享端点 ID 1/substep 2；
  P1-7 broken-edge collision restore/contact IDs 继续 CPU/CUDA exact。

### P1-8 unit / determinism / crosscheck / scene

- unit：row-major 12-particle fixture 的 IDs/counts/directions、warp/weft compliance、
  break threshold、固定顶行、bindings/indices 与 replay invalid/strong guarantee 全绿。
- determinism：同一 CPU timeline 独立运行两次 60 帧；command、cut result、
  full positions、broken IDs 与 cursor 的逐帧累计 hash bit-exact。
- crosscheck：CPU/CUDA 的 cut IDs/counts、particle count、broken IDs exact；
  positions 在 step 1 使用 `1e-5`、60 帧使用 `1e-4`。跨后端没有伪称 bit-exact，
  因 CPU/CUDA 浮点执行路径不同，DL-4 才是已锁定契约。
- scene：batchmode 打开已提交 `PhaseOneDemo.unity`，验证 400×250 serialized
  workload 与必需组件；进入 PlayMode 固定推进 31 ticks 后得到 250 splits、
  100,250 particles、nonzero replay hash 与 nonzero precise render-cut triangles。
- legacy：`CutTest.unity`、`ClothSim.unity` 及其 `.meta` 相对任务起点
  `git diff --exit-code` 为 0。

### Unity K5 与 100k 性能

- 五个独立 Unity 2022.3.54f1 batchmode 窗口均为
  `48/48 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- XML：`AdaptorPhysX_Native/out/P1-8-unity/results-final-k1.xml` 至
  `results-final-k5.xml`。
- 固定 workload：100,000 initial、250 split、100,250 active particles、
  199,350 warp/weft constraints、249 cut-broken IDs、100,000 render bindings、
  198,702 render triangles、radius 0.006、2 iterations、2 substeps/frame、
  120 warm-up + 600 samples、collision=true。
- timing：`Step(1/60) + direct NativeArray position/normal readback + Mesh upload`；
  steady managed allocation 每窗均为 `0 B`。

| window | median ms | p95 ms | cut event ms |
|---:|---:|---:|---:|
| 1 | 8.3056 | 9.3223 | 159.2044 |
| 2 | 8.3839 | 9.5666 | 154.6199 |
| 3 | 8.2904 | 9.4017 | 154.4263 |
| 4 | 8.2902 | 9.3653 | 152.5472 |
| 5 | 8.2775 | 9.4361 | 155.1192 |

- 保守结果：最大 median 的 K2 为 `8.3839 ms`、同窗 p95 `9.5666 ms`
  （约 `119.28 FPS`），通过 `16.667/33.334 ms` 绝对门。
- 最大一次性 cut event `159.2044 ms`，按 DL-11/DL-20 单独记录，不混入
  steady-state；它是产品体验待裁决项，不触发已定义的 `blocked:perf`。
- 环境：RTX 4070 Laptop GPU（driver 596.49，8188 MiB）、
  i9-13900HX、Unity 2022.3.54f1、MSVC 19.44.35226 /
  toolset 14.44.35207、CUDA 12.6.20、CMake 3.30.2。

## ABI

- 无 ABI 变更；保持 v0.6 / 22-symbol 精确集合及全部既有 POD layout。
- 本任务不重建 plugin；继续使用 P1-7 native baseline
  `6895db3a06c517cbee8d460421f7a31837845ab1`。
- `adaptorphysx.dll` SHA-256 保持
  `C786758E9656E3714C2B799195F0A2308860EB407DB3679F501A8DC787D6F215`。

## Phase 1 Exit Criteria 自评

| 条目 | 自评 | 数值证据 / 边界 |
|---|---|---|
| 实时任意轨迹剪开 + 撕裂扩展 | PASS（技术门） | 100k live/scripted query 共用 fixed-tick native/render cut；K5 119.28 FPS；P1-2 literal tear 为 ID 0/substep 1、共享端点 ID 1/substep 2。benchmark 默认 threshold 100 以保持固定拓扑，用户可调参数不混入性能口径。 |
| 各向异性可见可调 | PASS（技术门） | scene serialized warp/weft compliance `1e-7/2e-6`；P1-1 定量 strain fixture 与 P1-8 exact 参数门均通过。 |
| 渲染拓扑、法线与接缝正确 | PASS（数值门） | P1-5 triangle count/area/UV/normal/无孤立或退化顶点门；P1-8 同 query PlayMode render cut 非零，100k position/normal finite。人工观感仍属于未触碰的 P0-L。 |
| 确定性回放 | PASS | 同后端 60 帧逐帧 full-state hash bit-exact；CPU/CUDA 离散 exact、浮点 DL-4。 |
| Phase 1 完整性能 | PASS | K5 conservative `8.3839/9.5666 ms`、0 B，绝对门通过；独立 JSON/README，不污染既有基线。 |
| Claude Code 审核 | **未达标** | 本任务和 P1-1～P1-7 均只置 `review`；必须由 Claude Code 审核后才能置 `done`。 |

因此不得宣布 Phase 1 完成，也不得进入 Phase 2。P0-L 继续
`blocked:needs-human-validation`。

## Acceptance

- [x] 独立 100k demo、live arbitrary trajectory 与 scripted replay 可复验。
- [x] cut/split、tear evidence、P1-7 self-collision、dual-mesh/render cut 在同一
  Phase 1 门禁矩阵中有明确数值证据。
- [x] same-backend bit replay 与 cross-backend DL-4 边界写清。
- [x] native 四配置、Unity K5、P0/ABI/legacy scenes 零差异全绿。
- [x] 独立 tests/perf JSON + README 已落盘；未修改固定 workload 或既有 baseline。
- [x] 无文件删除、移动、GUID/`.meta` 变化；未触碰 P0-L。
- [ ] Claude Code 统一审核尚未完成。

## Open questions

- 一次性 100k cut event 最大 `159.2044 ms`；若产品要求 topology event 也小于
  16.667 ms，应另立后续优化任务，不回改当前 steady-state 基线。
- DL-6 禁止 friction/restitution；当前“卷曲”由 bend/外力与法向不穿透实现。
  若需要切向抓附手感，须由人类另行裁决 contact material。

## Decision Log

- 新增 DL-20：锁定当前 v0.6/P1-7 Phase 1 exit 证据、独立 K5 记录、
  replay 确定性边界与 cut-event 报告方式。
- 未修改 D1–D10 或 DL-1～DL-19。

---

## 附录：已被当前交付取代的早期 v0.3 记录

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
