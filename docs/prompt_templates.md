# Prompt Templates

This document collects reusable prompts for the staged `ai-agent-lab` learning plan.

## Week 0: Initialize Python Project

```text
请初始化这个仓库为 AI Agent 学习实验室。

目标：
- 建立 Python 项目结构。
- 创建 src/agent_lab、tests、examples、lessons、evals 目录。
- 添加最小 pyproject.toml。
- 添加 pytest 配置。
- 添加 README.md，说明学习路线。
- 添加 AGENTS.md，写入 Codex 工作规则。

约束：
- 使用 Python 3.11+。
- 不要引入复杂框架。
- 先只使用标准库和 pytest。
- 所有示例都要能本地运行。

验收标准：
- `pytest -q` 能运行。
- README 里有 10 周学习路线。
- lessons/00_setup.md 解释这个仓库的学习目标和目录结构。
```

## Week 1: LLM Calls and Prompting

```text
请为第 1 周实现一个最小 LLM 调用实验模块。

学习目标：
- 理解 system/developer/user 指令的作用差异。
- 理解输入、输出、结构化响应和错误处理。
- 理解为什么 agent 不等于单次 LLM 调用。

任务：
1. 创建 examples/01_minimal_chat.py。
2. 创建 src/agent_lab/core/messages.py，定义 Message、Role 等基础结构。
3. 创建 lessons/01_llm_prompting.md。
4. 写测试覆盖 message 构造和序列化。

约束：
- 不要硬编码 API key。
- 没有 API key 时，示例应给出清晰错误提示，而不是崩溃。
- 先不要实现 tool calling。

请先解释：普通 LLM app 和 AI Agent 的区别是什么。
```

## Week 2: Agent Loop

```text
请从零实现一个最小 AgentLoop，不使用任何 agent 框架。

学习目标：
- 理解 agent loop：model inference -> tool call -> observation -> next inference -> final answer。
- 理解 loop 的终止条件。
- 理解 event log 为什么重要。
- 理解工具失败时如何恢复。

任务：
1. 创建 src/agent_lab/core/loop.py。
2. 创建 src/agent_lab/core/runtime.py。
3. 创建 src/agent_lab/observability/events.py。
4. 创建 examples/02_minimal_agent_loop.py。
5. 添加 tests/test_loop.py。
6. 写 lessons/02_agent_loop.md。

实现要求：
- AgentLoop 接收 model_client、tool_registry、max_steps。
- 每一步都记录 event：model_request、model_response、tool_call、tool_result、final。
- 支持 mock model client，这样测试不依赖真实 API。
- 当超过 max_steps 时返回清晰错误。

验收标准：
- 测试覆盖：正常完成、工具调用、工具失败、超过 max_steps。
- lesson 文档用一张 ASCII 图解释 loop。
```

## Week 3: Tool Registry

```text
请实现一个通用 ToolRegistry。

学习目标：
- 理解 tool schema 的作用。
- 理解为什么工具参数必须验证。
- 理解工具权限边界。
- 理解工具输出如何影响下一轮模型推理。

任务：
1. 创建 src/agent_lab/tools/registry.py。
2. 创建 calculator tool：add、subtract、multiply、divide。
3. 创建 file read-only tool：只允许读取 examples/ 和 lessons/ 下的文件。
4. 添加 tests/test_tools.py。
5. 创建 examples/03_tool_agent.py。
6. 写 lessons/03_tool_calling.md。

约束：
- 工具函数必须有类型标注。
- 参数不合法时返回结构化错误。
- file tool 禁止读取仓库外路径。
- 不要引入网络访问。

验收标准：
- 工具注册、查找、执行、错误处理都有测试。
- lesson 文档解释 tool calling 和普通函数调用的区别。
```

## Week 4: Memory

```text
请实现 conversation memory 和 summary memory。

学习目标：
- 理解短期记忆、长期记忆和上下文窗口的区别。
- 理解为什么 agent 需要压缩历史。
- 理解 memory 不是“无限上下文”，而是选择性保留任务相关信息。

任务：
1. 创建 src/agent_lab/memory/conversation.py。
2. 创建 src/agent_lab/memory/summarizer.py。
3. 修改 AgentLoop，使其可以从 memory 中读取上下文并写入新事件。
4. 添加 tests/test_memory.py。
5. 创建 examples/04_memory_agent.py。
6. 写 lessons/04_memory_context.md。

实现要求：
- ConversationMemory 保存最近 N 条消息。
- SummaryMemory 在消息过多时调用 summarizer_client 生成摘要。
- summarizer_client 使用 mock，测试不依赖真实模型。
- 记录哪些内容被保留、哪些被摘要。

验收标准：
- 测试覆盖短历史、长历史、摘要触发、摘要失败。
- lesson 文档解释 context window、conversation state、summary memory 的区别。
```

## Week 5: RAG

```text
请实现一个最小 RAG Agent，用于回答 lessons/ 下的学习笔记问题。

学习目标：
- 理解 chunking、embedding、retrieval、reranking、context injection。
- 理解 RAG 和 memory 的区别。
- 理解 citation / evidence 为什么重要。

任务：
1. 创建 src/agent_lab/memory/vector_store.py。
2. 创建 src/agent_lab/tools/retrieval.py。
3. 创建 examples/05_rag_agent.py。
4. 添加 evals/cases.jsonl，至少 10 个问答 case。
5. 创建 evals/run_eval.py。
6. 写 lessons/05_rag.md。

约束：
- 第一版可以用简单 keyword/BM25-like 检索，不要急着上向量数据库。
- 每个回答必须返回引用的 source chunk。
- 检索不到信息时要明确说不知道。

验收标准：
- eval 脚本输出 accuracy-like 简单报告。
- lesson 文档解释 RAG pipeline。
```

## Week 6: Planning and Reflection

```text
请实现一个简单的 Planner-Executor-Reflector agent。

学习目标：
- 理解任务分解。
- 理解 plan 不是越复杂越好。
- 理解执行反馈如何修正计划。
- 理解 reflection 与 blind retry 的区别。

任务：
1. 创建 src/agent_lab/planning/planner.py。
2. 创建 src/agent_lab/planning/executor.py。
3. 创建 src/agent_lab/planning/reflector.py。
4. 创建 examples/06_planning_agent.py。
5. 添加 tests/test_planning.py。
6. 写 lessons/06_planning_reflection.md。

实现要求：
- Planner 输出 3-7 个 step。
- Executor 逐步执行，每步有 status。
- Reflector 根据失败结果提出修正建议。
- max_retries 可配置，避免无限循环。

验收标准：
- 测试覆盖计划生成、成功执行、失败反思、重试上限。
- lesson 文档比较 ReAct、Planner-Executor、Reflection。
```

## Week 7: Multi-Agent

```text
请实现一个最小 multi-agent 示例，先用我们自己的 from-scratch runtime，再给出 OpenAI Agents SDK 对照版本。

学习目标：
- 理解 manager agent 和 specialist agent。
- 理解 handoff 与 agents-as-tools 的区别。
- 理解为什么过早拆成多 agent 会增加复杂度。
- 理解 trace legibility 对多 agent 的重要性。

任务：
1. 创建 src/agent_lab/planning/multi_agent.py。
2. 创建 examples/07_multi_agent_support.py。
3. 创建 src/agent_lab/sdk_examples/multi_agent.py，使用 Agents SDK 写一个对照版本。
4. 添加 tests/test_multi_agent.py。
5. 写 lessons/07_multi_agent.md。

场景：
- Triage agent 判断用户问题类型。
- Research specialist 负责查资料。
- Coding specialist 负责代码建议。
- Summary specialist 负责最终总结。

验收标准：
- 文档明确说明什么时候用 handoff，什么时候用 agent-as-tool。
- 至少有 3 个测试 case。
- 对比 from-scratch runtime 和 SDK 版本的差异。
```

## Week 8: Guardrails

```text
请实现 guardrails 和 human approval 机制。

学习目标：
- 理解输入 guardrail、输出 guardrail、工具调用 guardrail。
- 理解 human-in-the-loop 不是失败，而是安全边界。
- 理解 approval policy 如何影响 agent 自主性。

任务：
1. 创建 src/agent_lab/guardrails/input_guardrails.py。
2. 创建 src/agent_lab/guardrails/output_guardrails.py。
3. 创建 src/agent_lab/guardrails/approvals.py。
4. 修改 ToolRegistry：高风险工具需要 approval。
5. 创建 examples/08_guarded_agent.py。
6. 添加 tests/test_guardrails.py。
7. 写 lessons/08_guardrails.md。

约束：
- 文件写入、删除、网络请求都视为需要 approval 的高风险动作。
- approval 可以先用 CLI yes/no 模拟。
- 测试中使用 mock approval provider。

验收标准：
- 测试覆盖允许、拒绝、超时、输出校验失败。
- lesson 文档解释 guardrail 与 eval 的区别。
```

## Week 9: Tracing and Evals

```text
请为我们的 agent runtime 实现最小 tracing 和 eval 系统。

学习目标：
- 理解 trace、log、metric、eval 的区别。
- 理解 agent 质量不能只靠人工感觉判断。
- 理解如何用 eval cases 防止能力回退。

任务：
1. 创建 src/agent_lab/observability/trace.py。
2. 修改 AgentLoop，把每次 run 保存为 trace JSON。
3. 创建 evals/cases.jsonl。
4. 创建 evals/run_eval.py。
5. 创建 evals/reports/latest.md。
6. 写 lessons/09_tracing_evals.md。

实现要求：
- trace 记录：input、steps、tool calls、latency、final output、error。
- eval case 包含：id、input、expected_behavior、rubric。
- eval runner 输出 pass/fail/reason。
- 不要求复杂打分，先做可解释的规则判断。

验收标准：
- 至少 15 个 eval cases。
- 每次 eval 生成 markdown report。
- lesson 文档解释为什么 agent eval 比普通单元测试更难。
```

## Week 10: Capstone

```text
请实现最终 Capstone：Codebase Research Agent。

目标：
构建一个 agent，能够阅读本仓库代码，回答“某个 agent 能力是如何实现的”，并给出文件引用、关键类/函数、测试位置和改进建议。

必须使用的能力：
- AgentLoop
- ToolRegistry
- File read tool
- Retrieval tool
- Memory
- Planning
- Guardrails
- Trace
- Eval

任务：
1. 创建 examples/10_codebase_research_agent.py。
2. 创建 docs/capstone_design.md。
3. 添加至少 10 个 capstone eval cases。
4. 运行 eval 并生成报告。
5. 写 lessons/10_capstone.md。

验收标准：
- 用户问“tool calling 是怎么实现的？”时，agent 能引用相关文件和测试。
- 用户问“memory 和 RAG 有什么区别？”时，agent 能结合本项目代码回答。
- agent 不知道时必须说明缺少证据。
- 所有测试通过。
- 生成最终学习总结。
```

## Advanced: Agents SDK and Codex MCP Plan

```text
请设计一个 Agents SDK + Codex MCP 的高级实验。

目标：
- Project Manager agent 负责任务拆解。
- Teacher agent 负责解释原理。
- Developer agent 通过 Codex MCP 修改代码。
- Reviewer agent 审查结果。
- Evaluator agent 运行 eval cases。

请先只创建 docs/advanced_codex_mcp_plan.md，不要写代码。
文档需要包含：
1. 架构图。
2. 每个 agent 的职责。
3. handoff 或 agent-as-tool 的选择理由。
4. trace 中应该看到哪些事件。
5. 安全边界和 approval 策略。
6. 最小可运行实验步骤。
```
