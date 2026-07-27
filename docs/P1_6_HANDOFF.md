# P1-6 交接：fixed-tick 刀刃输入与稳定抓取

## Task

- 状态：`review`（交 Claude Code 统一审核，不置 `done`）
- superproject / native / Unity 分支：`feat/P1-6-blade-input-grab`
- native commit：
  - `707ea34` `test: 复验刀刃输入 native 门禁 [P1-6]`
- Unity commit：
  - `430a963` `feat: 实现固定步刀刃输入与抓取命令 [P1-6]`

## What

- `BladeTrajectoryBuffer` 只接受显式 fixed tick、finite position/normal/radius；
  stable segment ID 与 bounded FIFO 决定提交顺序。
- 小于 minimum distance 的 sample 不移动 accepted anchor，因此 render-frame
  partition 不改变生成轨迹；capacity failure 不修改 anchor/ID/tick。
- 每个 segment 直接保存一个 `ApxCutQuery`，`ApxBladeInteractor` 按 FIFO
  先交 native `Cut`，再把同一 query 交 `ObjCut.ApplyPreciseWorldCut`。
- `GrabCommandBuffer` 保存 stable particle ID 的 Begin/Move/End；session 内 target
  固定、tick 单调、sequence ID 连续。
- Unity adapter 在 `FixedUpdate` 采样 blade transform；input frontend 只调用
  `SetCutHeld` / `SetGrabHeld`，可接 mouse、XR 或确定性 replay。
- grab 应用复用现有 `ApexDrag` / `ApexPin` 的 particleIndex、transform position
  与 drag/pin position 字段；未删除或移动遗留脚本。

## Files

- 新增：`Assets/Plugins/AdaptorPhysX/Runtime/BladeInteractionBuffers.cs` 与 `.meta`
- 新增：`Assets/Scripts/APEX/Usage/ApxBladeInteractor.cs` 与 `.meta`
- 扩展：`Assets/Scripts/APEX/Usage/ObjCut.cs`
- tests：`Assets/Plugins/AdaptorPhysX/Tests/EditMode/NativeWorldEditModeTests.cs`

## Tests

### native 四配置（native 源码相对 P1-5 无变更）

| 配置 | unit | determinism | crosscheck | perf | 结果 |
|---|---:|---:|---:|---:|---|
| CPU Debug | 85/85 | 7/7 | n/a | n/a | pass |
| CPU Release | 84/84 | 7/7 | n/a | n/a | pass |
| CUDA Debug | 103/103 | 14/14 | 15/15 | 2 pass + 2 Release-only skip | gate pass |
| CUDA Release | 102/102 | 14/14 | 15/15 | 4/4 | pass |

- P0 legacy bit-compatible：指定 P0 tests、C ABI determinism/crosscheck fixtures
  与 ABI/export/sync files 相对 `phase/P1-integration` 的
  `git diff --exit-code` 均为 0。

### input/grab 四类

- unit：minimum distance、短采样 anchor、capacity strong guarantee、tick 回退、
  stroke 生命周期、grab capacity 与 End 后状态全绿。
- determinism：同一 60 fixed ticks 的 cut segments 与 grab Begin/Move/End 双跑，
  IDs/ticks/query fields/positions/phase 完整 bit hash 一致。
- crosscheck：解析 fixture 精确得到 segment ID `0`、tick `12`、anchor `x=0`、
  end `x=1`、raw side normal `x=2`、radius `0.125`；grab sequence `0/1/2`、
  tick `20/21/22`、particle ID `7` 与 phase exact。
- perf：每个进程对固定 100,000 samples 做 5 窗并取 median；K5 process medians：
  - `31.0642 ms`
  - `24.7390 ms`
  - `26.3122 ms`
  - `26.2217 ms`
  - `26.8199 ms`
- 保守结果：最大 median `31.0642 ms`，满足 median ≤ `250 ms`。

### Unity

- Unity 2022.3.54f1 的五个独立 batchmode 窗口均为：
  `23/23 passed, 0 failed, 0 skipped, 0 inconclusive, 0 compile errors`。
- 正式 XML：`AdaptorPhysX_Native/out/P1-6-unity/results.xml`
- 其余 K5 XML：同目录 `results-k1.xml` 至 `results-k4.xml`

## ABI

- 无 ABI 变更；保持 v0.3、15-symbol 精确集合与全部既有 POD layout。
- 未重建或提交 plugin DLL；P1-4 baseline/SHA-256 保持不变。

## Acceptance

- [x] 刀刃 input 在 fixed tick 采样，稳定 FIFO 生成同一 native/render query。
- [x] short sample、capacity 与 tick 边界契约明确且 strong guarantee。
- [x] grab 复用 Drag/Pin stable particle ID 与位置语义，生命周期可回放。
- [x] 60-tick determinism、解析 crosscheck 与 100k sample K5 性能门全绿。
- [x] native 四配置、P0 legacy 零差异与 Unity 23/23 全绿。
- [x] 新 `.cs` 与 `.meta` 同步提交；无文件删除、移动或 GUID 改动。
- [x] 未修改 ABI、DL-4/DL-5、D1–D10 或 DL-1–DL-13；P0-L 原状态不变。

## Open questions

- 无阻塞项。P1-8 replay 可直接序列化 fixed tick + cut/grab command fields；
  P1-7 自碰撞不依赖 input adapter。

## Decision Log

- 新增 `DL-14`：锁定 fixed-tick sampling、accepted-anchor distance threshold、
  bounded stable FIFO、同 query 双 consumer 与 grab Begin/Move/End lifecycle。
- 未修改任何既有 DL。
