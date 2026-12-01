# OpenAI Agents SDK Plugin for Google Antigravity (`openai-agents-sdk`)

Native **Google Antigravity** plugin providing progressive-disclosure expertise for the **OpenAI Agents SDK** in both **Python** (`openai-agents`) and **TypeScript/JavaScript** (`@openai/agents`), paired with OpenAI's official live documentation MCP server (`https://developers.openai.com/mcp`).

## Installation

### Global Installation (All Workspaces)

```bash
git clone https://github.com/cyril-belin/antigravity-openai-agents-sdk.git ~/.gemini/config/plugins/openai-agents-sdk
```

Antigravity automatically discovers and enables the plugin on the next turn. Manage it anytime from Antigravity's **Customizations -> Plugins** page.

### Workspace Installation (Single Project)

```bash
git clone https://github.com/cyril-belin/antigravity-openai-agents-sdk.git .agents/plugins/openai-agents-sdk
```

## What's Included

- **Progressive-Disclosure Skill (`skills/openai-agents-sdk/SKILL.md`)** — mirrors the architecture of the official `google-antigravity-sdk` skill:
  - Installation, runtime checks (Python `>= 3.10`, Node.js `>= 22` / Deno / Bun), and authentication setup
  - Routing table across **10 specialized reference guides** and **9 runnable Python & TypeScript example sets**
- **Official OpenAI Docs MCP (`mcp_config.json`)**:
  - Connects directly to `https://developers.openai.com/mcp` (`openai-docs-mcp`, Streamable HTTP, no API key required)
  - Eager tools: `search_openai_docs`, `fetch_openai_doc`
  - On-demand tools: `list_openai_docs`, `list_api_endpoints`, `get_openapi_spec`

## Coverage

| Domain | Reference | Runnable Examples (Py + TS) |
| --- | --- | --- |
| Core Primitives (`Agent`, `Runner`, `Context`, `output_type`, `RunState`) | `references/architecture.md` | `examples/getting_started/quickstart.md` |
| Multi-Agent Orchestration, Handoffs & Subagents (`as_tool()`) | `references/multi_agent_handoffs.md` | `examples/getting_started/multi_agent_handoffs.md` |
| MCP (`HostedMCPTool`, Streamable HTTP, SSE, stdio) & Agent Skills | `references/mcp_and_skills.md` | `examples/getting_started/mcp_and_skills.md` |
| Sandbox Agents (`SandboxAgent`, `Manifest`, `Capabilities`, Docker/Local) | `references/sandbox_agents.md` | `examples/getting_started/sandbox_agent.md` |
| Sessions (`SQLite`, `Redis`, `SQLAlchemy`, `Encrypted`, Compaction) & Memory | `references/sessions_and_memory.md` | `examples/getting_started/sessions_and_hitl.md` |
| Hooks (`RunHooks`/`AgentHooks`), Guardrails & HITL Approvals | `references/hooks_and_guardrails.md` | `examples/getting_started/hooks_and_guardrails.md` |
| Streaming, Cancellation, Realtime API & Voice Pipelines | `references/streaming_realtime_voice.md` | `examples/getting_started/realtime_and_voice.md` |
| Models (Responses, Chat Completions, Decisions) & Third-Party Providers | `references/models_and_providers.md` | `examples/getting_started/custom_models_and_costs.md` |
| Observability, Tracing, OpenTelemetry, Evals & Token/Cost Management | `references/observability_evals_costs.md` | `examples/getting_started/custom_models_and_costs.md` |
| Deterministic Offline Testing (`ScriptedModel`) & Production Deployment | `references/testing_and_deployment.md` | `examples/getting_started/deterministic_testing.md` |

## License & Attribution

**MIT License** — see [LICENSE](./LICENSE).

All skill instructions, reference guides, examples, and assets in this plugin are **100% originally authored** for Google Antigravity based on public OpenAI documentation and the MIT-licensed SDK repositories [`openai/openai-agents-python`](https://github.com/openai/openai-agents-python) and [`openai/openai-agents-js`](https://github.com/openai/openai-agents-js). No content or assets were copied from proprietary plugin bundles.
