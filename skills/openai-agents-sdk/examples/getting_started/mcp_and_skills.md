# MCP Integrations & Lazy Agent Skills

## Python (`openai-agents`)

### 1. Local Streamable HTTP MCP Server (OpenAI Developer Docs MCP)

```python
import asyncio
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp, create_static_tool_filter


async def main() -> None:
    async with MCPServerStreamableHttp(
        name="openai-docs",
        params={"url": "https://developers.openai.com/mcp"},
        cache_tools_list=True,
        tool_filter=create_static_tool_filter(
            allowed_tool_names=["search_openai_docs", "fetch_openai_doc"]
        ),
    ) as docs_server:
        agent = Agent(
            name="OpenAI Docs Assistant",
            instructions="Use the openai-docs MCP tools to verify exact OpenAI API details before answering.",
            mcp_servers=[docs_server],
            mcp_config={
                "convert_schemas_to_strict": True,
                "include_server_in_tool_names": True,
            },
        )
        result = await Runner.run(agent, "Summarize the Responses API streaming event types.")
        print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

### 2. Hosted MCP Tool (Responses API)

```python
import asyncio
from agents import Agent, HostedMCPTool, Runner


async def main() -> None:
    agent = Agent(
        name="Hosted Docs Agent",
        instructions="Use the hosted OpenAI Docs MCP server to answer questions accurately.",
        tools=[
            HostedMCPTool(
                tool_config={
                    "type": "mcp",
                    "server_label": "openai_docs",
                    "server_url": "https://developers.openai.com/mcp",
                    "require_approval": "never",
                }
            )
        ],
    )
    result = await Runner.run(agent, "What tools does the OpenAI Docs MCP server expose?")
    print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

### 3. Stdio MCP Server

```python
import asyncio
from agents import Agent, Runner
from agents.mcp import MCPServerStdio


async def main() -> None:
    async with MCPServerStdio(
        name="local-fs",
        params={"command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "./docs"]},
        cache_tools_list=True,
    ) as fs_server:
        agent = Agent(
            name="Docs Reader",
            instructions="Read files from the local docs folder and summarize them.",
            mcp_servers=[fs_server],
        )
        result = await Runner.run(agent, "List the markdown files in ./docs.")
        print(result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

## TypeScript (`@openai/agents`)

### Streamable HTTP MCP Server

```typescript
import { Agent, MCPServerStreamableHttp, run } from '@openai/agents';

const docsServer = new MCPServerStreamableHttp({
  url: 'https://developers.openai.com/mcp',
  name: 'openai-docs',
  cacheToolsList: true,
});

await docsServer.connect();
try {
  const agent = new Agent({
    name: 'OpenAI Docs Assistant',
    instructions: 'Use the openai-docs MCP tools to answer accurately.',
    mcpServers: [docsServer],
  });
  const result = await run(agent, 'How do I configure streaming in the Responses API?');
  console.log(result.finalOutput);
} finally {
  await docsServer.close();
}
```
