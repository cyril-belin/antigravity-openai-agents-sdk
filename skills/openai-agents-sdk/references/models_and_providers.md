# Models & Third-Party Providers

The OpenAI Agents SDK is provider-agnostic at the `Model` / `ModelProvider` layer while offering first-class support for OpenAI's **Responses API** (recommended) and **Chat Completions API**.

## 1. OpenAI Model Configuration

- **Responses API (Default & Recommended)**: `OpenAIResponsesModel` supports hosted tools (`WebSearchTool`, `FileSearchTool`, `HostedMCPTool`, `CodeInterpreterTool`, `ImageGenerationTool`), server-side state (`previous_response_id` / `conversation_id`), compaction, and WebSocket transport.
- **Chat Completions API**: `OpenAIChatCompletionsModel` is useful for legacy integrations or OpenAI-compatible third-party endpoints that only implement `/v1/chat/completions`.
- **Model Resolution Precedence**:
  1. `Agent(model=...)`
  2. `RunConfig(model=...)`
  3. `OPENAI_DEFAULT_MODEL` environment variable
  4. SDK built-in default (cost-optimized fast model such as `gpt-5.6-luna`; explicitly set frontier models such as `gpt-5.6-sol` when deeper reasoning is needed — verify latest model IDs via the bundled `openai-docs` MCP `search_openai_docs`).
- **Tuning Reasoning & Verbosity (`ModelSettings`)**:
  - Pass `ModelSettings(reasoning=Reasoning(effort="medium"), verbosity="low", max_tokens=..., temperature=..., tool_choice=...)`.
  - Use `preserve_raw_usage=True` when you need the provider's untouched usage payload in `response.raw_usage`.
- **OpenAI Decisions API**: For fast, calibrated classification (predicate / choice / score) in input guardrails, tool review, or pre-run model routing, call `AsyncOpenAI.decisions.create(...)` directly (`openai>=3.26.0,<4`). Note that direct Decisions calls are tracked outside `Runner` `Usage` and spans.

## 2. Third-Party & Local Model Providers

| Approach | Python | TypeScript | Best For |
| --- | --- | --- | --- |
| **OpenAI-Compatible Base URL** | `AsyncOpenAI(base_url=..., api_key=...)` + `OpenAIChatCompletionsModel` or `set_default_openai_client(...)` | `new OpenAI({ baseURL, apiKey })` + `setDefaultOpenAIClient(...)` + `setDefaultOpenAIAPI('chat_completions')` | Ollama, LM Studio, vLLM, Groq, Together, Fireworks, DeepSeek, Azure OpenAI. |
| **LiteLLM Adapter** | `pip install "openai-agents[litellm]"` -> `LitellmModel(model="anthropic/claude-...", api_key=...)` | Via LiteLLM Proxy as OpenAI-compatible base URL | Routing across 100+ providers (Anthropic, Gemini, Bedrock, Vertex, Cohere) with unified model strings. |
| **any-llm Adapter** | `pip install "openai-agents[any-llm]"` -> `AnyLLMModel(...)` | — | Lightweight Python multi-provider adapter with automatic usage propagation. |
| **Vercel AI SDK Adapter** | — | `@openai/agents-extensions` (`aisdk(anthropic('...'))`) | Native TypeScript integration with `@ai-sdk/*` providers (Anthropic, Google, Bedrock, etc.). |
| **Custom `ModelProvider`** | Subclass `ModelProvider` and pass to `RunConfig(model_provider=...)` | Implement `ModelProvider` and pass to `new Runner({ modelProvider })` | Mixing multiple providers in one multi-agent workflow (e.g., fast triage model + frontier coding model). |

## 3. Multi-Provider Caveats & Checklist

1. **Hosted Tools**: OpenAI hosted tools (`WebSearchTool`, `HostedMCPTool`, `FileSearchTool`) require OpenAI's Responses API; use function tools or local MCP servers (`MCPServerStreamableHttp` / `MCPServerStdio`) when running on third-party models.
2. **Usage Reporting**: Some third-party Chat Completions backends omit token counts during streaming unless you set `ModelSettings(include_usage=True)`.
3. **Tracing**: If `OPENAI_API_KEY` is not set (or you do not want traces sent to OpenAI), disable OpenAI tracing (`set_tracing_disabled(True)` / `OPENAI_AGENTS_DISABLE_TRACING=1`) or configure a custom `TracingProcessor` (OpenTelemetry, Langfuse, Braintrust, Arize, etc.).
4. **Structured Outputs**: Not all third-party models support strict JSON Schema mode; test `output_type` / `outputType` against your target provider early.
