# Third-Party Models & Token/Cost Budget Enforcement

## Python (`openai-agents`)

### 1. OpenAI-Compatible Local Server (Ollama / vLLM / LM Studio)

```python
import asyncio
from openai import AsyncOpenAI
from agents import Agent, ModelSettings, OpenAIChatCompletionsModel, RunConfig, Runner


async def main() -> None:
    local_client = AsyncOpenAI(
        base_url="http://localhost:11434/v1",
        api_key="ollama",  # required by client constructor, ignored by Ollama
    )
    local_model = OpenAIChatCompletionsModel(
        model="qwen2.5:14b",
        openai_client=local_client,
    )
    agent = Agent(
        name="Local Assistant",
        instructions="Reply concisely.",
        model=local_model,
        model_settings=ModelSettings(include_usage=True),
    )

    result = await Runner.run(
        agent,
        "List 3 benefits of running models locally.",
        run_config=RunConfig(tracing_disabled=True),
    )
    print(result.final_output)
    print("Tokens:", result.context_wrapper.usage.total_tokens)


if __name__ == "__main__":
    asyncio.run(main())
```

### 2. LiteLLM Multi-Provider + Per-Request Cost & Token Budget Hook

Install: `pip install "openai-agents[litellm]"`

```python
import asyncio
from typing import Any
from agents import Agent, ModelSettings, RunContextWrapper, RunHooks, Runner, RunConfig
from agents.extensions.models.litellm_model import LitellmModel


class TokenBudgetExceeded(RuntimeError):
    pass


class BudgetGuardHooks(RunHooks[None]):
    def __init__(self, max_total_tokens: int) -> None:
        self.max_total_tokens = max_total_tokens

    async def on_llm_end(
        self, context: RunContextWrapper[None], agent: Agent[None], response: Any
    ) -> None:
        total = context.usage.total_tokens
        if total > self.max_total_tokens:
            raise TokenBudgetExceeded(
                f"Run exceeded token budget: {total} > {self.max_total_tokens}"
            )


async def main() -> None:
    agent = Agent(
        name="Multi-Provider Analyst",
        instructions="Summarize key risks in 3 concise bullets.",
        model=LitellmModel(model="anthropic/claude-sonnet-4-5"),
        model_settings=ModelSettings(include_usage=True, max_tokens=400),
    )

    result = await Runner.run(
        agent,
        "What are the main operational risks of unguarded tool execution?",
        max_turns=4,
        hooks=BudgetGuardHooks(max_total_tokens=4000),
        run_config=RunConfig(tracing_disabled=True),
    )

    usage = result.context_wrapper.usage
    print(result.final_output)
    print(f"Requests: {usage.requests} | Input: {usage.input_tokens} | Output: {usage.output_tokens}")
    for idx, entry in enumerate(usage.request_usage_entries, start=1):
        print(f"  Req #{idx}: in={entry.input_tokens}, out={entry.output_tokens}")


if __name__ == "__main__":
    asyncio.run(main())
```

## TypeScript (`@openai/agents`)

### Custom OpenAI-Compatible Provider + Usage Reporting

```typescript
import OpenAI from 'openai';
import {
  Agent,
  OpenAIChatCompletionsModel,
  Runner,
} from '@openai/agents';

const localClient = new OpenAI({
  baseURL: 'http://localhost:11434/v1',
  apiKey: 'ollama',
});

const agent = new Agent({
  name: 'Local Assistant',
  instructions: 'Reply concisely.',
  model: new OpenAIChatCompletionsModel(localClient, 'qwen2.5:14b'),
});

const runner = new Runner({ tracingDisabled: true });
const result = await runner.run(agent, 'Explain token budgeting in 2 sentences.', {
  maxTurns: 4,
});

console.log(result.finalOutput);
console.log('Usage:', result.state.usage);
```
