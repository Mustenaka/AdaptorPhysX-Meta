# P1-3 实施计划：确定性双网格重心映射

> 状态：已按 Phase 1 自动化队列授权自批准
> 分支：`feat/P1-3-dual-grid-mapping`
> 前置：P1-0/P1-0a 已 `done`，P1-1/P1-2 已进入 `review`

## 目标

把 fine render vertex 以三个 stable simulation particle ID 与三个非负权重绑定到
coarse simulation triangle。绑定拓扑只在首个正时间步前设置；每个 fixed substep
结束时由最终仿真位置更新 render positions，使渲染网格稳定跟随形变而不参与 XPBD。

## 数据与时序

1. 新增固定宽度 24-byte `ApxRenderVertexBindingDesc`：
   `particleA/B/C + weightA/B/C`。
2. 输入要求三个 particle ID 存在且互异；权重有限、非负且总和大于零。native
   以固定 `(A+B)+C` 顺序归一化后按 caller order 存储，render vertex stable ID
   即数组下标。
3. CPU 按 render vertex ID 升序计算
   `A*wA + B*wB + C*wC`；CUDA 每 vertex 唯一写者，不使用 atomic。
4. 固定 substep 时序在 P1-2 末尾只增加
   `update velocities → evaluate render bindings`。不压缩、不重排绑定。
5. 空绑定合法；批次验证失败采用 strong guarantee，不部分替换旧绑定。

## ABI 与 Decision Log

- 后向兼容 bump v0.1 → v0.2。
- 新增 `apxSetRenderVertexBindings` 与 `apxGetRenderVertexPositions`；后者沿用
  count-only / caller-owned / capacity-exceeded 不写的同步查询契约。
- 精确 export 集在 `.def`、CMake verifier、plugin sync `$expected`、Unity
  reflection 四处机械同步为 14 个。
- `DL-11` 已预留给 P1-4；本任务新增 `DL-12`，记录上述绑定 POD、归一化、
  substep 更新边界与 additive ABI v0.2。

## 测试

- unit：权重归一化、角点/边/内部、空集、非法 ID/重复 ID/NaN/负权/零和、
  strong guarantee、固定粒子 bit 行为与 C ABI 容量契约。
- determinism：CPU/CUDA 同输入双跑 60 帧，逐帧完整 simulation + binding +
  render-position hash bit-exact。
- crosscheck：step 1 `1e-5`、≤60 帧 `1e-4`；binding IDs/count 精确相等；
  fixture 的比较量显式避开容差边界。
- perf：固定 100k cloth+bend workload 加 100k render bindings；K≥5 独立
  process，保守 maximum median；绝对门仍为 median ≤ 8 ms、p95 < 16.667 ms。
- Unity：CPU/CUDA 60 帧映射位置、count-only、caller-owned、容量不足不写、
  ABI 0.2 与 14 exports；batchmode 0 failed / 0 skipped / 0 compile errors。

## 交付与停止线

- 不修改 P0 legacy tests、DL-4 容差、既有 workload 或已冻结 POD/symbols。
- native clean commit → Unity managed clean commit → sync → EditMode → DLL/README
  独立提交。
- 不删除资产；Unity 新文件必须连同 `.meta`。
- 完成后写 `docs/P1_3_HANDOFF.md`，状态置 `review`，不置 `done`。
