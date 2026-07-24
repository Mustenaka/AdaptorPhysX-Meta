# AdaptorPhysX — 项目文档

多智能体协作开发一个引擎无关、GPU 原生、统一 XPBD 的可变形体仿真库
(可裁剪/撕裂布料 · 可二次破坏体素柔体 · 可打结缠绕绳索),接入 Unity/UE/Godot。

## 从这里开始
1. **`ROADMAP.md`** — 先读:愿景、锁定决策(D1–D10)、分阶段里程碑与验收标准。
2. **`ARCHITECTURE.md`** — 核心库模块/目录/C ABI/确定性规范/GPU 抽象/双网格切割/编码规范。
3. **`LEGACY_AUDIT.md`** — 现有 `AdaptorPhysX/`(APEX CPU 探索)如何保留/改造/删除并接入。
4. **`WORKFLOW.md`** — 三方(Cowork 编排 / Codex 实现 / Claude Code 审核)协作循环与质量门禁。
5. **`TASKS.md`** — 活的任务板(Phase 0 已拆解)。

## 智能体提示词
- `prompts/CODEX_IMPLEMENTER.md` — 设为 Codex(实现者)系统提示。
- `prompts/CLAUDE_CODE_REVIEWER.md` — 设为 Claude Code(审核者)系统提示。

> 权威顺序:ROADMAP 为最高;代码与文档冲突时,停下对齐,不各自为政。
