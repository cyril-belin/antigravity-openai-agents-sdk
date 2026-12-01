# Multi-Agent Orchestration, Handoffs & Autonomous Subagents

The OpenAI Agents SDK supports three complementary multi-agent patterns. Choose the simplest pattern that satisfies ownership, latency, and auditability requirements.

## Pattern Selection Matrix

| Pattern | Mechanism | Control Flow | Best Used When |
| --- | --- | --- | --- |
| **Agents as Tools (Manager / Subagents)** | `specialist.as_tool(tool_name=..., tool_description=...)` (Py) / `specialist.asTool({...})` (TS) | Manager keeps control, calls subagents as bounded tools, synthesizes final reply. | One agent owns the user-facing response, combines multiple specialists, or enforces unified guardrails and tone. |
| **Handoffs (Decentralized Routing)** | `handoffs=[specialist]` or `handoff(specialist, on_handoff=..., input_type=..., input_filter=...)` | Triage agent transfers the active turn to the specialist, which responds directly to the user. | Routing itself is part of the UX, specialists need full conversation ownership, or prompt context should stay lean and focused. |
| **Code-Driven Orchestration** | `asyncio.gather` / `Promise.all`, deterministic `if/else` routing on `output_type`, evaluator-optimizer `while` loops | Application code controls sequencing, parallelism, retries, and stop conditions. | Workflows require predictable cost/latency, strict business-rule branching, or parallel fan-out/fan-in. |

## Handoffs in Depth

- **Recommended Prompting**: Wrap specialist and triage instructions with `prompt_with_handoff_instructions(...)` (from `agents.extensions.handoff_prompt` in Python or `@openai/agents-core/extensions` in TypeScript) so the model understands transfer semantics reliably.
- **Structured Handoff Inputs (`input_type`)**: Require the transferring agent to emit a Pydantic/Zod payload (e.g., `EscalationReason`) passed to an `on_handoff` callback for logging, ticket creation, or context hydration.
- **History Filtering (`input_filter`)**: Strip noisy tool calls or sensitive intermediate turns before transferring to a downstream specialist (e.g., `handoff_filters.remove_all_tools`).
- **Dynamic Enablement (`is_enabled`)**: Pass a predicate `(ctx, agent) -> bool` on `handoff(...)` to conditionally expose specialists based on user tier, permissions, or feature flags.
- **Tool Guardrails Boundary**: Handoffs execute through the handoff pipeline, not the `FunctionTool` pipeline; use `on_handoff` callbacks and `RunHooks.on_handoff` for auditing/validation.

## Autonomous Subagents & Nested Delegation

When building autonomous multi-tier systems (planner -> researcher -> coder -> verifier):

- **Shared `RunContextWrapper`**: `Agent.as_tool()` forwards the parent's context object and aggregates nested token `Usage` into the parent run's `context_wrapper.usage`.
- **Bounded Execution**: Pass `max_turns` and custom `run_config` or `custom_output_extractor` to `as_tool()` so a runaway subagent cannot exhaust the parent's budget.
- **Resumable Nested Approvals**: If a subagent invokes a tool with `needs_approval=True`, the interruption bubbles up cleanly to the outer run's `result.interruptions`; approving via `result.to_state()` resumes the nested subagent seamlessly.
- **Hosted Multi-Agent & Sandbox Subagents**: For long-horizon coding or filesystem tasks, combine a coordinator `Agent` with `SandboxAgent` specialists (each with isolated `MemoryLayoutConfig` if they share a workspace).

## Evaluator-Optimizer & Parallel Patterns

- **Parallel Fan-Out**: Run independent specialists concurrently with `asyncio.gather(*[Runner.run(a, q) for a in agents])` (Python) or `Promise.all(...)` (TypeScript), then feed their outputs into a synthesizer agent.
- **Evaluator-Optimizer Loop**: Run a generator agent, pass its output to a structured-output evaluator agent (`score: Literal["pass", "needs_improvement"]`, `feedback: str`), and loop up to `N` iterations until `pass`.
- **Graph Visualization (Python)**: Install `openai-agents[viz]` and call `draw_graph(triage_agent)` to render a Graphviz diagram of agents, tools, and handoffs for architecture reviews.
