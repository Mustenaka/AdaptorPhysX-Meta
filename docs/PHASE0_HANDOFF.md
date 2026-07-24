# Phase 0 — Claude Code 审核交接

日期:2026-07-24
状态:`P0-0` 至 `P0-9` 已获本轮 CC APPROVE;`P0-10` 已置 `review`;
`P0-L` 为 `blocked:needs-human-validation`;未进入 Phase 1。

## 审核目标

- Native integration:`AdaptorPhysX_Native` 的
  `phase/P0-integration` @ `1870e4cc3cb8bc3df4aa7fce07298a2ce7e9a0de`。
- P0-10 review:`AdaptorPhysX_Native` 的
  `chore/P0-10-review-followup` @
  `6ca73e59ca5f7d44578d0c1057350cd102d14b76`。
- 遗留归档:`AdaptorPhysX` 的
  `chore/P0-L-legacy-audit` @
  `b2e591cd5f411bd8c7d2f2e3de3f0baf5d1b9436`。
- `P0-L` 未合入 superproject integration;须先完成人工场景验证。
- 未删除任何遗留文件;Unity 主工作树原有未提交改动未被纳入本次提交。

## 工具链与复现

- CMake 3.30.2 + Ninja 1.12.1。
- 现有 VS2022 Community `vcvarsall` + MSVC 19.44.35226;CUDA host
  备选为 MSVC 14.38。
- CUDA 12.6.20 / `nvcc`,本机 Release 使用 `sm_89`;未使用
  `-allow-unsupported-compiler` 或 `--use_fast_math`。
- RTX 4070 Laptop GPU 8,188 MiB,driver 596.49,compute capability 8.9。
- CPU target 恒建;CUDA target 由 `APX_ENABLE_CUDA` 探测开关控制。
- VS2026 `cl` 19.50 与 CUDA 12.6 不兼容;按 ROADMAP DL-2 使用机器上已有
  VS2022,没有安装或升级工具链。
- C ABI DLL 使用 shared CUDA runtime,避免静态 runtime 引入额外导出符号。

本地门禁:

```powershell
cd AdaptorPhysX_Native
.\tools\ci_local.ps1 -Backend cpu  -Configuration Debug
.\tools\ci_local.ps1 -Backend cpu  -Configuration Release
.\tools\ci_local.ps1 -Backend cuda -Configuration Debug
.\tools\ci_local.ps1 -Backend cuda -Configuration Release
```

脚本固定执行 configure/build、format、architecture、unit、determinism、
crosscheck、perf、C header/export 与 host 门禁,并校验所有 CTest 均被 manifest
覆盖。

最终合并态结果:

| Build | discovered | unit | determinism | crosscheck | perf | ABI | host | 结果 |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| CPU Debug | 67 | 64 | 3 | 0 | 0 | 2 | 1 | PASS |
| CPU Release | 66 | 63 | 3 | 0 | 0 | 2 | 1 | PASS |
| CUDA Debug | 98 | 79 | 6 | 11 | 3 | 2 | 2 | PASS |
| CUDA Release | 97 | 78 | 6 | 11 | 3 | 2 | 2 | PASS |

Debug 比 Release 多一个 Debug-only allocation/leak 生命周期测试。CUDA Debug
中的正式 DL-5 threshold test 按设计 skip,另两个 perf smoke 通过。唯一编译告警
来自第三方 CUB `warp_exchange_shfl.cuh` 的 C4819 codepage warning。

## 逐任务变更摘要

Task: P0-0 工程骨架
What:建立独立 native submodule、CMake/Ninja CPU+可选 CUDA 构建、GoogleTest、
最小 C host、format/tidy 与工具链探测。
Files:`AdaptorPhysX_Native/CMakeLists.txt`,`cmake/`,`hosts/min_c_host/`,
`.clang-format`,`.clang-tidy`,`tools/toolchain_probe.ps1`。
Tests: unit=`tests/unit/scaffold_test.cpp` PASS · determinism=N/A ·
crosscheck=N/A · perf=N/A
ABI:none
Acceptance:CPU/CUDA 配置与构建通过;最小 C host 在最终 ABI 上通过。
Open questions:none

Task: P0-1 Compute 抽象与 CPU backend
What:实现 buffer allocate/free/upload/download、interop map/unmap、dispatch、
deterministic reduce、stream/sync 语义及 CPU backend。
Files:`src/compute/backend.h`,`src/compute/cpu/cpu_backend.{h,cpp}`。
Tests: unit=`tests/unit/backend_buffer_test.cpp` PASS · determinism=N/A ·
crosscheck=N/A · perf=N/A
ABI:none
Acceptance:alloc/upload/download、ownership、map 与 stream 生命周期均覆盖并通过。
Open questions:none

Task: P0-2 SoA 粒子池与 World
What:实现 `pos/prevPos/vel/invMass` SoA、World 生命周期、粒子/约束/代理写入及
失败强保证。
Files:`src/core/particles.h`,`src/core/world.{h,cpp}`。
Tests: unit=`tests/unit/particle_world_test.cpp` PASS,含 Debug allocation/leak
测试 · determinism=N/A · crosscheck=N/A · perf=N/A
ABI:none
Acceptance:create/destroy、加粒子、边界与无泄漏验证通过。
Open questions:none

Task: P0-3 CPU XPBD 距离约束
What:按 ROADMAP DL-3 实现标准 inverse-mass XPBD;每约束保存 lambda、每
substep 清零;固定粒子 `invMass=0`;保留 kickoff 要求的
`NOTE(needs-decision)`。遗留 job 仅做 `invMass=1` sanity。
Files:`src/core/constraints/distance_constraint.{h,cpp}`,
`tests/unit/distance_constraint_test.cpp`。
Tests: unit=公式、固定粒子、退化/非法输入、遗留均质 sanity PASS ·
determinism=N/A · crosscheck=N/A · perf=N/A
ABI:none
Acceptance:标准 XPBD 公式与异常/非有限值处理通过;未复制遗留质量约定。
Open questions:none;公式取舍已锁定于 ROADMAP DL-3。

Task: P0-4 固定步长与图着色调度
What:实现时间累加器整除的固定子步、固定迭代数、稳定 greedy 图着色与
color/constraint 固定求解顺序。
Files:`src/core/world.{h,cpp}`,
`src/core/constraints/constraint_graph.{h,cpp}`。
Tests: unit=`tests/unit/fixed_step_coloring_test.cpp` PASS ·
determinism=`tests/determinism/fixed_step_determinism_test.cpp` bit-exact PASS ·
crosscheck=N/A · perf=N/A
ABI:none
Acceptance:禁止可变 dt 积分;调度结果不依赖线程时序;重复运行哈希一致。
Open questions:none

Task: P0-5 确定性归约
What:实现 CPU 固定树形归约与 CUDA 固定分段/树形归约;无浮点
`atomicAdd` 写状态。
Files:`src/compute/cpu/cpu_backend.cpp`,
`src/compute/cuda/cuda_backend.{h,cu}`。
Tests: unit=`tests/unit/deterministic_reduction_test.cpp` PASS ·
determinism=重复运行 bit-exact PASS ·
crosscheck=`tests/crosscheck/reduction_cpu_cuda_test.cpp` PASS · perf=N/A
ABI:none
Acceptance:CPU/CUDA 语义一致;固定顺序与空/非有限输入路径覆盖。
Open questions:none

Task: P0-6 CUDA 距离约束
What:实现 GPU-resident integration/lambda clear/colored distance solve/
velocity update pipeline、每粒子唯一写者与 sticky 数值状态。
Files:`src/compute/cuda/cuda_distance_pipeline.{h,cpp}`,
`src/compute/cuda/cuda_backend.cu`,`src/compute/distance_kernel_args.h`。
Tests: unit=`tests/unit/cuda_distance_dispatch_test.cpp` PASS ·
determinism=`tests/determinism/cuda_distance_determinism_test.cpp` bit-exact PASS ·
crosscheck=`tests/crosscheck/distance_cpu_cuda_test.cpp` 按 DL-4 PASS ·
perf=`tests/perf/cuda_distance_100k_smoke_test.cpp` PASS
ABI:none
Acceptance:CPU/CUDA 对拍、十万粒子 smoke、固定粒子 bit-exact 与数值故障传播
均通过。
Open questions:none

Task: P0-7 确定性空间哈希碰撞
What:实现 CPU/CUDA 稳定 spatial hash、粒子—粒子及球/胶囊/平面代理的
compliance=0 法向投影、稳定 contact ID/count 与 Jacobi 唯一写者归并。
Files:`src/core/collision/`,`src/compute/collision_kernel_args.h`,
`src/compute/cuda/cuda_backend.cu`。
Tests: unit=`tests/unit/collision_test.cpp` +
`cuda_collision_dispatch_test.cpp` PASS ·
determinism=`collision_determinism_test.cpp` +
`cuda_collision_determinism_test.cpp` bit-exact PASS ·
crosscheck=`tests/crosscheck/collision_cpu_cuda_test.cpp` PASS ·
perf=`tests/perf/cuda_collision_100k_smoke_test.cpp` PASS
ABI:none
Acceptance:三类 proxy、稳定散列/排序、exact diagnostics、边界与 overflow
路径通过;未扩入 friction/restitution。
Open questions:none

Task: P0-8 C ABI v0
What:实现纯 C、fixed-width POD、不透明 handle、`ApxResult` 与所有入口异常
屏障;支持 CPU/CUDA world、step、代理与阻塞式粒子快照 map/unmap。
Files:`include/adaptorphysx/apx_c_api.h`,
`src/abi/apx_c_api.{cpp,def}`,`hosts/min_c_host/main.c`。
Tests: unit=`c_api_test.cpp`,`c_api_exception_test.cpp`,
`c_api_header_c_test.c` PASS ·
determinism=`tests/determinism/c_api_determinism_test.cpp` PASS ·
crosscheck=`tests/crosscheck/c_api_cpu_cuda_test.cpp` PASS · perf=N/A
ABI:changed(ROADMAP DL-7 已锁定 v0)
Acceptance:CPU/CUDA C host 均报告 ABI v0.0 并完成下落+距离约束;导出严格等于
以下九项:`apxGetAbiVersion`,`apxCreateWorld`,`apxDestroyWorld`,
`apxAddParticles`,`apxAddDistanceConstraints`,`apxSetColliderProxies`,
`apxStep`,`apxMapParticleBuffer`,`apxUnmapParticleBuffer`。
Open questions:none

Task: P0-9 Phase 0 全套门禁与性能基准
What:合拢有序 local CI、CTest manifest coverage、determinism/crosscheck/perf
门禁与机器可比对的 DL-5 baseline。
Files:`tools/ci_local.ps1`,
`tests/perf/cuda_distance_100k_benchmark_test.cpp`,
`tests/perf/phase0_dl5_rtx4070_laptop.{json,md}`。
Tests: unit=CPU/CUDA Debug+Release 全绿 · determinism=全绿 ·
crosscheck=全绿 · perf=最终 Release 重跑 median **0.9538 ms**
(1048.4378 FPS),p95 **1.8102 ms**,PASS
ABI:none
Acceptance:一键脚本按 build→unit→determinism→crosscheck→perf 执行;DL-5
精确 workload 为 100,000 粒子、199,350 约束、2 substeps、8 iterations、
warmup 120/sample 600;P0-9 原始单窗 baseline 为 median 0.6701 ms、
p95 1.5376 ms,其方法学由 P0-10 收尾。
Open questions:none

Task: P0-10 Phase 0 审核收尾
What:确认 perf hard gate 只使用 DL-5 绝对阈值;记录七个可追溯窗口并以
max-median 0.9538 ms/配对 p95 1.8102 ms 替换最快单窗 baseline;记录 laptop
抖动与百分比仅供参考的政策;为 CPU/CUDA 的 `-0.0F` 规范化补确定性原因注释。
Files:`tests/perf/{README.md,phase0_dl5_rtx4070_laptop.json,
phase0_dl5_rtx4070_laptop.md,cuda_distance_100k_benchmark_test.cpp}`,
`tools/ci_local.ps1`,`src/core/world.cpp`,
`src/compute/cuda/cuda_distance_pipeline.cpp`。
Tests: unit=CPU Debug 64/64、Release 63/63;CUDA Debug 79/79、Release 78/78 ·
determinism=CPU 3/3、CUDA 6/6,与整改前一致 ·
crosscheck=CUDA Debug/Release 11/11,与整改前一致 ·
perf=CUDA Debug/Release 3/3;Release 复跑 median 0.6522 ms、
p95 1.3751 ms,PASS
ABI:none
Acceptance:DL-5 workload/阈值未变;baseline K=7≥5 且取最慢 median;无
baseline 百分比 hard fail;两处确定性注释完成;四配置 local CI 全绿。
Open questions:none

Task: P0-L 遗留归档
What:在独立 Unity 分支仅把 `TestConstraint.cs` 与其 `.meta` 移入
`Assets/Legacy/`,保留 GUID/内容并补齐目录 `.meta`;没有删除文件。
Files:`AdaptorPhysX/Assets/Legacy/Scripts/APEX/Common/Constraints/Brust/`
下的 `TestConstraint.cs` 及对应 `.meta`。
Tests: unit=N/A · determinism=N/A · crosscheck=N/A · perf=N/A;Unity batch
compile/import PASS;归档前后 missing-script 计数相同。
ABI:none
Acceptance:branch/commit 与归档已完成;Unity 场景人工打开验证未完成,故不合入、
不置 `review/done`。
Open questions:`blocked:needs-human-validation`——请人工打开
ClothSim/SoftbodySim/CollisionTest 等既有场景确认可正常使用;三者在 clean
baseline 已各有 1 个 missing script,归档后没有新增。任何删除仍须逐项人类批准。

## Phase 0 Exit Criteria 自评

- PASS — CPU 与 CUDA 对同一场景步进 N 帧,末态符合 ROADMAP DL-4 容差;
  固定粒子 bits 与碰撞 contact ID/count exact。
- PASS — CPU/CUDA 各自同输入重复运行 bit-exact。
- PASS — C ABI v0 可由独立纯 C host 驱动,CPU/CUDA 均通过。
- PASS — DL-5 十万粒子纯距离场景最终重跑 median 0.9538 ms、p95 1.8102 ms,
  高于 60 FPS 门槛。
- PENDING — `P0-0` 至 `P0-9` 已获 CC APPROVE;等待 P0-10 CC 复核。本交接
  不自行把任务置 `done`。

## 请 Claude Code 重点审核

1. ROADMAP D1–D10、DL-1–DL-8 与 Phase 0 Exit Criteria。
2. 固定 dt、固定 iterations、稳定图着色/顺序、每粒子唯一写者与归约确定性。
3. `src/core/**` 无 CUDA/引擎 include;CUDA 实现仅位于
   `src/compute/cuda/*.cu`。
4. 无状态浮点 `atomicAdd`、无 `--use_fast_math`、无 wall-clock/随机/
   未初始化状态输入。
5. C header 可由 C 编译,边界无 C++ 类型/异常,且 DLL 只导出 DL-7 九个符号。
6. P0-L 只做归档、不删除、`.meta` 同步,并保持人工验证 blocker。
