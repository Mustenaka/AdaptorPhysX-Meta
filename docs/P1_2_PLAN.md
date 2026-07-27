# P1-2 实施计划：确定性撕裂与邻域应力传播

> 状态：已按 Phase 1 自动化队列授权自批准  
> 分支：`feat/P1-2-tearing`  
> 前置：P1-1 已进入 `review`，其 v0.1 active/query 数据通路可复用

## 审核复验补充（2026-07-27）

按已获 APPROVE 的联合计划 §9.2 在 P1-1 审核修正后的当前集成线复验。生产路径
继续复用既有 `activeFlags`、`breakLengthSquared`、
`supportingClothConstraint` 与 broken-ID query；不改 descriptor、不新增 ABI
symbol、不 bump version。本次重点把 determinism/crosscheck trace 显式扩展为：

- 每条约束的首次 broken substep（未断裂使用固定 sentinel）；
- 每帧累计、升序的 broken-ID 集合；
- CPU/CUDA 首断 substep 与 broken IDs 精确相等；
- literal notch 为 ID 0 / substep 1，共享端点邻边为 ID 1 / substep 2。

复验实测：native 四配置全部通过；100k current-integration superset 的 K=5
保守 median `4.7576 ms`、paired p95 `6.4417 ms`；Unity EditMode
`32/32 passed`。

## 目标

在不改变 ABI v0.1 布局和符号集合的前提下，实现 cloth distance 的阈值断裂、
supporting bend 同步失活、稳定 broken-ID 累计查询，以及由约束负载自然重分配形成
的邻域裂口扩展。

## 实施

1. CPU：在每个 fixed substep 的 integration 后、solver iteration 前，按 stable
   cloth constraint ID 升序执行一次平方阈值分类；只允许 active `1 → 0`。
2. CUDA：新增 tear-classification kernel；每线程只写自己的 `uint32 activeFlag`，
   无 compaction、无浮点 atomic、无 schedule rebuild。
3. 固定时序：
   clear lambdas → integrate → classify tears →
   `(legacy → active cloth → supported-active bend → collision) × iterations` →
   velocity update。
4. equality (`currentSquared == breakSquared`) 断裂；压缩侧
   (`currentSquared < restSquared`) 永不断裂；非有限状态进入既有 sticky numerical
   failure。
5. query 继续返回累计、升序、non-consuming stable IDs；不新增 export、不 bump
   ABI。

## 测试

- unit：equality、below-threshold、完全压缩、重复分类、broken lambda `+0`、
  supporting bend 同 substep no-op、非法/rollback 既有覆盖。
- determinism：CPU/CUDA 双跑 60 帧，每帧完整状态、active flags、broken IDs 与
  first-break substep hash bit-exact。
- crosscheck：step 1 `1e-5`、≤60 帧 `1e-4`；离散 IDs/flags/first-break frame
  精确相等；fixture 显式断言必断 ≥ `1.21×breakSquared`、必不断
  ≤ `0.81×breakSquared`。
- 邻域传播：低阈值 notch 先断，随后共享端点约束在 literal later substep 断裂；
  逐帧 cumulative ID set 写 literal。
- perf：复跑 P1-1 固定 100k cloth+bend workload，阈值远离断裂区；K≥5 独立
  process，绝对门不变。
- Unity：CPU/CUDA exact broken IDs、count-only、capacity-exceeded 不写 buffer、
  重复 query 一致；batchmode 0 failed / 0 skipped / 0 compile errors。

## 交付与停止线

- 不修改 P0 legacy test source、DL-4 容差或 workload。
- 不删除/压缩 constraint、不重排 stable ID。
- native clean commit → Unity managed clean commit → sync → EditMode → DLL/README
  独立提交。
- 完成后写 `docs/P1_2_HANDOFF.md`，状态置 `review`，不置 `done`。

