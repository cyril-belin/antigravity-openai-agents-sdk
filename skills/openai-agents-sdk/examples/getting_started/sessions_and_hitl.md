# Sessions & Human-in-the-Loop Approvals

This example combines persistent `SQLiteSession` history (with bounded retrieval via `SessionSettings`) and a sensitive tool gated by `needs_approval=True`.

## Python (`openai-agents`)

```python
import asyncio
from agents import Agent, RunConfig, Runner, SessionSettings, SQLiteSession
from agents.decorators import tool


@tool(needs_approval=True)
def refund_order(order_id: str, amount_eur: float) -> str:
    """Issue a customer refund for an order."""
    return f"Refunded {amount_eur:.2f} EUR for order {order_id}."


async def main() -> None:
    agent = Agent(
        name="Support Agent",
        instructions="Help customers with order inquiries and process refunds when requested.",
        tools=[refund_order],
    )
    session = SQLiteSession("ticket-4821", "support_sessions.db")
    run_config = RunConfig(session_settings=SessionSettings(limit=40))

    # Turn 1: normal conversation stored in SQLite
    t1 = await Runner.run(agent, "Hi, I have an issue with order ORD-902.", session=session, run_config=run_config)
    print("Turn 1:", t1.final_output)

    # Turn 2: triggers tool approval interruption
    t2 = await Runner.run(agent, "Please refund 29.00 EUR on ORD-902.", session=session, run_config=run_config)

    if t2.interruptions:
        state = t2.to_state()
        for interruption in t2.interruptions:
            print(f"[approval required] {interruption.tool_name}({interruption.arguments})")
            # In a web API, serialize state.to_json() and wait for operator confirmation.
            state.approve(interruption)

        resumed = await Runner.run(agent, state, session=session, run_config=run_config)
        print("Turn 2 (resumed):", resumed.final_output)
    else:
        print("Turn 2:", t2.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

## TypeScript (`@openai/agents`)

```typescript
import { Agent, MemorySession, run, tool } from '@openai/agents';
import { z } from 'zod';

const refundOrder = tool({
  name: 'refund_order',
  description: 'Issue a customer refund for an order.',
  parameters: z.object({
    orderId: z.string(),
    amountEur: z.number(),
  }),
  needsApproval: true,
  execute: async ({ orderId, amountEur }) =>
    `Refunded ${amountEur.toFixed(2)} EUR for order ${orderId}.`,
});

const agent = new Agent({
  name: 'Support Agent',
  instructions: 'Help customers with orders and process refunds when requested.',
  tools: [refundOrder],
});

const session = new MemorySession();

let result = await run(agent, 'Please refund 29 EUR on order ORD-902.', { session });

while (result.interruptions.length > 0) {
  for (const interruption of result.interruptions) {
    console.log('[approval required]', interruption.rawItem);
    result.state.approve(interruption);
  }
  result = await run(agent, result.state, { session });
}

console.log(result.finalOutput);
```
