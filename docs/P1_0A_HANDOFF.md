# P1-0a native→Unity 构建+复制脚本交审摘要

Task: P1-0a native→Unity 构建+复制脚本(DL-9)+ 标注 DLL 为生成物

What:
- 将已由 CC APPROVE 的 native `chore/P0-10-review-followup` 收敛进
  `phase/P0-integration`,并由该基线建立 `chore/P1-0a-plugin-sync`。
- 将已由 CC APPROVE 的 Unity `feat/P1-0-unity-plugin` 收敛进 `main`,
  并由该基线建立 `chore/P1-0a-plugin-readme`。
- 新增一键同步脚本:载入 VS2022 MSVC 14.44,使用 Ninja + CUDA 12.6
  `sm_89` 配置 Release,仅构建 `apx_c_api`,再复制
  `adaptorphysx.dll` 与 `cudart64_12.dll` 到 Unity 插件目录。
- 脚本在写入前验证 DL-7 恰好九个导出符号、唯一 NVIDIA 直接依赖为
  `cudart64_12.dll`;按 hash 跳过相同目标,复制后验证本次源/目标 hash
  一致,并在成功/失败路径都验证既有两个 `.meta` 的 SHA-256 不变。
- README 将 DLL 标注为 DL-9 锁定的入库生成物,记录一键命令、固定工具链、
  VC++ Redistributable 前置与功能等价判据;移除已裁决的待决 NOTE。
- 明确 MSVC PE 重建不保证跨构建逐位一致,禁止拿新构建与历史入库 DLL 做
  hash 等价判断。功能等价由当前源/目标复制 hash、导出/依赖契约和 Unity
  EditMode 测试共同证明。
- 未新增 GPU→CPU→GPU 回读路径;P1-0 已有 Phase 4 zero-copy 技术债保持不变。

Files:
- `AdaptorPhysX_Native/tools/sync_unity_plugin.ps1`
- `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/README.md`
- `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/x86_64/adaptorphysx.dll`
- `docs/TASKS.md`
- `docs/P1_0A_HANDOFF.md`

Tests:
- PowerShell syntax=PASS(AST parser,0 errors)。
- sync idempotency=PASS(最终脚本连续运行两次,两次均报告两个 DLL
  `Unchanged`,退出码 0)。
- copy integrity=PASS:
  `adaptorphysx.dll` 本次源/目标 SHA-256 均为
  `AEC2787A523932C959F6386D1C49E0186D3F9C53BB947D2E94ED68654DAFF7A4`;
  `cudart64_12.dll` 本次源/目标 SHA-256 均为
  `3DF50CF48718712F17B8C77AD72C45A1F43FF94781E302A4BE7F1D7A9B66C746`。
- Unity metadata=PASS:
  `adaptorphysx.dll.meta`
  `8080F4430B79882499791E31D2794371F1ACEB9F66B3D2FE07A8428986D74C6B`;
  `cudart64_12.dll.meta`
  `5A9BEF309CC071EE35323B6F5AB1C4F6EB24A910DFDE1809C734BF69BAD7EB54`;
  同步前后不变,`git status` 无 `.meta` 改动。
- export/dependency=PASS:恰好 DL-7 九导出;唯一 NVIDIA 直接依赖
  `cudart64_12.dll`。
- native CPU Debug:unit=64/64 · determinism=3/3。
- native CPU Release:unit=63/63 · determinism=3/3。
- native CUDA Debug:unit=79/79 · determinism=6/6 · crosscheck=11/11 ·
  perf=2 smoke PASS,Release-only benchmark 按既有配置 skip。
- native CUDA Release:unit=78/78 · determinism=6/6 · crosscheck=11/11 ·
  perf=3/3(含 DL-5 绝对性能阈值)。
- Unity 2022.3.54f1 EditMode=6/6 PASS · 0 failed · 0 skipped ·
  0 inconclusive · 0 compile/crash errors。结果:
  `AdaptorPhysX_Native/out/p1-0a-unity/editmode-results.xml`;日志:
  `AdaptorPhysX_Native/out/p1-0a-unity/Editor.log`。

ABI: none。未修改头文件、POD、版本或导出集合;仍为 DL-7 九符号。

Acceptance:
- PASS — 可从 superproject 根一键构建 CUDA Release `apx_c_api` 并同步
  两个 DLL 到 Unity `Assets/Plugins/AdaptorPhysX/x86_64/`。
- PASS — 脚本幂等、失败非零退出,只写目标 `.dll`,并强制 `.meta` 不变。
- PASS — 功能等价判据全绿:本次源/目标 hash 一致、导出/依赖契约精确、
  脚本产出 DLL 的 Unity EditMode 6/6。
- PASS — README 已标注生成物、一键命令、VC++ 前置、DL-9 已锁定及 PE
  非位可复现判据。
- PASS — native 四配置与 Unity batchmode 门禁全绿。

Open questions: none。
