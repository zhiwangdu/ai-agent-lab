# AGENTS.md

## Project Goal

This repository is an AI Agent learning lab. The goal is to help the user understand AI Agent internals by building small, testable implementations before using higher-level frameworks.

Current phase: documentation initialization only. Do not create source code, tests, examples, package configuration, or implementation scaffolding unless the user explicitly asks for the next implementation phase.

## Learning Mode

- Prefer minimal, readable implementations over overly abstract architecture.
- After every meaningful code change, add or update tests.
- After every lesson or feature, write a short note in `lessons/`.
- Explain concepts through the code that was just changed.
- Do not hide complexity behind a framework until the from-scratch version is understood.
- When using OpenAI Agents SDK or other frameworks, compare the framework behavior with our from-scratch implementation.
- Use Chinese for user-facing explanations and lesson documents unless the user requests otherwise.
- Keep code, comments, docstrings, and public identifiers in clear English.

## Documentation-First Rules

- Keep roadmap and architecture documents aligned with the actual repository state.
- If a document mentions future files such as `src/`, `tests/`, `examples/`, or `evals/`, make it clear whether those files already exist or are planned.
- Do not claim tests pass before a test suite exists and has been run.
- Prefer concise architecture notes over speculative production design.

## Future Commands

These commands become active after the Python project skeleton is created:

- Install dependencies: `uv sync` or `pip install -e ".[dev]"`
- Run tests: `pytest -q`
- Run a lesson example: `python examples/<file>.py`
- Run evals: `python evals/run_eval.py`

## Git Workflow

- After every repository code or documentation modification, create a focused git commit and push it to the current remote branch unless the user explicitly says not to.
- Stage only files that belong to the current task.
- Do not include unrelated local changes in the commit.
- If pushing is blocked by missing remotes, authentication, or rejected refs, explain the blocker and leave the local commit intact.

## Definition of Done

A coding task is complete only when:

1. The code runs.
2. Relevant tests pass.
3. The changed files are summarized.
4. A short explanation is added under `lessons/`.
5. Open questions or trade-offs are listed.

For documentation-only tasks, completion means:

1. The requested documents exist.
2. The documents match the current repository state.
3. Future implementation work is clearly separated from current completed work.
4. Links, commands, and acceptance criteria are internally consistent.

## Code Style

- Python 3.11+
- Prefer type hints.
- Prefer small modules and explicit interfaces.
- Avoid adding production dependencies unless necessary.
- Use docstrings for important abstractions such as `AgentLoop`, `ToolRegistry`, `MemoryStore`, `Planner`, `Guardrail`, and `Evaluator`.

## Safety and Scope

- Do not call paid or external services unless explicitly requested.
- Do not commit secrets or API keys.
- Use environment variables for credentials.
- For destructive file operations, explain the risk first.
- File-writing, deletion, network access, shell execution beyond local checks, and external API calls should be treated as higher-risk capabilities in future agent examples.

## Review Priorities

When reviewing work in this repository, prioritize:

1. Whether the implementation teaches the intended AI agent concept.
2. Whether the design is unnecessarily abstract.
3. Whether termination, retry, and failure behavior are explicit.
4. Whether tools have clear permission boundaries.
5. Whether tests cover normal paths, failures, and edge cases.
6. Whether lessons explain the code accurately.
