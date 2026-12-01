# Quickstart: Basic Agent, Structured Output & Streaming

## Python (`openai-agents`)

### Basic Agent with Function Tool & Structured Output

```python
import asyncio
from pydantic import BaseModel

from agents import Agent, Runner
from agents.decorators import tool


class WeatherBrief(BaseModel):
    city: str
    summary: str
    recommended_gear: list[str]


@tool
def lookup_weather(city: str) -> str:
    """Return current weather conditions for a city."""
    return f"{city}: 14C, light rain, wind 18 km/h"


async def main() -> None:
    agent = Agent(
        name="Weather Advisor",
        instructions="Check the weather with lookup_weather and return a concise WeatherBrief.",
        tools=[lookup_weather],
        output_type=WeatherBrief,
    )
    result = await Runner.run(agent, "What should I wear in Lyon today?")
    brief: WeatherBrief = result.final_output
    print(brief.model_dump_json(indent=2))


if __name__ == "__main__":
    asyncio.run(main())
```

### Token-by-Token Streaming

```python
import asyncio
from openai.types.responses import ResponseTextDeltaEvent
from agents import Agent, Runner


async def main() -> None:
    agent = Agent(name="Stream Writer", instructions="Answer concisely in 3 bullet points.")
    result = Runner.run_streamed(agent, "Explain why prompt caching reduces latency.")

    async for event in result.stream_events():
        if event.type == "raw_response_event" and isinstance(event.data, ResponseTextDeltaEvent):
            print(event.data.delta, end="", flush=True)
    print()


if __name__ == "__main__":
    asyncio.run(main())
```

## TypeScript (`@openai/agents`)

### Basic Agent, Tool & Zod Structured Output

```typescript
import { Agent, run, tool } from '@openai/agents';
import { z } from 'zod';

const WeatherBrief = z.object({
  city: z.string(),
  summary: z.string(),
  recommendedGear: z.array(z.string()),
});

const lookupWeather = tool({
  name: 'lookup_weather',
  description: 'Return current weather conditions for a city.',
  parameters: z.object({ city: z.string() }),
  execute: async ({ city }) => `${city}: 14C, light rain, wind 18 km/h`,
});

const agent = new Agent({
  name: 'Weather Advisor',
  instructions: 'Check the weather with lookup_weather and return a concise brief.',
  tools: [lookupWeather],
  outputType: WeatherBrief,
});

const result = await run(agent, 'What should I wear in Lyon today?');
console.log(result.finalOutput);
```

### Streaming Text

```typescript
import { Agent, run } from '@openai/agents';

const agent = new Agent({
  name: 'Stream Writer',
  instructions: 'Answer concisely in 3 bullet points.',
});

const stream = await run(agent, 'Explain why prompt caching reduces latency.', {
  stream: true,
});

for await (const chunk of stream.toTextStream()) {
  process.stdout.write(chunk);
}
await stream.completed;
console.log();
```
