# P1-0 Unity native plugin 交审摘要

Task: P1-0 Unity native plugin 打包 + C# `NativeMethods`/SafeHandle 绑定

What:
- 从已保存用户在制工作的 Unity 基线提交 `60d179f` 建立
  `feat/P1-0-unity-plugin`。
- 以 Ninja + MSVC 14.44、CUDA 12.6、`sm_89`、Release 构建并打包
  `adaptorphysx.dll`;同时放置其唯一直接 NVIDIA 依赖
  `cudart64_12.dll`。
- 在既有 `APEX` 命名空间下新增 `APEX.Native`:集中式九符号
  `NativeMethods`、C ABI v0 POD 镜像、`ApxWorldSafeHandle` 与
  `NativeWorld`。
- 提供显式 map/unmap 与可复用 managed readback buffer。mapped snapshot
  使用 generation 防止旧 view 在重新 map 后复活或误 unmap 新 view。
- Phase 1 当前仍为 blocking GPU-to-CPU readback fallback;未进入 P1-1+。

Files:
- `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/x86_64/`
  (`adaptorphysx.dll`,`cudart64_12.dll` 及 PluginImporter `.meta`)
- `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/Runtime/`
- `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/Tests/EditMode/`
- `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/README.md`
- `docs/ROADMAP.md`,`docs/TASKS.md`,`docs/P1_0_HANDOFF.md`

Tests:
- unit=Unity 2022.3.54f1 EditMode **6/6 PASS**,包括 ABI v0.0、全部
  `Marshal.SizeOf`/关键 offset、严格九个 Cdecl import、CPU/CUDA
  60-frame 场景、stale mapped snapshot 生命周期。
- determinism=native CUDA Release **6/6 PASS**,与整改前一致;本任务未修改
  native 数值代码。
- crosscheck=native CUDA Release **11/11 PASS**,与整改前一致;Unity CPU 与
  CUDA 场景均实际执行,CUDA 未 skip。
- perf=native CUDA Release **3/3 PASS**;本任务不改变 workload 或数值行为。
- native unit=CUDA Release **78/78 PASS**;CPU/CUDA min C host smoke PASS。
- Unity test results:
  `AdaptorPhysX_Native/out/p1-0-unity/editmode-results.xml`;log:
  `AdaptorPhysX_Native/out/p1-0-unity/Editor.log`。0 failed、0 skipped、
  0 compile errors。

ABI: none。仅绑定既有 C ABI v0;运行时验证 `apxGetAbiVersion()==0.0`,DLL
导出仍严格等于 DL-7 九符号。

Acceptance:
- PASS — `adaptorphysx.dll` 为 CUDA-enabled Windows x64 Release,
  SHA-256
  `4BAEAD2D32859FA315E569F36C93606B8F668D25711A5DF379AB1ECEDDED088E`。
- PASS — `cudart64_12.dll` 已由 `dumpbin /dependents` 确认并同目录打包,
  SHA-256
  `3DF50CF48718712F17B8C77AD72C45A1F43FF94781E302A4BE7F1D7A9B66C746`。
- PASS — PluginImporter 仅启用 Windows x64 Editor 与 Standalone Win64;
  所有新增 Unity 资产均有 `.meta`。
- PASS — C# 布局、九符号签名、SafeHandle、错误映射及高层生命周期与
  `apx_c_api.h` 一致。
- PASS — CPU 与 CUDA world 各自完成两粒子、距离约束、地面代理、
  60-frame step/map 回读;下落、约束长度与无穿地断言通过。
- PASS — native CUDA Release CI 与 Unity batchmode 门禁全绿。
- N/A — 可选 demo `MonoBehaviour` 未添加,避免扩展 P1-0 最小范围。

Open questions:
- `blocked:needs-human` — 候选 DL-9:是否确认把
  `adaptorphysx.dll` 直接提交到 Unity `Assets/`?当前默认实现为提交。
- `blocked:needs-human` — 候选 DL-9:是否确认把 CUDA 12.6 shared runtime
  `cudart64_12.dll` 同目录随附并提交,还是改用独立 redistributable/install
  pipeline?当前默认实现为同目录随附。CUDA EULA 分发条款及目标机
  VC++ Redistributable 前置已记录在插件 README。
- 两项确认后把 P1-0 从 `blocked:needs-human` 转为 `review`,交 Claude Code
  复核;不由 Codex 自行置 `done`。
