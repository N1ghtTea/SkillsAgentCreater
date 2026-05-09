# 代码片段粘贴区

这个文件用于接收用户从 NotebookLM 源链接或网页中复制过来的原始代码。粘贴后，再把代码提炼进对应 agent 类型的 `code-reference.md` 或本 skill 的 `code-patterns.md`。

不要在这里批量删除内容。若某段代码已整理，保留原文或手动标记“已整理”。

## Router / Coordinator Agent

待粘贴：

```python
# LangChain coordinator_router_chain / RunnableBranch 示例
```

```python
# ADK coordinator + sub_agents 示例
```

## Producer / Generator Agent

待粘贴：

```python
# Generator 写入 draft_text / state 的示例
```

## Reviewer / Critic Agent

待粘贴：

```python
# run_reflection_loop 示例
```

```python
# ADK SequentialAgent: generator -> reviewer 示例
```

## Fallback Handler Agent

待粘贴：

```python
# primary_handler / fallback_handler / precise location / general area 示例
```

## Policy Enforcer Agent

待粘贴：

```python
# SAFETY_GUARDRAIL_PROMPT
```

```python
# PolicyEvaluation Pydantic model
```

```python
# validate_policy_evaluation
```

```python
# CrewAI policy_enforcer_agent / evaluate_input_task
```

## LLM-as-a-Judge Agent

待粘贴：

```python
# LLMJudgeForLegalSurvey 类
```

```python
# rubric prompt 和 JSON 输出示例
```

## Parallel Researcher Agent

待粘贴：

```python
# ADK ParallelWebResearchAgent 示例
```

## Merger Agent

待粘贴：

```python
# MergerAgent 读取 state 并合成报告示例
```

## Scaffolding / Programmer Agent

待粘贴：

```python
# 附录 G coding agents 示例
```

```python
# SICA 自我改进循环示例
```

## Contractor Agent

待粘贴：

```python
# contract-driven agent / 验收测试示例
```

