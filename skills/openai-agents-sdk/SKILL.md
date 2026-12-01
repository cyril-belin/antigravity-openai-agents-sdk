---
name: openai-agents-sdk
description: "Design, implement, test, and deploy autonomous AI agents and multi-agent systems using the OpenAI Agents SDK in Python (openai-agents) and TypeScript (@openai/agents). ACTIVATE this skill when the user wants to build, configure, orchestrate, sandbox, test, or troubleshoot OpenAI Agents SDK workflows, MCP tools, guardrails, sessions, Realtime/voice agents, or third-party model adapters."
---

# OpenAI Agents SDK

## Installation & Setup

Before implementing any OpenAI Agents SDK workflow, verify the target runtime, dependencies, and credentials:

-   **Identify Runtime & Language**: Confirm whether the project targets **Python (`>= 3.10`)** or **TypeScript / Node.js (`>= 22`, Deno, or Bun)** (or both).
-   **Check & Install Packages**:
    -   **Python**: Check `pyproject.toml` / `requirements.txt` for `openai-agents`. Install with:
        -   Core: `pip install openai-agents` (or `uv add openai-agents`)
        -   Optional extras as needed: `openai-agents[voice]`, `openai-agents[realtime]`, `openai-agents[litellm]`, `openai-agents[any-llm]`, `openai-agents[redis]`, `openai-agents[sqlalchemy]`, `openai-agents[encrypt]`, `openai-agents[docker]`, `openai-agents[viz]`
    -   **TypeScript / JavaScript**: Check `package.json` for `@openai/agents` and `zod` (`^4.0.0` peer dependency). Install with:
        -   `npm install @openai/agents zod` (or `pnpm add @openai/agents zod`)
        -   Subpath entry points ship inside `@openai/agents`: `@openai/agents/sandbox`, `@openai/agents/sandbox/local`, `@openai/agents/realtime`, `@openai/agents/testing`, `@openai/agents/realtime/testing`.
-   **Authentication Setup**:
    -   **OpenAI Models (Default)**: Check for `OPENAI_API_KEY` in the environment or `.env` file.
        -   If missing, guide the user to create a key at `https://platform.openai.com/api-keys` and export `OPENAI_API_KEY` (never hardcode secrets in source code).
        -   Optional default model override: `OPENAI_DEFAULT_MODEL` (otherwise the SDK uses its built-in default model on the Responses API).
        -   Tracing is enabled by default when `OPENAI_API_KEY` is present; disable in offline tests or Zero Data Retention (ZDR) environments via `OPENAI_AGENTS_DISABLE_TRACING=1` or `RunConfig(tracing_disabled=True)`.
    -   **Third-Party / Local Providers**: When using non-OpenAI providers (LiteLLM, `any-llm`, Vercel AI SDK, Ollama, vLLM, Azure OpenAI, Bedrock, Vertex), configure the provider's API key or base URL and disable or redirect OpenAI tracing accordingly. See `references/models_and_providers.md`.
-   **Live OpenAI Documentation MCP (`openai-docs`)**:
    -   This plugin bundles the official OpenAI Developer Docs MCP server (`https://developers.openai.com/mcp`).
    -   Whenever you need to verify newly released model IDs, exact REST/Responses API schemas, rate limits, or edge-case changelog behavior, call `search_openai_docs` followed by `fetch_openai_doc` (or `list_api_endpoints` / `get_openapi_spec` for OpenAPI specs).

## Routing Table

Load only the specific references and examples needed for the user's request.

### References

-   If the user needs the core architecture and primitives (`Agent`, `Runner`, `RunConfig`, `RunContextWrapper`, structured `output_type`, `RunResult`, `RunState`) in Python and TypeScript, read `references/architecture.md`.
-   If the user needs multi-agent orchestration, autonomous subagent hierarchies, `handoffs`, `Agent.as_tool()`, or deterministic code-driven orchestration, read `references/multi_agent_handoffs.md`.
-   If the user needs Model Context Protocol (MCP) integrations (`HostedMCPTool`, `MCPServerStreamableHttp`, `MCPServerSse`, `MCPServerStdio`, tool filtering, caching, server-prefixed tool names) or Agent Skills (`Skills`, lazy loading), read `references/mcp_and_skills.md`.
-   If the user needs `SandboxAgent`, workspace `Manifest`, `Capabilities` (`Filesystem`, `Shell`, `Skills`, `Memory`, compaction), `UnixLocalSandboxClient`, Docker/hosted sandbox clients, snapshots, or security isolation boundaries, read `references/sandbox_agents.md`.
-   If the user needs conversation state and memory (`SQLiteSession`, `RedisSession`, `SQLAlchemySession`, `EncryptedSession`, `OpenAIResponsesCompactionSession`, `SessionSettings`, `session_input_callback`, or `SandboxAgent` persistent `Memory()`), read `references/sessions_and_memory.md`.
-   If the user needs lifecycle interception (`RunHooks`, `AgentHooks`), input/output/tool guardrails, blocking vs parallel execution, tripwires, or human-in-the-loop tool approvals (`needs_approval`, `interruptions`, `RunState.approve/reject`), read `references/hooks_and_guardrails.md`.
-   If the user needs token/event streaming (`Runner.run_streamed`, cancellation, early-exit cleanup), low-latency bidirectional Realtime agents (`RealtimeAgent`, `RealtimeRunner`, `RealtimeSession`, WebSocket vs WebRTC), or modular STT/TTS voice pipelines (`VoicePipeline`), read `references/streaming_realtime_voice.md`.
-   If the user needs model selection (Responses API vs Chat Completions API, GPT-5 reasoning/verbosity settings, Decisions API) or third-party/local model providers (`LitellmModel`, `AnyLLMModel`, custom `ModelProvider`, Vercel AI SDK, Ollama/vLLM), read `references/models_and_providers.md`.
-   If the user needs observability, built-in tracing, custom `TracingProcessor` / OpenTelemetry export, `flush_traces()`, evaluations (evals), or token/cost tracking (`Usage`, `request_usage_entries`, `preserve_raw_usage`, budget controls), read `references/observability_evals_costs.md`.
-   If the user needs deterministic offline unit testing (`ScriptedModel`, `scripted_sandbox_session`, `ScriptedRealtimeModel`, `ScriptedSTTModel`/`ScriptedTTSModel`) or production deployment patterns (workers, FastAPI/Node services, ZDR, retries), read `references/testing_and_deployment.md`.

### Examples

-   If the user needs a minimal working agent, structured output (Pydantic / Zod), or token streaming in Python and TypeScript, read `examples/getting_started/quickstart.md`.
-   If the user needs a multi-agent triage workflow combining `handoffs` and `Agent.as_tool()`, read `examples/getting_started/multi_agent_handoffs.md`.
-   If the user needs runnable examples for `HostedMCPTool`, local Streamable HTTP / stdio MCP servers, and lazy Agent Skills, read `examples/getting_started/mcp_and_skills.md`.
-   If the user needs a complete `SandboxAgent` setup with `Manifest`, `Capabilities`, `UnixLocalSandboxClient`, snapshots, and `Memory()`, read `examples/getting_started/sandbox_agent.md`.
-   If the user needs persistent multi-turn `SQLiteSession` state combined with human-in-the-loop approval pause/resume, read `examples/getting_started/sessions_and_hitl.md`.
-   If the user needs blocking input guardrails, tool input/output guardrails, and `RunHooks` lifecycle logging, read `examples/getting_started/hooks_and_guardrails.md`.
-   If the user needs a `RealtimeAgent` / `RealtimeSession` voice assistant or a `VoicePipeline` (STT -> Agent -> TTS) workflow, read `examples/getting_started/realtime_and_voice.md`.
-   If the user needs third-party model routing (`LitellmModel` / custom OpenAI-compatible client) and per-request token & cost budget enforcement, read `examples/getting_started/custom_models_and_costs.md`.
-   If the user needs deterministic, zero-network pytest / Vitest test suites using `ScriptedModel` and `assert_complete()`, read `examples/getting_started/deterministic_testing.md`.
