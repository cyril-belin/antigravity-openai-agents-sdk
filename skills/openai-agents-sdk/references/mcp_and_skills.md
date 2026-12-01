# MCP Integration & Agent Skills

The OpenAI Agents SDK natively supports the **Model Context Protocol (MCP)** across hosted and local transports, as well as **Agent Skills** for progressive instruction loading in sandboxed workspaces.

## Choosing an MCP Transport

| Need | Python Class | TypeScript Class / Helper | Where Tools Execute |
| --- | --- | --- | --- |
| Public remote MCP server called directly by OpenAI Responses API | `HostedMCPTool(tool_config={...})` | `hostedMcpTool({ serverLabel, serverUrl, ... })` | OpenAI infrastructure (no local round-trip; Responses API only) |
| Remote or local Streamable HTTP MCP server | `MCPServerStreamableHttp(params={...})` | `MCPServerStreamableHttp({ url, ... })` | Your application process -> MCP server |
| Legacy HTTP + SSE MCP server | `MCPServerSse(params={...})` | `MCPServerSSE({ url, ... })` | Your application process -> MCP server |
| Local CLI / subprocess MCP server over stdin/stdout | `MCPServerStdio(params={...})` | `MCPServerStdio({ command, args, ... })` | Child process spawned by your app |

## Security & Configuration Best Practices

- **Least Privilege & Credentials**: Never embed bearer tokens in URLs; pass them via `headers={"Authorization": f"Bearer {token}"}`. Always connect only to trusted servers.
- **Approval Gates**: Require human approval for mutating MCP tools:
  - Hosted MCP: `require_approval="always"` or `{"never": {"tool_names": ["read_only_tool"]}}` inside `tool_config`.
  - Local MCP: configure approval callbacks or `tool_input_guardrails` / `tool_output_guardrails` directly on the MCP server instance.
- **Agent-Level `mcp_config` (Python)**:
  - `convert_schemas_to_strict: True` — best-effort conversion of MCP tool schemas to strict JSON Schema.
  - `include_server_in_tool_names: True` — deterministically prefixes tool names with the server name to prevent collisions across multiple MCP servers.
  - `failure_error_function` — controls whether MCP failures raise exceptions (`None`) or return model-readable error messages.
- **Tool Filtering**: Use static filters (`create_static_tool_filter(allowed_tool_names=[...], blocked_tool_names=[...])`) or dynamic callable filters `(context, tool) -> bool` to expose only the minimal surface needed by each agent.
- **Caching `list_tools()`**: Set `cache_tools_list=True` on local MCP servers whose tool catalog is static to eliminate repeated `tools/list` round-trips on every turn. Call `server.invalidate_tools_cache()` if tools change dynamically.
- **MCP Python SDK v1 vs v2**: `openai-agents` supports `mcp>=1.19.0,<3` automatically. Prefer `Authorization` headers (compatible with both v1 `httpx` and v2 `httpx2`).
- **Lifecycle**: Always manage local MCP servers with `async with server:` (Python) or `await server.connect()` + `try { ... } finally { await server.close(); }` (TypeScript) so connections and child processes shut down cleanly.

## Agent Skills (Progressive Instruction Loading)

When an agent needs domain-specific procedures, scripts, or templates without bloating the base system prompt, use the **Skills** capability on `SandboxAgent`:

- **Lazy Loading (`LocalDirLazySkillSource`)**: Host-side skill folders (each containing a `SKILL.md` with YAML frontmatter `name` & `description` plus optional `references/` and `scripts/`) are indexed by summary only. When the agent requests a skill, the SDK copies only that skill into the sandbox workspace (`skills_path`).
- **Benefits**: Keeps initial context small, prevents prompt interference across unrelated domains, and lets sandboxed agents execute bundled helper scripts safely inside their workspace.
- **Combining MCP + Skills**: Use MCP for live external APIs/data access (e.g., `https://developers.openai.com/mcp`, databases, issue trackers) and Skills for reusable engineering workflows, checklists, and domain conventions.
