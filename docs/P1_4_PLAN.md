# P1-4 当前实施计划：预留粒子池上的确定性仿真切割

> 状态：已按 Phase 1 自动化授权于 2026-07-27 自我批准  
> 分支：`feat/P1-4-sim-cut`  
> 依赖：P0-7、P1-1；当前集成线已包含其实现  
> 人类裁决：DL-11 采用“预留容量 + inactive→active”，无需再确认

## 目标与非目标

实现运行态 `apxCut` 的确定性断键和粒子分裂，同时保持首次正时间
`apxStep` 后的 caller topology seal：所有 add 类入口仍返回
`APX_RESULT_INVALID_STATE`。split 只激活世界创建时已确定的最低 inactive
particle slot，不做运行时 particle/CUDA/collision buffer 重分配。

每个 `ApxCutQuery` 表示一段 swept blade segment；一条轨迹由调用方按稳定顺序
连续调用 `apxCut` 表示。这样保留既有 40-byte POD，不引入含平台相关 pointer
宽度的 trajectory POD，也与 P1-6 的 fixed-tick segment FIFO 一致。

## DL-11 实现定式

1. internal `WorldConfig` 新增 `maximumParticleCapacity`。CPU world 构造时为
   position/previous/velocity/inverse-mass 与 collision scratch 预留该上限，并
   建立同长度 slot active mask；building add 激活前缀 slot。
2. C ABI 不修改 48-byte `ApxWorldDesc`。新增 additive
   `apxCreateWorldWithParticleCapacity(desc, maximumParticleCapacity, outWorld)`；
   既有 `apxCreateWorld` 保持可用，并以 `initialParticleCapacity` 作为其保守
   maximum。显式新入口用于需要 runtime split 的 world。
3. CUDA 在 kBuilding→kRunning materialize、首个 substep 前，按同一 maximum
   一次分配 particle 与 P0-7 spatial-hash/collision buffers；cut 仅上传新 active
   prefix 和 endpoint/active-flag/schedule 数据，不 free/reallocate device buffer。
4. active particle IDs 始终是 `[0, activeCount)`；inactive slots 是其后的
   `[activeCount, maximum)`。split source 按 stable ID 升序处理，每次翻转最低
   inactive slot，故 activated IDs 连续升序。复制
   pos/prevPos/vel/invMass 的原始 bits。
5. 分类先完整生成 cut plan，并在任何状态写入前检查剩余 slot、几何有限性与
   schedule rebuild；容量不足返回 `CAPACITY_EXCEEDED`，summary/details/world
   均保持不变。
6. cloth constraint 按 stable ID 升序分类，只复用 P1-2 的同一
   `activeFlags` 做 `1→0`。`apxCut` 先同步至 fixed-substep boundary，再与 tear
   使用相同 active-mask 状态提交；不新增第二份断裂状态或 compaction。
7. 激活完成后 active prefix 直接成为下一 substep 的 dispatch/count，因而新
   particle 自动进入 P0-7 spatial hash。cloth/bend schedule 按 stable greedy
   顺序确定性重建。

## 查询结果

- 保留 16-byte `ApxCutResult`：stable cut ID、断约束数、激活数、首个激活 ID。
- 新增 additive `apxGetLastCutDetails`，以三个 caller-owned buffer 返回最近一次
  成功 cut 的：
  - newly deactivated cloth constraint IDs（升序）；
  - affected source particle IDs（断键端点与 split source 的升序去重并集）；
  - activated particle IDs（升序、连续）。
- count-only、capacity-exceeded 不写、重复查询不消费；失败 cut 不替换上一成功
  event。空切割成功并产生三个空集合。

## ABI

- v0.4 → v0.5，纯 additive。
- 新增两个 symbols：`apxCreateWorldWithParticleCapacity`、
  `apxGetLastCutDetails`；精确 export 集 19 → 21。
- 新入口沿用 `guardExceptions`、fixed-width counts、caller-owned buffers、
  opaque handle 与 `ApxResult`。
- 不修改任何既有 POD、19 个既有 exports、九个 frozen v0.0 symbols，尤其
  `ApxDistanceConstraintDesc` 仍为 16 bytes。
- `.def`、CMake verifier、sync script `$expected` 与 Unity reflection 四处同步。

## 测试

- unit：
  - segment/constraint crossing、穿过 vertex、coincident bond、共面/沿 blade、
    degenerate segment/normal、NaN/Inf、no-hit；
  - explicit maximum、最低 inactive slot、bit-copy、active mask、capacity
    exhaustion strong guarantee、add-after-seal invalid；
  - last-cut 三集合 literal、count-only、undersized no-write、重复查询不消费。
- determinism：同一 literal segment sequence 双跑 60 帧；每帧 hash 包含
  cloth active flags、首次 cut/affected/activated ID 集合、particle slot mask、
  endpoint rewrites 与完整 state，逐位一致。
- crosscheck：CPU/CUDA 的 deactivated/affected/activated IDs 与 active mask
  `EXPECT_EQ`；positions step 1 用 `1e-5`、≤60 帧用 `1e-4`；fixture 以前置
  margin 断言远离半径/side 临界值。
- perf：100k cloth+bend+render workload 使用显式 100,250 maximum。记录一次
  250-slot cut latency、cut 前后 device allocation count/bytes 必须相等；K≥5
  steady-state 仍按 median ≤8 ms、p95 <16.667 ms，不降低 workload。
- Unity：managed 创建入口显式传 maximum；验证 exact cut details、capacity
  exhaustion、particle count/新 ID、无 NaN 与 CPU/CUDA 一致。batchmode XML
  落到 `AdaptorPhysX_Native/out/P1-4-unity/`。

## 实施顺序与门禁

1. core capacity/active pool 与 cut plan。
2. CUDA fixed-capacity materialize/commit，暴露 allocation statistics 供 perf
   断言（仅 internal C++ API，不新增 C ABI）。
3. v0.5 两个 additive exports、四处 symbol 集合。
4. Unity managed wrapper 与 EditMode tests。
5. native cpu/cuda × Debug/Release、legacy diff、K=5、Unity K=5。
6. `docs/P1_4_HANDOFF.md`、TASKS `review`、队列报告、三仓 integration merge。

## Open questions

- 无阻塞架构问题。`apxCut` 的“轨迹”采用 repeated stable swept-segment calls，
  这是对既有 P1-6 segment FIFO 的实现选择，不改变 ARCHITECTURE 意图。
- host classification/schedule rebuild 仍是显式 cut event 的非热路径；本任务的
  绝对帧门只约束稳定仿真，cut event latency 与 allocation invariant 单独记录。

---

# 历史快照：早期 runtime append 方案

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-4-cut-query`
> 前置：P0-7/P1-1 已完成，P1-1 处于 `review`

## 目标

新增可在仿真运行期间调用的 `apxCut`：以有向线段、side normal 与半径描述
swept capsule，命中 cloth bond 后按 stable constraint ID 断键；当切缝恰好经过
共享粒子并且该粒子仍连接切缝两侧时，复制粒子状态并把正侧约束确定性改绑到
新 particle ID，使两侧独立运动。

## 数据、几何与提交边界

1. 新增 40-byte `ApxCutQuery`：
   `start/end/sideNormal/radius`；字段必须 finite，线段和 normal 必须非退化，
   radius 非负。native 用固定 FP32 顺序归一化 side normal。
2. 新增 16-byte `ApxCutResult`：
   `cutId/cutConstraintCount/splitParticleCount/firstSplitParticleId`；无 split 时
   first ID 为 `UINT32_MAX`。
3. `apxCut` 只在未 mapped 的 running world 上接受；一次调用先同步所有已提交
   substeps，因此调用点就是明确的 substep boundary。查询在函数返回前完成，
   cut ID 按成功调用顺序稳定递增。
4. 命中测试在 host 端使用同一份 engine-neutral segment-distance 算法，CPU/CUDA
   共享；约束按 ID 升序扫描。离散命中以 `distanceSquared <= radiusSquared` 为准，
   测试 fixture 显式远离等号临界面。
5. 断键只允许 cloth `activeFlag 1 → 0`，不删除 constraint、不重排 ID。

## DL-11：拓扑封印与 runtime split

- 首个正时间 step 继续封印 caller topology；runtime split 是唯一例外，只能由
  `apxCut` 在已同步 substep boundary 提交。
- 初始 particle ID 永不变化。每个初始粒子最多 split 一次；新 ID 从初始 count
  起按 source particle stable ID 升序连续分配，既有/新增粒子均不压缩。
- CPU 在 topology seal 时预留最多一份初始粒子数的 split capacity；CUDA 在
  pipeline materialize 时为 particle/collision buffers 预分配 2× capacity，
  运行时只激活最低可用 slot，不在 kernel 热路径重分配。
- split 逐位复制 position/previousPosition/velocity/inverseMass；incident active
  cloth constraints 以 normalized side normal 的 signed side 分类，正侧改绑到
  duplicate，负侧保留 original。恰在 plane 上稳定归入负侧。
- 所有 query、constraint、source particle 依次按 stable ID 处理；发生 endpoint
  改绑后，对 cloth/bend schedule 使用同一 stable greedy 算法确定性重建。
- CUDA cut 是明确的非热路径 sync/readback/upload 边界；常规 `apxStep` 仍 GPU
  resident。任何上传/同步失败进入 sticky terminal state。

## ABI

- 后向兼容 bump v0.2 → v0.3。
- 只新增两个 POD 与一个 export `apxCut`；既有 14 个 exports、旧 POD 和九个
  v0.0 symbols 均不改。
- 精确 export 集在 `.def`、CMake verifier、plugin sync `$expected`、Unity
  reflection 四处机械同步为 15 个。

## 测试

- unit：非法 query、无命中、单/多 bond 命中、等距命中规则、stable cut ID、
  active flag 单向翻转、共享粒子 split、state bit-copy、正/负侧改绑、一次
  split 上限、schedule conflict-free 与失败 strong guarantee。
- determinism：CPU/CUDA 各自同一 cut sequence 双跑 60 帧，逐帧完整 particle、
  topology、active flags、schedule 与 cut results hash bit-exact。
- crosscheck：step 1 `1e-5`、≤60 帧 `1e-4`；particle/constraint IDs、counts、
  active flags、endpoint rewrites、cut results 精确相等。命中距离与 radius
  squared 至少保留固定 margin，并以前置断言锁定。
- perf：固定 100k cloth+bend+mapping workload 在 warmup 前执行一次固定切缝；
  记录一次性 cut latency，稳态 K≥5 仍以 maximum median 判定，绝对门不变：
  median ≤8 ms、p95 <16.667 ms。
- Unity：CPU/CUDA 对同一 query 验证 exact cut result、particle count 增长、
  两侧独立运动、容量与 layout/export；batchmode 必须 0 failed / 0 skipped /
  0 compile errors。

## 交付与停止线

- 不修改 P0 legacy tests、DL-4 容差、固定 workload 或已冻结 POD/symbols。
- native clean commit → Unity managed clean commit → sync → EditMode → DLL/README
  独立提交。
- 不删除任何文件或资产；不触碰 P0-L。
- 完成后写 `docs/P1_4_HANDOFF.md`，状态置 `review`，不置 `done`。
