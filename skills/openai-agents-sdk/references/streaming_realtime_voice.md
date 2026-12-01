# Streaming, Realtime API & Voice Agents

The OpenAI Agents SDK supports three real-time interaction modalities: **text/event streaming**, **low-latency speech-to-speech Realtime agents**, and **modular STT -> Agent -> TTS voice pipelines**.

## 1. Streaming Standard Agent Runs

- **Python**: `result = Runner.run_streamed(agent, input=...)`, then iterate `async for event in result.stream_events():`.
- **TypeScript**: `const stream = await run(agent, input, { stream: true });` then `for await (const event of stream)` (or `stream.toTextStream()` for text-only output) and `await stream.completed`.

### Event Categories

1. **`raw_response_event` (`RawResponsesStreamEvent`)**: Direct Responses API events such as `ResponseTextDeltaEvent` (`response.output_text.delta`) for token-by-token UI rendering.
2. **`run_item_stream_event` (`RunItemStreamEvent`)**: High-level semantic milestones (`message_output_created`, `tool_called`, `tool_output`, `handoff_requested`, `handoff_occured`, `reasoning_item_created`).
3. **`agent_updated_stream_event`**: Emitted whenever a handoff changes the active agent.

### Completion, Approvals & Cancellation

- Always **drain the iterator to completion** — session writes, approval bookkeeping, and history compaction finalize after the last visible token arrives (`result.is_complete`).
- **Cancellation**:
  - `result.cancel()` — immediate cancellation.
  - `result.cancel(mode="after_turn")` — lets the active turn finish cleanly before stopping.
  - **Early Consumer Exit**: If your consumer breaks out of `async for` early, explicitly call `result.cancel()`, `await events.aclose()`, and drain `result.stream_events()` so background model/tool tasks do not keep running unattended.
- **Streaming + HITL**: After the stream ends, check `result.interruptions`; if non-empty, approve/reject via `result.to_state()` and resume with `Runner.run_streamed(agent, state)`.

## 2. Realtime Agents (Speech-to-Speech)

Built on the OpenAI Realtime API (e.g., `gpt-realtime-2.1`) for sub-second conversational voice with automatic barge-in / interruption detection, live tool calling, and multi-agent handoffs.

### Transport Selection (Python vs TypeScript)

| Runtime | Primary Transport | Package / Import | Typical Use Case |
| --- | --- | --- | --- |
| **Python** | Server-side **WebSocket** (no browser WebRTC transport in Python SDK) | `from agents.realtime import RealtimeAgent, RealtimeRunner` (`pip install "openai-agents[realtime]"`) | Server-side voice orchestration, telephony bridges (Twilio/SIP), backend tool execution & approvals. |
| **TypeScript (Browser)** | **WebRTC** (default in browser, automatic mic/speaker audio) | `import { RealtimeAgent, RealtimeSession } from '@openai/agents/realtime'` | Browser voice apps using ephemeral client secrets minted by your backend. |
| **TypeScript (Node / Server)** | **WebSocket** (or SIP) | `@openai/agents/realtime` (`transport: 'websocket'`) | Backend voice bots, telephony gateways, server-side audio streams. |

### Key Realtime Configuration (`audio.input` / `audio.output`)

- Prefer the nested `audio.input` / `audio.output` shape:
  - `audio.input`: `format: "pcm16"`, `transcription: {"model": "gpt-4o-mini-transcribe"}`, `turn_detection: {"type": "semantic_vad", "interrupt_response": True}`
  - `audio.output`: `format: "pcm16"`, `voice: "ash"` (or `"alloy"`, `"coral"`, `"sage"`, `"verse"`, etc.)
- **Session Lifecycle**: `session = await runner.run()`, enter `async with session:`, send text via `await session.send_message(...)` or raw PCM audio via `await session.send_audio(...)`, and handle `audio`, `history_added`, `tool_start`, `tool_end`, `audio_interrupted`, `agent_end`, and `error` events.

## 3. Modular Voice Pipelines (`VoicePipeline`, Python)

Install with `pip install "openai-agents[voice]"`. Use `VoicePipeline` when you want full control over **STT -> standard `Agent` workflow (including reasoning models, structured outputs, or non-realtime models) -> TTS**:

1. Wrap your agent(s) in `SingleAgentVoiceWorkflow(agent)` (or a custom `VoiceWorkflowBase`).
2. Construct `VoicePipeline(workflow=..., stt_model=..., tts_model=..., config=VoicePipelineConfig(...))`.
3. Feed `AudioInput(buffer=...)` or `StreamedAudioInput` into `await pipeline.run(audio_input)` and stream synthesized audio chunks from `result.stream()`.
4. Tracing automatically records `transcription_span`, `speech_span`, and `speech_group_span`.
