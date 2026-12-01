# Multi-Agent Orchestration: Handoffs & Agents-as-Tools

This example combines **handoffs** (decentralized routing to specialists) and **agents-as-tools** (bounded subagent delegation where the manager keeps control).

## Python (`openai-agents`)

```python
import asyncio
from pydantic import BaseModel

from agents import Agent, RunContextWrapper, Runner, handoff
from agents.extensions import handoff_filters
from agents.extensions.handoff_prompt import prompt_with_handoff_instructions


class EscalationPayload(BaseModel):
    reason: str
    priority: str


async def log_escalation(ctx: RunContextWrapper[None], data: EscalationPayload) -> None:
    print(f"[audit] Escalating ({data.priority}): {data.reason}")


policy_researcher = Agent(
    name="Policy Researcher",
    instructions="Answer factual questions about refund windows and SLA rules in 2 sentences.",
)

billing_specialist = Agent(
    name="Billing Specialist",
    handoff_description="Handles invoice disputes, refunds, and subscription billing.",
    instructions=prompt_with_handoff_instructions(
        "Resolve billing issues directly. Use check_policy when you need exact SLA rules."
    ),
    tools=[
        policy_researcher.as_tool(
            tool_name="check_policy",
            tool_description="Consult refund and SLA policy rules.",
        )
    ],
)

technical_specialist = Agent(
    name="Technical Specialist",
    handoff_description="Handles API errors, SDK bugs, and integration issues.",
    instructions=prompt_with_handoff_instructions(
        "Diagnose technical issues and propose concrete reproduction and fix steps."
    ),
)

triage_agent = Agent(
    name="Triage Router",
    instructions=prompt_with_handoff_instructions(
        "Route billing inquiries to Billing Specialist and technical issues to Technical Specialist."
    ),
    handoffs=[
        handoff(
            billing_specialist,
            on_handoff=log_escalation,
            input_type=EscalationPayload,
            input_filter=handoff_filters.remove_all_tools,
        ),
        technical_specialist,
    ],
)


async def main() -> None:
    result = await Runner.run(
        triage_agent,
        "I was billed twice for my Pro plan and want to know if I qualify for an instant refund.",
    )
    print(f"Final agent: {result.last_agent.name}")
    print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

## TypeScript (`@openai/agents`)

```typescript
import { Agent, handoff, run } from '@openai/agents';
import { RECOMMENDED_PROMPT_PREFIX } from '@openai/agents-core/extensions';
import { z } from 'zod';

const policyResearcher = new Agent({
  name: 'Policy Researcher',
  instructions: 'Answer factual questions about refund windows and SLA rules concisely.',
});

const billingSpecialist = new Agent({
  name: 'Billing Specialist',
  handoffDescription: 'Handles invoice disputes, refunds, and subscription billing.',
  instructions: `${RECOMMENDED_PROMPT_PREFIX}\nResolve billing issues directly. Use check_policy when needed.`,
  tools: [
    policyResearcher.asTool({
      toolName: 'check_policy',
      toolDescription: 'Consult refund and SLA policy rules.',
    }),
  ],
});

const technicalSpecialist = new Agent({
  name: 'Technical Specialist',
  handoffDescription: 'Handles API errors and SDK bugs.',
  instructions: `${RECOMMENDED_PROMPT_PREFIX}\nDiagnose technical issues with concrete steps.`,
});

const triageAgent = new Agent({
  name: 'Triage Router',
  instructions: `${RECOMMENDED_PROMPT_PREFIX}\nRoute billing questions to Billing Specialist and bugs to Technical Specialist.`,
  handoffs: [
    handoff(billingSpecialist, {
      inputType: z.object({ reason: z.string(), priority: z.string() }),
      onHandoff: async (_ctx, input) => {
        console.log(`[audit] Escalating (${input?.priority}): ${input?.reason}`);
      },
    }),
    technicalSpecialist,
  ],
});

const result = await run(
  triageAgent,
  'I was billed twice for my Pro plan and need a refund.',
);
console.log('Final agent:', result.lastAgent?.name);
console.log(result.finalOutput);
```
