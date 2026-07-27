# P1-7 实施计划：裂口两侧确定性自碰撞

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-7-seam-self-collision`
> 前置：P0-7、P1-2 与 P1-4 已完成并处于 `review`

## 目标

让 P1-4 在子步边界生成的 stable split particle 立即进入既有 P0-7 粒子自碰撞管线，
从而使裂口两侧在 CPU/CUDA 上确定性分开、受约束卷曲并继续碰撞。保持 particle ID
只追加不重排，contact diagnostics 使用 canonical pair ID，既有图着色和固定归约顺序不变。

## 实现

1. 修复 CPU `World::cut` 的运行时容量增长：在提交新拓扑前，随 particle storage 一并准备
   collision position scratch 与 spatial-hash entries；所有分配成功后再统一提交，失败保持
   world 原样。未启用粒子碰撞时不引入多余 scratch。
2. CUDA 保持 topology-seal 时的 2× 预分配策略，并用 cut 后首帧/60 帧用例证明新增 particle
   可进入现有 stable sort、canonical pair 与 Jacobi collision solve，不增加裸浮点 atomic。
3. seam fixture 固定使用稳定 ID：中心 particle 在 blade 两侧各连接一条 cloth constraint；
   cut 按 ID 升序复制中心 particle 并只重绑正侧约束。新旧 particle 初始重合，首个 collision
   solve 必须生成精确 `(sourceId, splitId)` pair，随后确定性分开。
4. 新增 `DL-15`，锁定 runtime split 与 self-collision scratch 的容量不变量、canonical seam
   contact 以及 CPU/CUDA 的固定提交顺序。

## 测试与门禁

- unit：覆盖启用/禁用粒子碰撞、cut 后 scratch 扩容、首帧 seam pair、非法输入/退化 query、
  强异常保证与两侧分离。
- determinism：CPU 与 CUDA 各自对同一 cut+collision 输入独立运行两次 60 帧，逐帧对
  positions/previousPositions/velocities/inverseMasses、constraint endpoints/active flags 和
  collision pair/proxy diagnostics 做全状态 bit hash。
- crosscheck：CPU/CUDA 的 cut result、split source IDs、constraint endpoints/flags 与所有
  contact IDs/counts/flags 精确相等；浮点在 step 1 使用 `1e-5`、60 帧使用 `1e-4`。
  fixture 以显式 margin 前置断言避开接触与 cut 临界值。
- perf：固定 CUDA Release workload 为 400×250（100,000）粒子、250 个 seam split、
  cut 后 100,250 particles、1/120 s fixed step、每个 60 Hz frame 两个 substeps、每子步
  1 iteration；120 帧 warm-up、600 帧采样。K≥5 独立进程取最保守 median，绝对门为
  median ≤ 16.667 ms、p95 ≤ 33.334 ms；另记录一次性 cut latency、GPU/CPU/工具链。
- native：`tools/ci_local.ps1` 的 CPU/CUDA × Debug/Release 全绿；P0 legacy test sources
  零差异且全部通过。
- Unity：新增 CPU/CUDA seam cut+collision EditMode 覆盖，batchmode 0 failed /
  0 skipped / 0 compile errors，XML 落盘到 `AdaptorPhysX_Native/out/P1-7-unity/`。

## ABI、交付与停止线

- 不新增 C ABI 符号，不改既有 POD，保持 ABI v0.3 与 15-symbol 精确集合。
- native 实现变更会按溯源顺序重新同步 Unity plugin：native commit/clean → managed tests
  commit/clean → sync → EditMode → 单独提交 DLL 与 README SHA-256/baseline。
- 不修改 P0 legacy tests、DL-4/DL-5、D1–D10 或既有 DL；不删除文件、不触碰 P0-L。
- 性能门失败时如实标 `blocked:perf`、追加 P1-9 并继续 P1-8；其余门失败按依赖关系记录。
- 完成后写 `docs/P1_7_HANDOFF.md`，TASKS 状态置 `review`，不置 `done`。
