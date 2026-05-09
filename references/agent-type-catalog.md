# 章节到 Agent/Skill 类型目录

优先级说明：如果用户提到“Gemini 总结的几种智能体”或“NotebookLM 里到底有几个智能体”，先读 [notebooklm-agent-types.md](notebooklm-agent-types.md)。本文件作为章节级补充目录，用来定位更细的模式和来源章节。

用这个目录先判断用户需要哪一类 agent/skill，再读取对应 reference。`专门 agent` 表示该章节更适合沉淀成独立的 agent/skill，而不是只作为普通设计原则。

| 章节 | 模式 | 可生成的 agent/skill 类型 | 触发关键词 | 建议 reference | 专门 agent |
| --- | --- | --- | --- | --- | --- |
| 第 1 章 | Prompt Chaining 提示词链 | 分步处理 skill、抽取-转换-格式化 agent、结构化输出流水线 | 提示词链、分步、extract、normalize、JSON、格式化 | `code-patterns.md#prompt-chaining` | 否 |
| 第 2 章 | Routing 路由 | 意图分类 agent、工具路由 skill、专家分流器 | 分类、路由、意图识别、分配给不同工具 | `code-patterns.md#routing` | 否 |
| 第 3 章 | Parallelization 并行化 | fan-out/fan-in 协调 agent、并行搜索/并行评审 skill | 并行、多个来源、同时搜索、汇总 | `code-patterns.md#parallelization` | 否 |
| 第 4 章 | Reflection 反思 | 审查者 agent、自我修订 skill、producer-reviewer 流程 | 反思、审查、修订、质量提升、reviewer | `code-patterns.md#reflection` | 否 |
| 第 5 章 | Tool Use 工具使用 | 工具调用 agent、函数调用 skill、API 动作 agent | 工具调用、function calling、API、外部系统 | `code-patterns.md#tool-use` | 否 |
| 第 6 章 | Planning 规划 | planner-executor agent、状态图 skill、多步任务规划器 | 规划、执行计划、多步、自主拆解、LangGraph | `code-patterns.md#planning` | 否 |
| 第 7 章 | Multi-Agent Collaboration 多智能体协作 | 角色团队 agent、协调器 skill、专家协作系统 | 多智能体、专家团队、CrewAI、协作 | `specialized-agent-builders.md#multi-agent` | 视任务而定 |
| 第 8 章 | Memory Management 记忆管理 | 记忆型 agent、长期记忆 skill、会话状态管理器 | 记忆、长期记忆、用户偏好、state、历史 | `code-patterns.md#memory` | 否 |
| 第 9 章 | Learning and Adaptation 学习与适应 | 反馈学习 agent、偏好适应 skill、持续改进流程 | 学习、适应、反馈、偏好更新 | `specialized-agent-builders.md#learning-adaptation` | 视任务而定 |
| 第 10 章 | MCP | MCP 工具边界 skill、资源/工具服务 agent、connector 设计 | MCP、工具服务器、资源暴露、协议 | `specialized-agent-builders.md#mcp` | 否 |
| 第 11 章 | Goal Setting and Monitoring 目标设定与监控 | 目标监控 agent、进度检查 skill、目标偏差检测器 | 目标、监控、进度、SMART、偏差 | `specialized-agent-builders.md#goal-monitor` | 是 |
| 第 12 章 | Exception Handling and Recovery 异常恢复 | 恢复 agent、失败处理 skill、fallback 协调器 | 异常、恢复、失败、重试、fallback、崩溃 | `specialized-agent-builders.md#recovery-agent` | 是 |
| 第 13 章 | Human-in-the-Loop 人机协同 | 审批 agent、人工升级 skill、高风险动作 gatekeeper | 人工审批、HITL、升级、确认、高风险 | `specialized-agent-builders.md#human-in-the-loop` | 是 |
| 第 14 章 | RAG 知识检索 | 检索增强 agent、引用型问答 skill、知识库问答 | RAG、检索、引用、知识库、来源 | `code-patterns.md#rag` | 否 |
| 第 15 章 | A2A 智能体间通信 | A2A 协议 skill、跨 agent 消息协调器 | A2A、agent 通信、协议、消息传递 | `specialized-agent-builders.md#a2a` | 是 |
| 第 16 章 | Resource-Aware Optimization 资源感知优化 | 资源优化 agent、成本/延迟/质量调度 skill | 资源、成本、token、延迟、预算、优化 | `specialized-agent-builders.md#resource-optimizer` | 是 |
| 第 17 章 | Reasoning Techniques 推理技术 | 推理策略选择 skill、复杂问题 solver agent | 推理、CoT、ReAct、自我纠错、复杂问题 | `code-patterns.md#reasoning` | 否 |
| 第 18 章 | Guardrails / Safety 安全围栏 | 安全审查 agent、guardrail skill、策略验证器 | 安全、围栏、guardrails、注入、越权、policy | `specialized-agent-builders.md#guardrail-agent` | 是 |
| 第 19 章 | Evaluation and Monitoring 评估与监测 | 评估 agent、监控 skill、轨迹评分器 | 评估、监测、eval、LLM-as-judge、指标 | `specialized-agent-builders.md#evaluation-monitor` | 是 |
| 第 20 章 | Prioritization 优先级排序 | 优先级 agent、任务调度 skill、队列排序器 | 优先级、排序、调度、队列、triage | `specialized-agent-builders.md#prioritizer` | 是 |
| 第 21 章 | Exploration and Discovery 探索与发现 | 研究发现 agent、探索 skill、假设生成器 | 探索、发现、调研、未知空间、线索 | `specialized-agent-builders.md#exploration-agent` | 是 |
| 附录 A | Advanced Prompting 高级提示 | 提示工程参考 skill、prompt 模板库 | few-shot、角色、约束、提示技巧 | `code-patterns.md#advanced-prompting` | 否 |
| 附录 B | GUI 到真实世界交互 | 浏览器/GUI 操作 agent、真实世界交互 skill | GUI、浏览器、点击、现实环境、操作 | `specialized-agent-builders.md#gui-world-agent` | 视任务而定 |
| 附录 C | Agentic Frameworks | 框架选型 skill、LangGraph/CrewAI/ADK 对照 | 框架、LangGraph、CrewAI、ADK、选型 | `generation-workflow.md#framework-choice` | 否 |
| 附录 D | AgentSpace | AgentSpace 构建参考 skill | AgentSpace、Google agent、平台搭建 | `generation-workflow.md#framework-choice` | 否 |
| 附录 E | CLI Agents | CLI agent skill、命令行工作流 agent | CLI、终端、命令行 agent | `specialized-agent-builders.md#cli-agent` | 视任务而定 |
| 附录 F | Reasoning Engines | 推理引擎架构 skill、高级 reasoning agent | reasoning engine、轨迹、搜索、回溯 | `code-patterns.md#reasoning` | 否 |
| 附录 G | Coding Agents | 编码 agent skill、代码生成/修复/评审 agent | coding agent、写代码、修 bug、代码评审 | `specialized-agent-builders.md#coding-agent` | 是 |

## 选择规则

- 用户要“做一个专门处理 X 的智能体”：优先找 `专门 agent = 是` 的章节。
- 用户要“某种工作流模式”：优先找第 1-10 章基础模式。
- 用户要“安全、评估、优先级、资源、监控”：不要只给原则，生成独立 agent/skill。
- 用户要“代码参考”：读取 [code-patterns.md](code-patterns.md)，复制结构，不复制长代码。
