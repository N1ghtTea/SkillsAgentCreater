# NotebookLM 总结的 10 类智能体

本文件是主分类参考。生成目标 skill 时优先按这里的 10 类智能体判断，而不是机械按 21 个章节展开。

来源：NotebookLM 笔记本 `Agentic Design Patterns: Prompt Chaining and Context Engineering` 的聚合问答。

## 总览

| # | 中文名称 | 英文名称 | 章节 | 核心职责 | 可迁移结构 |
| --- | --- | --- | --- | --- | --- |
| 1 | 路由器/协调器智能体 | Router / Coordinator Agent | 第 2、7、16 章 | 评估查询意图，将任务分发给下游模型、工具或子智能体。 | `意图分类 LLM -> 分支函数 -> 下游工具/节点` |
| 2 | 生产者/生成智能体 | Producer / Generator Agent | 第 4、16 章 | 根据任务简报生成初稿、代码、计划或中间产物。 | `任务简报 -> 生产者生成内容 -> 存入 State` |
| 3 | 评审者/批评智能体 | Reviewer / Critic Agent | 第 4、16 章 | 按标准审查生产者输出，返回结构化反馈，不直接承担生成职责。 | `生产者生成 -> 评审者反馈 -> 带反馈修订` |
| 4 | 异常回退智能体 | Fallback Handler Agent | 第 12 章 | 主流程失败时接管，执行降级、重试或备用工具策略。 | `主 Agent 记录 success_flag -> 回退 Agent 判断并触发备用工具` |
| 5 | 策略执行/安全智能体 | Policy Enforcer Agent | 第 18 章 | 前置过滤恶意输入、越狱、违规请求和不安全工具调用。 | `用户输入 -> 低成本安全 LLM -> Pydantic 校验 -> 拦截/放行` |
| 6 | 裁判/评估智能体 | LLM-as-a-Judge Agent | 第 19 章 | 按明确 rubric 对其他智能体输出进行评分、解释和改进建议。 | `rubric + 测试样本 -> 裁判 Agent -> JSON 评分与建议` |
| 7 | 平行研究员智能体 | Parallel Researcher Agent | 第 3、6 章 | 并发处理多个独立子任务，收集信息并写入共享上下文。 | `并发多个 Agent -> 各自结果写入 Context -> 等待同步` |
| 8 | 综合智能体 | Merger Agent | 第 3、6 章 | 读取并行结果或前置节点输出，合成为结构化最终产物。 | `读取聚合 Context -> 综合 LLM 整理 -> 最终报告` |
| 9 | 脚手架/程序员智能体 | Scaffolding / Programmer Agent | 附录 G、第 9 章 | 读取代码上下文，编写或修改代码，并运行测试验证。 | `读取代码上下文 -> 修改代码 -> 沙箱执行测试` |
| 10 | 高级承包商智能体 | Contractor Agent | 第 19 章 | 在高风险任务中基于明确合约执行、拆分、验证和交付。 | `明确合约 -> 协商/拆分子任务 -> 生成产物 -> 执行验证 -> 提交` |

## 1. Router / Coordinator Agent

职责边界：

- 对用户请求做意图识别、复杂度判断、风险判断。
- 将任务派发给最合适的下游 agent、工具、模型或路径。
- 不负责实际业务处理，负责调度和路由。

实现方式：

- 使用固定标签 schema 输出路由结果，例如 `booker`、`info`、`unclear`、`simple`、`reasoning`。
- 使用 `RunnableBranch`、if/else map、ADK `sub_agents` 或等价分支机制执行下游节点。
- 低置信度进入澄清或 `unknown` 路径。

代码参考应收集：

- LangChain `coordinator_router_chain` / `RunnableBranch` 示例。
- ADK coordinator 定义 `sub_agents` 并自动委派给 `Booker` / `Info` 的示例。

## 2. Producer / Generator Agent

职责边界：

- 根据任务说明生成初稿、计划、代码或内容。
- 只负责产出，不负责最终质量判定。

实现方式：

- 输入任务简报、约束、上下文。
- 输出初稿并写入状态键，例如 `draft_text`。
- 后续由 Reviewer / Critic 读取并审查。

代码参考应收集：

- ADK `SequentialAgent` 中 generator 写入 `draft_text` 的示例。
- 生产者与评审者串联的最小代码。

## 3. Reviewer / Critic Agent

职责边界：

- 审查 Producer 输出。
- 按 rubric 或事实标准输出结构化反馈。
- 不直接生成初稿，避免角色混淆。

实现方式：

- 读取 `draft_text` 或生产者输出。
- 输出 JSON，例如 `{ "status": "ACCURATE|INACCURATE", "reasoning": "...", "fixes": [...] }`。
- 若未通过，将反馈传回 Producer 进行下一轮修订。

代码参考应收集：

- LangChain `run_reflection_loop` 示例。
- ADK `SequentialAgent` 串联 generator/reviewer 示例。

## 4. Fallback Handler Agent

职责边界：

- 监听主流程或主工具是否失败。
- 根据失败类型执行恢复、降级或备用路径。

实现方式：

- 主 Agent 调用高精度工具并记录 `success_flag`、错误类型、原始输入。
- 回退 Agent 检查状态，失败时调用粗粒度但高可用的备用工具。
- 输出恢复结果和残余风险。

代码参考应收集：

- 第 12 章位置检索：`primary_handler` 调用 `get_precise_location_info`，失败后 `fallback_handler` 调用 `get_general_area_info`。

## 5. Policy Enforcer Agent

职责边界：

- 系统前置安全层。
- 检测恶意输入、越狱、敏感内容、越权工具参数。
- 决定拦截、放行、脱敏或要求人工审批。

实现方式：

- 使用低成本快速模型做前置判断。
- 强制输出 Pydantic schema，例如 `PolicyEvaluation`。
- 本地验证函数进行强校验，失败或违规直接阻断主业务链路。

代码参考应收集：

- CrewAI `policy_enforcer_agent`。
- `SAFETY_GUARDRAIL_PROMPT`。
- `PolicyEvaluation` Pydantic 模型。
- `validate_policy_evaluation` 校验函数。
- `evaluate_input_task` 使用 guardrail 和 `output_pydantic` 的示例。

## 6. LLM-as-a-Judge Agent

职责边界：

- 用明确 rubric 对输出进行评价。
- 产出分数、理由和改进建议。
- 适合主观质量评价，也适合轨迹评分。

实现方式：

- 输入：测试样本、候选输出、评分标准。
- 输出：结构化评分 JSON。
- 用于回归门、质量监控、模型/提示变更对比。

代码参考应收集：

- `LLMJudgeForLegalSurvey` 类。
- 5 个维度、1-5 分评分 rubric。
- 输出总体分数、逐项反馈、改进建议的 JSON 示例。

## 7. Parallel Researcher Agent

职责边界：

- 将大研究任务拆成多个独立子主题。
- 多个研究员并发检索、分析并写入共享 state。

实现方式：

- fan-out：多个研究员并发调用搜索/检索工具。
- 每个研究员只负责一个子主题。
- 输出摘要写入统一 context 字典或 session state。

代码参考应收集：

- ADK `ParallelWebResearchAgent`。
- 三个研究子领域并发调用 Google 搜索工具。
- 各研究员把摘要写入 `session.state` 的示例。

## 8. Merger Agent

职责边界：

- fan-in 节点。
- 读取多个上游结果并合成为最终报告或结构化产物。
- 不添加外部幻觉信息。

实现方式：

- 输入为共享 state 中的多个摘要。
- 严格限制只使用传入上下文。
- 输出带标题和结构的综合报告。

代码参考应收集：

- `MergerAgent` 读取并发研究结果并生成最终报告的示例。
- 防幻觉提示词：只能使用 state 中内容。

## 9. Scaffolding / Programmer Agent

职责边界：

- 读取任务上下文和代码库。
- 编写/修改代码。
- 运行测试并根据结果修复。

实现方式：

- 使用代码解释器或沙箱执行测试。
- 使用 AST、diff、符号定位等工具操作代码。
- 在 Docker 或隔离环境中运行，避免破坏宿主系统。

代码参考应收集：

- 附录 G coding agents 的脚手架、测试、文档、优化 agent 示例。
- SICA：读取历史版本和 benchmark，修改自身代码并沙箱测试。
- task-context 目录组织方式。

## 10. Contractor Agent

职责边界：

- 用于高风险、强约束任务。
- 不接受模糊任务，必须先明确合约。
- 可协商条件、拆分子合约，并只交付通过验证的产物。

实现方式：

- 输入硬性验收条件。
- 若条件不清晰，先澄清或协商。
- 生成产物后运行内部测试/验证。
- 只提交全部通过的版本。

代码参考应收集：

- 第 19 章 contractor / contract-driven agent 描述。
- 合约条件作为单元测试或验收测试的示例。

## 生成目标 Skill 时的使用方法

1. 先判断用户需要上面哪一类 agent。
2. 读取对应小节。
3. 若代码原文尚未收集，查看 [code-snippet-inbox.md](code-snippet-inbox.md) 是否已有粘贴内容。
4. 生成目标 skill 时，把“职责边界、实现方式、代码参考结构、评估清单”写进目标 skill 的 reference。

