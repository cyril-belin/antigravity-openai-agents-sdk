# Sandbox Agents & Secure Execution

**Sandbox Agents** extend the standard `Agent` / `Runner` workflow with a managed filesystem workspace, sandbox-native tools, resumable sessions, and pluggable isolation backends.

## When to Use `SandboxAgent` vs Standard `Agent`

- Use a standard `Agent` with `ShellTool` or `CodeInterpreterTool` when shell/code execution is an occasional helper tool.
- Use `SandboxAgent` when workspace staging (`Manifest`), filesystem inspection/patching, persistent cross-run `Memory()`, sandbox snapshots, or strict container/hosted isolation are core to the workflow.

## Core Sandbox Primitives

| Concept | Python (`agents.sandbox`) | TypeScript (`@openai/agents/sandbox`) | Purpose |
| --- | --- | --- | --- |
| **Agent** | `SandboxAgent` | `SandboxAgent` | Agent configured with `default_manifest`, `capabilities`, `instructions`, and optional `run_as`. |
| **Manifest** | `Manifest(entries={...})` + `LocalDir`, `LocalFile`, `GitRepo`, etc. | `Manifest` with workspace entries/mounts | Declares files, repositories, and mounts staged into fresh sandbox sessions. |
| **Capabilities** | `Capabilities.default()` (`Filesystem`, `Shell`, `ApplyPatch`, compaction) + `Skills(...)` + `Memory(...)` | `capabilities` (`filesystem`, `shell`, `skills`, `memory`, compaction) | Modular sandbox-native tool bundles attached to the agent. |
| **Run Config** | `RunConfig(sandbox=SandboxRunConfig(client=..., session=..., session_state=..., snapshot=...))` | `run(agent, prompt, { sandbox: { client, session, sessionState, snapshot } })` | Decouples agent definition from where and how the sandbox executes. |

## Sandbox Clients & Security Boundaries

Choosing the right sandbox client is a **security decision**:

| Client | Availability | Isolation Level | Recommended Use |
| --- | --- | --- | --- |
| `UnixLocalSandboxClient` | Python (`agents.sandbox.sandboxes.unix_local`) & TS (`@openai/agents/sandbox/local`) | **Trusted local dev only.** In Python on macOS, uses `sandbox-exec` for filesystem restrictions without network isolation; on Linux (and in TS on macOS/Linux), commands run as host processes with no OS confinement. | Trusted local development, CI inside an already-isolated container, or deterministic local demos. **Never use for untrusted prompts or untrusted code.** |
| `DockerSandboxClient` | Python (`pip install "openai-agents[docker]"`) & TS (`@openai/agents/sandbox/local`) | Container-level filesystem, process, and configurable network isolation (`--network=none`, read-only rootfs, CPU/memory limits, non-root `run_as`). | Untrusted code execution, multi-tenant self-hosted workers, reproducible build/test environments. |
| Hosted / Custom Sandbox Providers | Custom `SandboxClient` adapters (cloud sandboxes, Firecracker/microVMs, remote container pools) | Hardware/VM-level isolation managed out-of-process. | Production multi-tenant SaaS agents executing arbitrary user-influenced commands. |

## Security Hardening Checklist

1. **Never pass host secrets into sandbox env vars** unless explicitly required; inject API calls through host-side tools or MCP proxies instead.
2. **Disable egress networking** in Docker/hosted sandboxes when the agent only needs to edit and test local repo files.
3. **Set `run_as`** to a non-root user inside the sandbox image.
4. **Gate destructive or external actions** with `needs_approval=True` or tool guardrails.
5. **Use Snapshots (`LocalSnapshotSpec` / remote snapshots)** to checkpoint workspace state before risky refactors and resume cleanly across separate worker invocations.

## Resuming Work Across Runs

- **Live Session Reuse**: Create a sandbox via `sandbox = await client.create(manifest=...)`, enter `async with sandbox:`, and pass `SandboxRunConfig(session=sandbox)` across multiple `Runner.run(...)` turns.
- **Persisted State / Snapshots**: Serialize `session_state` or configure `snapshot=LocalSnapshotSpec(base_path=...)` so a later process or follow-up verifier agent can reconnect to the exact modified workspace and accumulated `memories/`.
