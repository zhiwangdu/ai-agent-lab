# Roadmap

This roadmap turns `ai-agent-lab` into a staged learning project. Each phase should produce code, tests, examples, and a lesson note, but the current repository initialization is documentation-only.

## Phase 0: Environment and Workflow

Goal: create the minimal Python project foundation and learn the Codex-assisted workflow.

Internal concepts:

- Codex CLI/App workflow
- Git and working tree hygiene
- `AGENTS.md` project instructions
- Test-first feedback loop
- Small task decomposition

Expected outputs:

- `pyproject.toml`
- `src/agent_lab/`
- `tests/`
- `examples/`
- `evals/`
- `lessons/00_setup.md`
- initial passing `pytest -q`

Acceptance criteria:

- Python 3.11+ project installs locally.
- `pytest -q` runs.
- README and AGENTS match actual commands.
- Setup lesson explains the repository structure.

## Phase 1: LLM Calls and Prompting

Goal: understand how a normal LLM call differs from an agent.

Internal concepts:

- message roles: system, developer, user, assistant
- input/output shape
- structured output
- API key handling
- error boundaries

Expected outputs:

- `src/agent_lab/core/messages.py`
- `examples/01_minimal_chat.py`
- `tests/test_messages.py`
- `lessons/01_llm_prompting.md`

Acceptance criteria:

- Message construction and serialization are tested.
- Missing API keys produce clear local errors.
- No tool calling is implemented in this phase.

## Phase 2: From-Scratch Agent Loop

Goal: implement the smallest useful agent loop without an agent framework.

Internal concepts:

- model inference
- tool call request
- runtime execution
- observation
- loop termination
- event logging
- tool failure recovery

Expected outputs:

- `src/agent_lab/core/loop.py`
- `src/agent_lab/core/runtime.py`
- `src/agent_lab/observability/events.py`
- `examples/02_minimal_agent_loop.py`
- `tests/test_loop.py`
- `lessons/02_agent_loop.md`

Acceptance criteria:

- Tests cover normal completion, tool call, tool failure, and max-step exhaustion.
- Lesson includes an ASCII diagram of the loop.
- Tests use a mock model client.

## Phase 3: Tool Registry and Tool Calling

Goal: understand why tools need schemas, validation, and permission boundaries.

Internal concepts:

- tool registry
- tool schema
- typed parameters
- structured tool errors
- read-only file permissions
- observation quality

Expected outputs:

- `src/agent_lab/tools/registry.py`
- calculator tools
- read-only file tool for `examples/` and `lessons/`
- `examples/03_tool_agent.py`
- `tests/test_tools.py`
- `lessons/03_tool_calling.md`

Acceptance criteria:

- Tool registration, lookup, execution, and errors are tested.
- File tool cannot read outside allowed directories.
- No network access is introduced.

## Phase 4: Memory and Context Management

Goal: understand memory as selective context management, not infinite context.

Internal concepts:

- conversation state
- short-term memory
- summary memory
- token budget
- context compaction
- summarization failure

Expected outputs:

- `src/agent_lab/memory/conversation.py`
- `src/agent_lab/memory/summarizer.py`
- memory integration in `AgentLoop`
- `examples/04_memory_agent.py`
- `tests/test_memory.py`
- `lessons/04_memory_context.md`

Acceptance criteria:

- Tests cover short history, long history, summary trigger, and summary failure.
- The implementation records which content is retained and summarized.
- Summarizer tests use mocks.

## Phase 5: RAG Agent

Goal: build a simple retrieval agent over the learning notes.

Internal concepts:

- chunking
- keyword or BM25-like retrieval
- embeddings as a later improvement
- context injection
- citations
- unknown-answer behavior

Expected outputs:

- `src/agent_lab/memory/vector_store.py`
- `src/agent_lab/tools/retrieval.py`
- `examples/05_rag_agent.py`
- `evals/cases.jsonl`
- `evals/run_eval.py`
- `lessons/05_rag.md`

Acceptance criteria:

- Answers include source chunks.
- Missing evidence returns an explicit unknown answer.
- Eval runner prints a simple accuracy-like report.

## Phase 6: Planner, Executor, Reflector

Goal: understand task decomposition and reflection without creating unnecessary complexity.

Internal concepts:

- planner-executor split
- ReAct comparison
- step status
- reflection versus blind retry
- retry limits

Expected outputs:

- `src/agent_lab/planning/planner.py`
- `src/agent_lab/planning/executor.py`
- `src/agent_lab/planning/reflector.py`
- `examples/06_planning_agent.py`
- `tests/test_planning.py`
- `lessons/06_planning_reflection.md`

Acceptance criteria:

- Planner emits 3-7 steps.
- Executor tracks per-step status.
- Reflector suggests corrections after failures.
- Retry limits prevent infinite loops.

## Phase 7: Multi-Agent and Handoff

Goal: compare manager-specialist handoffs with agents-as-tools.

Internal concepts:

- manager agent
- specialist agent
- handoff ownership
- agents-as-tools
- trace readability
- cost of premature multi-agent design

Expected outputs:

- `src/agent_lab/planning/multi_agent.py`
- `examples/07_multi_agent_support.py`
- `src/agent_lab/sdk_examples/multi_agent.py`
- `tests/test_multi_agent.py`
- `lessons/07_multi_agent.md`

Acceptance criteria:

- At least three routing test cases.
- Documentation explains when to use handoff versus agents-as-tools.
- From-scratch and SDK versions are compared.

## Phase 8: Guardrails and Human Approval

Goal: understand safety boundaries and human-in-the-loop workflows.

Internal concepts:

- input guardrails
- output guardrails
- tool-call guardrails
- high-risk actions
- approval policy
- autonomy versus control

Expected outputs:

- `src/agent_lab/guardrails/input_guardrails.py`
- `src/agent_lab/guardrails/output_guardrails.py`
- `src/agent_lab/guardrails/approvals.py`
- ToolRegistry approval integration
- `examples/08_guarded_agent.py`
- `tests/test_guardrails.py`
- `lessons/08_guardrails.md`

Acceptance criteria:

- Tests cover allowed, denied, timeout, and output validation failure.
- File writes, deletions, and network calls require approval.
- CLI approval is allowed for examples; tests use mocks.

## Phase 9: Tracing and Evals

Goal: make behavior inspectable and regressions measurable.

Internal concepts:

- trace
- log
- metric
- eval case
- pass/fail rubric
- regression checks

Expected outputs:

- `src/agent_lab/observability/trace.py`
- trace JSON output from `AgentLoop`
- `evals/cases.jsonl`
- `evals/run_eval.py`
- `evals/reports/latest.md`
- `lessons/09_tracing_evals.md`

Acceptance criteria:

- Trace records input, steps, tool calls, latency, final output, and error.
- Eval cases include id, input, expected behavior, and rubric.
- At least 15 eval cases exist.
- Eval report is Markdown.

## Phase 10: Capstone Codebase Research Agent

Goal: combine all previous concepts into an agent that can explain this repository.

Internal concepts:

- composed runtime capabilities
- repository file reading
- retrieval with evidence
- memory and planning
- guardrails
- traces and evals
- evidence-based final answers

Expected outputs:

- `examples/10_codebase_research_agent.py`
- `docs/capstone_design.md`
- capstone eval cases
- eval report
- `lessons/10_capstone.md`

Acceptance criteria:

- The agent can explain how tool calling is implemented with file references.
- The agent can compare memory and RAG using project code.
- Unsupported answers clearly state missing evidence.
- All tests pass.

## Weekly Recap

At the end of each phase, create or update a recap covering:

- concepts actually learned
- concepts still unclear
- code that best demonstrates the internal principle
- demo-only parts that are not production-ready
- three interview-level questions
- three engineering practice questions
- next week's plan
- concepts the learner should restate manually
