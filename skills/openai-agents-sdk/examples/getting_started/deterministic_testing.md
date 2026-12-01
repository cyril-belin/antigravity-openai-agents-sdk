# Deterministic Offline Testing (`ScriptedModel`)

Run fast, zero-network unit tests in CI that exercise the real SDK tool pipeline, handoffs, guardrails, and HITL approvals without calling the OpenAI API.

## Python (`pytest` + `agents.testing`)

```python
import pytest

from agents import Agent, RunConfig, Runner
from agents.decorators import tool
from agents.testing import ScriptedModel, assistant_message, function_call


@tool(needs_approval=True)
def issue_refund(order_id: str) -> str:
    """Refund a customer order."""
    return f"Refunded {order_id}"


@pytest.mark.asyncio
async def test_refund_approval_workflow() -> None:
    model = ScriptedModel(
        [
            [function_call("issue_refund", {"order_id": "ORD-77"}, call_id="call_1")],
            [assistant_message("Your refund for ORD-77 has been processed.")],
        ]
    )
    agent = Agent(name="Support", model=model, tools=[issue_refund])
    config = RunConfig(tracing_disabled=True)

    # First run pauses for approval
    paused = await Runner.run(agent, "Refund ORD-77", run_config=config)
    assert len(paused.interruptions) == 1
    assert paused.interruptions[0].tool_name == "issue_refund"

    # Approve and resume
    state = paused.to_state()
    state.approve(paused.interruptions[0])
    resumed = await Runner.run(agent, state, run_config=config)

    assert resumed.final_output == "Your refund for ORD-77 has been processed."
    assert len(model.calls) == 2
    model.assert_complete()
```

## TypeScript (`vitest` / `node:test` + `@openai/agents/testing`)

```typescript
import assert from 'node:assert/strict';
import { Agent, Runner, tool } from '@openai/agents';
import {
  ScriptedModel,
  assistantMessage,
  functionCall,
} from '@openai/agents/testing';
import { z } from 'zod';

const getWeather = tool({
  name: 'get_weather',
  description: 'Return weather for a city.',
  parameters: z.object({ city: z.string() }),
  execute: async ({ city }) => `${city}: sunny`,
});

const model = new ScriptedModel([
  [functionCall('get_weather', { city: 'Paris' }, { callId: 'call_1' })],
  [assistantMessage('It is sunny in Paris.')],
]);

const agent = new Agent({
  name: 'Weather Assistant',
  model,
  tools: [getWeather],
});

const runner = new Runner({ tracingDisabled: true });
const result = await runner.run(agent, 'What is the weather in Paris?');

assert.equal(result.finalOutput, 'It is sunny in Paris.');
assert.equal(model.calls.length, 2);
model.assertComplete();
```
