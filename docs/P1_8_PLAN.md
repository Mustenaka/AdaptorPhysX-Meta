# P1-8 实施计划：Unity Phase 1 demo、确定性回放与 100k 性能

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-8-unity-demo-replay`
> 前置：P1-5、P1-7 已完成并处于 `review`

## 目标

交付可直接打开的 Unity 2022.3 LTS `PhaseOneDemo` 场景，把 Phase 1 已有能力组合为
同一 fixed-tick 工作流：100k 级各向异性 cloth、stable cut/split、自碰撞、native
render binding/readback、同 query 的精确 render cut、刀刃输入与确定性 replay。
场景不把 `Time`、wall-clock、未种子随机数或 render frame partition 写入仿真状态。

## 实现

1. 在 engine-neutral managed runtime 新增 `PhaseOneClothWorkload`：按 row-major stable ID
   生成规则 cloth particles、warp/weft constraints、identity-like 三点 render bindings
   与 triangle indices；所有容量/finite/退化输入先验证，失败不返回部分 workload。
2. 新增 `PhaseOneReplayTimeline` / `PhaseOneReplayCursor`：命令包含连续 stable sequence ID、
   非递减 fixed tick 与完整 `ApxCutQuery`；cursor 只在显式 tick FIFO 提交，拒绝 tick 回退
   与漏帧，不读取 wall-clock。状态与命令使用固定 FNV-1a byte order 生成 replay hash。
3. 新增 `PhaseOneDemoController`：默认 400×250 cloth、CUDA（不可用时可显式 fallback）、
   `fixedDt=1/120`、每个 Unity fixed tick 提交固定 `1/60` frame delta。初始化后先用半子步
   materialize topology；scripted replay、live `ApxBladeInteractor` 与 `ObjCut` 精切复用
   同一 query。每帧读取 native render bindings 更新 Unity mesh，并记录状态 hash。
4. 新增可重复生成的 `PhaseOneDemoSceneBuilder` 与 `Assets/Scenes/PhaseOneDemo.unity`；
   场景含 Camera、Light、100k runtime cloth、精切 preview 与 fixed-tick blade。
   所有新 Unity assets 连同 `.meta` 提交，不移动/删除 `CutTest`、`ClothSim` 或遗留脚本。
5. 新增 `DL-16`，锁定 Phase 1 replay schema、tick/order、100k demo workload 与性能计时边界。

## 测试与门禁

- unit：workload 的 row-major IDs/counts/directions/固定顶行/render bindings/indices，
  replay 的非法 query、sequence/tick 回退、漏帧、空时间线与 cursor strong guarantee。
- determinism：同一 CPU world 与 timeline 独立运行两次 60 帧，逐帧对 cut result、
  particle positions 与 command cursor 做 bit hash，完整 hash stream 相等。
- crosscheck：CPU/CUDA 执行同一 replay；cut IDs/counts、broken constraint IDs、
  particle counts 精确相等；step 1 使用 DL-4 `1e-5`，至 60 帧使用 `1e-4`。
- perf：Unity EditMode CUDA workload 固定为 400×250 = 100,000 initial particles、
  199,350 warp/weft constraints、100,000 render bindings；tick 1 提交 250 stable splits，
  cut 后 100,250 particles；particle radius `0.006`、2 iterations、每 frame 2 substeps；
  timing 包含 `NativeWorld.Step(1/60)` + 100k render-position readback，不含初始化/cut；
  120 warm-up + 600 samples。K≥5 独立 Unity batchmode 取最大 median，绝对门
  median ≤ 16.667 ms、p95 ≤ 33.334 ms。
- native：源码不变，完整复跑 `tools/ci_local.ps1` 的 CPU/CUDA × Debug/Release；
  P0 legacy sources 零差异。
- Unity：每个 K5 batchmode 窗口均须 0 failed / 0 skipped / 0 compile errors，
  XML 落盘 `AdaptorPhysX_Native/out/P1-8-unity/`。

## ABI、交付与停止线

- 不改 C ABI，保持 v0.3、15-symbol 精确集合与 P1-7 plugin baseline/SHA-256；
  本任务不重建 DLL。
- managed/runtime/scene 提交前确认 native clean；Unity 新资产 `.meta` 同步。
- 不修改 P0 legacy tests、DL-4/DL-5、D1–D10 或既有 DL；不删除文件、不触碰 P0-L。
- 性能门失败时如实标 `blocked:perf` 并追加 P1-9，但仍完成队列报告。
- 完成后写 `docs/P1_8_HANDOFF.md`，TASKS 状态置 `review`，不置 `done`。
