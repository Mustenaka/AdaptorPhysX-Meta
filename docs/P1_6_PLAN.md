# P1-6 实施计划：刀刃轨迹输入与稳定抓取命令

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-6-blade-input-grab`
> 前置：P1-4/P1-5 已完成并处于 `review`

## 目标

在 Unity 输入层建立不依赖 wall-clock 的 fixed-tick 命令缓冲：刀刃采样按稳定
sequence ID 生成有限 `ApxCutQuery`，同一 ordered segment 可驱动 native cut 与
render-mesh cut；抓取复用现有 `ApexDrag` / `ApexPin` 的 particle ID 与位置语义，
以 begin/move/end 命令明确生命周期。

## 输入与提交模型

1. 在 `AdaptorPhysX.Runtime` 新增 engine-neutral `BladeTrajectoryBuffer` 与
   `GrabCommandBuffer`；输入只含 fixed tick、stable particle ID、finite position/
   side normal/radius，不读 `Time`、随机数或未初始化状态。
2. stroke 的 begin sample 建立 anchor；后续 sample 仅在距离达到配置的
   `minimumSampleDistance` 时生成 segment。segment ID 从 0 稳定递增，tick
   单调不降，输出严格 FIFO；短采样不移动 anchor，避免 frame partition 改变轨迹。
3. 每个 segment 直接保存同一 `ApxCutQuery`；native/render consumers 读取完全
   相同字段和顺序。buffer 有显式 capacity，满载返回失败且不部分写入。
4. grab command 使用 stable particle ID 与 `Begin/Move/End` phase；同一 session
   目标 ID 不可变化，tick 单调不降，End 后必须重新 Begin。
5. 新增 Unity `ApxBladeInteractor`，只在 `FixedUpdate` 采样 transform；public
   begin/end API 可由 mouse、XR 或回放系统调用。cut segments 在固定边界 FIFO
   提交；grab commands 复用 `ApexDrag` / `ApexPin` 的 particleIndex 与位置。
6. `ObjCut` 暴露显式 world-space query 入口，复用 P1-5 cutter，不复制几何算法。

## 测试

- unit：退化/NaN/负 radius、短采样、capacity、tick 回退、stroke/grab 生命周期、
  session target 不变与失败 strong guarantee。
- determinism：同一 60 fixed ticks 的 cut+grab 输入双跑，逐命令完整 bit hash 一致。
- crosscheck：解析轨迹精确核对 segment IDs/ticks/query fields 与 grab
  Begin/Move/End IDs/positions，离散量 exact。
- perf：固定 100,000 fixed-tick samples，进程内 5 窗取 median，K≥5 独立 Unity
  batchmode 进程取最大 median；绝对门 median ≤250 ms。
- native：无 native 源码变更，完整复跑 CPU/CUDA × Debug/Release 与 P0 legacy
  零差异。
- Unity：batchmode 0 failed / 0 skipped / 0 compile errors，XML 落盘到
  `AdaptorPhysX_Native/out/P1-6-unity/`。

## ABI、交付与停止线

- 不改 C ABI，保持 v0.3 与 15-symbol 精确集合；不更新 plugin DLL。
- 新增 `DL-14`，锁定 fixed-tick、stable FIFO、distance sampling 与 grab lifecycle。
- 新 Unity `.cs` 资产连同 `.meta` 提交；不删除/移动 `ApexDrag`、`ApexPin`、
  `ObjCut` 或其他遗留资产。
- 不修改 P0 legacy tests、DL-4/DL-5、D1–D10 或既有 DL；不触碰 P0-L。
- 完成后写 `docs/P1_6_HANDOFF.md`，状态置 `review`，不置 `done`。
