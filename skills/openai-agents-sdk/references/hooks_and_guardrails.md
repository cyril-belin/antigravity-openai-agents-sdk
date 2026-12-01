# Hooks, Guardrails & Human-in-the-Loop Approvals

The OpenAI Agents SDK provides three complementary control layers: **Guardrails** (policy validation and tripwires), **Hooks** (lifecycle observability and custom side effects), and **Human-in-the-Loop Approvals** (explicit pause/resume gates on sensitive tool calls).

## 1. Guardrails & Workflow Boundaries

| Guardrail Type | Where Attached | When It Runs | Tripwire Exception |
| --- | --- | --- | --- |
| **Input Guardrail** (`@input_guardrail`) | `Agent.input_guardrails` | Only on the **first** agent in a run (initial user input). | `InputGuardrailTripwireTriggered` |
| **Output Guardrail** (`@output_guardrail`) | `Agent.output_guardrails` | Only on the **last** agent producing the final output. | `OutputGuardrailTripwireTriggered` |
| **Tool Input Guardrail** (`@tool_input_guardrail`) | `FunctionTool` or local MCP server | Before **every** invocation of that tool; can allow, skip/replace output, or tripwire. | `ToolInputGuardrailTripwireTriggered` |
| **Tool Output Guardrail** (`@tool_output_guardrail`) | `FunctionTool` or local MCP server | After **every** invocation of that tool; can allow, replace output, or tripwire. | `ToolOutputGuardrailTripwireTriggered` |

### Execution Modes & Cost Control

- **Parallel (default, `run_in_parallel=True`)**: Input guardrail runs concurrently with the main agent for lowest latency. Risk: if the tripwire fires, the main agent may already have consumed tokens or started tool calls.
- **Blocking (`run_in_parallel=False`)**: Input guardrail finishes **before** the main agent starts. Prevents token spend and tool side effects on blocked inputs — recommended for security checks, prompt-injection filters, and cost protection.
- **Fast Classifiers**: Guardrails can invoke a lightweight model, deterministic regex/PII checks, or the native OpenAI **Decisions API** (`AsyncOpenAI.decisions.create(...)`) instead of a full sub-agent.
- **Output Tripwire Sanitization**: When an output tripwire rejects a candidate final answer, the runner excludes the rejected output from the `Session` while preserving replay-valid completed tool calls. For terminal tool outputs (`tool_use_behavior="stop_on_first_tool"`), customize the data-free placeholder via `RunConfig(output_guardrail_blocked_message=...)`.

## 2. Lifecycle Hooks (`RunHooks` & `AgentHooks`)

Hooks observe and react to lifecycle events without altering the core agent loop:

- **`RunHooks` (passed to `Runner.run(..., hooks=...)`)** — global across all agents in the run:
  - `on_llm_start` / `on_llm_end`
  - `on_agent_start` / `on_agent_end`
  - `on_handoff(context, from_agent, to_agent)`
  - `on_tool_start` / `on_tool_end`
- **`AgentHooks` (attached to `Agent(hooks=...)`)** — scoped to one specific agent:
  - `on_start`, `on_end`, `on_handoff`, `on_tool_start`, `on_tool_end`, `on_llm_start`, `on_llm_end`
- **TypeScript Events**: In `@openai/agents`, subscribe via `agent.on('agent_start' | 'agent_end' | 'agent_handoff' | 'agent_tool_start' | 'agent_tool_end', ...)` or `runner.on(...)`.
- Every hook receives `RunContextWrapper`, giving direct access to `context.usage` for real-time cost telemetry, structured audit logs, or custom metrics.

## 3. Human-in-the-Loop (HITL) Approvals

For sensitive actions (refunds, database mutations, emails, shell commands):

1. Mark the tool with `needs_approval=True` (or a predicate `(ctx, params, call_id) -> bool` for conditional approval).
2. Run normally (`Runner.run` or `Runner.run_streamed`). When the model invokes the tool, the run pauses cleanly and populates `result.interruptions`.
3. Inspect each interruption (`interruption.tool_name`, `interruption.arguments`), obtain user confirmation, and serialize `state = result.to_state()` if waiting asynchronously across HTTP requests or worker restarts.
4. Call `state.approve(interruption)` or `state.reject(interruption)` and resume with `Runner.run(agent, state, session=session)`.
5. **Pre-Approval Tool Guardrails**: By default, tool input guardrails run *after* approval. To validate arguments *before* prompting a human, set `RunConfig(tool_execution=ToolExecutionConfig(pre_approval_tool_input_guardrails=True))`.
