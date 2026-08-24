# 社区调研精华（orchestrator 视角）

> 提取日期 2026-08-23，全部通过安全健康审查（提示注入/恶意指令/数据外泄/版权许可/活跃健康）。

| 来源 | 链接 | 借鉴点 |
|------|------|--------|
| felipemelendez/llm-orchestrator | https://github.com/felipemelendez/llm-orchestrator | 结构化工作流 + 研究门禁（写 spec 前核实外部事实）+ 阻塞恢复 → 派发前先核实技术事实、子代理卡住时聚焦重派 |
| kelsi-andrewss/claude-multi-agent-pipeline | https://github.com/kelsi-andrewss/claude-multi-agent-pipeline | 阶段边界=代理边界（编码/审查/测试分离）→ 印证四智能体拓扑；并行 story 执行 |
| OrodruinLabs/nazgul | https://github.com/OrodruinLabs/nazgul | 上下文管理（省 token）+ 审查流水线；17 代理过多 → 反面教训：代理数量膨胀增加 token，精简为 4 |
| github/gh-aw PR #30387 | https://github.com/github/gh-aw/pull/30387 | 省 token 三技巧：截断、并发、回合上限 → 写入 shared/token-economy.md |
| longwindwang1/agent-team | https://github.com/longwindwang1/agent-team | 会话保持热保 prompt 缓存（= DSH send_message 续聊不重启）、人工审批门、互审互测 |
| anthropics/skills（官方） | https://github.com/anthropics/skills | Explain the why：章程/知识库给理由，不只有指令 → 各知识文件写作原则 |
