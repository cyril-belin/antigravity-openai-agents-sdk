# Observability, Tracing, Evals & Cost/Token Management

Production agent systems require end-to-end trace visibility, systematic quality evaluation, and strict token/cost accounting.

## 1. Built-In Tracing

Tracing is enabled by default and exports structured traces and spans to the OpenAI Traces dashboard (`https://platform.openai.com/traces`):

- **Automatic Spans**: `trace()` wraps the run, recording `task_span`, `turn_span`, `agent_span`, `generation_span`, `function_span`, `guardrail_span`, `handoff_span`, and voice spans (`transcription_span`, `speech_span`, `speech_group_span`).
- **Grouping Multi-Turn Conversations**: Pass `RunConfig(workflow_name="Support Bot", group_id=conversation_id, trace_metadata={"tenant": tenant_id})` or wrap multiple runs in `with trace("Checkout Flow", group_id=thread_id):`.
- **Compact Traces**: Disable noisy wrapper spans with `RunConfig(tracing={"include_task_and_turn_spans": False})`.
- **Sensitive Data Control**: Set `RunConfig(trace_include_sensitive_data=False)` to omit LLM inputs/outputs and tool arguments from exported traces.
- **Disabling Tracing** (required for offline tests and Zero Data Retention / ZDR organizations):
  - Env var: `OPENAI_AGENTS_DISABLE_TRACING=1`
  - Global: `set_tracing_disabled(True)`
  - Per-run: `RunConfig(tracing_disabled=True)`
- **Worker Flush Guarantee**: In short-lived serverless functions or background workers (Celery, RQ, FastAPI `BackgroundTasks`), call `flush_traces()` in a `finally:` block so `BatchTraceProcessor` exports spans before the job completes.

## 2. Custom Tracing Processors & OpenTelemetry

- **Add a Secondary Exporter**: `add_trace_processor(MyProcessor())` keeps OpenAI tracing active while mirroring spans to your own sink (OpenTelemetry, Datadog, Langfuse, Arize Phoenix, Braintrust, Weights & Biases Weave, Logfire).
- **Replace Default Exporter**: `set_trace_processors([MyProcessor()])` sends traces exclusively to your internal observability stack (ideal for ZDR or third-party models).
- **Custom Spans**: Use `with custom_span("vector_lookup", data={"k": 10}):` to instrument non-SDK application steps inside the same trace tree.

## 3. Token Usage & Cost Management

Every run aggregates token metrics on `result.context_wrapper.usage` (Python) / `result.state.usage` (TypeScript):

- **Tracked Fields**:
  - `requests` — total LLM API calls (including tool turns, handoffs, nested `as_tool()` subagents, and automatic compaction calls)
  - `input_tokens`, `output_tokens`, `total_tokens`
  - `input_tokens_details.cached_tokens` and `cache_write_tokens` (monitor prompt-cache hit rates!)
  - `output_tokens_details.reasoning_tokens` (critical when tuning GPT-5 reasoning effort)
  - `request_usage_entries` — exact per-request breakdown for model-aware cost calculation
- **Cost Calculation Pattern**:
  - Iterate `usage.request_usage_entries` (or inspect `on_llm_end` in `RunHooks`) and multiply `(input - cached) * input_rate + cached * cached_rate + output * output_rate` per model.
  - Because `RunState` checkpoints snapshot `Usage` independently, branching or resuming from a checkpoint never double-counts or mutates the parent `RunResult`'s usage.
- **Cost & Budget Guardrails**:
  1. Cap turns with `Runner.run(..., max_turns=N)`.
  2. Cap output size with `ModelSettings(max_tokens=...)` and `verbosity="low"`.
  3. Use `run_in_parallel=False` on cheap input guardrails to block off-topic requests before invoking an expensive model.
  4. Enforce hard token budgets in `RunHooks.on_llm_end` (check `context.usage.total_tokens > budget` and abort/cancel or raise a budget exception).
  5. Bound history growth with `SessionSettings(limit=N)`, `session_input_callback`, or `OpenAIResponsesCompactionSession`.
  6. Keep static instructions and tool schemas stable across turns to maximize prompt caching (`cached_tokens`).

## 4. Evaluations (Evals)

- **Trace-Driven Datasets**: Export failing or edge-case production traces into labeled evaluation datasets.
- **Layered Grading**:
  - **Deterministic Checks**: Schema validity (`output_type`), tool call sequence assertions, latency, and token budgets.
  - **LLM-as-a-Judge / Decisions API**: Grade factuality, helpfulness, policy compliance, and handoff accuracy.
  - **CI Regression Gate**: Run deterministic `ScriptedModel` unit tests on every PR, and scheduled live-model eval suites on prompt/model upgrades.
