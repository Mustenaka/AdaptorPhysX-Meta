# AdaptorPhysX — 现有代码审计与接入 (LEGACY_AUDIT)

> 对象:`AdaptorPhysX/`(Unity 2022.3.54f1 工程,命名空间 `APEX` = Adaptive Physics Extension)。
> 结论先行:**这是用户早年的 CPU XPBD 探索,结构完整、有真实价值,不做整体删除。**
> 它被重新定位为 **CPU 参考后端 + Unity 脚手架 + 几何/切割工具复用**。
> **任何删除都在 git 分支上进行,逐项经用户确认,保留可回滚历史。**

**审计时间:** 2026-07-24 · 代码规模:38 个 C# 文件,约 3,236 行。

---

## 1. 现状评估

现有工程用 **Unity Burst + Jobs** 实现 **PBD/XPBD**:
- 真实 XPBD 约束,带 compliance / Lagrange 乘子(`XDistanceConstraintJob`、`XBendConstraintJob`)。
- **固定子步长**求解循环(`ApexSolver`:`dt` + 时间累加器整除)——与新架构的确定性思路天然吻合。
- 多 actor 架构、粒子容器、Pin/Drag 交互。
- 绳索最成熟(`ApexRopeSimulator` 353 行,示例 1024 粒子);布料/柔体为骨架(`ApexCloth`/`ApexSoftbody` 各十余行)。
- 几何相交库 `IntersectUtil`(637 行:球/平面/三角形/射线)。
- 网格切割 `ObjCut`(936 行:平面切割 → 上下两半 verts/tris/uv/normal)。
- `EApexSolverBackend` 已预枚举 `SingleThread / JobsMultithreading / GPU`(当前标 `[Obsolete]`)——说明当年已预留多后端意图。

**定性:** 早期但非玩具。它是 native GPU 核心的**最佳 CPU 对拍基准**,其 Unity 侧脚手架与切割/几何工具可直接支撑 Phase 1。

---

## 2. 逐模块处置

图例:**保留(参考)** = 作为 CPU 参考后端 / 算法基准;**保留(复用)** = 直接进入 Phase 1 生产路径;**改造** = 需重构后接入;**归档** = 移入 `Legacy/`,暂不参与构建但保留历史;**删除** = 经确认后移除。

| 模块 / 文件 | 处置 | 说明 |
|---|---|---|
| `Common/Solver/ApexSolver.cs` | 保留(参考) | 固定子步长循环是确定性 CPU 基准的核心,抽为 CPU 参考后端的驱动。 |
| `Common/Solver/Type/EApexSolverBackend.cs` | 改造 | 去掉 `[Obsolete]`,新增 `NativeGPU`(接 native 核心)后端项。 |
| `Common/Constraints/Brust/XDistanceConstraintJob.cs` | 保留(参考) | XPBD 距离约束的 CPU 权威实现,用于对拍 native CUDA 版。 |
| `Common/Constraints/Brust/XBendConstraintJob.cs` | 保留(参考) | 同上,弯曲约束基准。 |
| `Common/Constraints/Brust/{Distance,Pin,Final}ConstraintJob.cs` | 保留(参考) | 基准与回归对照。 |
| `Common/Constraints/Brust/TestConstraint.cs` | 归档 | 试验代码,移入 `Legacy/`。 |
| `Common/Constraints/Connect/*`、`Type/*` | 保留(参考) | 约束连接数据结构,映射到 native 约束描述。 |
| `Common/Simulator/ApexRopeSimulator.cs` | 保留(参考) | 绳索算法认知来源,Phase 3 参考;作为 CPU 绳索基准。 |
| `Common/Simulator/Base/IApexSimulatorBase.cs` | 保留(参考) | actor 接口,CPU 后端沿用。 |
| `Common/Collider/**`、`Constraints/Brust/Collisions/**` | 保留(参考) | 碰撞描述/接触信息,映射到 native 碰撞代理与 §collision。 |
| `Common/Force/ForceJob.cs` | 保留(参考) | 外力施加基准。 |
| `Common/Particle/**` | 保留(参考) | 粒子数据定义,对齐 native SoA 布局。 |
| `Common/Render/*`、`Common/Break/*` | 保留(复用) | 渲染接口与断裂接口,Phase 1 切割/断键 Unity 侧沿用。 |
| `Math/Graphics/IntersectUtil.cs` | **保留(复用)** | 直接用于 Phase 1 切割查询几何;必要时移植到 native `collision/`。 |
| `Usage/ObjCut.cs` | **保留(复用)+改造** | 渲染网格切割起点;从"平面切"升级为"任意轨迹切"(见 ARCHITECTURE §6)。 |
| `Rope/ApexRope.cs`、`Rope/Create/ApexRopeCreate.cs` | 保留(复用) | 绳索建模/生成工具,Phase 3 Unity 侧沿用。 |
| `Cloth/ApexCloth.cs`、`Softbody/ApexSoftbody.cs` | 改造 | 骨架,重写为调用 native 核心的 Unity 组件。 |
| `Usage/ApexDrag.cs`、`Usage/ApexPin.cs` | 保留(复用) | 抓取/固定交互,Phase 1 直接复用。 |
| `Tools/**`(DataValidity/Extend/MathematicsTools) | 保留(参考) | 工具函数,按需保留。 |
| `Scenes/{ClothSim,RopeSim,SoftbodySim,CutTest}.unity` | **保留(复用)** | 现成测试床,Phase 1–3 的验证场景。 |
| `Scenes/Test/CollisionTest.unity` | 保留(复用) | 碰撞验证场景。 |
| `Assets/Plugins/Borodar/RainbowFolders/**` | 归档/删除(可选) | 第三方编辑器上色插件,与仿真无关;用户可决定是否保留。 |
| `Assets/Temp/**`、空 `StreamingAssets` | 删除(经确认) | 临时/空目录清理。 |

---

## 3. 接入目标结构

Unity 侧建议演进为:

```
AdaptorPhysX/Assets/
├─ Plugins/AdaptorPhysX/         # native 产物 (.dll) + C# 绑定 (NativeMethods, SafeHandle)
├─ Scripts/APEX/                 # 保留命名空间,逐步改造
│  ├─ Common/Solver/             # + NativeGPU 后端(桥接 native 核心)
│  ├─ Backends/Cpu/              # 现有 Burst/Jobs 收敛为 CPU 参考后端
│  ├─ Cloth|Rope|Softbody/       # 改造为 native 组件封装
│  ├─ Cutting/                   # ObjCut 升级版 + IntersectUtil(渲染网格精切)
│  └─ Interaction/               # ApexDrag / ApexPin
├─ Scenes/                       # 复用现有测试场景
└─ Legacy/                       # 归档的试验代码(不参与构建)
```

---

## 4. 接入步骤(供 Codex 执行,逐步、可回滚)

1. **建分支** `chore/legacy-audit`,先不删任何文件。
2. 新建 `Legacy/` 目录,把标"归档"的文件移入(保留 `.meta`,避免引用丢失)。
3. 把 CPU 求解相关(标"保留(参考)")收敛为清晰的 **CPU 参考后端**边界,去除对 `ObjCut` 等 Usage 的偶发耦合。
4. `EApexSolverBackend` 去 `[Obsolete]`,加 `NativeGPU`;新增桥接 native `apx_c_api` 的后端实现(Phase 0 完成 C ABI 后接)。
5. 将 `IntersectUtil` / `ObjCut` 归入 `Scripts/APEX/Cutting/`,`ObjCut` 标注为"待升级为任意轨迹切"。
6. 每步跑起 Unity、确认现有场景不报错;提交(Conventional Commits)。
7. 标"删除"的项:**列清单请用户逐项确认**后再删;第三方 RainbowFolders 由用户拍板。

---

## 5. 风险与注意

- **.meta 文件**:Unity 资产移动/删除必须连同 `.meta` 处理,否则引用与 GUID 丢失。Codex 操作 Unity 资产时一律带 `.meta`。
- **Unity 范型 Inspector Bug**(README 记录的 2022.3 约束显示问题):改造时留意,不要在此打转,以 native 后端为主路径。
- **不要就地大改**:先分支、先归档、后重构,保证任何一步都能回滚到可运行状态。
