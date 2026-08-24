# 社区调研精华（coder 视角）

> 提取日期 2026-08-23，全部通过安全健康审查（提示注入/恶意指令/数据外泄/版权许可/活跃健康）。

| 来源 | 链接 | 借鉴点 |
|------|------|--------|
| valorisa/Claude-Skills | https://github.com/valorisa/Claude-Skills | rescue-tokens：90% 冗长削减、9 优化模式 → 简洁编码/无废话注释；TDD RED-GREEN-REFACTOR → 轻量 TDD |
| github/gh-aw PR #30387 | https://github.com/github/gh-aw/pull/30387 | 截断/并发/回合上限 → 增量交付、并行子任务、不无限返工 |
| longwindwang1/agent-team | https://github.com/longwindwang1/agent-team | 并行 worktree 编码、互审互测 → 独立模块并行实现 |
| anthropics/skills（官方） | https://github.com/anthropics/skills | 技能写作 Explain the why → 注释只写为什么 |
