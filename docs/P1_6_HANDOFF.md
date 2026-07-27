# P1-6 交接：轨迹输入、native 抓取与固定帧回放

## Task

- 状态：`review`，交 Claude Code 统一审核；未置 `done`。
- superproject / native / Unity 分支：`feat/P1-6-interaction`。
- integration commits：native `9a89634`、Unity `c3f2327`；superproject
  feature pointer `e89e244`；superproject integration merge `00011aa`。
- native commits：
  - `4140c36` `feat(P1-6): 新增确定性运动学抓取目标`
  - `ffa7523` `test(P1-6): 覆盖抓取目标四类门禁`
- Unity commits：
  - `d64ae64` `feat(P1-6): 接入射线抓取与固定帧回放`
  - `66818bc` `test(P1-6): 覆盖拾取抓取与记录回放`
  - `a6953d8` `build(P1-6): 同步 v0.6 Unity 插件`
  - `77897b1`、`e7e8e7d`、`3f41337`：EditMode 射线夹具生命周期、layer 与切面校准。
  - `6b2061b` `fix(P1-6): 拒绝零 tick 回放序列`
  - `ad22aba` `build(P1-6): 固化 integration 插件基线`
  - `354d4bc` `fix(P1-6): 提取可挂载粒子拾取组件`

## What

- 新增 additive `apxSetKinematicTargets`。同一 batch 按 particle stable ID
  严格升序、无重复；每粒子唯一写者在 integration 后和每轮 solver iteration
  后重施目标，release 清零 velocity 后恢复普通积分。
- CUDA 为 maximum particle capacity 一次性分配 target slots；交互时仅同步并上传
  被点选 particle 的固定 offset，不下载完整状态、不改变 invMass、不运行时重分配。
- `ApxBladeInteractor` 支持 caller/XR world-position sample、legacy mouse camera ray、
  layer-filtered collider picking；`ApxParticlePickTarget` 把命中 collider 映射为 stable
  native particle ID。同一或下一 `FixedUpdate` 把稳定 FIFO query 交给 `apxCut`。
- 保留 `ApexDrag` / `ApexPin` 旧字段与 CPU 路径；同一 Begin/Move/End 命令同时更新
  legacy handle 与 native kinematic target。
- `InteractionRecorder` 把 cut/grab 标准化为 contiguous sequence ID +
  non-decreasing fixed tick；`InteractionReplayTimeline` deep clone、可按值序列化并生成
  content hash，cursor 拒绝 tick 回退或漏帧。给定同一 timeline 的 60 tick native
  末态逐位一致。
- `BladeTrajectoryBuffer` / `GrabCommandBuffer` 改为可逐项 dequeue 的 bounded queue；
  `ApxBladeInteractor` 不再为每个 fixed tick 的 drain 分配数组。

## Files

- native：`src/core/interaction/kinematic_target.h`、
  `src/compute/kinematic_target_kernel_args.h`、`world.*`、CUDA pipeline/backend。
- ABI：`include/adaptorphysx/apx_c_api.h`、`src/abi/apx_c_api.*` 与四处 symbol
  精确集合。
- native tests：新增 kinematic target 的 unit、determinism、CPU/CUDA crosscheck、
  CUDA 100k perf。
- Unity runtime：`NativeTypes.cs`、`NativeMethods.cs`、`NativeWorld.cs`、
  `BladeInteractionBuffers.cs`、新增 `InteractionReplay.cs` 与 `.meta`。
- Unity input：`Assets/Scripts/APEX/Usage/ApxBladeInteractor.cs`、
  `ApxParticlePickTarget.cs` 与 `.meta`。
- Unity tests：`NativeWorldEditModeTests.cs`。
- plugin：`Assets/Plugins/AdaptorPhysX/x86_64/adaptorphysx.dll` 与 plugin README。
- 未修改 `ApexDrag.cs`、`ApexPin.cs`、`ObjCut.cs`；未删除或移动任何文件。

## Tests

### native 四配置

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 99/99 | 9/9 | n/a | n/a | pass |
| CPU Release | 98/98 | 9/9 | n/a | n/a | pass |
| CUDA Debug | 118/118 | 18/18 | 18/18 | 2 pass + 4 Release-only skip | gate pass |
| CUDA Release | 117/117 | 18/18 | 18/18 | 6/6 | pass |

- 日志：`AdaptorPhysX_Native/out/P1-6-native/*-final.log`。
- P0 legacy bit-compatible：相对 P1-5 native baseline `fe707cc`，以下五个
  determinism/crosscheck fixture 的 `git diff --exit-code` 为 `0`：
  `fixed_step_determinism_test.cpp`、`cuda_distance_determinism_test.cpp`、
  `distance_cpu_cuda_test.cpp`、`c_api_determinism_test.cpp`、
  `c_api_cpu_cuda_test.cpp`。
- 仅机械同步 ABI minor、additive symbol/layout 期望；未放宽 DL-4、确定性契约或
  workload。

### 四类新增覆盖

- unit：active/move/release、solver 重施、空 batch、null、非有限 position、
  非法 flag/ID、未排序/重复 batch 与不部分提交。
- determinism：CPU 与 CUDA 分别对相同 60 tick target sequence 双跑，逐帧完整
  state hash 逐位一致；Unity recorded timeline 双跑 native state hash 一致。
- crosscheck：CPU/CUDA 60 帧 active/move/release，离散 flag/ID 精确相等，
  step-1 使用 `1e-5`、60 帧使用 `1e-4`。
- perf：100,000 particles、每帧更新一个 target、2 substeps、120 warm-up +
  600 samples；五个独立进程窗口：

| window | median ms | p95 ms |
|---:|---:|---:|
| 1 | 0.0914 | 0.2030 |
| 2 | 0.0922 | 0.1745 |
| 3 | 0.0907 | 0.1823 |
| 4 | 0.1043 | 0.2375 |
| 5 | 0.1276 | 0.2714 |

保守结果 median `0.1276 ms`、p95 `0.2714 ms`，通过
`16.667/33.334 ms` 门；无 `blocked:perf`，未创建 P1-9。

### Unity EditMode

- Unity 2022.3.54f1 五个独立 batchmode 进程均为
  `46/46 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- 正式 XML：`AdaptorPhysX_Native/out/P1-6-unity/results-final-k1.xml` 至
  `results-final-k5.xml`。
- ray picking→fixed-tick trajectory→`apxCut`、native pin/move/release、非法输入、
  timeline clone/validation/cursor 与 60 tick replay determinism 全绿。
- 100k input K5 median：`26.0645 / 26.2603 / 26.8431 / 24.7855 /
  27.6522 ms`；保守 `27.6522 ms`，通过 `250 ms` 门。
- 既有 100k demo 热路径最保守 median `7.2329 ms`、p95 `8.4024 ms`，
  steady-state managed allocation `0 B`；最大一次性 cut event `163.6677 ms`。
- 环境：NVIDIA GeForce RTX 4070 Laptop GPU（driver 596.49）、
  Intel Core i9-13900HX、MSVC 19.44.35226、CUDA 12.6、CMake 3.30.2、
  Unity 2022.3.54f1。

## ABI

- `APX_ABI_VERSION_MINOR`：`5 → 6`；新增 20-byte `ApxKinematicTarget` 与
  `apxSetKinematicTargets`；精确 exports `21 → 22`。
- 既有九个 v0.0 symbols、所有既有 POD（含 16-byte
  `ApxDistanceConstraintDesc`）与 topology seal 均未改变。
- `.def`、CMake export verifier、sync script `$expected`、Unity reflection
  期望集四处同步。
- plugin native baseline：`9a896344c88e72a5b842d511e934268cf92e8831`；
  `adaptorphysx.dll` SHA-256：
  `C51DF66B92F3AFD5B2DC38402FE16F311767FF135D6501232DF1EFE4307E0F4D`。

## Acceptance

- [x] mouse/ray/caller sample 形成稳定 fixed-tick 刀刃轨迹并进入 `apxCut`。
- [x] native pin/drag 在 active 期间抵抗 solver 投影，move 与 release 生效；
  legacy `ApexDrag` / `ApexPin` 路径保留。
- [x] interaction timeline 可记录、deep-clone、按固定 tick 回放；相同序列产生
  bit-exact 核心结果。
- [x] unit / determinism / crosscheck / perf、新 Unity 数值测试、native 四配置、
  Unity K5 与 P0 frozen diff 全绿。
- [x] ABI 仅 additive；22-symbol 四处集合、plugin baseline/hash 完整。
- [x] 无文件删除/移动、无遗留 GUID 改动、P0-L 原状态不变。

## 人工可玩性验证步骤

1. 打开 `Assets/Scenes/PhaseOneDemo.unity`，在 interactor 上绑定 camera，启用
   `sampleLegacyMouseInput`。
2. 给可拾取 collider 添加 `ApxParticlePickTarget` 并填写对应 stable particle ID。
3. 按住鼠标左键跨布面拖动；切割应在同一或下一 `FixedUpdate` 同时驱动 native /
   render cut。
4. 按住鼠标右键移动命中点，粒子应跟随且保持 pinned；释放后应以零陈旧速度恢复
   重力。旧 `ApexDrag` / `ApexPin` CPU 场景应保持原手感。
5. 调用 `BeginRecording`，完成一段 cut+grab 后取 `EndRecording()` timeline；
   在同初态 world 调用 `BeginReplay`，逐 fixed tick 对比 cut IDs 与末态 hash。

本任务未执行人工可玩性主观验证；它不是 P1-6 自动门禁。P0-L 仍保持
`blocked:needs-human-validation`，未触碰。

## Open questions

- 无阻塞项；等待 Claude Code 统一审核。

## Decision Log

- 保留既有 `DL-14`（fixed-tick sampling / FIFO / grab lifecycle）。
- 新增 `DL-18`（native kinematic target、固定应用时序、release 语义与 additive
  ABI v0.6）。
- 未修改 D1–D10 或 DL-1–DL-17。
