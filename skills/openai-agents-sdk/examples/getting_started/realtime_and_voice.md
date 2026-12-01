# Realtime API & Voice Agents

## 1. Python Server-Side Realtime Agent (WebSocket)

Install: `pip install "openai-agents[realtime]"`

```python
import asyncio
from agents.decorators import tool
from agents.realtime import RealtimeAgent, RealtimeRunner


@tool
def get_order_status(order_id: str) -> str:
    """Look up current shipping status for an order."""
    return f"Order {order_id} is out for delivery today."


async def main() -> None:
    agent = RealtimeAgent(
        name="Voice Concierge",
        instructions="You are a concise, polite voice assistant. Answer in 1-2 short sentences.",
        tools=[get_order_status],
    )

    runner = RealtimeRunner(
        starting_agent=agent,
        config={
            "model_settings": {
                "model_name": "gpt-realtime-2.1",
                "audio": {
                    "input": {
                        "format": "pcm16",
                        "transcription": {"model": "gpt-4o-mini-transcribe"},
                        "turn_detection": {
                            "type": "semantic_vad",
                            "interrupt_response": True,
                        },
                    },
                    "output": {
                        "format": "pcm16",
                        "voice": "ash",
                    },
                },
            }
        },
    )

    session = await runner.run()
    async with session:
        await session.send_message("Check the status of order ORD-42.")
        async for event in session:
            if event.type == "audio":
                # Stream event.audio.data (PCM16 bytes) to speaker or telephony socket
                pass
            elif event.type == "history_added":
                print("History item:", event.item)
            elif event.type == "agent_end":
                break
            elif event.type == "error":
                print("Realtime error:", event.error)


if __name__ == "__main__":
    asyncio.run(main())
```

## 2. Python Modular Voice Pipeline (STT -> Agent -> TTS)

Install: `pip install "openai-agents[voice]"`

```python
import asyncio
import numpy as np

from agents import Agent
from agents.voice import AudioInput, SingleAgentVoiceWorkflow, VoicePipeline


async def main() -> None:
    agent = Agent(
        name="Voice Summarizer",
        instructions="Speak naturally and concisely. Keep replies under 2 sentences.",
    )
    pipeline = VoicePipeline(workflow=SingleAgentVoiceWorkflow(agent))

    # Replace with microphone PCM16 int16 numpy array (24kHz mono)
    dummy_pcm = np.zeros(24000, dtype=np.int16)
    result = await pipeline.run(AudioInput(buffer=dummy_pcm))

    async for event in result.stream():
        if event.type == "voice_stream_event_audio":
            # Play event.data (PCM16 numpy array)
            pass


if __name__ == "__main__":
    asyncio.run(main())
```

## 3. TypeScript Realtime Voice Agent (Browser WebRTC / Node WebSocket)

```typescript
import { RealtimeAgent, RealtimeSession } from '@openai/agents/realtime';
import { tool } from '@openai/agents';
import { z } from 'zod';

const getOrderStatus = tool({
  name: 'get_order_status',
  description: 'Look up current shipping status for an order.',
  parameters: z.object({ orderId: z.string() }),
  execute: async ({ orderId }) => `Order ${orderId} is out for delivery today.`,
});

const agent = new RealtimeAgent({
  name: 'Voice Concierge',
  instructions: 'Be polite and concise. Reply in 1-2 short sentences.',
  tools: [getOrderStatus],
});

// In a browser, RealtimeSession defaults to WebRTC and uses an ephemeral client secret
// minted by your backend (never ship your long-lived OPENAI_API_KEY to the browser).
const session = new RealtimeSession(agent, {
  model: 'gpt-realtime-2.1',
});

await session.connect({ apiKey: process.env.OPENAI_EPHEMERAL_KEY! });
session.on('audio_interrupted', () => console.log('User barged in'));
```
