# AI Agent Lab

`ai-agent-lab` is a learning repository for understanding how AI agents work from the inside out. The project starts with a small from-scratch agent runtime, then compares each concept with production-oriented workflows such as OpenAI Agents SDK and Codex.

Current status: documentation initialized only. No Python package, tests, examples, or runtime implementation have been created yet.

## Goals

- Learn the core mechanics of AI agents through small, testable implementations.
- Build concepts in layers: LLM calls, agent loop, tools, memory, retrieval, planning, guardrails, tracing, and evals.
- Use Codex as a mentor, pair programmer, test engineer, reviewer, and debugging assistant.
- Keep every implementation step tied to a short learning note in `lessons/`.

## Learning Model

The central agent flow this repository will study is:

```text
user goal
  -> instructions and messages
  -> model reasoning
  -> final answer or tool call
  -> runtime executes the tool
  -> observation is added back to context
  -> repeat until done
```

The repository will use a two-layer approach:

1. From-scratch runtime: implement small versions of the agent loop, tool registry, memory, planning, guardrails, traces, and evals.
2. Framework comparison: compare the from-scratch implementation with OpenAI Agents SDK and Codex workflows after the underlying concept is clear.

## Documentation Map

- `ROADMAP.md`: 10-week learning roadmap and deliverables.
- `AGENTS.md`: Codex working rules for this repository.
- `docs/architecture.md`: target architecture and subsystem responsibilities.
- `docs/codex_workflow.md`: repeatable Codex learning, debugging, review, and recap workflows.
- `docs/prompt_templates.md`: reusable prompts for each learning phase.
- `lessons/00_setup.md`: setup lesson explaining the repository purpose and current structure.

## Future Repository Shape

The implementation phases will gradually create this structure:

```text
ai-agent-lab/
  AGENTS.md
  README.md
  ROADMAP.md
  pyproject.toml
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
  evals/
  lessons/
  examples/
  docs/
```

This first initialization intentionally does not create the Python project files. They belong to the week 0 implementation task.

## 10-Week Roadmap

| Week | Topic | Main Internal Concept | Expected Output |
| --- | --- | --- | --- |
| 0 | Environment and workflow | Codex, Git, tests, project conventions | Python project skeleton, README, AGENTS, first tests |
| 1 | LLM calls and prompting | roles, messages, structured output, errors | minimal chat example and message types |
| 2 | Agent loop | inference, tool calls, observations, termination | `AgentLoop`, runtime, event log |
| 3 | Tool calling | schemas, validation, permission boundaries | `ToolRegistry`, calculator and read-only file tools |
| 4 | Memory and context | conversation state, summaries, context window | conversation memory and summary memory |
| 5 | RAG agent | chunking, retrieval, citations, context injection | simple retrieval tool and eval cases |
| 6 | Planning and reflection | task decomposition, executor feedback, retries | planner, executor, reflector |
| 7 | Multi-agent | manager, specialist, handoff, agents-as-tools | support-style multi-agent demo |
| 8 | Guardrails and approval | input/output checks, high-risk tool approval | approval queue and policy checks |
| 9 | Tracing and evals | traces, logs, metrics, regression evals | trace JSON and eval reports |
| 10 | Capstone | composed agent capabilities | codebase research agent |

## Working Agreement

Every coding task after this documentation phase should include:

- Background: what concept is being learned.
- Goal: which internal mechanism should become clear.
- Tasks: which capabilities or files should change.
- Constraints: what should not be added.
- Acceptance criteria: how completion is judged.
- Learning output: which `lessons/` file explains the result.

## References

- Codex: https://developers.openai.com/codex
- Codex agent loop: https://openai.com/index/unrolling-the-codex-agent-loop/
- Agents SDK: https://developers.openai.com/api/docs/guides/agents
- AGENTS.md guidance: https://developers.openai.com/codex/guides/agents-md
