# AdaptorPhysX Phase 1 审核报告 (Claude Code)

> 审核者：Claude Code (Opus 5)
> 审核日期：2026-08-28
> 范围：P1-1 ~ P1-8，三仓 `phase/P1-integration`
> 依据：`WORKFLOW.md §3` 审核清单、`ARCHITECTURE.md §4/§5/§8/§9`、`ROADMAP.md` D1–D10 与 DL-10~DL-20
> 被审提交：superproject `3d9172c` / native `763cf04` / Unity `529c4ff`

---

## 0. 独立复验证据

本次审核**未采信 Codex 自报数字**，全部门禁由审核者在本机重新执行。

### native 四配置（`tools/ci_local.ps1`，全新 build dir）

| 配置 | unit | determinism | crosscheck | perf | 架构边界 | clang-format |
|---|---|---|---|---|---|---|
| cpu Debug | 104/104 | 10/10 | — | — | PASS | PASS |
| cpu Release | 103/103 | 10/10 | — | — | PASS | PASS |
| cuda Debug | 123/123 | 20/20 | 20/20 | 6/6 | PASS | PASS |
| cuda Release | 122/122 | 20/20 | 20/20 | 6/6 | PASS | PASS |

四配置 exit code 均为 0，0 failed / 0 skipped。实测测试数**多于** `PHASE1_QUEUE_REPORT.md`
记录的每任务快照数（该报告为逐任务时点值，最终集成线单调增长，不构成矛盾）。

### Unity EditMode

`Unity 2022.3.54f1 -batchmode -runTests -testPlatform EditMode`：
**48/48 passed，0 failed / 0 skipped / 0 inconclusive**，0 编译错误。与 P1-8 声称一致。

> 复验陷阱备忘：`Unity.exe` 是 Windows GUI 子系统程序，PowerShell 的 `&` 调用不会阻塞等待；
> 必须用 `Start-Process -Wait` 或 `Wait-Process`，否则会得到「exit 0 但无结果 XML」的假通过。

### 四条红线（逐条实测）

1. **确定性**：`src/` 内唯一 atomic 为 `cuda_backend.cu:36` 的
   `atomicExch(numericalStatus, 1U)` —— 对 `uint32_t` 失败标志的**幂等**置位，非浮点累加，
   不违反 D8 规则 4。无 `--use_fast_math`。
2. **架构边界**：`src/core/**` 的 include 面仅为标准库 + core 自身头文件，
   **零** `cuda_runtime` / 引擎头 / 后端 API 调用。四配置的 `verify_architecture.ps1` 全部通过。
3. **C ABI 稳定**：`apx_c_api.h` 自 P0 基线至今的完整 diff **只有一行删除** ——
   `APX_ABI_VERSION_MINOR` 由 0 改 6。P0 冻结的九个符号原封未动，现共 22 个导出，
   纯 `extern "C"` + fixed-width POD + 不透明句柄，无 C++ 类型 / 异常跨界。
4. **遗留代码安全**：Unity 仓自 P1-0a 基线起 **0 删除、0 重命名、0 GUID 变更**，
   新增 `.cs` 全部配对 `.meta`。`P0-L` 未被触碰。

### 测试实质性核查（非空跑）

- 确定性测试用 FNV-1a 对 **positions + velocities + XPBD lambdas + 图着色调度顺序** 做全状态哈希，
  并以 `floatBits()` 做**位级** `EXPECT_EQ`，非容差比较。18 个文件覆盖 CPU / CUDA 两侧。
- 对拍测试：**97 条离散量 exact 断言**（拓扑 / 断裂 ID / 计数 / flags），浮点才走容差；
  容差为 step1 `1e-5` abs+rel、60 帧 `1e-4` abs+rel，对 FP32 属紧口径。
- Unity 48 例逐一映射 P1-1~P1-8，大量以 `(Cpu)` / `(Cuda)` 参数化双跑，含
  `ReplayProducesBitExactCpuHashForEveryOneOfSixtyFrames` 等托管层确定性门。

---

## Review: P1-1 布料距离+弯曲约束与各向异性

Verdict: **APPROVE**
Summary: 经 / 纬 / 剪切三类 XPBD distance + 四粒子 isometric bend stencil 落地，按 stable ID 升序
确定性 greedy coloring，family 执行次序固定。退化 stencil 有明确的有限投影行为并有专门用例覆盖。
ABI 增量纯 additive。

Findings:
- 无 P0/P1。

Determinism: PASS（`cloth_bend_determinism_test.cpp` 哈希含 lambdas 与 schedule；CPU/CUDA 各 60 帧位级一致）
Crosscheck (CPU vs CUDA): PASS
Perf vs budget: 100k 保守 resident median `5.0368 ms` / p95 `6.7639 ms`，对 8 ms 仿真预算达标；
broken-ID query `0.7602 ms`。本次复验 `CudaClothBendHundredThousandBenchmark` 通过。
ABI impact: changed（v0.0→v0.1，additive；DL-10 已在 ROADMAP 留痕）
Next: 置 `done`。

---

## Review: P1-2 撕裂：约束超阈断裂与邻域应力传播

Verdict: **APPROVE**
Summary: 断裂沿 P1-1 的 active mask 单向 `1→0`，逐帧累计 broken IDs 与 first-broken-substep 向量
显式进入状态哈希并 CPU/CUDA exact 对拍。literal trace（ID 0 / substep 1、共享端点 ID 1 / substep 2）
可复验，不是笼统的「能撕裂」。

Findings:
- 无 P0/P1。

Determinism: PASS（断裂 ID 集合与首次断裂子步入 hash，属拓扑离散量，要求 exact）
Crosscheck (CPU vs CUDA): PASS（离散 exact）
Perf vs budget: K5 median `4.7576 ms` / p95 `6.4417 ms`，达标。
ABI impact: none
Next: 置 `done`。

---

## Review: P1-3 双网格映射

Verdict: **APPROVE**
Summary: 一次性自动绑定按 simulation triangle stable ID 升序取最近点，等距时保留较小 ID 作为
tie-break —— 这是让绑定可复现的关键，做对了。法线以 CSR 邻接固定顺序 area-weighted 归约，
每个 render vertex 唯一写者，无浮点 atomic。

Findings:
- 无 P0/P1。

Determinism: PASS
Crosscheck (CPU vs CUDA): PASS
Perf vs budget: native resident median `4.4312 ms`；两次 100k position/normal 回读保守
median `0.8831 ms`；Unity K5 `7.0262 ms`、0 B 托管 GC。均达标。
ABI impact: changed（v0.2→v0.4，四个 additive exports，精确集 19；DL-12/DL-17 已留痕）
Next: 置 `done`。

---

## Review: P1-4 断键切割与运行时粒子分裂

Verdict: **APPROVE**
Summary: 严格实施人类预裁的 DL-11：显式 maximum capacity、从最低 inactive slot 分配、
逐位继承 pos/prevPos/vel/invMass、不压缩不重排不运行时扩容。容量耗尽返回 `CAPACITY_EXCEEDED`
且**不部分提交** —— `CutCapacityExhaustionPreservesManagedAndNativeState` 双后端覆盖了这条。

Findings:
- 无 P0/P1。

Determinism: PASS（分配顺序由 stable ID 与最低 inactive slot 唯一确定，无时序依赖）
Crosscheck (CPU vs CUDA): PASS
Perf vs budget: steady median `5.2034 ms` 达标；一次性 cut event `132.6136 ms` 按 DL-11/DL-20
单独记录，不混入 steady-state（见 §3 人类裁决项）。
ABI impact: changed（v0.3→v0.5，additive，21 symbols；DL-11 已留痕）
Next: 置 `done`。

---

## Review: P1-5 渲染网格任意轨迹精切

Verdict: **APPROVE**
Summary: 从「无限平面切」升级为有限 swept-segment 切，crossing edge 用 `(minId,maxId)` stable key
避免邻接三角形重复交点造成裂缝，seam 两侧显式复制顶点使两侧可分离。退化输入（顶点/边重合、
孤立点、面积为零）有 4 个专门用例，且保留了 legacy `ObjCut` 平面路径的数值回归。

Findings:
- 无 P0/P1。

Determinism: PASS（`RenderMeshCutterDeterminismMatchesCompleteHashAcrossSixtySegmentCommits`）
Crosscheck (CPU vs CUDA): N/A（该模块 managed-only，不入 native ABI）
Perf vs budget: 100k triangles K5 保守 median `61.2039 ms`。**该数字属切割事件而非稳态帧**，
不占 16.667 ms 帧预算；稳态帧路径不含此开销。
ABI impact: none（DL-13 明确该模块不改 ABI 或 plugin DLL）
Next: 置 `done`。

---

## Review: P1-6 刀刃轨迹输入与抓取

Verdict: **APPROVE**
Summary: DL-14 的核心约束 —— 只在 `FixedUpdate` 显式 tick 采样、不把 `Time` / wall-clock / 输入回调
到达时刻写进命令 —— 在 `ApxBladeInteractor` 中被正确实现（`[DefaultExecutionOrder(-100)]` +
`FixedUpdate()`），且运行时链路完整：同一 query 同步驱动 native world 与 render mesh。
native kinematic target 以固定 slot、每粒子唯一写者覆盖位置，release 清零速度。

Findings:
- [P3][API 卫生] `BladeTrajectoryBuffer.Drain()` / `GrabCommandBuffer.Drain()` 是 public 运行时
  API，返回托管数组（分配），但**仅被 EditMode 测试调用**；运行时走无分配的 `TryDequeue`。
  → 建议标 `internal` 或补注释说明不得在每帧路径调用，避免插件使用者破坏 DL-20 的 0 B 稳态门。
  (`Assets/Plugins/AdaptorPhysX/Runtime/BladeInteractionBuffers.cs:150`、`:303`)

Determinism: PASS（`BladeInteractionDeterminismMatchesCompleteSixtyTickCommandHash`、
`RecordedGrabReplayProducesBitExactNativeStateForSixtyTicks`）
Crosscheck (CPU vs CUDA): PASS（`BladeInteractionCrosscheckPreservesExactFifoIdsTicksAndFields`）
Perf vs budget: `CudaKinematicTargetHundredThousandBenchmark` 通过实时门。
ABI impact: changed（v0.5→v0.6，additive，22 symbols；DL-18 已留痕）
Next: 置 `done`。

---

## Review: P1-7 裂口自碰撞

Verdict: **APPROVE**
Summary: 把「直接相连」精确定义为**仍 active** 的二体 cloth distance endpoints，是这个任务的关键
判断：永久排除会让裂口两侧穿透，不排除则结构邻边被 particle radius 持续撑开导致布料自锁。
canonical `(minId,maxId,constraintId)` 记录 + 当场读取 active flag，使断裂后同一子步即可恢复碰撞。
P1-7 还补上了 P1-4 暴露的真实缺口 —— CPU 切割扩容粒子 SoA 后未同步扩容 collision scratch，
会在首步毒化 world；现已纳入 topology 的 strong commit。

Findings:
- 无 P0/P1。

Determinism: PASS（60 帧位级；`ActiveClothNeighborIsExcludedAndBrokenEdgeRestoresSelfCollision` 双后端）
Crosscheck (CPU vs CUDA): PASS（接触对 ID 与 flags exact）
Perf vs budget: 100,250 粒子 K5 `3.0749 / 4.3931 ms`，达标。
ABI impact: none（保持 v0.6 / 22 symbols）
Next: 置 `done`。

---

## Review: P1-8 Unity demo、确定性回放与性能

Verdict: **APPROVE**
Summary: 把 P1-1~P1-7 合成为可打开、可回放、可量化的场景。性能口径诚实 —— 把阻塞式
render readback 计入帧预算（而非排除后报一个好看的数字），并把一次性 cut event 单独记录
而不是摊进 steady-state。这是本次审核中特别值得认可的一点。

Findings:
- 无 P0/P1。

Determinism: PASS（同后端 60 帧逐帧 full-state hash bit-exact）
Crosscheck (CPU vs CUDA): PASS（离散 exact、浮点遵守 DL-4）
Perf vs budget: K5 保守 median `8.3839 ms` / p95 `9.5666 ms`（约 119.28 FPS），
对绝对门 16.667 / 33.334 ms 达标，steady managed allocation `0 B`。
ABI impact: none
Next: 置 `done`。

---

## 1. 跨任务 findings（均不阻断合入）

- **[P2][确定性守卫]** `tools/verify_architecture.ps1:26` 的正则只匹配 `atomicAdd\s*\(`，
  漏掉 `atomicAdd_block(` / `atomicAdd_system(`、`atomicSub`、以及基于 `atomicCAS` 的浮点累加循环。
  当前代码干净，但这个脚本是确定性红线的**自动守卫**，模式过窄会让未来的回归溜过去。
  → 建议放宽为 `atomic(Add|Sub|CAS|Exch|Min|Max)\w*\s*\(`，并对
  `reportNumericalFailure` 的合法幂等用法加显式白名单。

- **[P2][文档漂移]** `ARCHITECTURE.md §3` 规定 `src/core/solver.{h,cpp}`，实际固定子步长循环在
  `src/core/world.cpp`；§2/§5 表述为「核心依赖 Compute 抽象」，实际是 **core 零后端依赖、
  由 compute / abi 层反向组合**。实现比文档更严格（更好），但文档与实现不一致会误导后续 agent。
  → 属计划级问题，按 `WORKFLOW.md §1` 不由审核者擅改，**交人类经 Cowork 裁决**是否更新
  ARCHITECTURE §2/§3/§5 以反映实际分层。

- **[P3][确定性注释]** `cuda_backend.cu` 多处以非原子读 `*numericalStatus` 与 `atomicExch` 竞争。
  因 `world.h:160` 已声明「poison 后 World 终止、必须销毁重建」，该非确定性在契约内不可观测；
  但 CUDA 侧缺少对应注释。→ 建议补一句，显式说明失败态不属于 D8 bit 级契约，与 `world.h` 对齐。

---

## 2. Phase 1 Exit Criteria 核对

| 条目 | 审核结论 | 依据 |
|---|---|---|
| 实时任意轨迹剪开 + 撕裂扩展 | PASS | Unity 用例 17/18/31/33-40/46/47；K5 119.28 FPS |
| 各向异性可见可调 | PASS | P1-1 定量 strain fixture + P1-8 exact 参数门 |
| 切割后渲染拓扑 / 法线正确 | PASS（数值门） | Unity 用例 29/33/34/36/39；**人工观感仍未验证**，见 §3 |
| 确定性回放 | PASS | 同后端 60 帧 bit-exact；CPU/CUDA 离散 exact + DL-4 |
| 100k 性能 + 0 B 稳态分配 | PASS | K5 `8.3839 / 9.5666 ms`、`0 B` |
| CC 审核通过 | **PASS（本报告）** | 四配置 + Unity 48/48 独立复验 |

**结论：Phase 1 Exit Criteria 六项全部满足。**

---

## 3. 仍需人类处理的事项（审核者不代决）

1. **P0-L 人工场景验证** —— 仍为 `blocked:needs-human-validation`。clean baseline 的
   ClothSim / SoftbodySim / CollisionTest 各有 1 个 missing script，需要人打开 Unity 场景确认。
   本次审核未触碰。
2. **一次性 cut event 延迟** —— 100k 场景最大 `159.2044 ms`。技术上不触发任何已定义门禁
   （steady-state 与 topology event 已按 DL-20 分开记录），但**产品体验上切割瞬间会明显卡顿**。
   是否另立优化任务由人类裁决；审核者不建议回改已锁定的 steady-state 基线口径。
3. **DL-6 禁用 friction / restitution** —— 当前「卷曲」由 bend + 外力 + 法向不穿透实现。
   若需要切向抓附手感，需人类裁决是否引入 contact material。
4. **ARCHITECTURE 文档漂移**（见 §1 第二条）。

> 按 `WORKFLOW.md §2`，八个任务置 `done` 后仍需 **用户验收** 才能进入 Phase 2。
> 审核者不代替用户做阶段验收。
