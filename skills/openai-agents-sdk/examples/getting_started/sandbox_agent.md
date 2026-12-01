# Sandbox Agent with Manifest, Lazy Skills, Snapshots & Memory

> **Security Note**: `UnixLocalSandboxClient` is for **trusted local development** only. For untrusted prompts or multi-tenant workloads, swap `UnixLocalSandboxClient` for `DockerSandboxClient` (`pip install "openai-agents[docker]"`) or a hosted sandbox client.

## Python (`openai-agents`)

```python
import asyncio
from pathlib import Path
import tempfile

from agents import Runner, SQLiteSession
from agents.run import RunConfig
from agents.sandbox import (
    LocalSnapshotSpec,
    Manifest,
    MemoryGenerateConfig,
    MemoryLayoutConfig,
    SandboxAgent,
    SandboxRunConfig,
)
from agents.sandbox.capabilities import (
    Capabilities,
    LocalDirLazySkillSource,
    Memory,
    Skills,
)
from agents.sandbox.entries import LocalDir
from agents.sandbox.sandboxes.unix_local import UnixLocalSandboxClient

WORKSPACE_REPO = Path("./sample_repo").resolve()
SKILLS_DIR = Path("./agent_skills").resolve()


def build_engineer_agent() -> SandboxAgent[None]:
    return SandboxAgent(
        name="Sandbox Engineer",
        model="gpt-5.6-sol",
        instructions=(
            "Inspect repo/ first, run the test suite before and after changes, "
            "and report the exact verification command and result."
        ),
        default_manifest=Manifest(entries={"repo": LocalDir(src=WORKSPACE_REPO)}),
        capabilities=Capabilities.default()
        + [
            Skills(
                lazy_from=LocalDirLazySkillSource(source=LocalDir(src=SKILLS_DIR))
            ),
            Memory(
                layout=MemoryLayoutConfig(
                    memories_dir="memories/engineer",
                    sessions_dir="sessions/engineer",
                ),
                generate=MemoryGenerateConfig(
                    max_raw_memories_for_consolidation=128,
                    extra_prompt="Record build commands, test quirks, and repo conventions.",
                ),
            ),
        ],
    )


async def main() -> None:
    agent = build_engineer_agent()
    client = UnixLocalSandboxClient()
    conversation = SQLiteSession("sandbox-task-001")

    with tempfile.TemporaryDirectory(prefix="sandbox-snap-") as snap_dir:
        sandbox = await client.create(
            manifest=agent.default_manifest,
            snapshot=LocalSnapshotSpec(base_path=Path(snap_dir)),
        )
        async with sandbox:
            run_config = RunConfig(
                sandbox=SandboxRunConfig(session=sandbox),
                workflow_name="Sandbox Engineering Session",
            )
            first = await Runner.run(
                agent,
                "Inspect repo/ and run existing tests.",
                session=conversation,
                run_config=run_config,
            )
            print(first.final_output)

            second = await Runner.run(
                agent,
                "Fix the failing test and re-run verification.",
                session=conversation,
                run_config=run_config,
            )
            print(second.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

## TypeScript (`@openai/agents`)

```typescript
import { run } from '@openai/agents';
import { SandboxAgent, Manifest } from '@openai/agents/sandbox';
import { UnixLocalSandboxClient } from '@openai/agents/sandbox/local';
import path from 'node:path';

const agent = new SandboxAgent({
  name: 'Sandbox Engineer',
  model: 'gpt-5.6-sol',
  instructions:
    'Inspect repo/ before editing files and report the exact verification command you ran.',
  defaultManifest: new Manifest({
    entries: {
      repo: { type: 'localDir', src: path.resolve('./sample_repo') },
    },
  }),
});

const result = await run(agent, 'Inspect repo/ and summarize the test setup.', {
  sandbox: {
    client: new UnixLocalSandboxClient(),
  },
});

console.log(result.finalOutput);
```
