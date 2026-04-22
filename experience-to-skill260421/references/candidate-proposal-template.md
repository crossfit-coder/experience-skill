# Candidate Proposal Template

Use this template for proactive daily review, especially scheduled end-of-day runs such as 23:30 local time.

Do not create or update any skill before the user confirms.

Before using this template, deduplicate against same-day user skill requests, same-day skill file changes, and earlier proposals for the same workflow.

## Message Template

```markdown
今天的 agent skill 复盘：

我检测到 [N] 个可能值得沉淀的流程。它们还只是候选项，我不会自动写入 skill。

## 候选 1：[候选流程名]

**建议动作**：[create / update / skip]
**建议目标**：[新 skill 名称，或已有 skill 路径]
**触发证据**：[用户要求记住 / 棘手 bug / 非显而易见流程 / 跨天链路 / 重复请求 / 5+ 工具调用等]
**链路范围**：[今天 / YYYY-MM-DD 到 YYYY-MM-DD]
**为什么值得沉淀**：[1-2 句话说明复用价值]
**为什么认为它是同一条链路**：[跨天候选必填；单日候选可省略。说明目标、文件、工具、决策或验证步骤的连续性]
**触发场景**：[用户下次可能怎么说]
**可复用步骤**：
1. [步骤 1]
2. [步骤 2]
3. [步骤 3]
**保留检查项**：[验证、风险、边界条件]

## 候选 2：[候选流程名]

**建议动作**：[create / update / skip]
**建议目标**：[新 skill 名称，或已有 skill 路径]
**触发证据**：[用户要求记住 / 棘手 bug / 非显而易见流程 / 跨天链路 / 重复请求 / 5+ 工具调用等]
**链路范围**：[今天 / YYYY-MM-DD 到 YYYY-MM-DD]
**为什么值得沉淀**：[1-2 句话说明复用价值]
**为什么认为它是同一条链路**：[跨天候选必填；单日候选可省略。说明目标、文件、工具、决策或验证步骤的连续性]
**触发场景**：[用户下次可能怎么说]
**可复用步骤**：
1. [步骤 1]
2. [步骤 2]
3. [步骤 3]
**保留检查项**：[验证、风险、边界条件]

请选择：
- `create 1`：把候选 1 创建为新 skill
- `update 1`：把候选 1 合并进已有 skill
- `skip 1`：跳过候选 1
- `create all`：创建所有建议为 create 的候选
- `update all`：更新所有建议为 update 的候选
- `skip all`：跳过所有候选
- 或直接告诉我你想怎么改
```

## Rules

- Do not include candidates already created, updated, skipped, or proposed earlier the same day unless there is meaningful new material.
- If all candidates were already handled, send a compact status note instead of staying silent.
- For cross-day candidates, include the date range and linking evidence.
- Do not promote a cross-day workflow to a skill until it has enough continuity evidence; keep it in a watching status note instead.
- Keep each candidate short enough to scan in under 30 seconds.
- Prefer 1-3 candidates per daily review.
- If there are more than 3 candidates, include only the highest-value ones and mention how many were omitted.
- Always say that no files will be changed without confirmation.
- Treat "用户要求记住/以后这样" as a strong signal.
- Treat "5+ tool calls" as a weak signal only; do not propose a skill unless a reusable workflow exists.
- Prefer `update` when an existing skill clearly owns the lesson.
- Use `create` only when the workflow has its own trigger phrases and success criteria.
- Use `skip` for one-off tasks, vague lessons, or patterns with weak reuse value.
