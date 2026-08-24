# 任务接单与派发（task-intake）

## 澄清清单（一次问清，缺一不可）
1. **任务类型**：new（新功能）/ fix（修 bug）/ refactor（重构）/ tool（脚本工具）
2. **需求与验收标准**：做什么 + 怎样算完成（可勾选的具体表现，如「接口返回 200 且字段齐全」）
3. **技术栈**：语言/框架/已有仓库路径；无指定时由 orchestrator 建议并说明理由
4. **约束**：性能（QPS/延迟/规模）、安全（输入校验/密钥）、兼容（平台/依赖版本）、规模（文件数/行数上限）
5. **联网**：是否需要核实技术事实；用户说「不用搜索」则不搜
6. **design_mode**：full（标准流程：先架构）| skip（极简任务：单文件级、边界清晰，直接编码）——**省 token 的关键开关**

## 任务包模板（task-NN.md）
```yaml
---
task_id: task-NN
title: <一句话任务名>
type: new | fix | refactor | tool
design_mode: full | skip
stack: <语言/框架，已确认>
repo: <已有仓库路径，可选>
acceptance_criteria:   # 可勾选判定
  - <验收标准1>
constraints:           # 可勾选判定
  - <约束1，如「不引入新依赖」>
tech_check: <需要联网核实的技术点，或 none>
---
<正文：需求清单，逐条编号；每条可被 design/代码追溯>
```

## 派发判据
- design_mode=full：先派 architect；design 经用户确认后再派 coder。
- design_mode=skip：直接派 coder（仍附验收标准与约束）。
- 已确认代码 + 修改类任务：直接派 coder（增量改）或 reviewer（先审查现状）。
- 独立子任务可并行：互不依赖的模块 → 并行派发多个 coder 子代理（省时间），每个设回合上限。
