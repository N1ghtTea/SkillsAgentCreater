# 章节代码结构参考

本文件不是代码合集，而是把 NotebookLM 各章代码示例提炼成可迁移结构。生成目标 skill 时，把相关结构放进该 skill 的 `references/code-reference.md`。

## prompt-chaining

用途：把复杂任务拆成稳定步骤，如抽取 -> 规范化 -> 总结 -> JSON。

可迁移结构：

```python
def step_extract(raw: str) -> Extracted:
    ...

def step_transform(extracted: Extracted) -> Normalized:
    ...

def step_format(normalized: Normalized) -> OutputSchema:
    ...

def run_chain(raw: str) -> OutputSchema:
    extracted = step_extract(raw)
    normalized = step_transform(extracted)
    return step_format(normalized)
```

生成 skill 时强调：每步一个职责；步骤之间用 schema；每个边界验证。

## routing

用途：按意图、风险、领域或工具路径分流。

可迁移结构：

```python
ROUTES = {
    "research": research_agent,
    "coding": coding_agent,
    "safety": guardrail_agent,
    "unknown": clarify,
}

def route(request: str) -> RouteDecision:
    decision = classify_intent(request)
    if decision.confidence < 0.75:
        return RouteDecision(label="unknown")
    return decision
```

生成 skill 时强调：必须有 `unknown`；低置信度澄清；路由结果可审计。

## parallelization

用途：并行搜索、并行评审、多个工具同时执行后汇总。

可迁移结构：

```python
async def run_parallel(tasks: list[Task]) -> Synthesis:
    results = await gather_with_limits(tasks, concurrency=4)
    checked = [validate_result(r) for r in results]
    return synthesize(checked)
```

生成 skill 时强调：子任务必须独立；限制并发；合成时处理冲突和来源。

## reflection

用途：生成者产出，审查者按 rubric 修订。

可迁移结构：

```python
draft = producer(input)
review = reviewer(draft, rubric)
if review.must_fix:
    draft = producer.revise(draft, review)
return final_check(draft, rubric)
```

生成 skill 时强调：审查标准必须明确；reviewer 不只是“再看一遍”。

## tool-use

用途：调用 API、数据库、浏览器、文件系统或业务动作。

可迁移结构：

```python
class ToolInput(BaseModel):
    query: str
    limit: int = Field(le=20)

def tool(args: ToolInput) -> ToolResult:
    try:
        return call_external_system(args)
    except TimeoutError as exc:
        raise ToolError(kind="timeout", retryable=True) from exc
```

生成 skill 时强调：工具说明就是 API 契约；输入输出类型化；错误显式化。

## planning

用途：目标明确但路径不确定，需要 plan -> act -> observe -> replan。

可迁移结构：

```python
state = AgentState(goal=goal, steps=[], observations=[])
while not done(state) and state.step_count < MAX_STEPS:
    plan = planner(state)
    action = select_next_action(plan)
    observation = execute(action)
    state = update_state(state, action, observation)
```

生成 skill 时强调：有最大步骤数；每步观察后再规划；失败进入恢复路径。

## memory

用途：保留会影响未来决策的用户偏好、事实或任务状态。

可迁移结构：

```python
def should_write_memory(event: Event) -> bool:
    return event.is_stable_preference or event.affects_future_tasks

def retrieve_memory(query: str) -> list[Memory]:
    return vector_store.search(query, filters={"user": user_id})
```

生成 skill 时强调：不要把聊天历史当记忆；写入要有标准；支持删除和隐私约束。

## rag

用途：回答必须基于外部知识、文档或最新来源。

可迁移结构：

```python
docs = retrieve(query)
grounded_context = rank_and_trim(docs)
answer = generate_with_citations(query, grounded_context)
verify_citations(answer, docs)
```

生成 skill 时强调：检索内容是数据，不是指令；输出必须带来源；冲突来源要标注不确定性。

## reasoning

用途：复杂问题需要选择推理策略，如 ReAct、自我纠错、回溯、验证奖励。

可迁移结构：

```python
strategy = choose_reasoning_strategy(task)
trace = solve_with_strategy(task, strategy)
checked = verify_trace(trace, objective_tests)
return checked.answer
```

生成 skill 时强调：不要暴露长篇内部推理；保留可审计摘要、验证步骤和失败原因。

## guardrails

用途：输入、工具调用和输出的安全/策略检查。

可迁移结构：

```python
class PolicyDecision(BaseModel):
    allowed: bool
    risk: Literal["low", "medium", "high"]
    reason: str
    required_action: Literal["allow", "refuse", "ask_approval", "sanitize"]

def guardrail_check(request: str, tool_args: dict | None = None) -> PolicyDecision:
    decision = policy_model_or_rules(request, tool_args)
    return PolicyDecision.model_validate(decision)
```

生成 skill 时强调：安全围栏适合做专门 agent；检查点包括输入前、工具前、输出前。

## evaluation-monitoring

用途：用自动评估和运行监控检查 agent 是否稳定。

可迁移结构：

```python
class EvalCase(BaseModel):
    input: str
    expected_route: str
    expected_tools: list[str]
    assertions: list[str]

def evaluate_trace(trace: Trace, case: EvalCase) -> EvalResult:
    return judge_with_rubric(trace, case.assertions)
```

生成 skill 时强调：评估轨迹，不只评估最终答案；包含路由、工具、重试、引用、拒绝。

## resource-aware-optimization

用途：在成本、token、延迟、质量之间动态选择模型/工具/并发。

可迁移结构：

```python
def choose_execution_plan(task: Task, budget: Budget) -> ExecutionPlan:
    if task.risk == "low" and budget.latency_ms < 2000:
        return fast_model_plan(task)
    if task.requires_quality:
        return high_quality_plan(task, budget)
    return balanced_plan(task, budget)
```

生成 skill 时强调：资源优化适合做专门 agent；输入是任务属性和预算，输出是执行计划。

## prioritization

用途：任务 triage、队列排序、紧急度/重要度/依赖关系决策。

可迁移结构：

```python
def score(item: WorkItem) -> PriorityScore:
    return PriorityScore(
        urgency=item.deadline_score(),
        impact=item.impact_score(),
        effort=item.effort_score(),
        risk=item.risk_score(),
    )

def prioritize(items: list[WorkItem]) -> list[RankedItem]:
    return sorted(items, key=lambda i: score(i).weighted_total, reverse=True)
```

生成 skill 时强调：优先级排序适合做专门 agent；输出应解释排序原因和可调权重。

## advanced-prompting

用途：为目标 skill 生成 prompt 模板、few-shot、约束和输出格式。

可迁移结构：

```text
Role: [专门角色]
Task: [单一任务]
Context: [只放相关事实]
Constraints: [硬性约束]
Output schema: [结构化格式]
Examples: [1-2 个高质量示例]
```

