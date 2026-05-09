---
name: skillcreateagent
description: Use when creating Codex skills or agent configurations for specialized agentic patterns such as prompt chaining, routing, planning, memory, RAG, MCP, guardrails, resource-aware optimization, prioritization, evaluation/monitoring, A2A, CLI agents, coding agents, or multi-agent workflows.
---

# 智能体 Skill 生成器

## 概述

这个 skill 不是通用的“如何搭建 agent”说明，而是一个分类生成器：先判断用户要创建哪一类智能体/skill，再读取对应章节 reference，最后生成可落地的 Codex skill、agent 配置或实现蓝图。

来源是 NotebookLM 笔记本 `Agentic Design Patterns: Prompt Chaining and Context Engineering`，按第 1-21 章和附录 A-G 沉淀。

## 工作方式

1. 识别用户要创建的 agent/skill 类型。
2. 优先读取 [notebooklm-agent-types.md](references/notebooklm-agent-types.md)，按 NotebookLM 总结出的 10 类智能体定位职责和实现方式。
3. 必要时再读取 [agent-type-catalog.md](references/agent-type-catalog.md)，找到对应章节和补充 reference。
4. 只读取匹配类型的详细参考，不要一次加载全部 reference。
5. 从对应 reference 中抽取：
   - 触发场景
   - 生成流程
   - 必备组件
   - 代码结构参考
   - 校验清单
6. 按 [generation-workflow.md](references/generation-workflow.md) 输出目标 skill。

## 路由规则

如果用户需求中出现下面的意图，优先读取对应 reference：

| 用户想要 | 读取 |
| --- | --- |
| 按 Gemini/NotebookLM 总结的智能体类型生成 skill | [notebooklm-agent-types.md](references/notebooklm-agent-types.md) |
| 提示词链、分步处理、结构化输出 | [agent-type-catalog.md](references/agent-type-catalog.md) + [code-patterns.md](references/code-patterns.md) |
| 路由、分类、意图识别、分流到不同工具 | [agent-type-catalog.md](references/agent-type-catalog.md) + [code-patterns.md](references/code-patterns.md) |
| 规划、执行、反思、多步任务 | [agent-type-catalog.md](references/agent-type-catalog.md) + [code-patterns.md](references/code-patterns.md) |
| 专门 agent：资源感知优化、优先级排序、安全围栏、评估监控、目标监控、异常恢复 | [specialized-agent-builders.md](references/specialized-agent-builders.md) |
| RAG、记忆、MCP、A2A、多智能体协作 | [agent-type-catalog.md](references/agent-type-catalog.md) + [specialized-agent-builders.md](references/specialized-agent-builders.md) |
| 需要代码参考或框架迁移 | [code-patterns.md](references/code-patterns.md) |
| 用户提供了链接或代码片段 | [code-snippet-inbox.md](references/code-snippet-inbox.md)，把片段整理进对应类型 reference |
| 要求直接生成一个 Codex skill | [generation-workflow.md](references/generation-workflow.md) |

## 生成原则

- 按“用户要哪类智能体”生成，不要返回泛泛的 agent 架构建议。
- 对每个目标 skill，写清楚它何时触发、读取哪个 reference、生成哪些文件。
- 如果对应章节有代码示例，不复制长代码；提炼可迁移结构、关键类/函数、输入输出 schema 和校验点。
- 如果缺少原始代码片段，先在 [code-snippet-inbox.md](references/code-snippet-inbox.md) 对应小节留下待粘贴位置，不要编造源码。
- 对安全、评估、优先级、资源优化这类章节，默认按“专门 agent”生成，而不是普通工具函数。
- 生成的 skill 必须包含 `SKILL.md`，必要时包含 `references/`；只有重复性代码或确定性操作才放 `scripts/`。

## 输出格式

当用户要求生成某类 agent/skill 时，输出：

1. 分类判断：属于哪个章节/模式。
2. 需要读取的 reference 文件。
3. 目标 skill 的目录结构。
4. `SKILL.md` 草案或完整内容。
5. 对应代码参考应放入哪个 reference，以及应包含哪些代码结构。
6. 校验清单：触发描述、路由、代码参考、失败模式、测试场景。
