# Testing & Production Deployment

Ship reliable agents by testing SDK orchestration **deterministically offline** in CI and isolating external I/O, secrets, and lifecycle cleanup in production.

## 1. Deterministic Offline Testing

Both Python (`agents.testing`, `agents.realtime.testing`, `agents.voice.testing`) and TypeScript (`@openai/agents/testing`, `@openai/agents/realtime/testing`) provide first-class, zero-network test doubles.

> **Always disable tracing in unit tests** (`RunConfig(tracing_disabled=True)`, `OPENAI_AGENTS_DISABLE_TRACING=1`, `NODE_ENV=test`, or `set_tracing_disabled(True)`) so tests never attempt network trace uploads.

### Test Double Reference

| Boundary to Test | Python (`agents.testing` / subpackages) | TypeScript (`@openai/agents/testing` / `realtime/testing`) | What It Verifies |
| --- | --- | --- | --- |
| **Agent, Tools, Handoffs, Guardrails, Hooks, Sessions** | `ScriptedModel`, `assistant_message()`, `function_call()`, `ModelStep.respond()`, `ModelStep.stream()`, `ModelStep.raise_error()` | `ScriptedModel`, `assistantMessage()`, `functionCall()`, `modelResponder()`, `modelStream()`, `modelError()` | Full SDK loop: schema validation, tool execution, handoffs, tripwires, retries, streaming, HITL approvals (`RunState.approve/reject`). |
| **Workflow Drift Detection** | `model.calls`, `model.first_call`, `model.last_call`, `model.assert_complete()` | `model.calls`, `model.firstCall`, `model.lastCall`, `model.assertComplete()` | Guarantees exact expected turn count and fails immediately if a refactor adds/skips a model call. |
| **Sandbox Agents** | `scripted_sandbox_session()` + `ScriptedModel` | `scriptedSandboxSession()` + `ScriptedModel` | Tests `SandboxAgent` orchestration without starting Docker or touching the host filesystem. |
| **Realtime Sessions** | `ScriptedRealtimeModel`, `RealtimeStep`, `RealtimeModelToolCallEvent` | `runScenario()`, `expectCall()`, `emit()`, `failNextCall()`, `disconnect()` | Tests voice tool execution, barge-in interruptions, error recovery, and disconnects deterministically. |
| **Voice Pipelines** | `ScriptedSTTModel`, `ScriptedTTSModel` (`agents.voice.testing`) | — | Tests STT -> workflow -> TTS composition without microphone or audio APIs. |

### Testing Pyramid for Agents

1. **Unit Tests (Fast, Offline, Every PR)**: Use `ScriptedModel` to exercise real tool wrappers, guardrails, handoffs, HITL interruptions, error paths, and session persistence.
2. **Contract / Integration Tests (Staging)**: Run real provider adapters (`OpenAIResponsesModel`, real MCP servers, real Docker sandboxes) against controlled test fixtures.
3. **Behavioral Evals (Scheduled / Release Gate)**: Run live models against curated task benchmarks measuring accuracy, tool-selection precision, latency, and token cost.

## 2. Production Deployment Patterns

### Stateless Web Services (FastAPI / Express / Next.js / Workers)

- **Externalize State**: Never store `SQLiteSession` in ephemeral container filesystems in multi-replica deployments. Use `RedisSession`, `SQLAlchemySession` (PostgreSQL), `EncryptedSession`, or `OpenAIConversationsSession`.
- **HITL Across HTTP Requests**: When `result.interruptions` is non-empty, serialize `result.to_state().to_json()` into your DB/cache keyed by `run_id`, return pending approval metadata to the UI, and on confirmation reconstruct `RunState.from_json(...)`, call `approve()`/`reject()`, and resume.
- **Streaming Responses**: Map `result.stream_events()` to Server-Sent Events (SSE) or WebSockets; always hook client-disconnect signals to `result.cancel()` + stream cleanup so disconnected users do not burn tokens.
- **Tracing Flush**: Call `flush_traces()` in background workers and serverless handlers (AWS Lambda, Cloud Run, Vercel Functions) before returning.
- **Timeouts & Retries**: Configure explicit HTTP client timeouts, `max_turns`, and tool-level timeouts. Treat `MaxTurnsExceeded`, `InputGuardrailTripwireTriggered`, `OutputGuardrailTripwireTriggered`, and provider rate limits (`429`) as first-class application states.
- **Zero Data Retention (ZDR)**: Disable OpenAI tracing (`OPENAI_AGENTS_DISABLE_TRACING=1`), avoid server-side storage features incompatible with ZDR, and route telemetry to your self-hosted OpenTelemetry collector via `set_trace_processors([...])`.
- **Sandbox Isolation**: In production, run `SandboxAgent` workloads inside `DockerSandboxClient` (non-root `run_as`, memory/CPU caps, restricted egress) or a hosted microVM sandbox provider — never `UnixLocalSandboxClient` for untrusted user inputs.
