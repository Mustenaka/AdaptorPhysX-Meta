# AdaptorPhysX — 任务板 (TASKS)

> 跨 agent 的**唯一任务真相**。协议见 `WORKFLOW.md §4`。
> `status`: `todo → doing → review → done`(或 `blocked`)。任务号 `P{阶段}-{序号}`。
> Codex 认领置 `doing`+owner;交审置 `review`;Claude Code 通过置 `done`。

**当前阶段:** Phase 1(P1-0/P1-0a done;P1-1～P1-8 review;P0-L 人工验证待定) · **最后更新:** 2026-07-27

> P0-0〜P0-10 已 CC 审核 **APPROVE** 并 `done`;CC 于 2026-07-26 独立复跑四配置门禁(cpu/cuda × Debug/Release)全绿、min_c_host CPU/CUDA 实机通过。仅剩 `P0-L` 待人工 Unity 场景验证。

---

## Phase 0 — 基础框架 (`AdaptorPhysX_Native/`)

| ID | 标题 | status | owner | 依赖 | 验收要点 |
|---|---|---|---|---|---|
| P0-0 | 工程骨架:CMake + 目录结构 + 测试框架 + 最小 C 宿主 | done | codex | — | `min_c_host` 能链接空 core 跑通;CMake 生成 CUDA 与 CPU 两目标 |
| P0-1 | Compute 抽象接口 `backend.h`(Buffer/dispatch/reduce/sync) | done | codex | P0-0 | 接口 + CPU 后端桩;单测覆盖 alloc/upload/download |
| P0-2 | SoA 粒子池 + World 对象 + 生命周期 | done | codex | P0-0 | create/destroy world;加粒子;内存无泄漏(测试) |
| P0-3 | XPBD 距离约束(CPU 参考实现) | done | codex | P0-1,P0-2 | 与现有 `XDistanceConstraintJob` 数值一致(对照);单测。NOTE(needs-decision): 遗留 job 质量约定与标准 XPBD 不一致,native 采用标准 invMass 公式,详见 kickoff |
| P0-4 | XPBD 固定子步长积分器 + 图着色约束调度 | done | codex | P0-3 | 固定顺序求解;确定性回归通过 |
| P0-5 | 确定性归约原语(CPU + CUDA) | done | codex | P0-1 | 固定顺序归约;禁裸 atomicAdd;两后端语义一致测试 |
| P0-6 | CUDA 后端:距离约束 kernel | done | codex | P0-3,P0-5 | 与 CPU 对拍在容差内一致;十万粒子跑通 |
| P0-7 | GPU 空间哈希碰撞(粒子-粒子、粒子-代理) | done | codex | P0-6 | 球/胶囊/平面代理;稳定;对拍 |
| P0-8 | C ABI v0(`apx_c_api.h` + 实现) | done | codex | P0-2,P0-4 | `min_c_host` 驱动一个下落+约束场景;版本查询 |
| P0-9 | 确定性回归 + CPU/CUDA 对拍 + 性能基准 三套测试 | done | codex | P0-6,P0-8 | CI 本地脚本一键跑;十万粒子 60+FPS 数字入库 |
| P0-10 | Phase 0 审核收尾:性能基线方法学 + 确定性不变量注释 | done | codex | P0-9 | DL-5 绝对阈值为权威门禁;K≥5 采样取保守基线;补 `-0.0F` 规范化原因注释;四配置门禁不变 |
| P0-L | 遗留代码归档(`chore/legacy-audit`,先分支+归档不删) | blocked:needs-human-validation | codex | — | 归档前后编译一致;clean baseline 的 ClothSim/SoftbodySim/CollisionTest 各已有 1 个 missing script,需人类验证场景 |

**Phase 0 Exit Criteria(见 ROADMAP §4):** CPU/CUDA 对拍一致 · 确定性回归通过 · C ABI v0 可独立驱动 · 十万粒子 60+FPS · CC 审核无 P0/P1。

---

## Phase 1 — 布料切割(Unity 论证) — *预置,Phase 0 完成后细化*

| ID | 标题 | status | owner | 依赖 | 验收要点 |
|---|---|---|---|---|---|
| P1-0 | Unity native plugin 打包 + C# `NativeMethods`/SafeHandle 绑定 | done | codex | P0-8 | Windows x64 CPU/CUDA EditMode 6/6;回读兜底已实现;CC APPROVE(2026-07-26 逐项实机核对)。DL-9 已锁定(DLL+cudart 入库) |
| P1-0a | native→Unity 构建+复制脚本(DL-9)+ 标注 DLL 为生成物 | done | codex | P1-0 | 一键构建/复制通过;本次源/目标 hash 一致;九导出、唯一 NVIDIA 直接依赖与 Unity EditMode 6/6 证明功能等价;README 已标注生成物与 VC++ 前置 |
| P1-1 | 布料:距离+弯曲约束 + 各向异性(经/纬刚度、纤维撕裂阈值) | review | codex | P0-4 | 审核修正后四配置全绿；current 退化执行有限合法投影；K5 保守 median 5.0368ms/p95 6.7639ms，broken-ID query 0.7602ms；Unity 32/32；待 CC 审核 |
| P1-2 | 撕裂:约束超阈断裂 + 邻域应力传播 | review | codex | P1-1 | 复验后四配置全绿；ID 0/substep 1、共享端点 ID 1/substep 2，逐帧累计 IDs 与首次 broken substep 显式入 hash 且 CPU/CUDA exact；K5 median 4.7576ms/p95 6.4417ms；Unity 32/32；待 CC 审核 |
| P1-3 | 双网格映射(渲染网格蒙皮到仿真网格) | review | codex | P1-0 | 确定性最近三角形绑定、可序列化 binding、GPU position/area-weighted normal、Unity direct NativeArray 写回；ABI v0.4/19 exports；native K5 4.4312ms、Unity K5 7.0262ms/0B GC；待 CC 审核 |
| P1-4 | 断键切割(仿真网格)+ 切割查询 `apxCut` | review | codex | P0-7,P1-1 | `feat/P1-4-sim-cut`：DL-11 显式 maximum + 最低 inactive slot；ABI v0.5 / 21 exports；四配置、K5 perf、Unity 36/36 全绿，待 Claude Code 审核 |
| P1-5 | 渲染网格任意轨迹精切(升级 `ObjCut` + `IntersectUtil`) | review | codex | P1-3,P1-4 | `feat/P1-5-render-cut`：两网格同 query 提交、normal 重建、退化/面积/孤立点/legacy 全绿；100k triangles K5 保守 median 61.2039ms、GC.Alloc 3641 blocks；Unity 42/42；待 CC 审核 |
| P1-6 | 剪刀/刀刃轨迹输入 + 抓取(复用 Drag/Pin) | review | codex | P1-4 | `feat/P1-6-interaction`：ray→apxCut、native kinematic pin/drag/release、fixed-tick 记录回放；ABI v0.6 / 22 exports；四配置、K5 perf、Unity 46/46 全绿，待 Claude Code 审核 |
| P1-7 | 自碰撞:裂口两侧分开/卷曲/碰撞 | review | codex | P0-7,P1-2 | `feat/P1-7-self-collision`：active cloth-neighbor canonical 排除与 tear/cut 后同子步恢复；CPU/CUDA 四类门禁、100,250-particle K5（3.0749/4.3931ms）及 Unity 48/48 全绿；待 CC 审核 |
| P1-8 | Unity demo 场景 + 确定性回放 + 性能 | review | codex | P1-5,P1-7 | `PhaseOneDemo.unity` + fixed-tick replay/scene PlayMode 门；100,250 particles step+100k readback K5 保守 median 8.2999ms、p95 9.5147ms；Unity 30/30；待 CC 审核 |

**Phase 1 Exit Criteria:** 实时任意轨迹剪开+撕裂扩展 · 各向异性可见 · 切割渲染正确 · 确定性回放 · CC 审核通过。

---

## Phase 2 / 3 / 4 — 占位(进入前由 Cowork 细化)

- **Phase 2**(体素柔体切割+二次破坏+粘性):点阵/四面体约束、断键整体/半切、内聚+摩擦。
- **Phase 3**(绳索打结/缠绕):Cosserat/XPBD rod、稳健自接触+摩擦锁结、CCD。
- **Phase 4**(多引擎+零拷贝+AMD):UE/Godot 接入、显存互操作、Vulkan/HIP 后端。

> 细化时机:上一阶段 Exit Criteria 全绿后,Cowork 把对应占位展开为带验收要点的任务行。
