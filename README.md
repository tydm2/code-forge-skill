# code-forge —— 编码多智能体工作流

> 目标平台：**DSH**（本环境）。基于「编程模式」（coding preset）升级：**1 个大脑 + 4 个专精子智能体（架构/编码/自检/审查）** 组成的编码流水线。
> **硬性要求：节省 token · 高质 · 高效 · 意图精确** —— 省 token 落地见 `shared/token-economy.md` 十条铁律；意图识别见 orchestrator 章程「意图回读确认」。

## 与 workflow-builder（工作流技能）的关系与联合使用

> **本接线技能可与 [workflow-builder（工作流构建器技能）](https://github.com/tydm2/workflow-builder-skill) 联合使用。** workflow-builder 是「母机 / 建造器」：把任意领域需求固化成「1 个大脑 + N 个专精子智能体 + 一句话串联」的多智能体工作流；本技能是它产出的**编码领域接线成品**——把「编程模式」接到 1 个大脑 + 4 个专精（架构 / 编码 / 自检 / 审查）的编码流水线上。一句话：**workflow-builder 教你「怎么接线」，code-forge 是「接好线的一条编码流水线成品」。**

| | workflow-builder（工作流技能） | code-forge（本接线技能） |
|---|---|---|
| 角色 | 母机 / 建造器（方法论） | 成品 / 接线实例（编码领域） |
| 做什么 | 搭建 / 迭代**任意领域**的工作流 | 直接驱动**编码任务**的流水线 |
| 产出 | 一套工作流文件结构 + 接线协议（AGENT.md / 文件契约 / 触发词登记） | 1 大脑 + 4 专精的完整编码流水线（含各 AGENT.md 与知识库） |
| 联合使用 | ① **用 workflow-builder 迭代本工作流**：读根目录 `feedback-log.md` / `usage-log.md`，按运行期迭代协议改进 README 与各 `agents/*/AGENT.md`；② **搭建新领域工作流时把本仓库当参考蓝图**：拓扑拆分、专家形态抉择、文件契约、触发词登记、安全门禁的落地范例 | 直接跑编码任务；同时作为 workflow-builder 的教学示例 |

两者共同遵守同一套规范：专家形态证据抉择、文件契约单一事实源、触发词唯一登记、安全门禁与独立复查——本 README 的「四、文件契约」「二、触发词映射表」「八、安全门禁」均由 workflow-builder 的契约规范落地而来。

## 一、流水线图

```
用户一句话（「帮我实现…」/「开始开发」）
        │
        ▼
orchestrator（大脑·调度）──澄清需求（选项式提问）+ 意图回读确认 ──▶ outputs/tasks/task-NN.md ──▶ 用户确认
        │
        │ 派发自包含任务包（design_mode: full / skip）
        ▼
  architect（架构设计·小组）──研究门禁+技术方案──▶ outputs/designs/design-NN.md ──▶ 用户确认
        │
        ▼
  coder（编码实现·小组）──逐子任务实现──▶ outputs/src/<task_id>/（代码 + meta.md）
        │
        ▼
  self-checker（逻辑自检·单一专家）──静态推演判断逻辑正确性──▶ outputs/selfchecks/selfcheck-NN.md
        │
        ├── passed ──────────────────────────────────────▶ 进入审查
        └── rejected（P0/P1）──▶ coder 修订（send_message）──▶ 复检（只聚焦上轮 P0/P1）
                                                              │
                                                              ▼
  reviewer（审查测试·小组）──两阶段审查（含 VERIFY-BY-RUN 运行确认）──▶ outputs/reviews/review-NN.md
        │
        ├── passed ──▶ orchestrator 汇总交付用户 ──▶ 迭代（send_message 续聊）
        └── rejected（P0/P1）──▶ coder 修订（send_message）──▶ 复审（只聚焦上轮 P0/P1）
```

## 二、触发词映射表

| 智能体 | 一句话职责 | 触发词（自然语言，含同义变体） |
|--------|-----------|------------------------------|
| **orchestrator**（大脑） | 吃需求 → 吐已确认任务包 → 派发 → 汇总交付 | `开始开发` `开始编码` `新建项目` `帮我实现…` `做一个功能` `修复bug` `重构代码` `写个脚本` |
| **architect** | 吃 task → 吐技术方案与任务分解 | `设计方案` `架构设计` `技术方案` `出方案` `拆任务` |
| **coder** | 吃 design/task → 吐可运行代码 + meta.md | `编码实现` `落地代码` `实现方案` `写代码` |
| **self-checker** | 吃代码 → 静态推演判断逻辑是否正确 → 自检报告与判定 | `自检代码` `逻辑自检` `检查逻辑` `自检` `self-check` |
| **reviewer** | 吃代码+自检报告 → 吐两阶段审查报告与判定 | `审查代码` `代码审查` `测试` `验收` `review` |

**触发规则**：新任务（无对应 task 存档）一律先进 `orchestrator` 澄清；下游直达词（设计方案/编码实现/审查代码）只对「已确认上游产出」生效——缺上游时会被引导先跑对应环节。触发词互不冲突，也不与系统内置命令冲突。

## 三、目录结构

```
code-forge/
  README.md                      # 本文件：导航 + 流水线图 + 触发词映射 + 安全门禁
  shared/
    token-economy.md             # ★ 省 token 铁律（内置型，全流水线强制）
    tech-stack-quickref.md       # 刷新型技术栈速查（调用时先联网刷新）
  agents/
    orchestrator/                # 大脑（单一调度岗）
      AGENT.md
      knowledge/                 # task-intake / quality-redlines / community-refs
      references/                # feedback-log / usage-log
    architect/                   # 架构设计（专家小组制）
      AGENT.md
      knowledge/                 # architecture-methodology / design-template / community-refs
      references/
    coder/                       # 编码实现（专家小组制）
      AGENT.md
      knowledge/                 # coding-methodology / code-quality-checklist / community-refs
      references/
    self-checker/                # 逻辑自检（单一资深专家）
      AGENT.md
      knowledge/                 # logic-selfcheck-methodology / selfcheck-checklist / community-refs
      references/
    reviewer/                    # 审查测试（专家小组制）
      AGENT.md
      knowledge/                 # review-methodology / review-checklist / test-protocol / community-refs
      references/
  outputs/
    tasks/                       # 任务包 task-NN.md
    designs/                     # 技术方案 design-NN.md
    src/                         # 代码 <task_id>/（含 meta.md）
    selfchecks/                  # 逻辑自检报告 selfcheck-NN.md
    reviews/                     # 审查报告 review-NN.md
```

## 四、文件契约（上游产出 → 下游读取）

1. **大脑 → architect/coder**：`outputs/tasks/task-NN.md`，头部元信息固定：
   ```yaml
   ---
   task_id: task-NN
   title: <一句话任务名>
   type: new | fix | refactor | tool
   design_mode: full | skip
   stack: <语言/框架>
   repo: <仓库路径，可选>
   acceptance_criteria: [<可勾选验收标准>]
   constraints: [<约束>]
   tech_check: <需联网核实项或 none>
   ---
   ```
2. **architect → coder**：`outputs/designs/design-NN.md`（目标/约束/架构决策/模块划分/接口契约/任务分解/风险与降级/技术事实核实记录），模板见 `agents/architect/knowledge/design-template.md`。
3. **coder → self-checker**：`outputs/src/<task_id>/` 代码 + `meta.md`（改动文件清单、自检勾选、验证记录）。
3b. **self-checker → reviewer**：`outputs/selfchecks/selfcheck-NN.md`（意图符合度逐条判定 + P0/P1/P2 逻辑问题清单 + 推演证据 + 通过/打回判定 + 最小修改集 + VERIFY-BY-RUN 疑点）。
4. **reviewer → 交付**：`outputs/reviews/review-NN.md`（验收标准对照 + P0/P1/P2 问题清单 + 验证记录 + 通过/打回判定 + 最小修改集；含对 VERIFY-BY-RUN 疑点的运行确认）。
5. **迭代回路**：修改意见一律通过 DSH `send_message` 续聊同一子代理（保留上下文，不重启）；自检/审查打回后只聚焦上轮 P0/P1 点；修订写进对应产出文件的改动记录区。

## 五、设计说明与运行期复评

- **形态决策（用户抉择）**：architect/coder/reviewer 三个专精岗采用**专家小组制**（1 主角色 + 2~3 资深专家，质量优先）；大脑为**单一调度岗**（一人决策更快更省 token）；**self-checker 为单一资深专家**（静态逻辑推演是聚焦型工作，单专家更快更省 token，与 reviewer 小组互补）。形态依据：kelsi-andrewss 流水线（阶段边界=代理边界）、nazgul 审查流水线；小组制收益与 token 代价见 workflow-builder `pipeline-design`「专家形态选择」。
- **省 token 落地**：`shared/token-economy.md` 十条铁律全流水线强制；`design_mode: skip` 开关省掉非必要架构环节；派发提示词按需注入、截断聚焦；审查打回聚焦最小修改集；迭代一律续聊不重启。
- **运行期复评（成果质量 > token 消耗）**：每完成一轮交付，对比成果质量与 token 消耗，把复评结论**反馈用户**——小组制成果明显更优则保留；成果无实质提升但 token 明显增加，建议降级为单一专家（由用户确认后调整，改各 AGENT.md 身份设定即可）。

## 六、社区先例致谢（设计参考，安全健康审查通过）

| 来源 | 借鉴点 |
|------|--------|
| [felipemelendez/llm-orchestrator](https://github.com/felipemelendez/llm-orchestrator) | 结构化工作流 + 研究门禁 + 两阶段代码审查 + 阻塞恢复 |
| [kelsi-andrewss/claude-multi-agent-pipeline](https://github.com/kelsi-andrewss/claude-multi-agent-pipeline) | 阶段边界=代理边界（编码/审查/测试分离）、并行执行 |
| [OrodruinLabs/nazgul](https://github.com/OrodruinLabs/nazgul) | 上下文管理（省 token）+ 审查流水线；17 代理过多 → 反面教训：精简为 4 |
| [github/gh-aw PR #30387](https://github.com/github/gh-aw/pull/30387) | 省 token 三技巧：截断 / 并发 / 回合上限 |
| [valorisa/Claude-Skills](https://github.com/valorisa/Claude-Skills) | rescue-tokens 9 种优化模式、TDD（RED-GREEN-REFACTOR） |
| [longwindwang1/agent-team](https://github.com/longwindwang1/agent-team) | 会话复用保缓存（= send_message 续聊）、人工审批门、互审互测 |
| [anthropics/skills](https://github.com/anthropics/skills)（官方） | 章程/知识库「Explain the why」写作原则 |

以上来源均通过安全与健康审查（提示注入/恶意指令/数据外泄/版权许可/活跃健康，2026-08-23），仅提炼精华、适配改写后入库（各 `agents/*/knowledge/community-refs.md`），未整段照搬。

## 七、首跑指令

1. 新建任务：直接说「**开始开发**」或「**帮我实现 …**」+ 需求，orchestrator 澄清（含**意图回读确认**）后产出 `outputs/tasks/task-NN.md`，确认后进入下一环。
2. 方案设计：说「**设计方案**」→ architect 产出 `outputs/designs/design-NN.md`（极简单任务可在澄清时要求跳过架构环节）。
3. 编码实现：确认 design 后说「**编码实现**」→ coder 产出 `outputs/src/<task_id>/`。
4. 逻辑自检：说「**自检代码**」（orchestrator 在 coder 产出后自动派发）→ self-checker 静态推演判断逻辑是否正确，产出 `outputs/selfchecks/selfcheck-NN.md`；passed 进入审查，打回则 coder 修订后复检（聚焦 P0/P1）。
5. 审查验收：自检 passed 后说「**审查代码**」→ reviewer 两阶段审查（含对 VERIFY-BY-RUN 疑点的运行确认）；passed 即交付，打回则 coder 修订后复审（聚焦 P0/P1）。
6. 修改迭代：直接说改哪里，orchestrator 用 `send_message` 让对应子代理续聊修订，不重启。

## 八、安全门禁

**安全门禁通过（2026-08-23）**：全部 AGENT.md 与 knowledge/ 已通过提示注入 / 恶意指令 / 数据外泄 / 供应链投毒 / 平台安全五项审查，社区来源内容可追溯、审查结论随附（各 AGENT.md「社区来源」节 + README 第六节）。
