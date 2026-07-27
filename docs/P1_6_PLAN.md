# P1-6 实施计划：刀刃轨迹输入与稳定抓取命令

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-6-interaction`
> 前置：P1-4/P1-5 已完成并处于 `review`

## 目标

在 Unity 输入层建立不依赖 wall-clock 的 fixed-tick 命令缓冲：鼠标或调用方 ray
拾取生成刀刃采样，按稳定 sequence ID 形成有限 `ApxCutQuery`，同一 ordered
segment 驱动 native 与 render cut。抓取复用现有 `ApexDrag` / `ApexPin` 的
particle ID、位置与手感，但通过新的 native kinematic target 真正约束粒子。
同时提供包含 cut/grab 事件与 fixed tick 的 immutable 记录/回放接口，供 P1-8
直接消费。

## 输入与提交模型

1. 保留并加固 engine-neutral `BladeTrajectoryBuffer` 与 `GrabCommandBuffer`；
   输入只含 fixed tick、stable particle ID、finite position/side normal/radius，
   不把 `Time`、随机数或未初始化状态写入命令。
2. stroke 的 begin sample 建立 anchor；后续 sample 仅在距离达到配置的
   `minimumSampleDistance` 时生成 segment。segment ID 从 0 稳定递增，tick
   单调不降，输出严格 FIFO；短采样不移动 anchor，避免 frame partition 改变轨迹。
3. 每个 segment 直接保存同一 `ApxCutQuery`；native/render consumers 读取完全
   相同字段和顺序。buffer 有显式 capacity，满载返回失败且不部分写入。
4. grab command 使用 stable particle ID 与 `Begin/Move/End` phase；同一 session
   目标 ID 不可变化，tick 单调不降，End 后必须重新 Begin。
5. `ApxBladeInteractor` 支持 Camera mouse ray 与调用方 ray；`Update` 只缓存外部
   intent/最近 hit，`FixedUpdate` 才分配 tick、采样 geometry 并提交。cut segments
   在同 tick 或下一 tick FIFO 喂给 `apxCut`，继续复用 P1-5 的 coupled cut。
6. 新增 `ApxKinematicTarget` 与 additive `apxSetKinematicTargets`。目标 batch
   先整批验证，下一 completed substep 在 integration 后、tear classification 前
   以及每轮 solver 末尾按 particle ID 扫描应用；每粒子唯一写者，不用 atomic。
   release 清零该粒子 velocity，之后恢复普通积分。CUDA 只做目标槽位的固定 offset
   upload，不做全粒子 readback/reallocation。
7. `ApxBladeInteractor` 把 `GrabCommand` 映射为 active=1 的 Begin/Move 与
   active=0 的 End；同时继续同步 `ApexDrag` / `ApexPin` 字段，遗留 CPU 路径可用。
8. 新增 immutable interaction timeline/recorder/cursor。事件包含 contiguous
   sequence ID、positive non-decreasing fixed tick、cut query 或
   grab Begin/Move/End；回放严格拒绝 tick 回退或漏帧，同 tick 保持 FIFO。

## 测试

- unit：退化/NaN/负 radius、ray miss/hit、短采样、capacity、tick 回退、
  stroke/grab/replay 生命周期、kinematic 越界/重复/非有限输入与失败 strong guarantee；
  pin/move/release 使用 literal 位置验证。
- determinism：同一 60 fixed ticks 的 cut+grab 记录序列在两个 world 回放，
  每 tick 事件、cut/broken IDs 与完整末态 hash 逐位一致。
- crosscheck：CPU/CUDA 的 kinematic active/release、cut IDs/broken IDs 精确一致；
  位置 step 1 用 `1e-5`、不超过 60 frames 用 `1e-4`。
- perf：固定 100,000 fixed-tick samples，进程内 5 窗取 median，K≥5 独立 Unity
  batchmode 进程取最大 median；绝对门 median ≤250 ms。另记录 100k-particle
  world 单粒子 target update + fixed step 的 K5 数字，不修改 DL-5 workload。
- native：完整复跑 CPU/CUDA × Debug/Release；P0 三个冻结测试源与 C ABI
  determinism/crosscheck fixtures 必须 `git diff --exit-code` 为 0。
- Unity：batchmode 0 failed / 0 skipped / 0 compile errors，XML 落盘到
  `AdaptorPhysX_Native/out/P1-6-unity/`。

## ABI、交付与停止线

- C ABI 只新增 20-byte `ApxKinematicTarget` 与 `apxSetKinematicTargets`，minor
  v0.5 → v0.6，精确导出集 21 → 22；四处 symbol expectation 同步。
- 保留既有 DL-14；新增 `DL-18`，锁定 kinematic target 的 fixed-substep 时序、
  release 语义、CPU/CUDA 唯一写者与 additive ABI v0.6。
- 新 Unity `.cs` 资产连同 `.meta` 提交；不删除/移动 `ApexDrag`、`ApexPin`、
  `ObjCut` 或其他遗留资产。
- native 提交且 clean 后再提交 managed binding，之后才运行
  `tools/sync_unity_plugin.ps1`、Unity EditMode，并单独提交 DLL/README hash。
- 不修改 P0 legacy tests、DL-4/DL-5、D1–D10 或既有 DL；不触碰 P0-L。
- 完成后写 `docs/P1_6_HANDOFF.md`，状态置 `review`，不置 `done`。
