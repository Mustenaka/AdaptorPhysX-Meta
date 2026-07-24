# AdaptorPhysX — 架构与规范 (ARCHITECTURE)

> 本文件定义 `AdaptorPhysX_Native` 的模块划分、目录结构、C ABI、确定性规范、GPU 抽象、
> 双网格切割、引擎耦合、性能预算与编码规范。**Codex 依此实现,CC 依此审核。**
> 与 `ROADMAP.md` 的锁定决策(D1–D10)保持一致;冲突以 ROADMAP 为准。

---

## 1. 设计原则

1. **引擎无关**:核心不 include 任何引擎头文件。引擎相关代码只存在于各自的绑定层。
2. **确定性优先于微优化**:任何优化不得破坏 D8 的确定性契约(见 §4)。
3. **后端可替换**:核心算法不直接调用 CUDA API,一律经 Compute 抽象层(见 §5)。
4. **数据导向 (SoA)**:热路径用 Structure-of-Arrays,利于 GPU 合并访存与 CPU/GPU 一致布局。
5. **ABI 稳定**:C 边界只用 POD 与不透明句柄,版本化(见 §9)。
6. **可测**:每个求解模块都有 CPU 参考实现 + 确定性回归 + 性能基准。

---

## 2. 分层

| 层 | 语言 | 职责 | 依赖 |
|---|---|---|---|
| 引擎绑定层 | C#/C++/GDExtension | 渲染、输入、场景刚体代理、显存互操作 | C ABI |
| **C ABI** | C | 稳定边界:世界生命周期、物体/约束、碰撞代理、step、缓冲映射 | 核心 |
| 核心仿真 | C++17/20 | 统一 XPBD、碰撞/自接触、切割/断键、双网格映射、耦合 | Compute 抽象 |
| Compute 抽象 | C++ | 内存/kernel 调度接口 | 后端 |
| 后端 | CUDA(首发)/ CPU 参考 / Vulkan·HIP(后续) | 实际计算 | — |

---

## 3. 目录结构 (`AdaptorPhysX_Native/`)

```
AdaptorPhysX_Native/
├─ CMakeLists.txt
├─ cmake/                     # toolchain、FindCUDA 等
├─ include/adaptorphysx/
│  └─ apx_c_api.h             # 唯一对外 C ABI 头(版本化)
├─ src/
│  ├─ core/
│  │  ├─ world.{h,cpp}        # World:粒子池、约束图、参数、生命周期
│  │  ├─ particles.h          # SoA 粒子数据
│  │  ├─ constraints/         # distance / bend / volume / tet / rod / attach
│  │  ├─ solver.{h,cpp}       # XPBD 固定子步长循环、图着色调度
│  │  ├─ collision/           # 空间哈希、粒子-粒子、粒子-代理、CCD
│  │  ├─ cutting/             # 断键、切割查询、双网格映射
│  │  └─ coupling/            # 引擎刚体代理、冲量回传
│  ├─ compute/
│  │  ├─ backend.h            # 抽象接口(Buffer, Kernel, dispatch, reduce)
│  │  ├─ cpu/                 # CPU 参考后端(确定性权威)
│  │  └─ cuda/                # CUDA 后端(.cu kernels)
│  ├─ abi/
│  │  └─ apx_c_api.cpp        # C ABI 实现(句柄 ↔ 核心对象)
│  └─ util/                   # 确定性归约、日志、断言、哈希
├─ tests/
│  ├─ unit/                   # 各约束/碰撞单测
│  ├─ determinism/            # 同输入→同哈希 回归
│  ├─ crosscheck/             # CPU vs CUDA 对拍
│  └─ perf/                   # 性能基准(十万粒子)
├─ hosts/
│  └─ min_c_host/             # 不依赖引擎的最小 C 驱动程序
└─ docs/ -> ../docs           # 指向仓库根 docs(说明用)
```

> Unity 侧的 native plugin 二进制产物与 C# 绑定放在 `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/`(见 LEGACY_AUDIT)。

---

## 4. 确定性规范 (Determinism Spec) — D8

**契约范围:核心仿真在"同一二进制 + 同一后端 + 同一输入序列"下,逐帧 bit 级可复现。**
引擎耦合(§7)为尽力项,不纳入 bit 级契约。

硬性规则(Codex 必守,CC 必查):
1. **固定子步长**:`dt` 固定,帧内子步数由时间累加器整除决定;禁止用可变 `dt` 直接积分。
2. **固定迭代次数**:约束求解迭代数为常量参数,不依赖收敛判据的浮动。
3. **固定约束顺序**:约束按**图着色**分组,组内与组间顺序确定且稳定(与线程调度无关)。
4. **确定性归约**:凡是影响状态的并行累加,使用**固定顺序的分段/树形归约**或 per-particle 无竞争写入;**禁止裸 `atomicAdd` 浮点累加到状态量**。
5. **无未定顺序竞争**:粒子状态写入按所有者划分(每粒子唯一写者),避免 read-modify-write 竞争。
6. **浮点纪律**:统一 `float`(FP32);禁止 `--use_fast_math` 影响这些 kernel;避免依赖平台相关的超越函数结果进入状态(必要时用受控近似)。
7. **无时间/随机源泄漏**:不得把 wall-clock、未种子随机数、未初始化内存带入仿真状态;随机需显式种子且确定。
8. **确定性容器**:遍历顺序确定(不用无序哈希遍历来产生状态)。

验证:
- `tests/determinism/`:连续两次运行结果哈希一致。
- `tests/crosscheck/`:CPU 与 CUDA 后端在数值容差内一致(容差记录在测试里)。
- 每个新求解模块必须附带上述两类测试,否则 CC 拒绝合入。

---

## 5. GPU 后端抽象 (Compute Abstraction) — D4

**目标:算法只写一次,后端可换(CUDA 首发,Vulkan/HIP 后续支持 AMD)。**

`compute/backend.h` 提供最小接口(示意):
- `Buffer`:设备内存句柄(alloc/free/upload/download/map-for-interop)。
- `dispatch(kernelId, gridDim, args)`:提交 kernel。
- `reduce(...)`:**确定性**归约原语(后端各自实现但语义一致)。
- `sync()` / `stream` 语义。

规则:
- 核心 `src/core/**` **不得** `#include <cuda_runtime.h>` 或直接调用后端 API,一律经 `compute/backend.h`。
- CUDA kernel 放 `compute/cuda/*.cu`;CPU 参考放 `compute/cpu/`。
- 建议 kernel 逻辑以**可移植写法**组织(便于未来 Slang/HIP 复用);是否引入 Slang 由后续任务评估,不在 Phase 0 强制。
- 显存互操作(与引擎渲染器共享 buffer)通过 backend 的 `map-for-interop` 暴露:CUDA external memory ↔ DX/GL/VK。

---

## 6. 双网格混合切割 (Hybrid Cutting) — D5

两张网格 + 一层映射:

- **仿真网格 (coarse)**:参与 XPBD;切割 = **断键**(移除跨切缝的约束),必要时在切缝处**分裂粒子**(一分为二,继承状态)以让两侧独立运动。全 GPU、稳定。
- **渲染网格 (fine)**:高精度,做**任意轨迹精切**(沿刀刃/剪刀轨迹在三角形内部生成新顶点/边),负责视觉。切割时**动态更新索引缓冲**、重建法线与 UV 接缝。
- **映射**:渲染顶点绑定到仿真网格(重心坐标/蒙皮),每帧由仿真网格驱动渲染网格形变;切割在两张网格上一致地发生。

复用现有资产(见 LEGACY_AUDIT):
- `IntersectUtil`(三角形/平面/射线相交)→ 切割查询几何基础。
- `ObjCut`(平面切割 → 上下两半 verts/tris/uv/normal)→ 渲染网格切割的起点,需从"平面切"升级为"任意轨迹切"。

切割保真取舍:任意轨迹的精确性放在**渲染网格**;仿真网格用断键近似,细分足够时物理表现可接受。

---

## 7. 引擎耦合 (Coupling) — D6

**双向互推,尽力项(不进入确定性 bit 级闭环)。**

- 引擎 → 核心:每帧把引擎碰撞体/角色作为 **kinematic 代理**(球/胶囊/凸包/SDF)喂入,提供上一帧与当前变换以估计速度。
- 核心 → 引擎:核心子步多次,累计对代理的**反作用冲量**,在**帧边界**一次性回传给引擎刚体(施加冲量/力),避免子步级力回传的时序耦合与抖动。
- 稳定性:回传冲量做上限钳制与松弛;代理穿透用位置投影 + 摩擦。
- 说明:由于引擎自带物理跨机不一致,一旦回传闭环,整体跨机一致性只能到"尽力"。核心自身仿真仍满足 §4。

---

## 8. 性能预算 (Budget) — D7

目标:**十万级活动粒子 @ 60+FPS**(单主机高端 N 卡)。

- 每帧预算 ≈ 16.6ms;仿真目标占用 ≤ 8ms,留出渲染/互操作/引擎。
- 子步 + 迭代数在满足稳定的前提下取最小;空间哈希重建每子步一次或增量。
- 优先减少 CPU↔GPU 往返:Phase 1 允许回读兜底,但记为技术债,Phase 4 转零拷贝。
- 每阶段 `tests/perf/` 给出十万粒子基准数字;CC 在审核中比对回归(不得无理由劣化 >10%)。

---

## 9. C ABI 契约 (`apx_c_api.h`) — D1

原则:
- 只用 POD 结构体、基础类型、**不透明句柄**(`typedef struct ApxWorld* ApxWorldHandle;`)。
- 无 C++ 类型跨界、无异常跨界;错误用返回码 `ApxResult`。
- **版本化**:`APX_ABI_VERSION` 宏 + `apxGetAbiVersion()`;破坏性变更升主版本。
- 稳定性:Phase 0 定 v0(可迭代);进入 Phase 1 后对已发布符号保持后向兼容,变更需在 ROADMAP 留痕。

草案(示意,最终以头文件为准):
```c
ApxResult      apxGetAbiVersion(int* major, int* minor);
ApxWorldHandle apxCreateWorld(const ApxWorldDesc* desc);
void           apxDestroyWorld(ApxWorldHandle w);
ApxResult      apxAddParticles(ApxWorldHandle w, const ApxParticleDesc* p, int count, int* outFirstId);
ApxResult      apxAddConstraints(ApxWorldHandle w, ApxConstraintType t, const void* data, int count);
ApxResult      apxSetColliderProxies(ApxWorldHandle w, const ApxColliderProxy* c, int count);
ApxResult      apxStep(ApxWorldHandle w, float frameDt);          // 内部固定子步长
ApxResult      apxMapParticleBuffer(ApxWorldHandle w, ApxBufferView* out); // 供渲染/互操作
ApxResult      apxCut(ApxWorldHandle w, const ApxCutQuery* q);    // 断键 + 切割查询
ApxResult      apxReadbackImpulses(ApxWorldHandle w, ApxImpulse* out, int cap, int* n); // 回传引擎
```

---

## 10. 编码规范 (Coding Standards) — 全体遵守

**C++(核心):**
- 标准:C++17(可选 20);编译器:MSVC(Windows 首要)+ Clang。
- 命名:类型 `PascalCase`,函数/变量 `camelCase`,常量 `kCamelCase`,宏 `APX_UPPER`,文件 `snake_case`。
- 内存:RAII;设备内存经 backend 句柄;禁止裸 new/delete 于热路径;CUDA 资源用 RAII 包装,杜绝泄漏。
- 头文件:核心不泄漏后端头;`apx_c_api.h` 纯 C 可编译。
- 错误:C ABI 用返回码;核心内部可用异常但**不得跨越 C 边界**。
- 格式:`clang-format`(仓库根提供 `.clang-format`);静态检查 `clang-tidy`。
- 注释:公共 API 与不变量(尤其确定性相关)必须注释"为什么",而非"做什么"。

**C#(Unity 绑定):**
- `DllImport` 集中在一个 `NativeMethods` 静态类;句柄用 `SafeHandle` 包装。
- 缓冲优先 `GraphicsBuffer`/`NativeArray`;避免每帧 GC 分配。
- 命名遵循 Unity/C# 约定(`PascalCase` 公有,`_camelCase` 私有字段)。
- 保留并逐步改造现有 `APEX` 命名空间(见 LEGACY_AUDIT),不平行造第二套。

**测试:**
- 框架:C++ 用 GoogleTest 或 doctest(择一,写进 CMake)。
- 每个求解/碰撞/切割模块:单测 + 确定性回归 + (若有 GPU 版)CPU 对拍。
- 性能基准进 `tests/perf/`,输出可比对数字。

**提交:**
- Conventional Commits(`feat:`/`fix:`/`test:`/`refactor:`/`docs:`/`perf:`)。
- 小步提交,一次提交聚焦一件事,附带对应测试。
- 提交信息引用 `TASKS.md` 的任务号(如 `feat(solver): XPBD distance constraint [P0-3]`)。
