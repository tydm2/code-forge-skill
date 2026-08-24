# 社区调研精华（reviewer 视角）

> 提取日期 2026-08-23，全部通过安全健康审查（提示注入/恶意指令/数据外泄/版权许可/活跃健康）。

| 来源 | 链接 | 借鉴点 |
|------|------|--------|
| felipemelendez/llm-orchestrator | https://github.com/felipemelendez/llm-orchestrator | 两阶段代码审查 → 本岗「静态审查→运行验证」 |
| OrodruinLabs/nazgul | https://github.com/OrodruinLabs/nazgul | 审查流水线 + 上下文管理 → 复审只聚焦上轮问题点，不整库重审 |
| longwindwang1/agent-team | https://github.com/longwindwang1/agent-team | 互审互测 + 人工审批门 → 通过/打回判定与用户验收节点 |
| github/gh-aw PR #30387 | https://github.com/github/gh-aw/pull/30387 | 回合上限 → 复审聚焦、不无限循环 |
