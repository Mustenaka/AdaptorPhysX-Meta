# P1-7 实施计划：动态拓扑邻接排除的确定性布料自碰撞

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-7-self-collision`
> 前置：P0-7、P1-2 已完成并处于 `review`；P1-4 的 runtime split 能力作为覆盖范围一并回归

## 目标与验收解释

在既有 P0-7 deterministic spatial hash 与 Jacobi 每粒子唯一写者路径上完成布料自碰撞：

1. 仍 active 的 cloth distance constraint，其两个端点互相排除，防止布料结构邻边被粒子半径
   反复撑开而自锁；冻结的 P0 legacy `DistanceConstraint` collision 行为保持 bit-compatible。
2. P1-2 tear 或 P1-4 cut 将 cloth `activeFlags[id]` 从 `1` 翻为 `0` 后，该 canonical particle
   pair 从同一子步后续 collision layer 起恢复参与；不压缩数组、不重排 ID、不造第二套提交时序。
3. P1-4 激活的 split particle 继续沿用 DL-15 的 stable-ID fallback normal 与 fixed collision
   pipeline，使裂口两侧可分开、折叠后继续碰撞且 60 帧内保持有限稳定。
4. 严格遵守 DL-6：只做 `compliance=0` 法向位置投影，不加入 friction、restitution 或 impulse。
   “卷曲”验收限定为受 bend/外力驱动的稳定折叠与接触，不承诺切向摩擦塑形。

## 实现方案

1. 新增 core-only self-collision filter：对 cloth distance endpoints 生成按
   `(canonicalPairKey, stableConstraintId)` 升序的 records；查询扫描相同 key 的连续区间，
   只要任一对应 `activeFlags[id] == 1` 就排除。
2. `World` 在 building 阶段新增 cloth constraint 后确定性重建过滤索引；P1-4 cut 改写 endpoint
   后在 topology commit 中一并重建。CPU collision solve 与 diagnostics 共用同一查询，
   避免求解/观测语义分叉。
3. CUDA pipeline 创建时上传相同 canonical key/constraint-ID buffers。tear classification
   直接更新既有 device `activeFlags`，collision kernel 与 contact count/write kernels 当场读取，
   因而断裂恢复无需 host readback。cut 已有 host boundary commit 改写 endpoints 时，在既有
   constraint-count 容量内重建并上传 cloth records。
4. kernel 仍保持一线程唯一写一个 particle、stable spatial-hash 遍历和固定累加顺序；
   filter 只跳过 pair，不增加浮点 atomic、fast-math、随机数或 wall-clock 状态。
5. 新增 DL-19，锁定“直接相连”在本布料模块中指二体 cloth distance endpoints；P0 legacy
   distance 路径保持冻结语义。四体 bend stencil 不额外扩张为全连接排除，bend 的 supporting
   cloth edge 由对应 active cloth constraint 管理。

## 测试

- unit：
  - overlapping active cloth 直接邻边不进入 contact diagnostics；
  - legacy `DistanceConstraint` 继续产生冻结的 P0 collision 结果；
  - cloth threshold 使用显式 margin，`classifyClothTearsCpu` 后 active flag 精确变 `0`，
    同 pair 精确恢复为 contact；
  - parallel cloth constraints 中任一 active 时仍排除，全部 broken 才恢复；
  - 密集重叠输出有限，固定粒子位置/前态/速度 bit-exact；
  - 既有 runtime split seam、禁用 collision、非法输入回归。
- determinism：CPU/CUDA 各自独立运行同一 active→broken 裂口场景两次 60 帧，逐帧 hash
  全粒子状态、active flags、canonical contact IDs/counts，要求逐位相等。
- crosscheck：CPU/CUDA 每帧 contact pair IDs/counts 与 flags `EXPECT_EQ`；位置按 DL-4
  step 1=`1e-5`、≤60 frames=`1e-4`；fixture 对 break/contact 临界值写显式 margin 断言。
- perf：独立 CUDA Release 100k cloth/self-collision workload，120 warm-up + 600 samples，
  K≥5 独立进程取最保守 median；固定 workload 不下调，记录 median/p95、过滤索引内存、
  GPU/CPU/driver/CUDA/compiler。绝对门为 median ≤16.667 ms、p95 ≤33.334 ms。
- Unity EditMode：数值验证 active 邻边不自撞、tear 后恢复 contact、裂口 60 帧有限且分离；
  CPU/CUDA 可用时均覆盖，0 failed / 0 skipped / 0 compile errors，XML 落盘
  `AdaptorPhysX_Native/out/P1-7-unity/`。

## ABI、门禁与交付

- 不新增 C ABI symbol、不改 POD、不 bump ABI；保持当前 v0.6 / 22-symbol 精确集合。
- native 四配置 `tools/ci_local.ps1` 全绿；P0 frozen legacy sources `git diff --exit-code`。
- 按 native commit/clean → managed commit/clean → plugin sync → Unity EditMode →
  单独 plugin DLL/README SHA-256 commit 的顺序交付。
- 不改 DL-4/DL-6 或既有 DL，不删文件，不触碰 P0-L；用户未跟踪草稿不读取、不暂存。
- perf 失败则如实标 `blocked:perf` 并追加 P1-9；完成只将 TASKS 置 `review`，不置 `done`。

## Open questions

- DL-6 禁止 friction/restitution，因此可证明的是法向不穿透与受既有 bend/外力驱动的稳定折叠。
  若产品要求布料接触后的切向抓附或更强“卷曲手感”，需后续人类裁决接触材质模型；本任务不扩权。
