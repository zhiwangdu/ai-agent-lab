# Lesson 00: Setup

## 本节目标

本仓库的目标是用最小、可测试的代码逐步理解 AI Agent 的内部原理。学习顺序不是直接使用完整框架，而是先手写一层简单 runtime，再对照 OpenAI Agents SDK 和 Codex 的生产级工作流。

本次初始化只完成文档和计划，不实现代码。

## 为什么先做文档

AI Agent 项目很容易一开始就变成复杂框架集合：模型调用、工具、记忆、检索、规划、多 agent、guardrails、tracing 和 evals 都混在一起。先写文档的作用是把学习边界固定下来：

- 每一周只学习一个主要概念。
- 每个概念都要有最小实现、测试和 lesson。
- 不在还没理解 agent loop 时提前隐藏到框架里。
- 不在没有安全边界时添加高风险工具。
- 不把 demo 当成生产设计。

## 当前仓库结构

```text
ai-agent-lab/
  AGENTS.md
  README.md
  ROADMAP.md
  docs/
    architecture.md
    codex_workflow.md
    prompt_templates.md
  lessons/
    00_setup.md
```

这些文件的职责：

- `README.md` 说明项目目标、学习模型、文档地图和 10 周路线。
- `ROADMAP.md` 把每一周拆成目标、内部概念、产出物和验收标准。
- `AGENTS.md` 约束 Codex 在本仓库中的工作方式。
- `docs/architecture.md` 描述未来实现的目标架构。
- `docs/codex_workflow.md` 固化 Codex 辅助学习、调试、审查和复盘流程。
- `docs/prompt_templates.md` 保存后续每一周可直接复用的任务提示词。

## 未来目录结构

后续第 0 周实现任务会创建 Python 项目骨架：

```text
src/
  agent_lab/
    core/
    tools/
    memory/
    planning/
    guardrails/
    observability/
    sdk_examples/
tests/
examples/
evals/
```

这些目录现在还没有创建，因为本轮要求是不实现代码，只完成架构和计划文档。

## 核心学习主线

Agent 的内部循环可以理解成：

```text
用户目标
  -> prompt 和 messages
  -> 模型推理
  -> final answer 或 tool call
  -> runtime 执行 tool
  -> observation 写回上下文
  -> 继续推理或结束
```

后续所有模块都会围绕这条主线展开：

- `messages` 解释输入如何进入模型。
- `AgentLoop` 解释推理和工具调用如何反复发生。
- `ToolRegistry` 解释模型如何安全地使用外部能力。
- `Memory` 解释上下文如何被保留和压缩。
- `RAG` 解释外部知识如何带证据注入上下文。
- `Planning` 解释复杂目标如何拆解和修正。
- `Guardrails` 解释安全边界如何影响自主性。
- `Tracing` 和 `Evals` 解释如何观察和评估 agent 行为。

## 本节完成标准

本节完成后，仓库应该具备：

- 清晰的项目目标。
- 明确的 10 周学习路线。
- Codex 工作规则。
- 目标架构说明。
- 可复用提示词模板。
- 当前状态与未来实现范围的明确区分。

## 下一步

下一步是执行第 0 周实现任务：创建 Python 3.11+ 项目结构、最小 `pyproject.toml`、pytest 配置、空包入口、最小测试，并确保 `pytest -q` 能运行。
