# Core Architecture (Python & TypeScript)

The OpenAI Agents SDK is built around a small set of composable primitives that behave consistently across **Python** (`openai-agents`) and **TypeScript** (`@openai/agents`).

## Core Primitives

| Primitive | Python (`agents`) | TypeScript (`@openai/agents`) | Responsibility |
| --- | --- | --- | --- |
| **Agent** | `Agent[TContext]` | `Agent<TContext, TOutput>` | Declarative unit: `name`, `instructions` (static or dynamic), `model`, `model_settings`, `tools`, `handoffs`, `mcp_servers`, `input_guardrails`, `output_guardrails`, `output_type`, `hooks`. |
| **Runner** | `Runner.run` / `run_sync` / `run_streamed` | `run(agent, input, opts)` / `new Runner(config)` | Executes the agent loop until a final output is produced, a handoff completes, an interruption pauses for approval, or `max_turns` is reached. |
| **Context** | `RunContextWrapper[TContext]` | `RunContext<TContext>` | Dependency-injection container passed to tools, dynamic instructions, guardrails, and hooks. **Never sent to the LLM** — holds DB pools, auth tokens, logger instances, and `usage`. |
| **Tools** | `@tool` / `@function_tool`, hosted tools (`WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool`, `ImageGenerationTool`, `HostedMCPTool`, `ShellTool`, `ApplyPatchTool`, `ComputerTool`) | `tool({ name, description, parameters: z.object(...), execute })`, hosted tools (`webSearchTool`, `fileSearchTool`, `hostedMcpTool`, `codeInterpreterTool`, `imageGenerationTool`, `computerTool`, `shellTool`, `applyPatchTool`) | Capabilities invoked by the model. Schemas are generated automatically from Python type hints / docstrings or Zod v4 schemas. |
| **Results & State** | `RunResult`, `RunResultStreaming`, `RunState` | `RunResult`, `StreamedRunResult`, `RunState` | Expose `final_output` / `finalOutput`, `last_agent` / `lastAgent`, `to_input_list()`, `interruptions`, `to_state()` / `state`, `raw_responses`, and aggregated `usage`. |

## The Agent Loop

Every `Runner` execution follows a deterministic loop:

1. **Input Guardrails** run on the starting agent's input (in parallel by default, or blocking with `run_in_parallel=False`).
2. **Model Invocation**: The SDK resolves the agent's model (agent-level `model` -> `RunConfig.model` -> `OPENAI_DEFAULT_MODEL` -> SDK default) and sends system/developer `instructions`, conversation history, tool definitions, and handoff definitions.
3. **Branching on Model Output**:
   - **Final output** (text or validated `output_type` schema) with no pending tool calls -> run **Output Guardrails** on the final agent -> terminate and return `RunResult`.
   - **Handoff call** -> switch active `Agent` to the target specialist, optionally filter/transform history via `input_filter`, and continue the loop.
   - **Tool calls** -> run tool input guardrails / approval checks -> if approval is required, pause and return `result.interruptions` -> execute tools -> run tool output guardrails -> append tool outputs and continue the loop.
4. **Loop Guards**: If the iteration count exceeds `max_turns` (default `10`), the runner raises `MaxTurnsExceeded`.

## Structured Outputs (`output_type` / `outputType`)

- **Python**: Pass a Pydantic `BaseModel`, dataclass, `TypedDict`, or `AgentOutputSchema(MyModel, strict_json_schema=True)` to `Agent(output_type=...)`. `result.final_output` is validated and typed as `MyModel`.
- **TypeScript**: Pass a Zod v4 schema (`z.object({...})`) to `new Agent({ outputType: MySchema })`. `result.finalOutput` is statically inferred and validated at runtime.
- **Tool Use Behavior**: Control whether tool outputs immediately finish the run or loop back to the LLM via `tool_use_behavior` (`"run_llm_again"`, `"stop_on_first_tool"`, `StopAtTools(stop_at_tool_names=[...])`, or a custom callable).

## Dynamic Instructions & Agent Cloning

- **Dynamic Instructions**: Pass a function `(ctx: RunContextWrapper[T], agent: Agent[T]) -> str` (sync or async) to inject per-user state, locale, or feature flags at runtime without rebuilding the agent.
- **Cloning**: Use `agent.clone(model=..., instructions=..., tools=...)` to derive specialized variants cleanly without mutating the base definition.
- **Checkpointing (`RunState`)**: Call `result.to_state()` to capture a serializable checkpoint (`state.to_json()` / `RunState.from_json(...)`) for human-in-the-loop approvals, distributed workers, or adding staged user input (`state.add_input(...)`) before resuming.
