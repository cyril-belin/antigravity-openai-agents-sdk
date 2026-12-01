# Hooks & Guardrails (Blocking Input, Tool Guardrails & Lifecycle Telemetry)

## Python (`openai-agents`)

```python
import asyncio
import json
from typing import Any

from agents import (
    Agent,
    GuardrailFunctionOutput,
    InputGuardrailTripwireTriggered,
    RunContextWrapper,
    RunHooks,
    Runner,
    TResponseInputItem,
    ToolGuardrailFunctionOutput,
)
from agents.decorators import input_guardrail, tool, tool_input_guardrail


@input_guardrail(run_in_parallel=False)
async def block_secret_exfiltration(
    ctx: RunContextWrapper[None],
    agent: Agent[None],
    input: str | list[TResponseInputItem],
) -> GuardrailFunctionOutput:
    text = input if isinstance(input, str) else str(input)
    flagged = "api_key" in text.lower() or "sk-" in text.lower()
    return GuardrailFunctionOutput(
        output_info={"reason": "Secret request blocked" if flagged else "ok"},
        tripwire_triggered=flagged,
    )


@tool_input_guardrail
def validate_sql_readonly(data: Any) -> ToolGuardrailFunctionOutput:
    args = json.loads(data.context.tool_arguments or "{}")
    query = str(args.get("sql", "")).strip().upper()
    if not query.startswith("SELECT "):
        return ToolGuardrailFunctionOutput.reject_content(
            "Only read-only SELECT queries are permitted."
        )
    return ToolGuardrailFunctionOutput.allow()


@tool(tool_input_guardrails=[validate_sql_readonly])
def run_query(sql: str) -> str:
    """Execute a read-only analytics query."""
    return f"Executed: {sql}"


class TelemetryHooks(RunHooks[None]):
    async def on_agent_start(self, context: RunContextWrapper[None], agent: Agent[None]) -> None:
        print(f"[hook] agent_start={agent.name}")

    async def on_agent_end(
        self, context: RunContextWrapper[None], agent: Agent[None], output: Any
    ) -> None:
        u = context.usage
        print(f"[hook] agent_end={agent.name} tokens={u.total_tokens} requests={u.requests}")


async def main() -> None:
    agent = Agent(
        name="Analytics Assistant",
        instructions="Use run_query for read-only SQL analytics.",
        tools=[run_query],
        input_guardrails=[block_secret_exfiltration],
    )

    try:
        res = await Runner.run(
            agent,
            "Count active users from the users table.",
            hooks=TelemetryHooks(),
        )
        print(res.final_output)
    except InputGuardrailTripwireTriggered as exc:
        print("Blocked by input guardrail:", exc.guardrail_result.output.output_info)


if __name__ == "__main__":
    asyncio.run(main())
```

## TypeScript (`@openai/agents`)

```typescript
import {
  Agent,
  InputGuardrail,
  InputGuardrailTripwireTriggered,
  run,
} from '@openai/agents';

const blockSecretExfiltration: InputGuardrail = {
  name: 'block_secret_exfiltration',
  runInParallel: false,
  execute: async ({ input }) => {
    const text = typeof input === 'string' ? input : JSON.stringify(input);
    const flagged = /api_key|sk-/i.test(text);
    return {
      outputInfo: { reason: flagged ? 'Secret request blocked' : 'ok' },
      tripwireTriggered: flagged,
    };
  },
};

const agent = new Agent({
  name: 'Analytics Assistant',
  instructions: 'Answer analytics questions concisely.',
  inputGuardrails: [blockSecretExfiltration],
});

agent.on('agent_start', (_ctx, a) => console.log(`[hook] start=${a.name}`));
agent.on('agent_end', (ctx, a) =>
  console.log(`[hook] end=${a.name} totalTokens=${ctx.usage.totalTokens}`),
);

try {
  const result = await run(agent, 'How do we compute 7-day retention?');
  console.log(result.finalOutput);
} catch (err) {
  if (err instanceof InputGuardrailTripwireTriggered) {
    console.log('Blocked:', err.result.output.outputInfo);
  } else {
    throw err;
  }
}
```
