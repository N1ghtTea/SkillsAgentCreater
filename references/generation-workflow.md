# 生成目标 Codex Skill 的流程

## 输入

用户通常会说：

- “帮我生成一个安全围栏 agent 的 skill”
- “我要一个优先级排序 agent”
- “做一个资源感知优化的 agent 配置”
- “根据 RAG 章节生成一个 skill”
- “把某章的代码参考加到 reference”

## 流程

1. 到 [agent-type-catalog.md](agent-type-catalog.md) 确定章节和 agent/skill 类型。
2. 如果是专门 agent，读取 [specialized-agent-builders.md](specialized-agent-builders.md)。
3. 如果需要代码结构，读取 [code-patterns.md](code-patterns.md)。
4. 生成目标 skill 目录结构：

```text
target-skill/
  SKILL.md
  references/
    pattern.md
    code-reference.md
  agents/
    openai.yaml
```

5. `SKILL.md` 只放触发条件、主流程、何时读取 reference。
6. `references/pattern.md` 放模式细节、失败模式、检查清单。
7. `references/code-reference.md` 放从章节代码提炼出的可迁移结构。

## SKILL.md 模板

```markdown
---
name: target-skill-name
description: Use when [触发场景，不要总结流程]
---

# [中文名称]

## 概述

[一句话说明这个 agent/skill 解决什么问题。]

## 使用流程

1. 识别输入和目标。
2. 读取 `references/pattern.md`。
3. 按 `references/code-reference.md` 选择实现结构。
4. 生成配置、提示、工具 schema 或代码骨架。
5. 按评估清单检查。

## 何时读取 Reference

- 需要实现细节：读 `references/pattern.md`
- 需要代码结构：读 `references/code-reference.md`
- 需要测试：读 `references/pattern.md#评估`
```

## framework-choice

生成时按场景选框架：

| 场景 | 倾向 |
| --- | --- |
| 明确状态图、多步循环、可恢复执行 | LangGraph / 状态图 |
| 多角色协作、专家分工清晰 | CrewAI / 多 agent 编排 |
| Google 生态或 AgentSpace 平台 | ADK / AgentSpace |
| 只需要本地技能说明 | Codex skill + references |
| 工具边界要共享给多个客户端 | MCP server / connector |

不要为了展示框架而引入框架。先判断是否能用一个 skill + reference 解决。

