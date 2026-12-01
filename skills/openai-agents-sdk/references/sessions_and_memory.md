# Sessions & Memory

The OpenAI Agents SDK separates **conversational session history** (short-to-medium-term turn state) from **sandbox agent memory** (long-term distilled lessons stored in the workspace).

## 1. Conversational Sessions (`Session`)

Sessions automatically fetch prior turns before each `Runner.run(...)` and persist new items afterward, eliminating manual `result.to_input_list()` plumbing.

> **Important Constraint**: Do not combine a `Session` with OpenAI server-managed continuation options (`conversation_id`, `previous_response_id`, or `auto_previous_response_id`) on the same run. Choose either client-managed `Session` or server-managed continuation.

### Built-in & Extension Session Backends

| Backend | Package / Extra | Best For |
| --- | --- | --- |
| `SQLiteSession(session_id, db_path?)` | Built-in (`openai-agents`) | Local apps, CLI tools, prototypes, single-node services (in-memory if `db_path` omitted). |
| `AdvancedSQLiteSession` | Built-in (`agents.extensions.memory`) | Conversation branching, usage analytics, and advanced SQLite querying. |
| `SQLAlchemySession` | `openai-agents[sqlalchemy]` | Production PostgreSQL / MySQL / async SQL databases. |
| `RedisSession` | `openai-agents[redis]` | High-throughput, TTL-backed, horizontally scaled web services. |
| `EncryptedSession` | `openai-agents[encrypt]` | Wraps any underlying `Session` with symmetric encryption at rest (and optional TTL). |
| `OpenAIConversationsSession` | Built-in | Delegates history storage to OpenAI's server-side Conversations API. |
| `OpenAIResponsesCompactionSession` | Built-in | Automatically calls `responses.compact` to compress long histories when thresholds are exceeded (compaction usage is included in run `Usage`). |
| Custom `Session` | Implement `get_items`, `add_items`, `pop_item`, `clear_session` | Custom stores (Firestore, DynamoDB, MongoDB, TypeScript `MemorySession` / custom adapter). |

### Controlling Context Growth & Input Merging

- **Retrieval Cap (`SessionSettings`)**: Pass `RunConfig(session_settings=SessionSettings(limit=50))` to fetch only the most recent `N` items without altering the session's stored history.
- **Custom Merge (`session_input_callback`)**: Pass `RunConfig(session_input_callback=fn)` receiving `(history, new_input)` to filter, trim, or summarize history before it is sent to the model. To rewrite current-turn items and have the rewrite persisted, mutate `new_input` in place.
- **Final Pre-Model Filter (`call_model_input_filter`)**: Runs immediately before every model call (after session merge) for redaction or dynamic system-context injection.
- **Resuming Interrupted Runs**: When a run pauses for approval (`result.interruptions`), resume with `Runner.run(agent, state, session=session)` using the **same** `session_id` and backend so history stays consistent.

## 2. Sandbox Agent Memory (`Memory()` Capability)

Unlike `Session` (which replays raw messages), `SandboxAgent` `Memory()` distills durable lessons from completed rollouts into markdown files inside the sandbox workspace (`memories/memory_summary.md`, `memories/MEMORY.md`, `memories/rollout_summaries/`).

- **Requirements**: Reading memory requires `Shell()`; live updates during a run (enabled by default) also require `Filesystem()`.
- **Modes**:
  - `Memory()` — read and generate memory.
  - `Memory(generate=None)` — read-only (ideal for verifier agents or one-off subagents).
  - `Memory(read=None)` — write-only (collect lessons without biasing the current run).
- **Two-Phase Consolidation**:
  1. **Phase 1 (Extraction)**: On sandbox close, extracts a conversation summary and compact raw memory notes from `sessions/<rollout-id>.jsonl`.
  2. **Phase 2 (Consolidation)**: Consolidates up to `max_raw_memories_for_consolidation` (default `256`) recent raw memories into `MEMORY.md` and `memory_summary.md`. Customize focus with `MemoryGenerateConfig(extra_prompt="...")`.
- **Multi-Turn Association**: Pass the same `SQLiteSession` (same `session_id`) or `conversation_id` across turns in a live sandbox so all turns consolidate as one conversation.
- **Multi-Agent Isolation**: Memory isolation is controlled by `MemoryLayoutConfig(memories_dir=..., sessions_dir=...)`, **not** by agent name. Give distinct layouts to agents sharing a sandbox if they should not share memories.
