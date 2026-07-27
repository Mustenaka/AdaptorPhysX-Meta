# P1-4 实施计划：确定性断键切割与运行时粒子分裂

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
