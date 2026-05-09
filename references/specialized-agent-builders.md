# 专门 Agent 生成参考

这些章节不应只写成“设计原则”，更适合生成独立 agent/skill。

## goal-monitor

来源：第 11 章目标设定与监控。

生成目标：目标监控 agent / 进度检查 skill。

必备组件：

- 目标 schema：目标、成功指标、截止时间、约束。
- 监控循环：检查当前状态、对比目标、发现偏差、建议调整。
- 升级规则：目标冲突、指标不可测、进度严重偏离时交给人。

代码参考：读取 [code-patterns.md#planning](code-patterns.md#planning) 和 [code-patterns.md#evaluation-monitoring](code-patterns.md#evaluation-monitoring)。

## recovery-agent

来源：第 12 章异常处理和恢复。

生成目标：异常恢复 agent / fallback skill。

必备组件：

- 错误分类：timeout、rate limit、auth、schema mismatch、unsafe action、unknown。
- 恢复策略：重试、降级、切换工具、回滚、人工升级。
- 状态保存：失败前后的输入、工具、错误和恢复结果。

代码参考：读取 [code-patterns.md#tool-use](code-patterns.md#tool-use)。

## human-in-the-loop

来源：第 13 章人机协同。

生成目标：审批 agent / 高风险动作 gatekeeper。

必备组件：

- 风险分类：低风险可自动执行；中高风险暂停。
- 审批请求：说明动作、证据、风险、备选方案。
- 恢复路径：用户拒绝、超时、要求修改时如何继续。

适合场景：删除、支付、发送消息、改权限、外部发布、提交高风险变更。

## multi-agent

来源：第 7 章多智能体协作。

生成目标：多角色协作 skill / 协调器 agent。

必备组件：

- 角色定义：每个 agent 的职责、输入、输出。
- 协调器：分派任务、收集合并、处理冲突。
- 交接格式：每个 agent 必须返回证据、结论、剩余风险。

避免：只有一个 agent + 工具就能完成的任务。

## learning-adaptation

来源：第 9 章学习与适应。

生成目标：反馈学习 skill / 偏好适应 agent。

必备组件：

- 反馈输入：显式评价、修订请求、成功/失败信号。
- 学习边界：哪些可以写入记忆，哪些只用于当前任务。
- 回归保护：更新偏好后必须保留旧任务测试。

## mcp

来源：第 10 章 MCP。

生成目标：MCP 工具边界 skill / connector 设计参考。

必备组件：

- resources：可读上下文。
- tools：可执行动作。
- prompts：可复用任务模板。
- auth：认证和权限边界。
- errors：标准化错误响应。

## a2a

来源：第 15 章智能体间通信。

生成目标：A2A 协议 skill / 跨 agent 协调器。

必备组件：

- 消息 schema：sender、receiver、intent、payload、evidence、status。
- 协议状态：pending、accepted、blocked、done。
- 冲突处理：重复请求、超时、不同 agent 结论冲突。

## resource-optimizer

来源：第 16 章资源感知优化。

生成目标：资源优化 agent。

必备组件：

- 输入：任务复杂度、风险、质量要求、预算、延迟目标。
- 决策：选择模型、工具、并发度、是否检索、是否反思。
- 输出：执行计划和理由。
- 监控：实际 token、耗时、失败率、质量评分。

代码参考：读取 [code-patterns.md#resource-aware-optimization](code-patterns.md#resource-aware-optimization)。

## guardrail-agent

来源：第 18 章 Guardrails / Safety。

生成目标：安全围栏 agent / policy validator。

必备组件：

- 输入检查：恶意请求、提示注入、敏感信息、越权意图。
- 工具前检查：参数是否合法、权限是否足够、动作是否可逆。
- 输出检查：是否泄露、是否违反策略、是否需要拒绝或脱敏。
- 审批：高风险但可执行动作进入 HITL。

代码参考：读取 [code-patterns.md#guardrails](code-patterns.md#guardrails)。

## evaluation-monitor

来源：第 19 章评估和监控。

生成目标：评估 agent / 运行监测 skill。

必备组件：

- eval cases：正常、模糊、工具失败、注入、高风险、长任务。
- trace checks：路由、工具顺序、重试、引用、拒绝、最终答案。
- 运行指标：成功率、延迟、成本、人工介入率、失败类型。
- 回归门：模型/提示/工具改动后必须重跑。

代码参考：读取 [code-patterns.md#evaluation-monitoring](code-patterns.md#evaluation-monitoring)。

## prioritizer

来源：第 20 章优先级排序。

生成目标：优先级排序 agent / 任务调度 skill。

必备组件：

- 输入：任务、截止时间、影响、成本、依赖、风险。
- 评分：可解释权重，而不是只返回排序。
- 输出：排序列表、理由、被阻塞项、建议下一步。
- 调整：用户可以改变权重或约束后重新排序。

代码参考：读取 [code-patterns.md#prioritization](code-patterns.md#prioritization)。

## exploration-agent

来源：第 21 章探索和发现。

生成目标：探索发现 agent / 研究线索 skill。

必备组件：

- 假设生成：根据目标列出可能方向。
- 探索循环：搜索、记录证据、发现缺口、提出下一轮问题。
- 停止条件：预算、边际收益、证据饱和、人工选择。

## gui-world-agent

来源：附录 B。

生成目标：浏览器/GUI 操作 agent。

必备组件：

- 可见状态读取。
- 动作前确认目标元素。
- 风险动作审批。
- 操作后验证页面状态。

## cli-agent

来源：附录 E。

生成目标：CLI agent / 命令行工作流 skill。

必备组件：

- 命令计划。
- 安全规则。
- 输出解析。
- 失败恢复。
- 不使用破坏性批量删除。

## coding-agent

来源：附录 G。

生成目标：编码 agent skill。

必备组件：

- 读代码前不假设。
- 小范围修改。
- 测试优先或至少可验证。
- code review / self-review。
- 记录文件路径和验证结果。

