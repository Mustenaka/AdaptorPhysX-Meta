# AdaptorPhysX — 总体路线图 (ROADMAP)

> 本文件是整个项目的**唯一权威计划来源 (single source of truth)**。
> Cowork(编排/文档)、Claude Code(审核/监督)、Codex(落地实现)三方都以本文件及其引用的文档为准。
> 任何与本文件冲突的实现或提交都视为偏离,需回到本文件对齐后再继续。

**最后更新:** 2026-07-24 · **当前阶段:** Phase 0(基础框架)启动前

---

## 0. 文档索引

| 文档 | 作用 | 读者 |
|---|---|---|
| `docs/ROADMAP.md`(本文件) | 愿景、锁定决策、分阶段里程碑与验收标准 | 全体 |
| `docs/ARCHITECTURE.md` | 核心库模块划分、目录结构、C ABI 草案、确定性规范、GPU 抽象、编码规范 | Codex / CC |
| `docs/LEGACY_AUDIT.md` | 现有 APEX(CPU)代码的保留/改造/删除清单与接入策略 | Codex / CC / 用户 |
| `docs/WORKFLOW.md` | 三方协作循环、任务板协议、完成定义(DoD)、质量门禁 | 全体 |
| `docs/TASKS.md` | 活的任务板(跨 agent 共享),按阶段拆解 | Codex / CC |
| `docs/prompts/CODEX_IMPLEMENTER.md` | Codex 实现者的系统提示词 | 用户 → Codex |
| `docs/prompts/CLAUDE_CODE_REVIEWER.md` | Claude Code 审核者的系统提示词 | 用户 → CC |

---

## 1. 愿景 (Vision)

构建一个**引擎无关、GPU 原生、以统一 XPBD 为核心**的可变形体仿真库 `AdaptorPhysX_Native`,
支持三类"追求仿真表现"的玩法,并可接入 Unity / Unreal / Godot:

1. **可定向裁剪/撕裂的布料** — 剪刀沿任意轨迹剪开;刀刃穿过三角形生成新切口;拉力下从局部裂口继续扩展;裂口两侧自然分开、卷曲、碰撞;撕裂方向受经纬线/纤维方向影响。
2. **基于体素的柔体** — 允许二次破坏(整体切割、半切割),具备粘性摩擦等材质表现。
3. **复杂绳索** — 打结、缠绕的稳健自接触与摩擦锁结模拟。

**平台:** PC + 高性能 NVIDIA 显卡(AMD 为后续目标)。非移动端、非主机。**实时交互,立即响应输入。**

---

## 2. 锁定的技术决策 (Locked Decisions)

以下决策已与用户确认,非经用户同意不得更改。改动需在本节留痕(日期 + 原因)。

| # | 决策项 | 结论 | 备注 |
|---|---|---|---|
| D1 | 核心形态 | 引擎无关的独立 native 库 + **C ABI** 边界,三引擎各写薄绑定 | 见 ARCHITECTURE §2 |
| D2 | 语言 | **C++**(核心);Unity 侧 C#,UE 侧 C++,Godot 侧 GDExtension | |
| D3 | 求解范式 | **统一 XPBD**:布料/绳/柔体/刚体共用一套粒子 + 约束图 + 碰撞 | 体素柔体先用 XPBD 点阵,MPM 预留 |
| D4 | GPU 后端 | **CUDA 优先**,kernel 置于抽象层之后,预留 Vulkan/HIP 以支持 AMD | 见 ARCHITECTURE §5 |
| D5 | 切割方式 | **混合切割**:粗仿真网格断键 + 高精渲染网格任意轨迹精切(双网格) | 见 ARCHITECTURE §6 |
| D6 | 引擎耦合 | 与引擎自带物理**双向互推**,在帧边界以冲量回传(尽力) | 见 ARCHITECTURE §7 |
| D7 | 规模目标 | **十万级粒子 @ 60+FPS** 实时 | 性能预算见 ARCHITECTURE §8 |
| D8 | 确定性 | **核心确定 + 引擎尽力**:固定子步长、固定约束顺序、确定性归约;引擎耦合不进入 bit 级闭环 | 见 ARCHITECTURE §4 |
| D9 | 首验证引擎 | **Unity**(`AdaptorPhysX/`),Unity 2022.3 LTS;之后 UE → Godot | |
| D10 | 现有代码 | 现有 APEX CPU/Burst 框架**保留为 CPU 参考后端 + Unity 脚手架**,非整体删除 | 见 LEGACY_AUDIT |

### 2.1 决策留痕 (Decision Log)

> Phase 0 计划评审 / 实机对账中由用户拍板的**实现级锁定决策**,按 §2 规则留痕(日期 + 原因)。非经用户同意不得更改。

| # | 日期 | 决策 | 原因 / 依据 |
|---|---|---|---|
| DL-1 | 2026-07-24 | **Git 拓扑**:仓库根为 superproject(承载 `docs/` 与编排/工具链);现有 `AdaptorPhysX/`(Unity)保留历史,登记为 submodule(不吸收/不删其 `.git`、不提交其当前未提交改动、HEAD 保持 `476e74d`);新建 `AdaptorPhysX_Native/` 为**独立 git 仓库**,登记为第二个 submodule,承载 C++ 核心实现。 | 实机发现根目录非 git 仓,而 `AdaptorPhysX/` 是含 20 项未提交改动的嵌套仓;直接根 `git init` 会把它记成 gitlink、无法形成完整 Unity 基线。双 submodule 与 D1「引擎无关的独立 native 库」一致,利于 native 独立版本化 / 跨引擎复用。兜底:若纯本地无 remote 致 submodule 注册受阻,native 可先以独立本地仓承载实现,正式登记待有 remote 补,核心实现不因 git 机制阻塞。 |
| DL-2 | 2026-07-24 | **CUDA host 编译器**:采用机器现有 **VS2022 MSVC 14.44**(备选 14.38)作为 `cl` 与 `nvcc` host;构建走 **Ninja + MSVC(vcvars)**,不用 VS generator;**禁止 `-allow-unsupported-compiler`**;CUDA arch 本机 Release gate 用 `sm_89`,不开 fast math。 | CUDA 12.6 的 `host_config.h` 拒绝 `_MSC_VER >= 1950`,机器所装 VS2026(cl 19.50)必被 nvcc 拒绝;CMake 3.30.2 亦无 VS2026 生成器。以现成 VS2022 兼容 host 保证 CUDA 后端可构建,不引入未支持编译器风险(先对 VS2026 实测并记录预期报错,再正式采用 VS2022)。 |
| DL-3 | 2026-07-24 | **距离约束公式**:native 采用标准 XPBD inverse-mass 公式;每约束保存 `lambda`,每个 substep 开始清零;固定粒子 `invMass=0`。遗留 `XDistanceConstraintJob` 仅作结构参照,只以 `invMass=1` 均质用例 sanity check。 | 遗留 job 把 masses 同时用于求和与除数,仅在质量全为 1 时等价;Phase 0 数值权威是 native CPU reference vs native CUDA。 |
| DL-4 | 2026-07-24 | **CPU/CUDA 对拍**:`abs(a-b) <= atol + rtol*max(abs(a),abs(b))`;step 1 采用 `1e-5`,不超过 60 frames 采用 `1e-4`;使用独立 mild scene。`invMass=0` 粒子要求 bit-exact,碰撞 pair/proxy ID 与 count 要求 exact;仅有书面理由时可对 aggregate metrics 放宽。 | 给 P0-6/P0-7/P0-9 一致且可审核的容差与离散结果契约。 |
| DL-5 | 2026-07-24 | **Phase 0 perf gate**:400×250=100,000 粒子、199,350 条距离约束、顶行固定,`fixedDt=1/120`,每 frame 2 substeps、8 iterations、无碰撞;GPU resident;warmup 120 frames、sample 600 frames。计时包含 integration/lambda clear/solver/velocity/sync,排除初始化与 readback;median ≤8ms 且 p95 <16.667ms。基准机为 RTX 4070 Laptop 8GB、driver 596.49、CUDA 12.6.20、cc 8.9。 | 固定 workload、计时边界与硬件元数据,使 60+FPS 和回归比较可复现。 |
| DL-6 | 2026-07-24 | **Phase 0 collision scope**:粒子使用全局 radius;粒子—粒子及球/胶囊/平面代理均做 compliance=0 的法向位置投影;不实现 friction、restitution 或 impulse。 | 锁定 P0-7 最小稳定范围,避免把 Phase 1+ 接触材质扩入地基任务。 |
| DL-7 | 2026-07-24 | **C ABI v0**:对外符号限于 version/create/destroy/addParticles/addDistanceConstraints/setColliderProxies/step/map/unmap;只用 fixed-width POD、不透明句柄与 `ApxResult`,所有入口捕获异常。 | 固定 Phase 0 的最小引擎无关边界;任何后续破坏性 ABI 改动须先更新本决策留痕。 |
| DL-8 | 2026-07-24 | **P0-L 范围**:仅归档 `TestConstraint.cs` 与其 `.meta`,不删除 RainbowFolders/Temp/StreamingAssets 等其他候选;Unity 验证若因既有场景问题不能全绿,标 `blocked:needs-human-validation`。 | 遵守“不删、`.meta` 同步、先分支归档”与人类裁决边界。 |
| DL-9 | 2026-07-26 | **Unity 插件二进制随附**:P1-0 的 native 产物 `adaptorphysx.dll` 与其 CUDA 依赖 `cudart64_12.dll` 一并**提交进 Unity `Assets/Plugins/AdaptorPhysX/x86_64/`**(cudart 同目录随附);另提供 native→Unity 的**构建+复制脚本**使 DLL 可一键重生成、避免与源码失步。DLL 视为生成物;目标机需 VC++ Redistributable(插件 README 已记)。 | 用户 2026-07-26 裁决:Unity 需插件在 `Assets/` 内即可零设置打开;cudart 为 NVIDIA 可再发行库,同目录随附使插件在无 N 卡机器亦可加载(CPU 后端可用,CUDA 优雅返回 Unsupported)。后续 native 变更后经脚本重建重提交;Phase 4 换零拷贝互操作时再评估是否改 gitignore。 |
| DL-10 | 2026-07-27 | **Phase 1 布料约束、调度与 ABI v0.1**：布料拉伸使用 warp/weft/shear 三类 XPBD distance constraint；弯曲使用四粒子 isometric bending stencil。每个 constraint family 以 stable ID 升序做确定性 greedy coloring，单个 substep 内固定执行 legacy distance → cloth distance → bend → collision；fixed particle 仍由唯一写者按位保留。C ABI 仅新增 `ApxClothDistanceConstraintDesc`、`ApxBendConstraintDesc`、`apxAddClothDistanceConstraints`、`apxAddBendConstraints`、`apxGetBrokenClothDistanceConstraintIds`，版本从 v0.0 增量到 v0.1，既有九个符号与 POD 布局不变。 | P1-1 需要在不破坏 P0 ABI 与确定性契约的前提下暴露各向异性 cloth/bend，并为 P1-2 的断裂查询预留稳定 ID/active flag。family 固定次序及 stable coloring 使 CPU/CUDA 无浮点 atomic 累加且可审计；新增符号采用相同 exception barrier、fixed-width POD、不透明句柄和 `ApxResult` 规则。 |
| DL-12 | 2026-07-27 | **确定性双网格映射与 ABI v0.2**：render vertex 以 24-byte `ApxRenderVertexBindingDesc` 保存三个互异 stable particle ID 与三个非负权重；native 按固定 `(A+B)+C` 次序归一化并按 caller order 赋予 stable render vertex ID。每个 fixed substep 在 velocity update 后按 ID 升序求值，CPU/CUDA 均为每个输出唯一写者，不使用浮点 atomic。C ABI 仅新增 `apxSetRenderVertexBindings`、`apxGetRenderVertexPositions`，版本由 v0.1 增量到 v0.2，既有 12 个 symbols 与 POD 布局不变。 | P1-3 需要让高精渲染网格稳定跟随粗仿真网格，又不能把渲染数据纳入 solver 或引入非确定归约。固定三点重心映射可由 CPU/CUDA 用相同算式独立求值；拓扑在首个正时间步前封印，查询沿用 count-only / caller-owned / capacity-exceeded 不写契约。`DL-11` 已预留给 P1-4，故本条按授权使用下一编号。 |
| DL-11 | 2026-07-27 | **人类预先裁决：预留容量 + inactive→active runtime split**。首个正时间 `apxStep` 仍封印 caller topology，所有 add 类入口在 seal 后继续返回 `INVALID_STATE`。创建 world 时显式确定 maximum particle capacity 并为超出实际 particle count 的 slot 建立 inactive 状态；CUDA 在首个 substep 前按同一 maximum 一次物化 particle 与 P0-7 collision/spatial-hash buffers。`apxCut` 只在已同步 substep boundary 提交：cloth bond 复用 P1-2 的同一 active mask，按 stable constraint ID 只做 `1→0`；split source 按 stable ID 升序，从最低 inactive particle ID 开始只做 `0→1`，逐位继承 pos/prevPos/vel/invMass，不压缩、不重排、不运行时扩容。容量耗尽返回 `CAPACITY_EXCEEDED` 且不部分提交；activated prefix 在下一 substep 自动进入 spatial hash。C ABI 保留 v0.3 的 40-byte `ApxCutQuery`、16-byte `ApxCutResult` 与 `apxCut`，本次以 additive v0.5 创建/明细查询入口表达 maximum 与 exact ID 集合，既有 POD/exports 不改。 | 本条由人类在 Phase 1 队列启动时预先裁决，P1-4 直接实施。固定池消除仿真中途 CUDA buffer 重分配及其性能/确定性风险；最低 inactive ID 使分配天然稳定，并与 P1-2 已确立的 active-mask 单向状态变化保持同一模型，而不放宽 topology seal。 |
| DL-13 | 2026-07-27 | **确定性 render-mesh 精切**：每个轨迹段复用 `ApxCutQuery` 的 finite swept-segment/side-normal 语义，render triangles 按原 ID 升序扫描，仅切 separating-plane 交线与有限 segment 距离不大于 radius 的三角形。crossing edge 使用 `(minVertexId,maxVertexId)` stable key；交点 position/UV 固定线性插值，normal 固定插值后归一化。每条首次命中 edge 按 encounter order 追加 negative/positive 两个属性逐位相同的 seam vertex，negative polygon 先于 positive polygon、均按原 winding fan triangulation；既有 vertex ID 不变，不压缩或重排。polyline 严格按 caller segment 顺序逐段提交。该模块为 managed-only，不改 C ABI v0.3 或 plugin DLL。 | P1-5 需要在任意有限轨迹上生成真实三角形内部顶点/边，同时避免遗留无限平面误切、邻接三角形重复交点造成裂缝，以及 seam 两侧共享同一 vertex 导致无法分离。stable edge cache、固定插值/triangulation 顺序和显式 seam duplication 使 topology/normal/UV 可逐位复现，并保留 P1-3/P1-4 的 stable native ABI。 |
| DL-14 | 2026-07-27 | **fixed-tick 刀刃输入与稳定抓取命令**：刀刃与抓取只在 Unity `FixedUpdate` 的显式 tick 采样，不把 `Time`、wall-clock 或 input callback 到达时刻写入命令。`BladeTrajectoryBuffer` 以 accepted anchor 和 stable segment ID 生成 FIFO `ApxCutQuery`；短于 minimum distance 的 sample 不移动 anchor，capacity failure 不部分提交。native/render consumers 消费完全相同 query fields/order。`GrabCommandBuffer` 以 stable particle ID 保存 Begin/Move/End，session 内 target 不变、tick 单调、FIFO sequence ID 连续；Unity adapter 复用既有 `ApexDrag`/`ApexPin` 字段。该层 managed-only，不改 ABI v0.3。 | P1-6 的 mouse/XR/replay 输入到达频率不同，若按 render frame 或短采样持续移动 anchor，会让相同轨迹因 frame partition 生成不同 cuts。fixed-tick、distance threshold、显式 lifecycle 与 bounded FIFO 使交互可回放、失败可见，并让同一 ordered trajectory 同步驱动 simulation topology 与 render topology。 |
| DL-15 | 2026-07-27 | **runtime split 自碰撞容量与 seam contact**：P1-4 追加 stable split particle 时，所有启用的 collision scratch/storage 必须在 topology commit 前准备到与新 particle count 等长；任一分配或 schedule rebuild 失败均不提交部分状态。source/split 初始重合使用既有 stable-ID fallback normal，contact ID 固定 canonical `(minId,maxId)`；CPU/CUDA 均沿用 stable spatial-hash order 与 Jacobi 每粒子唯一写者，不增加浮点 atomic。particle ID 只追加不重排，cut 后下一固定子步立即参与 collision。C ABI 保持 v0.3/15 symbols。 | P1-7 暴露出 CPU cut 扩容 particle SoA 后未同步扩容 collision scratch 的缺口，会把启用 self-collision 的 world 在首步毒化。把 scratch allocation 纳入 topology 的 strong commit，并以 source/split canonical pair、60 帧 bit determinism、DL-4 crosscheck 和 100,250-particle K5 性能门固化，可确保裂口两侧稳定分开/卷曲/碰撞，同时不改变已冻结 ABI 或确定性归约。 |
| DL-16 | 2026-07-27 | **Phase 1 Unity replay 与 demo 门禁**：replay command 固定包含 contiguous sequence ID、positive/non-decreasing fixed tick 与完整 `ApxCutQuery`；timeline 构造时 deep clone 并一次性验证，cursor 只按 tick/FIFO 提交且拒绝回退或漏帧。`ApxBladeInteractor` 以 `DefaultExecutionOrder(-100)` 固定在 demo step 前提交 live command；scripted cut 位于 tick 1，以显式几何 margin 避免演化后的临界命中。100k Unity gate 固定为 400×250 initial particles、199,350 warp/weft constraints、100,000 render bindings、250 splits、100,250 active particles、radius 0.006、2 iterations、2 substeps/frame；120 warm-up + 600 samples，计时包含 `Step(1/60)+100k render-position readback`，排除初始化与一次性 cut，median ≤16.667 ms、p95 ≤33.334 ms，K≥5 独立 Unity batchmode 取最保守值。C ABI/plugin 保持 v0.3。 | P1-8 需要把 P1-1～P1-7 组合成可打开、可回放、可量化的 Unity 场景。显式 sequence/tick 与脚本执行顺序防止 render-frame/input 到达顺序改变状态；tick-1 cut 避开动态布面相对窄 blade 的临界分类；把 blocking render readback 纳入帧预算可诚实覆盖当前 Phase 4 零拷贝前的实际 Unity 热路径，而单独记录 DL-11 cut event 避免混淆 steady-state 与 topology event。 |
| DL-17 | 2026-07-27 | **P1-3 双网格自动绑定、法线与 ABI v0.4 增量**：一次性 binder 对每个 render vertex 按 simulation triangle stable ID 升序求最近点与重心权重，距离严格变小时才替换，等距保持较小 triangle ID；退化、重复/越界 ID 或非有限输入整批拒绝且不部分提交。render triangles 保存为 stable flattened IDs 与按 triangle ID 升序的 CSR 邻接；每个 fixed substep 在 position skinning 后由 GPU 以 area-weighted face normal 固定顺序归约，每个 render vertex 唯一写者、无浮点 atomic，运行时面退化输出有限零法线。`compute/backend.h` 暴露 GPU resident `RenderOutputBuffers`；Unity 的 Phase 4 前兜底直接回读到 persistent `NativeArray<Vector3>` 并无分配上传 Mesh。C ABI 由 v0.3 增量到 v0.4，仅新增 `apxBindRenderVertices`、`apxGetRenderVertexBindings`、`apxSetRenderTriangles`、`apxGetRenderVertexNormals`，精确导出集为 19，既有 symbols/POD 均不改。 | 原 DL-12 已锁定 caller-provided binding 与 position skinning，但本次 P1-3 验收还要求确定的一次性几何绑定、可序列化数据、形变法线以及 GPU/Unity 完整通路。stable tie-break、CSR 固定归约与唯一写者保证 CPU/CUDA 的离散结果和 60 帧状态可复现；additive v0.4 保留所有已发布 ABI。当前两次 100k position/normal readback 的 K=5 保守中位数为 `0.8831 ms`，保留 `TODO(phase4-zerocopy)` 以便 Phase 4 改为 graphics-buffer interop。 |
| DL-18 | 2026-07-27 | **P1-6 runtime kinematic target 与 ABI v0.6 增量**：新增 20-byte `ApxKinematicTarget` 与 `apxSetKinematicTargets`，batch 必须按 particle stable ID 严格升序且无重复；active target 在每个 fixed substep 的 integration 后、tear classification 前以及每轮 solver iteration 后由每粒子唯一写者覆盖 position，release 清零 velocity 后恢复普通积分。CUDA 只按 stable particle ID 上传固定容量 target slot，不回读完整粒子状态、不重分配、不修改 invMass/topology；C ABI 从 v0.5 增量到 v0.6，精确导出集 21→22，既有 symbols、POD 与 topology seal 不变。 | `ApexDrag`/`ApexPin` 的 managed 字段复用只能保持旧 CPU 路径手感，不能驱动 native world。固定 slot、唯一写者和 solver 边界重复钉住可抵抗约束投影且不引入浮点 atomic；release 清零速度避免拖拽期间累积的陈旧速度。additive 入口让 mouse/ray/replay 共用同一 native 语义，同时保持冻结 ABI 后向兼容。 |
| DL-19 | 2026-07-27 | **active cloth-neighbor 自碰撞排除**：P1 布料中“直接相连”定义为仍 active 的二体 cloth distance endpoints。过滤 records 按 canonical `(minParticleId,maxParticleId,stableConstraintId)` 升序；同 pair 任一 cloth flag 为 `1` 即排除，全部变为 `0` 后从同一子步后续 collision layer 起恢复参与。P1-4 改写 endpoint 时在 topology boundary 确定性重建，不压缩/重排 ID。P0 legacy `DistanceConstraint` pair 保持冻结的原碰撞语义与测试结果；四体 bend stencil 不扩张为全连接排除，其 supporting cloth edge 服从对应 active flag。CPU solve/diagnostics 与 CUDA solve/count/write 共用该语义，不新增浮点 atomic，仍遵守 DL-6 的 compliance=0 法向投影且不加入 friction/restitution。C ABI 保持 v0.6/22 symbols。 | active cloth 结构邻边若参与粒子碰撞，会被全局 particle radius 持续撑开并造成布料自锁；若永久排除，又会让 tear/cut 后的裂口两侧互相穿透。canonical record 与当场读取 active flag 同时保证 parallel constraints、断裂恢复和 CPU/CUDA 离散结果一致；限定到 cloth 二体 edge 既覆盖 P1-2/P1-4 的 active-mask 时序，又避免破坏冻结 P0 `DistanceConstraint` 的既有 bit-compatible collision fixture，也避免把 bend 四点能量误解释为六条拓扑邻边。 |
| DL-20 | 2026-07-27 | **Phase 1 Unity exit 证据与独立性能记录**：沿用 DL-16 的 400×250 workload、fixed-tick replay 与 `step + direct NativeArray position/normal readback + Mesh upload` 计时边界，在当前 v0.6/P1-7 集成线上固定 100,000 initial、250 splits、100,250 active、199,350 warp/weft constraints、249 cut-broken IDs、100,000 render bindings、198,702 render triangles、radius 0.006、2 iterations、2 substeps/frame、120 warm-up + 600 samples。K≥5 独立 Unity batchmode 取最大 per-window median 及同窗 p95；绝对门 median ≤16.667 ms、p95 ≤33.334 ms、steady managed allocation=0 B。原始窗口独立记录在 `tests/perf/phase1_exit_unity_rtx4070_laptop.json`，不得并入或回改 DL-5 pure-distance 与 P1-1 cloth+bend 基线。同后端 replay 为逐帧 full-state hash bit-exact；CPU/CUDA 只要求离散 ID/count/flags exact、浮点遵守 DL-4。一次性 cut event 单独报告。C ABI/plugin 保持 v0.6/22 symbols。 | Phase 1 收官需要把 P1-1～P1-7 的功能证据、Unity 实际帧路径和当前 P1-7 自碰撞语义汇总为可复验门禁，同时避免拿集成场景数字污染两个更窄且已锁定的性能基线。明确 same-backend bit determinism 与 cross-backend tolerance 的边界可防止把不同契约混写；把 cut event 与 steady-state 分开可诚实暴露 topology 延迟而不粉饰实时帧预算。 |

---

## 3. 顶层架构一览

```
┌─────────────────────────────────────────────────────────────┐
│  游戏引擎 (Unity / UE / Godot)  — 渲染 + 输入 + 场景刚体      │
│    └─ 薄绑定层 (C# P/Invoke / UE Plugin / GDExtension)        │
├─────────────────────────────────────────────────────────────┤
│  C ABI 边界  (稳定、版本化)                                   │
├─────────────────────────────────────────────────────────────┤
│  AdaptorPhysX_Native  (C++)                                   │
│   ┌───────────────┬───────────────┬───────────────────────┐  │
│   │ 统一 XPBD 求解 │ 碰撞/自接触    │ 切割/断键 (拓扑变更)   │  │
│   │  布料/绳/柔体  │ GPU 空间哈希   │  双网格映射            │  │
│   └───────────────┴───────────────┴───────────────────────┘  │
│   ┌───────────────────────────────────────────────────────┐  │
│   │ Compute 抽象层  →  CUDA 后端 (首发) / Vulkan·HIP (后续) │  │
│   └───────────────────────────────────────────────────────┘  │
│   ┌───────────────────────────────────────────────────────┐  │
│   │ CPU 参考后端 (确定性对拍 / 单测基准) ← 复用现有 APEX    │  │
│   └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

细节见 `docs/ARCHITECTURE.md`。

---

## 4. 分阶段里程碑 (Milestones)

每个阶段都有明确的**验收标准 (Exit Criteria)**。未全部满足不得进入下一阶段。
任务粒度拆解见 `docs/TASKS.md`。

### Phase 0 — 基础框架 (`AdaptorPhysX_Native/`)

**目标:** 立住地基,能在 CPU 与 CUDA 两条后端上跑通"粒子 + 距离约束 + 固定步长积分",并通过确定性回归。

范围:
- 工程骨架:CMake、目录结构(见 ARCHITECTURE §3)、CI 本地脚本、单元测试框架(GoogleTest 或 doctest)。
- 数据层:SoA 粒子池(pos / prevPos / vel / invMass)、约束数据结构、世界(World)对象。
- 求解层:XPBD 固定子步长积分器;距离约束 + 固定图着色顺序 + **确定性分段归约**(禁止裸 `atomicAdd` 累加影响状态)。
- 后端:Compute 抽象接口;**CPU 后端**(权威参考)+ **CUDA 后端**(首个 GPU 实现)。
- 碰撞:GPU 空间哈希(粒子—粒子、粒子—代理球/胶囊/平面)。
- 边界:**C ABI v0**(创建/销毁世界、加粒子与约束、喂碰撞代理、step、读取粒子缓冲)。
- 测试:CPU vs CUDA **对拍**(数值容差内一致);**同输入→同结果哈希**的确定性回归。

**验收标准:**
- [ ] CPU 与 CUDA 后端对同一场景步进 N 帧,末态在容差内一致。
- [ ] 同一后端、同输入、连续两次运行结果 bit 级一致(确定性回归通过)。
- [ ] C ABI v0 可从一个最小 C 宿主程序驱动(不依赖 Unity)。
- [ ] 十万粒子纯距离约束场景 CUDA 后端 60+FPS。
- [ ] CC 审核通过,无 P0/P1 遗留。

### Phase 1 — 布料切割(在 Unity 论证)

**目标:** 打通完整仿真管线并在 Unity 里可交互,验证核心玩法。

范围:
- 布料:距离 + 弯曲约束;**各向异性**(经/纬不同刚度,纤维方向更低撕裂阈值)。
- 撕裂:约束超阈断裂 + 邻域应力集中传播;拉力下从局部裂口扩展。
- **混合切割**:粗仿真网格断键 + 高精渲染网格任意轨迹精切;两网格映射/蒙皮;渲染侧动态索引缓冲、法线/UV 接缝重建。复用现有 `IntersectUtil` / `ObjCut`(见 LEGACY_AUDIT)。
- 交互:剪刀/刀刃轨迹输入 → 切割查询;抓取(复用 `ApexDrag`/`ApexPin` 思路)。
- 自碰撞:裂口两侧分开、卷曲、碰撞。
- Unity 接入:native plugin + C# 绑定;**先允许 GPU→CPU→GPU 回读兜底**,渲染动态网格。

**验收标准:**
- [x] Unity 场景中实时(60+FPS)十万级布料粒子,可沿任意轨迹剪开、可撕裂扩展。
- [x] 撕裂方向随经纬/纤维方向变化可见且可调。
- [x] 切割后渲染网格拓扑正确(无裂缝穿帮、法线正确)。
- [x] 确定性回放:同一操作序列可复现核心仿真结果。
- [x] Phase 1 integrated 100k benchmark 达到绝对性能门且 steady managed allocation 为 0 B。
- [x] CC 审核通过。(2026-08-28)

P1-8 的逐项数值证据与确定性边界见 `docs/P1_8_HANDOFF.md`。CC 已于 2026-08-28
完成 P1-1～P1-8 统一审核，结论 **APPROVE**，无 P0/P1 findings；四配置 native 门禁与
Unity EditMode 48/48 均由审核者独立复跑通过，逐项证据见 `docs/PHASE1_REVIEW.md`。
Phase 1 Exit Criteria 六项已全部满足，**待用户阶段验收后**方可进入 Phase 2
(`WORKFLOW.md §2`)。P0-L 的人工场景验证仍保持 `blocked:needs-human-validation`。

### Phase 2 — 体素柔体切割 + 二次破坏 + 粘性

**目标:** 复用统一 XPBD,交付可二次破坏的体素柔体。

范围:点阵 + 四面体/形状匹配约束;断键实现整体/半切割与二次破坏;粘性摩擦(阻尼 + 内聚键 + 库仑摩擦);复用 Phase 0 碰撞与耦合。

**验收标准:**
- [ ] 可对柔体做整体切割与半切割,切面稳定、无爆裂。
- [ ] 二次破坏(已切割块再切)成立。
- [ ] 粘性/摩擦质感可调且稳定。
- [ ] 性能达标、确定性回归通过、CC 审核通过。

### Phase 3 — 绳索打结 / 缠绕

**目标:** 交付稳健的绳索自接触与摩擦锁结。

范围:Cosserat / XPBD rod(拉伸 + 弯曲 + 扭转);稳健段间自接触 + 摩擦;substep 与必要时 CCD 防穿透;复用统一碰撞。可参考并升级现有 `ApexRopeSimulator` 的算法认知。

**验收标准:**
- [ ] 绳可打结并被拉紧锁死(摩擦锁结成立),无穿透爆炸。
- [ ] 多绳缠绕稳定实时。
- [ ] 确定性回归通过、CC 审核通过。

### Phase 4 — 多引擎接入 + 零拷贝互操作

**目标:** UE、Godot 接入;各引擎从回读兜底优化到零拷贝;起步 AMD/Vulkan 后端。

范围:UE 插件(RHI ↔ CUDA external memory)、Godot GDExtension(Vulkan external memory);通过 Compute 抽象层加 Vulkan/HIP 后端以支持 AMD。

**验收标准:**
- [ ] 同一核心在 Unity/UE/Godot 三端跑通同一 demo。
- [ ] 至少 Unity + 一个引擎达成零拷贝显存互操作。
- [ ] Vulkan 后端可在 AMD 上跑通 Phase 1 布料 demo(可暂不达满性能)。

---

## 5. 现有代码接入策略(摘要)

现有 `AdaptorPhysX/`(Unity)是用户早年的 CPU XPBD 探索(Unity Burst/Jobs,命名空间 `APEX`),
包含真实的 XPBD 约束(带 compliance/Lagrange)、固定子步长求解循环、较完整的绳索模拟、
`IntersectUtil` 几何相交库、`ObjCut` 网格切割工具。**它不是要整体删除的废料**,而是:

- **保留为 CPU 参考后端**:为 native 的确定性对拍提供 CPU 基准。
- **保留为 Unity 脚手架**:场景(ClothSim/RopeSim/SoftbodySim/CutTest)、交互(Drag/Pin)、几何与切割工具(IntersectUtil/ObjCut)直接复用到 Phase 1。
- **删除/归档**:已被 native 取代、且无参考价值的重复实现,以及第三方无关资产。

精确的逐文件"保留/改造/删除"清单见 `docs/LEGACY_AUDIT.md`。
**实际删除操作需用户逐项确认后,由 Codex 在 git 分支上执行,不做无备份的破坏性删除。**

---

## 6. 术语

- **XPBD**:Extended Position Based Dynamics,带 compliance 的位置约束动力学。
- **断键 (bond severing)**:通过删除粒子间约束实现拓扑变更(切割),避免运行时重网格化。
- **双网格**:粗"仿真网格"(参与物理)+ 高精"渲染网格"(视觉精切),两者蒙皮映射。
- **确定性归约**:固定顺序的并行求和(如分段/树形归约),避免浮点加法非结合性带来的不确定性。
- **代理 (proxy)**:引擎碰撞体在核心里的 kinematic 表示。
