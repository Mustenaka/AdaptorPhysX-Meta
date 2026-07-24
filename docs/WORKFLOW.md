# AdaptorPhysX — 多智能体协作流程 (WORKFLOW)

> 三方协作的规则手册。目标:让 Cowork(编排)、Codex(实现)、Claude Code(审核)
> 围绕同一套文档持续推进,互不踩踏、质量可控、进度可见。

---

## 1. 角色与边界

| 角色 | 工具/模型 | 职责 | 不做什么 |
|---|---|---|---|
| **编排者** | Cowork (Opus 4.8) | 维护 ROADMAP/ARCHITECTURE/WORKFLOW/TASKS;拆解阶段为任务;仲裁分歧;更新计划 | 不持续写生产代码 |
| **实现者** | Codex (5.6) | 按文档与任务落地代码 + 测试;小步提交;自检后交审 | 不擅自扩大范围;不改锁定决策;不无确认删除 |
| **审核者** | Claude Code (Opus 4.8) | 持续代码审核 + 架构监督;守护确定性/ABI/性能;给结论与整改项 | 不替 Codex 大改实现;不私自改计划 |
| **人类** | 用户 | 拍板锁定决策、确认删除、验收阶段、解争议 | — |

**单一权威:** 所有决策以 `docs/` 下文件为准。代码与文档冲突 → 停下对齐,不各自为政。

---

## 2. 核心循环 (Implement → Review → Fix)

```
        ┌──────────────────────────────────────────────┐
        │ TASKS.md:选取下一个 status=todo 且无阻塞的任务 │
        └───────────────────────┬──────────────────────┘
                                 ▼
   Codex: 认领(status=doing, owner=codex)→ 实现 + 写测试
                                 │
                                 ▼
   Codex: 本地自检(编译/单测/确定性回归/对拍/性能)
          → 通过则 status=review,附变更摘要(见 §4)
                                 │
                                 ▼
   Claude Code: 按 §3 清单审核 → 结论 approve / changes-requested
        ├─ approve         → status=done,解锁后继任务
        └─ changes-requested→ status=doing,Codex 依整改项修正后重回 review
                                 │
                                 ▼
   阶段所有任务 done → Cowork 核对阶段验收标准 → 请用户验收 → 进入下一阶段
```

**升级路径:** 任一方发现"计划级/架构级"问题(与锁定决策冲突、需求歧义、决策代价超预期),
不得私自改计划,应在任务里标 `blocked:needs-human`,由 Cowork 汇总、用户裁决、Cowork 更新文档后继续。

---

## 3. 审核清单 (Definition of Done 门禁)

Claude Code 对每个 `review` 任务逐条核对;任一 P0/P1 未过则 changes-requested。

**功能与正确性**
- [ ] 满足该任务的验收标准与所属阶段 Exit Criteria 的相关条目。
- [ ] 有对应单元测试且通过。

**确定性(ARCHITECTURE §4)**
- [ ] 固定子步长、固定迭代数、固定约束顺序。
- [ ] 无裸 `atomicAdd` 浮点累加到状态量;归约确定。
- [ ] 确定性回归测试存在且通过(同输入→同哈希)。
- [ ] 若有 GPU 版:CPU 对拍在记录容差内通过。

**架构合规**
- [ ] 核心不 include 引擎/后端头;算法只经 Compute 抽象。
- [ ] C ABI 只用 POD/句柄,无异常/ C++ 类型跨界;ABI 变更已在 ROADMAP 留痕。
- [ ] 后端可替换边界未被打穿。

**性能(ARCHITECTURE §8)**
- [ ] 命中阶段性能预算;`tests/perf/` 无无理由回退(>10% 需说明)。

**内存/资源**
- [ ] CUDA/设备资源 RAII,无泄漏;热路径无多余分配。
- [ ] Unity 资产改动带 `.meta`。

**范围与卫生**
- [ ] 无范围蔓延;改动聚焦任务。
- [ ] Conventional Commits,提交引用任务号。
- [ ] 遗留代码处置遵循 LEGACY_AUDIT(未确认不删除)。

审核结论格式见 `docs/prompts/CLAUDE_CODE_REVIEWER.md`。

---

## 4. 任务板协议 (TASKS.md)

`docs/TASKS.md` 是跨 agent 的**唯一任务真相**。字段:
`ID | 阶段 | 标题 | status | owner | 依赖 | 验收要点`。

- `status`:`todo → doing → review → done`(或 `blocked`)。
- Codex 认领即置 `doing` 并写 `owner`;交审置 `review`;CC 通过置 `done`,打回置 `doing`。
- 任务号规则:`P{阶段}-{序号}`,如 `P0-3`。提交信息与 PR 引用该号。
- 依赖:被阻塞任务不得先行;完成后解锁后继。
- 新发现的工作 → 追加为新任务(不塞进现有任务偷偷扩范围)。

> 若后续接入真正的 issue tracker / git PR 流,TASKS.md 可退化为镜像索引;在此之前它就是主板。

---

## 5. 分支与提交

- 每任务一分支:`feat/P0-3-xpbd-distance`、`chore/legacy-audit` 等。
- 小步提交、可回滚;每次提交编译通过。
- Conventional Commits + 任务号:`feat(solver): XPBD distance constraint [P0-3]`。
- 合入前必过:编译 + 单测 + 确定性回归 +(涉 GPU)对拍 + CC approve。

---

## 6. 沟通载体

- **计划变更**:改 `docs/` 对应文件,并在 ROADMAP 相关处留痕(日期+原因)。
- **实现↔审核**:通过 TASKS.md 的 status + 变更摘要 + 整改项流转。
- **歧义/阻塞**:任务标 `blocked:needs-human`,附一句话问题;Cowork 汇总给用户。
- **禁止**:任一 agent 绕过文档私自改锁定决策、私自删代码、私自扩范围。

---

## 7. 启动顺序(首次)

1. 用户把 `docs/prompts/CODEX_IMPLEMENTER.md` 设为 Codex 系统提示;把 `docs/prompts/CLAUDE_CODE_REVIEWER.md` 设为 Claude Code 系统提示。
2. Codex 先做 `P0-0`(工程骨架)与 `chore/legacy-audit`(按 LEGACY_AUDIT,先分支+归档,不删)。
3. 按 TASKS.md 顺序推进 Phase 0;每任务走 §2 循环。
4. Phase 0 Exit Criteria 全绿 → 用户验收 → 进入 Phase 1(Unity 布料切割)。
