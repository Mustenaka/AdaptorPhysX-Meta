# P1-8 实施计划：Unity Phase 1 demo、确定性回放与性能收官

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-8-demo-and-gates`
> 前置：P1-5、P1-7 已完成并处于 `review`

## 当前基线与目标

当前 integration 已有独立 `Assets/Scenes/PhaseOneDemo.unity`、100k row-major
workload、fixed-tick replay、native/render coupled cut 与 Unity 100k gate。本轮不重写
`CutTest.unity`、`ClothSim.unity`，而是在该独立场景和附加组件上完成收官复验：

1. 把当前 v0.6/P1-7 active cloth-neighbor 排除纳入组合证据，证明 cut/tear 后的
   broken IDs、裂口分离、自碰撞与 render 更新共同工作。
2. 固化 replay 的确定性边界：同后端同操作序列 60 帧逐帧 full-state hash bit-exact；
   CPU/CUDA 的离散 ID/count/flags exact，浮点位置仅按 DL-4。
3. 对 100,000 initial + 250 split 的 Unity `step + position/normal readback + Mesh upload`
   运行 K≥5 独立进程，记录最保守 median/p95、cut event、0-B steady allocation、
   硬件与工具链。
4. 在 native `tests/perf/` 新增独立 Phase 1 exit JSON 记录并在 README 建立独立条目；
   不修改 DL-5 pure-distance 或 P1-1 cloth+bend workload/baseline。
5. 在 HANDOFF 与 ROADMAP §4 对 Phase 1 五条 Exit Criteria 逐条写证据和未达标项。

## 实现

1. 保持 `PhaseOneClothWorkload` 的 row-major stable IDs、199,350 warp/weft constraints、
   100,000 render bindings 与 198,702 render triangles；用显式不同 warp/weft compliance
   证明各向异性可调。断裂 fixture 的 threshold 远离非目标临界值。
2. 复用 `PhaseOneReplayTimeline` / `PhaseOneReplayCursor`：contiguous sequence ID、
   positive/non-decreasing fixed tick、deep clone、FIFO 和漏帧拒绝均保持；hash 固定
   little-endian FNV-1a，不读取 wall-clock、随机数或 render-frame partition。
3. 复用 `PhaseOneDemoController` / `ApxBladeInteractor` / `ObjCut`：
   `fixedDt=1/120`，每 fixed tick 输入 `1/60`，同一 query 先 native strong commit，
   再发布 precise render cut；每帧直接写 persistent `NativeArray`，不产生 steady GC。
4. 增强 Unity 数值门，显式覆盖 replay 中的 cut/broken IDs、P1-7 裂口接触恢复、
   position/normal finite、scene 的 100,250 particles 与 render cut triangles。
5. 新增 `tests/perf/phase1_exit_unity_rtx4070_laptop.json`，包含五个原始窗口、
   conservative 选择规则与 provenance；README 新增 “Phase 1 Unity exit workload”。
6. 新增 DL-20，仅锁定当前 v0.6 exit 自评/证据汇总，不回改已锁定 DL-16。

## 测试与门禁

- unit：workload 的 row-major IDs/counts/directions/固定顶行/render bindings/indices，
  warp/weft 参数可调，replay 的非法 query、sequence/tick 回退、漏帧、空时间线与
  cursor strong guarantee；场景必需组件与 serialized 100k 参数精确断言。
- determinism：同一 CPU world 与 timeline 独立运行两次 60 帧，逐帧对 cut result、
  particle positions、broken IDs 与 command cursor 做 bit hash，完整 hash stream
  bit-exact；不把 CPU/CUDA float 对拍伪称为逐位一致。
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
- legacy scenes：`Assets/Scenes/CutTest.unity`、`Assets/Scenes/ClothSim.unity` 与其
  `.meta` 相对任务起点 `git diff --exit-code`；不得移动、覆盖或重新生成。

## ABI、交付与停止线

- 不改 C ABI，保持 v0.6、22-symbol 精确集合与 P1-7 plugin baseline/SHA-256；
  本任务不重建 DLL。
- managed/runtime/scene 提交前确认 native clean；Unity 新资产 `.meta` 同步。
- 不修改 P0 legacy tests、DL-4/DL-5、D1–D10 或既有 DL；不删除文件、不触碰 P0-L；
  不把 Claude Code 尚未审核伪装为已满足。
- 性能门失败时如实标 `blocked:perf` 并追加 P1-9，但仍完成队列报告。
- 完成后更新 `docs/P1_8_HANDOFF.md`、`docs/PHASE1_QUEUE_REPORT.md` 与 ROADMAP §4；
  所有 P1 任务保持/置 `review`，不置 `done`，不进入 Phase 2。

## Open questions

- 当前法向接触遵守 DL-6、无 friction/restitution；“卷曲”只承诺 bend/外力驱动的稳定
  折叠与不穿透，不扩权加入切向材质。
- 一次性 100k cut event 单独记录，不计入 steady-state 60+FPS；若超一帧不粉饰，
  在 HANDOFF 列为产品裁决项，但不改既有 workload。
