# 社区调研精华（self-checker 视角）

> 全部来源通过安全与健康审查（提示注入/恶意指令/数据外泄/版权许可/活跃健康，2026-08-23），仅提炼精华，未整段照搬。

| 来源 | 链接 | 借鉴点 |
|------|------|--------|
| felipemelendez/llm-orchestrator | https://github.com/felipemelendez/llm-orchestrator | 静态审查先行 + 阻塞恢复：逻辑问题先于运行验证发现 |
| OrodruinLabs/nazgul | https://github.com/OrodruinLabs/nazgul | 上下文管理：只读必要文件、结论聚焦 |
| github/gh-aw PR #30387 | https://github.com/github/gh-aw/pull/30387 | 复审只聚焦上轮问题点，不整库重推 |
| anthropics/skills（官方） | https://github.com/anthropics/skills | Explain the why：每条判定给出推演证据 |

**核心提炼**：业界把「审查」分为静态与动态两环，但多数方案把逻辑正确性混在静态审查里一笔带过。本智能体把它独立成岗——因为逻辑错误是「运行验证测不出、但行为错误」的那一类，必须靠静态推演专门拦截。
