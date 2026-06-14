# Codex Workflow

This repository uses Codex as a learning partner, not just as an implementation tool.

## Standard Task Loop

For every small implementation task:

```text
1. Explain the concept and task goal.
2. Implement the smallest runnable version.
3. Add or update tests.
4. Add 2-3 failure or edge cases.
5. Fix failures without hiding the issue.
6. Review the changed code.
7. Write or update a lesson note.
8. The learner restates the concept and asks Codex to correct misunderstandings.
```

## Task Prompt Shape

Use this shape for future coding tasks:

```text
背景：
我正在学习 AI Agent 的 {主题}，当前仓库是 ai-agent-lab。

目标：
通过最小代码实现理解 {概念} 的内部机制。

任务：
- ...

约束：
- 不要引入复杂框架。
- 不要跳过测试。
- 不要只给解释不改代码。
- 不要一次实现超出本节范围的功能。

验收标准：
- ...

学习产出：
请更新 lessons/{编号}_{主题}.md，用中文解释本次实现体现的 agent 原理。
```

## Master Prompt for New Threads

```text
你是我的 AI Agent 开发导师和结对程序员。

当前仓库是 ai-agent-lab，目标是通过从零实现 mini agent runtime 来学习 AI Agent 的内部原理，然后再对照 OpenAI Agents SDK / Codex 的生产级设计。

工作方式：
1. 每次任务先用 5-10 行解释相关原理。
2. 再说明你准备修改哪些文件。
3. 实现最小可运行版本，不要过度设计。
4. 添加或更新 pytest 测试。
5. 运行测试，并根据失败结果修复。
6. 最后写一份 lessons/<编号>_<主题>.md，内容包括：
   - 本节学到的核心概念
   - 本次代码如何体现这个概念
   - 常见误区
   - 下一步问题

验收标准：
- 代码可运行。
- 测试通过。
- 没有不必要的新依赖。
- 输出 changed files summary。
- 用中文解释，但代码、注释和 docstring 可以用英文。
```

## Review Prompt

```text
请审查当前未提交改动，重点关注：

1. 是否真正体现本节 AI Agent 原理。
2. 是否过度设计。
3. 是否有未测试的边界情况。
4. 是否有隐藏的安全风险，例如任意文件读写、无限循环、无上限重试。
5. 是否有不清晰的抽象命名。
6. lessons 文档是否准确解释了代码。

输出格式：
- Critical issues
- Important improvements
- Nice-to-have
- Suggested tests
- 是否满足 Definition of Done
```

## Debugging Prompt

```text
测试失败了。请不要直接重写全部代码。

请按这个顺序处理：
1. 解释失败测试想验证什么行为。
2. 定位最可能的根因。
3. 给出最小修复方案。
4. 只修改必要文件。
5. 重新运行相关测试。
6. 如果修复改变了原理说明，请更新 lessons 文档。

额外要求：
- 不要删除失败测试来让测试通过。
- 不要放宽断言来掩盖问题。
- 最后解释这个 bug 暴露了哪个 agent 设计问题。
```

## Internal Concept Prompt

```text
请围绕「{概念名}」做一次 agent 内部原理讲解。

要求：
1. 用一句话定义它。
2. 说明它解决什么问题。
3. 说明它在 agent loop 的哪个位置发生作用。
4. 用本仓库已有代码举例。
5. 给一个最小伪代码。
6. 说明常见错误设计。
7. 给我 3 个自测问题。
8. 最后指出我下一步应该读哪个文件或运行哪个 example。
```

## Multi-Agent Review Prompt

Use this only for larger milestone reviews, because each independent review consumes extra model and tool work.

```text
请为当前分支启动多个审查视角。每个视角作为一个独立 subagent 进行分析，等待所有结果后合并总结。

审查视角：
1. Agent runtime correctness：检查 loop、状态、终止条件。
2. Tool security：检查工具权限、路径限制、参数验证。
3. Test quality：检查测试是否覆盖关键行为。
4. Learning quality：检查 lessons 文档是否真正帮助理解原理。
5. Simplicity：检查是否过度抽象。

输出：
- 每个视角的结论。
- 必须修复的问题。
- 可延后优化的问题。
- 建议下一步学习任务。
```

## Weekly Recap Prompt

```text
请根据本周新增代码、测试、examples 和 lessons，帮我做一次学习复盘。

输出：
1. 本周真正掌握的概念。
2. 仍然模糊的概念。
3. 哪些代码最能体现 agent 内部原理。
4. 哪些实现只是 demo，不适合生产。
5. 3 个面试级问题。
6. 3 个工程实践问题。
7. 下周学习计划。
8. 建议我手写复述的知识点。
```
