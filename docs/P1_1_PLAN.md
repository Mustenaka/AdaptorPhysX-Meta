# P1-1 实施计划：布料约束与各向异性

> 状态：Codex 已按 Phase 1 自动化队列宪章自我批准
> 分支：`feat/P1-1-cloth-anisotropy`
> 基线：P1-0a

## 目标

在不改变 v0.0 九个导出与既有 POD 布局的前提下，新增 cloth distance 与
cotangent isometric bend 两类 XPBD 约束；固定求解层顺序为
`legacy distance → cloth distance → bend → collision`，并让 warp、weft、shear
拥有独立 compliance 与撕裂阈值。

## 实施

1. 新增独立的 cloth distance/bend SoA、稳定 ID、stable-greedy 着色及 CPU/CUDA
   buffer/kernel；legacy distance 继续走原数值表达式。
2. cloth distance 预计算 `restLengthSquared` 与 `breakLengthSquared`，P1-1
   仅保存 active flag，不执行断裂分类。
3. bend 在 CPU 建模阶段预计算 cotangent stencil、`qScale` 与 rest energy；
   rest 退化几何保持 stable ID 并确定性 no-op；current geometry 不重做退化
   检查，因为运行时能量/梯度是无除法、开方或归一化的多项式，有限性与
   denominator 守卫足够。CUDA 不重复几何预计算。
4. ABI minor 升至 0.1，严格 additive 新增两个 24-byte descriptor 与三个入口：
   `apxAddClothDistanceConstraints`、`apxAddBendConstraints`、
   `apxGetBrokenClothDistanceConstraintIds`。四处 exact export 集合同步。
5. Unity 增加 POD/PInvoke/SafeHandle 上层调用和 CPU/CUDA EditMode 覆盖；native
   clean 后才同步 DLL，二进制与 README 哈希单独提交。

## 门禁

- unit：输入边界、batch rollback、各向异性数值、bend literal/退化/固定粒子、
  stable-greedy 与固定层顺序；current 退化断言结果有限且合法投影，不断言 no-op。
- determinism：CPU/CUDA 各自同输入两次、60 帧完整状态 hash 逐位一致。
- crosscheck：step 1 使用 DL-4 `1e-5`，60 帧使用 `1e-4`；ID、方向、active flag、
  schedule 精确相等。
- perf：独立 100k cloth+bend workload，K≥5；median ≤8 ms 且 p95 <16.667 ms。
  broken-ID 查询另测 298,701 个 active flags（1,194,804 bytes）的
  `sync + download + stable host scan`，不计入 resident gate；审核修正 K=5
  实测 `0.5202 / 0.5160 / 0.5469 / 0.7602 / 0.5387 ms`，最保守值
  `0.7602 ms`。
- 四配置：`tools/ci_local.ps1` 的 cpu/cuda × Debug/Release。
- Unity：batchmode EditMode 0 failed / 0 skipped / 0 compile errors，XML 落盘到
  `AdaptorPhysX_Native/out/P1-1-unity/`。
- P0 legacy 指定测试源保持一字不改，并以 `git diff --exit-code` 证明。

## ABI 与决策

在 `ROADMAP.md` 追加 DL-10，记录 v0.1 additive 布局、三个符号、累计升序
broken-ID 查询语义，以及 P1-2 不再次 bump。D1–D10、DL-1–DL-9 均不修改。

## 完成条件

全部门禁通过则写 `docs/P1_1_HANDOFF.md` 并把 P1-1 置 `review`；性能硬门失败则
如实标 `blocked:perf`、追加 P1-9 并继续队列。
