# AdaptorPhysX Phase 1 自动化队列报告

> 队列：P1-1 → P1-8  
> 执行者：Codex  
> 执行日期：2026-07-27  
> 交付状态：八个任务均为 `review`，等待 Claude Code 统一审核；未自行置 `done`，未进入 Phase 2。

## 1. 队列结论

- P1-1～P1-8 全部按依赖顺序执行并合入三个仓库的 `phase/P1-integration`。
- native `cpu/cuda × Debug/Release` 四配置在每个任务上均通过。
- Unity 2022.3.54f1 batchmode EditMode 由 P1-1 的 8/8 增长至
  P1-8 当前 K5 各 48/48；P1-1、P1-2 审核复验后的当前集成线为 32/32。
  P1-3 补齐自动绑定、法线和 direct NativeArray 通路后为 K5 各 34/34。
  P1-4 按人类 DL-11 补齐显式 maximum、exact details 与无重分配门禁后为
  36/36。
  P1-5 补齐 native/render 同 query 提交、normal 重建及遗留数值回归后为
  K5 各 42/42。
  P1-6 补齐 native kinematic target、ray picking 与 interaction replay 后为
  K5 各 46/46。
  P1-7 补齐 active cloth 邻边排除与断裂恢复后为 48/48。
  所有正式结果均为 0 failed、0 skipped、0 inconclusive、0 compile errors。
- 所有绝对性能门均通过；没有任务标记 `blocked:perf`，因此未追加 P1-9。
- C ABI 只做后向兼容增量：P1-1 升至 v0.1、P1-3 先升至 v0.2、
  P1-4 升至 v0.3，本次 P1-3 补齐范围再升至 v0.4；P1-2/P1-5/P1-7/P1-8
  不改 ABI；本次 P1-4 DL-11 补齐再以纯 additive 方式升至 v0.5 / 21
  symbols，P1-6 native 抓取再升至 v0.6 / 22 symbols。已冻结 v0.0 九个
  symbols、既有 POD 布局以及 16-byte `ApxDistanceConstraintDesc` 均保持不变。
- 新增 DL-10～DL-20；预分配给 P1-4 的 DL-11 按授权保留原编号，因此文档中的
  时间顺序为 DL-10、DL-12、DL-11、DL-13～DL-20。
- 未删除、移动文件或改变既有 Unity GUID；新增 Unity 资产均带 `.meta`。
- P0-L 保持 `blocked:needs-human-validation`，未触碰其 Unity 场景人工验证。

## 2. 逐任务交付

三个仓库的任务分支名称一致，均为表中 `feature`；任务交付已合入各仓
`phase/P1-integration`。commit 使用短 SHA，完整对象可由 Git 解析。

| Task | status | feature | native integration | Unity integration | superproject integration / pointer |
|---|---|---|---|---|---|
| P1-1 | review | `feat/P1-1-cloth-anisotropy` | `4fc4530` | `08b1040` | `eb467f4` / `721f485` |
| P1-2 | review | `feat/P1-2-tearing` | `c8308df` | `a1ac220` | `ff87d2a` / `290b6c4` |
| P1-3 | review | `feat/P1-3-dual-mesh` | `6492f4d` | `4c663aa` | `0c6f1b1` / `8e13216` |
| P1-4 | review | `feat/P1-4-sim-cut` | `9a353f3` | `bf0d6d8` | `088f4d7` / `eb55a35` |
| P1-5 | review | `feat/P1-5-render-cut` | `fe707cc` | `2efe945` | `0f82952` / `6f1bee2` |
| P1-6 | review | `feat/P1-6-interaction` | `9a89634` | `c3f2327` | `00011aa` / `e89e244` |
| P1-7 | review | `feat/P1-7-self-collision` | `851d4b7` | `9b666c6` | `1904a1e` / `57cfbe7` |
| P1-8 | review | `feat/P1-8-demo-and-gates` | `763cf04` | `529c4ff` | `6e0e3f8` / `3bdb6db` |

### P1-1：布料距离、弯曲与各向异性

- 审核修正交付：superproject feature `cd97686` / integration merge
  `510f7d8`；native integration `8590246`；Unity integration `2d9af6b`。
- native：CPU Debug 90/90 unit、8/8 determinism；CPU Release 89/89、8/8；
  CUDA Debug 108/108、16/16、17/17 crosscheck、2 perf pass + 3
  Release-only skip；CUDA Release 107/107、16/16、17/17、5/5 perf。
- Unity：32/32；XML
  `AdaptorPhysX_Native/out/P1-1-unity/results-review.xml`。
- perf：100k-particle K5 保守 median `5.0368 ms`、paired p95
  `6.7639 ms`；通过 median ≤ 8 ms、p95 < 16.667 ms。
- broken-ID query：298,701 active flags / 1,194,804 bytes，K5 保守单次
  `0.7602 ms`。
- 审核项：删除 current geometry 退化 no-op；fixture threshold 改为
  warp `1.60` / weft `2.00`；constraint count 上限为 `UINT32_MAX-1`；
  C ABI 记录 predicted-strain 语义；驻点行为与 Phase 4 查询代价均已留痕。
- ABI / DL：v0.0 → v0.1，新增 additive cloth/bend POD 与 3 个 exports；
  本次修正不改 ABI/export/DL，当前集成线保持 v0.3 / 15 symbols；DL-10
  保持已锁定内容。
- blocked：无。

### P1-2：确定性撕裂与邻域应力传播

- 审核复验交付：superproject feature `47a74c1` / integration merge
  `a965581`；native integration `d56bc7e`；Unity integration `1bc96b0`。
- native：CPU Debug 90/90 unit、8/8 determinism；CPU Release 89/89、8/8；
  CUDA Debug 108/108、16/16、17/17 crosscheck、2 perf pass + 3
  Release-only skip；CUDA Release 107/107、16/16、17/17、5/5 perf。
- literal trace：ID 0 / substep 1；共享端点 ID 1 / substep 2；frame 1
  cumulative `{0}`，frame 2～60 `{0,1}`。first-broken-substep vector 与逐帧
  cumulative IDs 显式入 CPU/CUDA hash，并精确对拍。
- Unity：32/32；XML
  `AdaptorPhysX_Native/out/P1-2-unity/results-review.xml`。
- perf：K5 保守 median `4.7576 ms`、paired p95 `6.4417 ms`；
  通过 median ≤ 8 ms、p95 < 16.667 ms；broken-ID query 保守
  `0.8152 ms`。
- ABI / DL：P1-2 delta 仍不改 descriptor、symbol 或 version；原始里程碑保持
  v0.1 / 12 symbols，当前完整集成线保持 v0.3 / 15 symbols；无新增/修改 DL。
- blocked：无。

### P1-3：确定性双网格映射

- 当前补齐交付：native integration `6492f4d`，Unity integration
  `4c663aa`；分支均为 `feat/P1-3-dual-mesh`。
- native：CPU Debug 94/94 unit、8/8 determinism；CPU Release 93/93、8/8；
  CUDA Debug 112/112、16/16、17/17 crosscheck、2 perf pass + 3
  Release-only skip；CUDA Release 111/111、16/16、17/17、5/5 perf。
- native perf workload：100,000 particles、298,701 cloth、297,405 bend、
  100,000 render vertices、198,702 render triangles。K5 保守 resident median
  `4.4312 ms`、paired p95 `5.8276 ms`；两次 position/normal readback
  保守 median `0.8831 ms`。
- Unity：五个独立 batchmode 窗口均 34/34；正式 XML 为
  `AdaptorPhysX_Native/out/P1-3-unity/results-final5-k1.xml` ～
  `results-final5-k5.xml`。
- Unity perf K5 median：`7.0138 / 7.0262 / 6.9092 / 7.0066 / 6.8692 ms`；
  保守 median `7.0262 ms`、最大 p95 `8.4177 ms`、每窗 0 B managed GC，
  通过 16.667/33.334 ms 门。
- ABI / DL：保留 DL-12 的 v0.2 caller-provided mapping；本次 v0.3 → v0.4
  纯 additive，新增 auto bind / serialized binding / render topology /
  normal 四个 exports，精确集合 19；新增 DL-17。
- plugin：native baseline `81fde7e`，`adaptorphysx.dll` SHA-256
  `EBFF37B5EAD3F7BC066B2F84E208F2CA76B6F92BB9571253A54268A126A07EF8`。
- blocked：无。

### P1-4：确定性断键切割与运行时粒子分裂

- 当前 DL-11 补齐交付：native integration `9a353f3`、Unity integration
  `bf0d6d8`、superproject integration `088f4d7`；feature
  `feat/P1-4-sim-cut`。
- native：CPU Debug 96/96 unit、8/8 determinism；CPU Release 95/95、8/8；
  CUDA Debug 114/114、16/16、17/17 crosscheck、2 perf pass + 3
  Release-only skip；CUDA Release 113/113、16/16、17/17、5/5 perf。
- 实现：创建期 immutable maximum + 同长度 particle slot mask；split source
  按 stable ID 升序激活最低 inactive ID，逐位复制 pos/prevPos/vel/invMass；
  capacity failure strong guarantee；cut 与 P1-2 复用 cloth active flags，
  activated prefix 在下一 substep 直接进入 P0-7 spatial hash。
- query：新增 last-event deactivated constraint / affected particle /
  activated particle 三个升序 exact 集合；count-only、undersized no-write、
  repeated non-consuming 均已覆盖。
- native perf：
  - 100k cloth+bend K5 保守 median `4.2622 ms`、最大 p95 `6.1927 ms`，
    一次性 no-hit topology event 最慢 `138.3431 ms`；
  - 100,250 active + collision + 250 splits K5 保守 median `2.3853 ms`、
    最大 p95 `3.9630 ms`、cut 最慢 `7.4725 ms`；
  - 五窗 cut 前后 backend live buffer count / allocated bytes 均精确相等。
- Unity：36/36；XML `AdaptorPhysX_Native/out/P1-4-unity/results.xml`。
  同窗 100k median `6.4008 ms`、p95 `6.8149 ms`、0 B steady-state
  managed allocation；cut event `136.2507 ms`。
- ABI / DL：v0.4 → v0.5，新增 additive
  `apxCreateWorldWithParticleCapacity`、`apxGetLastCutDetails`，exact exports
  19 → 21；既有 `apxCreateWorld` reserve-only 行为及全部 POD 不变。
  DL-11 按人类预裁决更新，未新增其他 DL。
- plugin：native baseline `b831cc9`，`adaptorphysx.dll` SHA-256
  `8C491EFD71920FD7761F8620B963FABE4E806ADA2BA482137EC7FBF6603C907B`。
- blocked：无。

### P1-5：确定性渲染网格任意轨迹精切

- 当前交付：native integration `fe707cc`、Unity integration `2efe945`、
  superproject feature pointer `6f1bee2` / integration merge `0f82952`；
  分支均为 `feat/P1-5-render-cut`。
- native：源码相对 P1-4 无变更；CPU Debug 96/96 unit、8/8 determinism；
  CPU Release 95/95、8/8；CUDA Debug 114/114、16/16、17/17 crosscheck、
  2 perf pass + 3 Release-only skip；CUDA Release 113/113、16/16、17/17、
  5/5 perf。
- Unity：K5 每窗均 42/42、0 failed/skipped/inconclusive/compile errors；正式 XML
  `AdaptorPhysX_Native/out/P1-5-unity/results-final-review-k1.xml` 至
  `results-final-review-k5.xml`。
- 实现：render candidate 与 P1-4 native cut 由同一 query 联动，native 成功后
  才发布 MeshFilter/MeshCollider；支持 finite segment/polyline、stable seam IDs、
  area-weighted normal 重建、UV seam，并拒绝退化 triangle 与孤立 vertex。
- legacy：`ObjCut.Cut()` 仍默认原 plane cut；`IntersectUtil.cs`、`CutTest.unity`
  及既有 GUID 未改；无文件删除，新资产均配对 `.meta`。
- perf：固定 251×201 vertices / 100,000 triangles，K5 保守 managed cut
  median `61.2039 ms`；每窗 `GC.Alloc` median `3641` blocks，retained result
  payload `2,852,904 bytes`；通过 median ≤ 1500 ms 与 payload ≤ 8 MiB。
- ABI / DL：保持 v0.5 / 21 symbols；plugin DLL 未重建，SHA-256 保持
  `8C491EFD71920FD7761F8620B963FABE4E806ADA2BA482137EC7FBF6603C907B`；
  复用已锁定 DL-13，未新增或修改 DL。
- blocked：无。

### P1-6：ray 轨迹、native kinematic 抓取与 interaction replay

- 当前交付：native integration `9a89634`、Unity integration `c3f2327`、
  superproject feature pointer `e89e244`；三仓分支均为
  `feat/P1-6-interaction`。
- native：CPU Debug 99/99 unit、9/9 determinism；CPU Release 98/98、9/9；
  CUDA Debug 118/118、18/18 determinism、18/18 crosscheck、2 perf pass +
  4 Release-only skip；CUDA Release 117/117、18/18、18/18、6/6 perf。
- Unity：K5 每窗均 `46/46 passed, 0 failed, 0 skipped, 0 compile errors`；
  XML 为 `AdaptorPhysX_Native/out/P1-6-unity/results-final-k1.xml` 至
  `results-final-k5.xml`。
- 实现：camera/caller ray picking→stable fixed-tick trajectory→`apxCut`；
  `ApxParticlePickTarget` 映射 stable particle ID；native target 在 integration
  后与每轮 solver 后重施，release 清零 velocity；CUDA 固定 slot partial upload，
  无完整 readback 或 runtime realloc。interaction timeline deep clone、content
  hash、contiguous ID/non-decreasing tick validation 与拒绝漏帧 cursor 已落地。
- native 100k target perf K5 保守 median `0.1276 ms`、p95 `0.2714 ms`，
  通过 `16.667/33.334 ms` 门。Unity 100k input K5 保守 median
  `27.6522 ms`，通过 `250 ms` 门；既有 100k demo 热路径保守 median
  `7.2329 ms`、p95 `8.4024 ms`，steady-state managed allocation `0 B`。
- 环境：RTX 4070 Laptop GPU（driver 596.49）、i9-13900HX、MSVC
  19.44.35226、CUDA 12.6、CMake 3.30.2、Unity 2022.3.54f1。
- ABI / DL：v0.5→v0.6；新增 20-byte `ApxKinematicTarget` 与
  `apxSetKinematicTargets`，exact exports 21→22；保留 DL-14，新增 DL-18。
  plugin native baseline `9a89634`，SHA-256
  `C51DF66B92F3AFD5B2DC38402FE16F311767FF135D6501232DF1EFE4307E0F4D`。
- P0 frozen 五个 fixture 相对 P1-5 baseline `fe707cc` 的
  `git diff --exit-code` 为 0；未修改 `ApexDrag` / `ApexPin`，无文件删除。
- blocked：无；未创建 P1-9。

### P1-7：裂口两侧确定性自碰撞

- 当前交付：native feature `6895db3` / integration `851d4b7`；
  Unity plugin `1acae98` / integration `9b666c6`；三仓 feature 均为
  `feat/P1-7-self-collision`。
- 实现：active cloth endpoints 用 canonical
  `(minParticleId,maxParticleId,stableConstraintId)` records 排除；parallel
  edge 任一 active 即排除，P1-2 tear 或 P1-4 cut 后全部 flags 为 `0` 时从同一
  substep 后续 collision layer 恢复；cut endpoint 在 topology boundary 重建。
  P0 legacy `DistanceConstraint` collision 语义保持冻结。
- native：CPU Debug 104/104 unit、10/10 determinism；CPU Release
  103/103、10/10；CUDA Debug 123/123、20/20、20/20 crosscheck、
  2 perf pass + 4 Release-only skip；CUDA Release 122/122、20/20、
  20/20、6/6 perf。
- Unity：48/48，0 failed/skipped/inconclusive/compile errors；XML
  `AdaptorPhysX_Native/out/P1-7-unity/results-final-k1.xml`。
- perf：100,000 initial + 250 splits = 100,250 active particles，K5
  保守最大 median `3.0749 ms`、最大 p95 `4.3931 ms`、最大 cut event
  `8.6507 ms`，五窗均无 cut device reallocation；通过 16.667/33.334 ms 门。
- ABI / DL：保持 v0.6 / 22 symbols；plugin SHA-256
  `C786758E9656E3714C2B799195F0A2308860EB407DB3679F501A8DC787D6F215`；
  保留早期 seam scratch 的 DL-15，新增 cloth 邻边语义 DL-19。
- blocked：无。

### P1-8：Unity Phase 1 demo、回放与 100k 性能

- 当前交付：native feature `7978658` / integration `763cf04`；
  Unity feature `e724ccf` / integration `529c4ff`；三仓 feature 均为
  `feat/P1-8-demo-and-gates`。
- native：计算源码相对 P1-7 无变更；CPU Debug 104/104 unit、10/10
  determinism；CPU Release 103/103、10/10；CUDA Debug 123/123、
  20/20、20/20 crosscheck、2 perf pass + 4 Release-only skip；
  CUDA Release 122/122、20/20、20/20、6/6 perf。
- Unity：五个独立 batchmode 窗口均 48/48，0 failed/skipped/inconclusive/
  compile errors；XML 为
  `AdaptorPhysX_Native/out/P1-8-unity/results-final-k1.xml` 至
  `results-final-k5.xml`。
- workload：100,000 initial particles、250 splits、100,250 active particles、
  199,350 warp/weft constraints、249 cut-broken IDs、100,000 render bindings、
  198,702 render triangles、radius 0.006、2 iterations、2 substeps/frame、
  120 warm-up + 600 samples；计时包含 `Step(1/60) + direct NativeArray
  position/normal readback + Mesh upload`，五窗 steady managed allocation 均 0 B。
- perf K5：

| window | median ms | p95 ms | cut event ms |
|---:|---:|---:|---:|
| 1 | 8.3056 | 9.3223 | 159.2044 |
| 2 | 8.3839 | 9.5666 | 154.6199 |
| 3 | 8.2904 | 9.4017 | 154.4263 |
| 4 | 8.2902 | 9.3653 | 152.5472 |
| 5 | 8.2775 | 9.4361 | 155.1192 |

- 保守结果：最大 median 的 K2 为 `8.3839 ms`、同窗 p95 `9.5666 ms`
  （约 119.28 FPS），通过 16.667/33.334 ms 门；最大一次性 cut event
  `159.2044 ms`，按 DL-11/DL-20 作为 topology event 单独记录。
- 独立记录：`AdaptorPhysX_Native/tests/perf/phase1_exit_unity_rtx4070_laptop.json`
  与 `tests/perf/README.md` 新条目；未修改 DL-5 或 P1-1 baseline。
- Phase 1 Exit 自评：五个技术项通过；Claude Code 审核未通过，因此 ROADMAP §4
  CC 项保持未勾选，Phase 1 未完成。
- 环境：RTX 4070 Laptop GPU（driver 596.49，8188 MiB）、i9-13900HX、
  Unity 2022.3.54f1、MSVC 19.44.35226 / toolset 14.44.35207、
  CUDA 12.6.20、CMake 3.30.2。
- ABI / DL：保持 v0.6 / 22 symbols，plugin SHA-256
  `C786758E9656E3714C2B799195F0A2308860EB407DB3679F501A8DC787D6F215`；
  保留 DL-16，新增 DL-20。
- blocked：无。

## 3. 新增 Decision Log

| DL | Task | 决策摘要 |
|---|---|---|
| DL-10 | P1-1 | cloth distance/bend 公式、constraint family 固定调度、stable coloring 与 additive ABI v0.1。 |
| DL-11 | P1-4 | 人类预裁决的 immutable maximum + inactive→active：最低 slot、四字段 bit-copy、capacity strong guarantee、无 runtime device realloc；substep boundary 与 P1-2 共用 active mask，并以 additive ABI v0.5 暴露创建/详情查询。 |
| DL-12 | P1-3 | 三点 stable-ID render binding、固定权重归一化/求值顺序、唯一写者与 additive ABI v0.2。 |
| DL-13 | P1-5 | finite-segment triangle hit、stable edge cache、双份 seam vertex、固定 normal/UV 插值与 triangulation。 |
| DL-14 | P1-6 | fixed-tick sampling、accepted-anchor 距离门、bounded stable FIFO、双 consumer 与 grab lifecycle。 |
| DL-15 | P1-7 | runtime split collision scratch 强提交、canonical seam contact 与 CPU/CUDA 固定求解顺序。 |
| DL-16 | P1-8 | replay schema、scene fixed-tick ordering 与 100k Unity `step + render readback` K5 方法学。 |
| DL-17 | P1-3 | stable closest-triangle auto bind、serialized binding、CSR area-weighted GPU normal、direct NativeArray fallback 与 additive ABI v0.4。 |
| DL-18 | P1-6 | stable-ID kinematic target、integration/solver 固定重施、release 清零 velocity、CUDA fixed-slot partial upload 与 additive ABI v0.6。 |
| DL-19 | P1-7 | active cloth-neighbor canonical records、parallel edge 语义、tear/cut 后恢复、P0 legacy distance 冻结边界与 CPU/CUDA 共用查询。 |
| DL-20 | P1-8 | 当前 v0.6/P1-7 Unity exit workload、独立 K5 JSON/README、same-backend bit replay 与 CPU/CUDA DL-4 边界、cut event 单独报告。 |

完整内容与理由见 `docs/ROADMAP.md`；D1–D10 与 DL-1～DL-10 的既有内容未修改。

## 4. 不变量与溯源审计

- Phase 1 起点 native commit：`ec1ec951f8f723e316e10ab7f936329d444e1373`。
- 对以下既有测试源执行
  `git diff --exit-code ec1ec951..HEAD -- <files>`，结果为 `0`：
  - `tests/determinism/fixed_step_determinism_test.cpp`
  - `tests/determinism/cuda_distance_determinism_test.cpp`
  - `tests/crosscheck/distance_cpu_cuda_test.cpp`
  - `tests/determinism/c_api_determinism_test.cpp`
  - `tests/crosscheck/c_api_cpu_cuda_test.cpp`
- ABI 符号新增时均同步 native `.def`、CMake export verifier、
  `sync_unity_plugin.ps1` 的 `$expected` 与 Unity reflection 精确集合。
- 允许的机械更新仅限 ABI version、additive symbol/layout expectations；
  未放宽 DL-4、确定性契约或固定 workload。
- P1-8 交付合入后的历史集成点：
  - superproject：`ef446595728ae33b514e10c5bc44469460afa8ec`
  - native：`f48d9c06253444ea0f43738cc4eb06d566eb03e3`
  - Unity：`6bc926e8c9fec58593b23c897134b7eb01c25081`
- P1-1 审核修正后的当前 submodule 集成点：
  - native：`8590246de74ed5bc72541c5c93c71cb56b51bbcd`
  - Unity：`2d9af6bbeab47e2f25ec0f7da3e0c418d81ca5ff`
- P1-2 审核复验后的当前 submodule 集成点：
  - native：`d56bc7e1f9ae18aa1c09fc2d0f3babaad0e190e6`
  - Unity：`1bc96b0d735bd40a42025e90561010ee51cb8d4d`
- P1-3 补齐交付后的当前 submodule 集成点：
  - superproject feature：`8e13216cf5985ba8fdc083200fb462c06cbdeea5`
  - superproject integration merge：`0c6f1b1b795c37218d775bbbd2ac1e0c54de72bb`
  - native：`6492f4d5c263dc8616089887446d75ad4dd649a4`
  - Unity：`4c663aa585dba55a0bee7d860612957501517112`
- P1-4 DL-11 补齐后的当前集成点：
  - superproject feature：`eb55a35c3981cb5d0e9d4761cf3074e045ebe2dd`
  - superproject integration merge：`088f4d7f38c67c53b5b90aabb7fc68145c365646`
  - native：`9a353f36b954825c144e4cb5be7a259f3e854e51`
  - Unity：`bf0d6d8b68bd67edcb5e3d359b539cffdc7d27fd`
- P1-5 复验交付后的当前集成点：
  - superproject feature：`6f1bee24e1be083e415a35db1a3ed21444a9daa4`
  - superproject integration merge：`0f8295288beeb8aa9dab9b9a7fb26582aee844f7`
  - native：`fe707cc2f7a80736c4a4b6a679afd5493636e593`
  - Unity：`2efe94567c8dc59791bcd11d671578249790daa6`
- P1-6 native 抓取补齐后的当前集成点：
  - superproject feature pointer：`e89e244419605de1dfaf1ab0f8836bc924a41c50`
  - superproject integration merge：`00011aa2b6d58b91c168efbe4f730b499ea1fdb6`
  - native：`9a896344c88e72a5b842d511e934268cf92e8831`
  - Unity：`c3f23271bc082b49bfb326af4e0e20bb44e2d39f`
- P1-7 active cloth 邻边补齐后的 submodule 集成点：
  - superproject feature：`57cfbe704e7e27d3d30ab8b2ae3c740ed9a2b0aa`
  - superproject integration merge：`1904a1e7ce30b2d1d18c10b3aa319c147dfb45e8`
  - native：`851d4b79cdef34e00e6af6a846f533c41fb635ed`
  - Unity：`9b666c6bcc01ce941aad6038801a54a6d275b70c`
- P1-8 demo-and-gates 收官后的 submodule 集成点：
  - superproject feature：`3bdb6dba9f92995778066c6f1ff45f05f21f2556`
  - superproject integration merge：`6e0e3f8f239aedb4dd0d93866eb47f1bc5506a14`
  - native：`763cf0483e84ff66450620ff90a36de877019d68`
  - Unity：`529c4ff9c3067f71bffb3948e9254e0d0cc1e3de`
- native 与 Unity 位于 `phase/P1-integration` 且工作树 clean。
  superproject 除用户原有未跟踪 `docs/草稿/草稿` 外 clean，该路径未读取、
  修改、暂存或提交。

## 5. blocked 与待人类裁决

- 队列任务 blocked：无。
- 性能 blocked：无；未创建 P1-9。
- 保留的既有 blocked：P0-L 仍为 `blocked:needs-human-validation`，需要人类按
  原任务验收 Unity 场景；本队列未执行或改变该验证。
- Claude Code：统一审核 P1-1～P1-8；通过后才可把各任务从 `review`
  置为 `done`。
- 产品级可选裁决：P1-8 当前一次性 100k topology cut event 最慢
  `159.2044 ms`，不属于已锁定 steady-state 60+FPS 门；若产品要求切割事件也有
  硬实时预算，应另立性能任务，不回改本阶段基线。
- 在 Claude Code 审核与 P0-L 人工裁决前，不宣布 Phase 1 完成，不进入 Phase 2。
