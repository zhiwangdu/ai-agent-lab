# Target Architecture

This document describes the intended architecture for `ai-agent-lab`. It is a planning document only; the implementation does not exist yet.

## Design Principles

- Build the smallest useful version of each agent concept before using a framework.
- Keep every module easy to inspect and test.
- Prefer explicit data flow over hidden global state.
- Treat tool execution, file access, network access, and approval as runtime responsibilities.
- Keep lessons synchronized with the code that demonstrates each concept.

## High-Level Flow

```text
user input
  -> message builder
  -> agent loop
  -> model client
  -> model response
     -> final answer
     -> tool call request
        -> guardrail and approval checks
        -> tool registry
        -> tool execution
        -> observation
        -> memory update
        -> next loop step
  -> trace and eval artifacts
```

## Core Runtime

The core runtime will own the agent loop.

Responsibilities:

- Build model requests from instructions, user messages, memory, and observations.
- Call a model client through a small interface that can be mocked.
- Detect final answers versus tool calls.
- Execute tool calls through the tool registry.
- Stop after a final answer, unrecoverable error, or `max_steps`.
- Emit events for every meaningful transition.

Planned modules:

- `src/agent_lab/core/messages.py`
- `src/agent_lab/core/loop.py`
- `src/agent_lab/core/runtime.py`

## Tools

The tool layer will expose typed, bounded capabilities to the agent.

Responsibilities:

- Register tool functions by name.
- Describe tool schemas.
- Validate arguments.
- Return structured results and structured errors.
- Mark high-risk tools as requiring approval.
- Prevent unsafe file access.

Initial tools:

- calculator
- read-only file access for selected project directories
- retrieval over lesson notes
- network stubs only, until explicitly enabled

Planned modules:

- `src/agent_lab/tools/registry.py`
- `src/agent_lab/tools/calculator.py`
- `src/agent_lab/tools/file_tools.py`
- `src/agent_lab/tools/retrieval.py`

## Memory

Memory will manage what context is sent back into the loop.

Responsibilities:

- Store recent conversation messages.
- Keep only the most relevant recent history.
- Summarize older history when limits are exceeded.
- Record what was kept versus summarized.
- Keep summarization mockable in tests.

Memory is not the same as RAG. Memory tracks the ongoing conversation and task state. RAG retrieves external or persisted knowledge by evidence.

Planned modules:

- `src/agent_lab/memory/conversation.py`
- `src/agent_lab/memory/summarizer.py`
- `src/agent_lab/memory/vector_store.py`

## Planning

Planning will be introduced after the basic loop, tools, and memory are understood.

Responsibilities:

- Break a user goal into a small number of steps.
- Execute steps with status tracking.
- Reflect on failed steps and propose corrections.
- Enforce retry limits.
- Compare ReAct, planner-executor, and reflection patterns.

Planned modules:

- `src/agent_lab/planning/planner.py`
- `src/agent_lab/planning/executor.py`
- `src/agent_lab/planning/reflector.py`
- `src/agent_lab/planning/multi_agent.py`

## Guardrails and Approval

Guardrails will make boundaries explicit.

Responsibilities:

- Validate user input before running the agent.
- Validate final output before returning it.
- Require approval for high-risk tools.
- Make refusal, denial, timeout, and validation failures testable.

High-risk examples:

- file writing
- file deletion
- network requests
- shell execution
- calls to paid or external services

Planned modules:

- `src/agent_lab/guardrails/input_guardrails.py`
- `src/agent_lab/guardrails/output_guardrails.py`
- `src/agent_lab/guardrails/approvals.py`

## Observability and Evals

Observability will explain what happened during a run. Evals will check whether behavior regresses.

Responsibilities:

- Record run inputs, steps, tool calls, observations, latency, final output, and errors.
- Save traces as JSON.
- Define eval cases with expected behavior and rubrics.
- Generate Markdown reports.
- Keep scoring simple and explainable at first.

Planned modules:

- `src/agent_lab/observability/events.py`
- `src/agent_lab/observability/trace.py`
- `evals/cases.jsonl`
- `evals/run_eval.py`

## SDK Comparison Layer

After the from-scratch version of a concept exists, the repository can add OpenAI Agents SDK examples.

The comparison should answer:

- Which runtime concerns does the SDK handle for us?
- Which concepts remain our responsibility?
- How do tools, handoffs, guardrails, tracing, and state differ from the from-scratch version?
- What is easier to test in each approach?

Planned modules:

- `src/agent_lab/sdk_examples/single_agent.py`
- `src/agent_lab/sdk_examples/multi_agent.py`

## Capstone Shape

The final capstone is a Codebase Research Agent. It should read this repository, retrieve relevant files, answer questions with evidence, and explain which code and tests demonstrate a given agent capability.

Required capabilities:

- agent loop
- tool registry
- read-only file tool
- retrieval
- memory
- planning
- guardrails
- traces
- evals
