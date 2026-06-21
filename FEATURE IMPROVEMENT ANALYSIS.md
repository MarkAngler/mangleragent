# FEATURE IMPROVEMENT ANALYSIS

> **Persistent ledger for nightly improvement runs.**
> Never delete prior entries. Append new ideas under their component, using the stable ID format below.
> Status values: `Proposed` | `Planned` | `Done`

---

## Run Log

| Run | Date | Ideas Added | Idea Selected |
|-----|------|-------------|---------------|
| 1 | 2026-06-07 | MA-001, MA-002, MA-003, OR-001, OR-002, OR-003, RT-001, SC-001, SC-002, SC-003, ME-001, ME-002, DF-001 | MA-002 |
| 2 | 2026-06-21 | AG-001, MCP-001, MCP-002, GH-001 | OR-001 |

---

## 1. Product Comprehension

### Vision

Mangled Agents is a local-first, single-package full-stack TypeScript workspace for a staff engineer to manage software projects and orchestrate Claude Code agents. The user talks to **Mangler** — a persistent chat agent — to track work, create kanban tickets, and delegate coding tasks to isolated sub-agents that edit files and execute commands on the local machine. Everything runs bound to `127.0.0.1`; there is no cloud dependency beyond the Anthropic API.

### Core Component Inventory (as of 2026-06-07)

| # | Component | Primary Files | Maturity | Key Gaps |
|---|-----------|--------------|----------|----------|
| 1 | **Mangler Chat Agent** | `src/server/agents/mangler.ts`, `manglerTools.ts` | High | 12-turn hard cap with no summarization; full message history sent each turn |
| 2 | **Orchestrated Agent Runs** | `src/server/agents/orchestrator.ts` | High | Plan approval unlocks all tools globally; no token/cost metrics stored; no run resume after failure |
| 3 | **PTY Terminal** | `src/server/agents/pty.ts`, `pty.serialize.ts` | Medium | No automatic reconnection; sessions marked stopped on server restart |
| 4 | **Kanban Board** | `src/server/db/tickets.ts`, `src/shared/board.ts` | Medium | No ticket→run linking; no blocking relationships or story-point estimates |
| 5 | **Real-time Hub** | `src/server/realtime/hub.ts` | Low-Medium | No sequence numbers; no event buffering; client disconnect = all live events lost |
| 6 | **Definitions System** | `src/server/defs.ts`, `src/server/api/defs.ts` | Medium | No versioning; no diff history; no validation of definition schema |
| 7 | **Scheduling** | `src/server/scheduler.ts`, `src/server/cron.ts` | Low | 30 s polling; no retry on failure; no error column; missed runs silently skipped |
| 8 | **External Agent Chat** | `src/server/agents/externalAgentChat.ts`, `genie.ts` | Early | No streaming parity with Mangler; no tool-call transparency |
| 9 | **Memory (Honcho)** | `src/server/honcho.ts` | Low | Off by default; requires external SaaS; no local fallback; conversation history grows unbounded |
| 10 | **Local SDK Agents** | `src/server/agents/agentRun.ts`, `src/server/db/agents.ts` | Medium | Tool calls invisible in chat mode; no cost tracking; `agentRun.ts` added since Run 1 |
| 11 | **MCP Integration** | `src/server/agents/mcp.ts`, `src/server/db/mcpServers.ts` | Medium | `listTools()` called fresh every Mangler turn despite connection cache; no health status in UI; added since Run 1 |
| 12 | **GitHub Sources** | `src/server/github/sync.ts`, `src/server/db/githubSources.ts` | Early | Startup-only sync; no periodic refresh; additive-only (deletions never propagate); added since Run 1 |
| 13 | **Commit Message AI** | `src/server/agents/commitMessage.ts` | Medium | Single-call Haiku generation; no user feedback loop; added since Run 1 |

---

## 2. Frontier Research Findings

### 2.1 Multiagent Orchestration

**Key advances (2025–2026):**

- **Claude Agent SDK** (renamed from Claude Code SDK, late 2025) now ships two experimental coordination primitives: **Agent Teams** (one session as team lead, teammates with isolated context windows communicating directly) and **Dynamic Workflows** (orchestrator script creates and dispatches sub-agents in parallel, validates results).
  - Sources: [Anthropic docs — Agent Teams](https://code.claude.com/docs/en/agent-teams); [InfoQ — Dynamic Workflows, June 2026](https://www.infoq.com/news/2026/06/dynamic-workflows-claude-code/); [9to5Mac — Claude Managed Agents, May 2026](https://9to5mac.com/2026/05/07/anthropic-updates-claude-managed-agents-with-three-new-features/)
- **Claude Managed Agents** entered public beta (April 2026): hosted runtime for stateful, long-running agent sessions with persistence across connections.
  - Source: [Anthropic multi-agent docs](https://platform.claude.com/docs/en/managed-agents/multi-agent)
- **2026 framework landscape**: Claude SDK, LangGraph, CrewAI, AG2 (AutoGen 2), Strands, OpenAI Swarm are the active contenders. Claude SDK differentiates on plan-mode gating and native file-system safety.
  - Source: [QubitTool framework comparison, 2026](https://qubittool.com/blog/ai-agent-framework-comparison-2026)
- **Deterministic orchestration patterns** (fan-out/fan-in scripts) are gaining traction as a complement to LLM-driven orchestration; they give predictable parallelism without requiring the LLM to manage sub-agent lifecycle.
  - Source: [alexop.dev — Deterministic orchestration, 2026](https://alexop.dev/posts/claude-code-workflows-deterministic-orchestration/)

**Conflicts / caveats:** Dynamic Workflows are in research preview as of June 2026; production stability is unconfirmed.

### 2.2 Agent Memory Systems

**Key advances (2025–2026):**

- **Mem0** operates as a memory service layer: wraps LLM calls, extracts facts from conversations, stores them in a hybrid store (vector + graph + KV), injects relevant context into future prompts. Three-tier scopes: user, session, agent. Measured accuracy: 66.9% at 0.71 s median latency and ~1,800 tokens/conversation vs. full-context baseline of 72.9% accuracy at ~26,000 tokens.
  - Sources: [Vectorize.io — Mem0 vs Letta, 2026](https://vectorize.io/articles/mem0-vs-letta); [AgentMarketCap — Memory vendor landscape, Apr 2026](https://agentmarketcap.ai/blog/2026/04/10/agent-memory-vendor-landscape-2026-letta-zep-mem0-langmem)
- **Letta (MemGPT)** treats LLM context as virtual memory: main context (active) + recall storage (recent, vector-indexed) + archival storage (long-term, semantic retrieval). The runtime decides when to page in/out and when to compress.
  - Source: [Tokenmix.ai — Mem0 vs Letta, 2026](https://tokenmix.ai/blog/ai-agent-memory-mem0-vs-letta-vs-memgpt-2026)
- **Market context:** Agent memory infrastructure was valued at ~$6.3 B in 2025, projecting $28.5 B by 2030 (35% CAGR). Memory is cited as "the #1 differentiator between toy and production agents in 2026."
  - Source: [Medium — Top 10 AI Memory Products, 2026](https://medium.com/@bumurzaqov2/top-10-ai-memory-products-2026-09d7900b5ab1)

### 2.3 Resumable Real-time Streaming

**Key advances (2025–2026):**

- **Durable sessions pattern**: client reconnects at last-acknowledged sequence offset, receiving no duplicate events and no restart penalty. Becoming standard for agentic UIs.
  - Sources: [Ably — Reliable resumable token streaming](https://ably.com/blog/token-streaming-for-ai-ux); [DEV Community — Resume tokens](https://dev.to/ablyblog/resume-tokens-and-last-event-ids-for-llm-streaming-how-they-work-what-they-cost-to-build-4l7e)
- **Implementations**: Upstash Redis Streams (tokens persist in Redis, reconnect from offset); ElectricSQL Hosted Durable Streams (launched Jan 2026); MCP StreamableHTTP transport with `EventStore` interface for replay on reconnect.
  - Sources: [ElectricSQL — Hosted Durable Streams, Jan 2026](https://electric-sql.com/blog/2026/01/22/announcing-hosted-durable-streams); [Starcite.ai — Why Agent UIs lose messages](https://starcite.ai/blog/why-agent-uis-lose-messages-on-refresh)
- **The core failure mode**: "A 5-minute agent task that drops at minute 4 means restarting from scratch — wasted compute, wasted money, frustrated user." (Ably, 2025)
- `WebSocket` natively has no resume semantics; SSE has `Last-Event-ID` but generation state is gone on reconnect. Both require server-side buffering.
  - Source: [WebSocket.org — AI token streaming guide](https://websocket.org/guides/use-cases/ai-streaming/)

### 2.4 Durable Execution and Scheduling

**Key advances (2025–2026):**

- **Temporal** (Replay 2026): Serverless Workers, Standalone Activities, Workflow Streams; integrations with Google ADK and OpenAI Agents SDK. Temporal Schedules fire "nudge" workflows at cron intervals with exactly-once semantics.
  - Sources: [Temporal.io — Orchestrating ambient agents](https://temporal.io/blog/orchestrating-ambient-agents-with-temporal); [Spheron — Workflow orchestration platforms, 2026](https://www.spheron.network/blog/ai-agent-workflow-orchestration-temporal-inngest-restate-gpu-cloud/)
- **Inngest** (TypeScript-native): `step.run()` with built-in retries, observability, and scheduling from any trigger (API, webhook, cron). Positioned as the lightweight Temporal alternative for serverless/edge.
  - Source: [Inngest](https://www.inngest.com/)
- **Trigger.dev**: durable agents with queues, streaming, retries, and logging. Strong developer experience story.
  - Source: [Trigger.dev](https://trigger.dev/)
- **Pattern consensus**: Temporal for multi-day workflows requiring replay history; Inngest for event-driven pipelines; exactly-once semantics are essential when chaining multiple LLM calls.
  - Source: [Render.com — Durable workflow platforms](https://render.com/articles/durable-workflow-platforms-ai-agents-llm-workloads)

### 2.5 Prompt Caching and Cost Optimization

**Key advances (2025–2026):**

- **Anthropic prompt caching** pricing (current): cache writes at 1.25× input price (5 min TTL) or 2× (1 hour TTL); cache reads at **0.1× input price (90% discount)**. Workspace-level isolation since Feb 2026.
  - Sources: [Anthropic pricing docs](https://platform.claude.com/docs/en/about-claude/pricing); [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching); [FinOut — Anthropic API pricing 2026](https://www.finout.io/blog/anthropic-api-pricing)
- Industry measurement: ProjectDiscovery cut LLM costs 59% using prompt caching on repeated system-prompt-heavy agents.
  - Source: [ProjectDiscovery — Cut LLM cost with prompt caching](https://projectdiscovery.io/blog/how-we-cut-llm-cost-with-prompt-caching)
- "Prompt caching is not optional for agentic systems — if your agents run more than 3–5 steps, you're leaving significant money on the table."
  - Source: [FinOut — Anthropic API pricing 2026](https://www.finout.io/blog/anthropic-api-pricing)
- **Adaptive thinking** (Sonnet 4.6, Opus 4.6): model auto-skips expensive extended thinking for simple requests; no manual budget management needed.
  - Source: [Anthropic pricing docs](https://platform.claude.com/docs/en/about-claude/pricing)

### 2.6 Agent Observability

**Key advances (2025–2026):**

- **OpenTelemetry + GenAI semantic conventions** are the emerging standard: standardized attributes for LLM calls, tool invocations, agent reasoning steps, token usage, and costs. Vendor-neutral export.
  - Sources: [Uptrace — OTel for AI systems, 2026](https://uptrace.dev/blog/opentelemetry-ai-systems); [CallSphere — AI agent observability, 2026](https://callsphere.ai/blog/ai-agent-observability-tracing-logging-monitoring-opentelemetry-2026)
- Target granularity: "This agent made 3 LLM calls, invoked 2 tools, consumed 12,400 tokens costing $0.037." Under 1 ms per-call overhead from OTel instrumentation.
  - Source: [Uptrace — LLM cost monitoring](https://uptrace.dev/blog/llm-cost-monitoring)
- MLflow now includes LLM observability tooling as a first-class feature.
  - Source: [MLflow — Top LLM observability tools 2026](https://mlflow.org/articles/top-llm-observability-tools-in-2026-a-pro-guide/)

### 2.7 MCP Performance: Tools-List Caching (Run 2)

**Key advances (2026):**

- **MCP specification release candidate (RC locked May 21, 2026; final July 28, 2026)** introduces `ttlMs` and `cacheScope` on `tools/list` (and `resources/list`, `resources/read`, etc.) responses — modeled on HTTP `Cache-Control`. `ttlMs` is a freshness hint in milliseconds; `cacheScope` is `"public"` (same for all users) or `"private"` (user-specific). Clients are now spec-compliant to cache the tools list for `ttlMs` ms rather than re-fetching every call.
  - Sources: [MCP Blog — 2026-07-28 RC](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/); [MCP spec — Caching](https://modelcontextprotocol.io/specification/draft/server/utilities/caching); [Stacktree — MCP 2026 spec changes](https://stacktr.ee/blog/mcp-2026-spec-changes)
- **Tool metadata inflation** is a documented cost concern: injecting large tool lists into the model's context on every turn inflates token usage. A 2026 arXiv paper characterizes this as a structural inefficiency of the MCP architecture that can be mitigated by improving tool descriptions AND by reducing how often the list is fetched.
  - Source: [arXiv 2602.14878v2 — MCP Tool Descriptions](https://arxiv.org/html/2602.14878v2)
- **Current behavior in `mcp.ts`**: the process-wide connection cache (`cache` Map keyed by server id) caches only the raw `Client` connection. `listTools()` is called fresh on every `loadMcpToolset()` invocation, which is called on every Mangler turn (line 151 of `mangler.ts`). For remote HTTP/SSE servers, this adds a round-trip per turn even when the toolset is unchanged.
  - Source: direct code inspection (`src/server/agents/mcp.ts`)

**Conflicts / caveats:** The new MCP spec `ttlMs` field is on the server-side response; clients implementing the current `@modelcontextprotocol/sdk ^1.29.0` may need to manually parse it from the raw response until the SDK surface updates. A simpler approach is a client-side 60s TTL per server independent of the spec field.

---

### 2.8 Local Agent Transparency and Tool Call Observability (Run 2)

**Key advances (2026):**

- **McKinsey State of AI 2026**: "lack of trace-level visibility is the #1 reason agent rollouts stall in production." Enterprises that can't answer 'why did the agent do that?' do not deploy.
  - Source: [Atlan — AI Agent Observability guide](https://atlan.com/know/ai-agent-observability/)
- **Gartner prediction**: by 2028, 60% of software engineering teams will use AI evaluation and observability platforms, up from 18% in 2025. The primary driver is user trust, not debugging.
  - Source: [Braintrust — AI Observability Tools 2026](https://www.braintrust.dev/articles/best-ai-observability-tools-2026)
- **Industry consensus (2026)**: traces that expose every tool invocation (name, input, output) are now considered a minimum bar for production-grade agents. "Without decision traces, forensics and trust are unattainable."
  - Sources: [Arize — AI Observability 2026](https://arize.com/blog/best-ai-observability-tools-for-autonomous-agents-in-2026/); [Confident AI — Observability platforms 2026](https://www.confident-ai.com/knowledge-base/compare/best-ai-agent-observability-tools-2026)
- **Gap in `agentRun.ts` `runLocalAgentTurn()`**: only text blocks from assistant SDK messages are surfaced as `agent.delta` WS events. Tool-use blocks (`type === "tool_use"`) and tool results are silently discarded. The analogous Mangler chat path in `mangler.ts` already broadcasts `mangler.tool` events for every tool call — the same pattern must be applied to local agent chat.
  - Source: direct code inspection (`src/server/agents/agentRun.ts`, `src/server/agents/mangler.ts`)

---

### 2.9 Claude Agent SDK Cost Tracking API (Run 2)

**Key advances (2026):**

- **`SDKResultMessage` in `@anthropic-ai/claude-agent-sdk ^0.3.158`** carries three cost/usage fields at the end of every `query()` call:
  - `total_cost_usd: number` — client-side estimated cost across all steps in the call
  - `usage: { input_tokens, output_tokens, cache_creation_input_tokens, cache_read_input_tokens }` — cumulative across all steps
  - `modelUsage: Record<string, { costUSD, inputTokens, outputTokens, cacheReadInputTokens, cacheCreationInputTokens }>` — per-model breakdown
  - Source: [Claude Agent SDK — Track cost and usage](https://code.claude.com/docs/en/agent-sdk/cost-tracking)
- **Parallel-tool-call deduplication**: when Claude uses multiple tools in one turn, all assistant messages in that turn share the same `BetaMessage.id` — summing naively inflates token counts. The per-step accumulator must deduplicate by ID. The `total_cost_usd` from the result message avoids this problem entirely.
  - Source: [Claude Agent SDK — Track cost and usage](https://code.claude.com/docs/en/agent-sdk/cost-tracking)
- **Both success and error result messages carry cost data** — failed runs that consumed tokens before erroring still report `total_cost_usd`. The current `handleMessage()` in `runEngine.ts` sets status on the result but never reads cost fields.
  - Source: [Claude Agent SDK — Track cost and usage](https://code.claude.com/docs/en/agent-sdk/cost-tracking); direct code inspection (`src/server/agents/runEngine.ts`)
- **Important caveat**: `total_cost_usd` is a client-side estimate computed from a price table bundled at SDK build time. It can drift from actual billing when prices change or the SDK version predates a model. Must be labeled as "estimated cost" in the UI and must not be used for billing decisions.
  - Source: [Claude Agent SDK — Track cost and usage](https://code.claude.com/docs/en/agent-sdk/cost-tracking)

---

## 3. Idea Log

> Entry format: `[ID]` — Date — Status — Component

---

### Component: Mangler Chat Agent

---

#### [MA-001] Conversation Context Summarization
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Letta/MemGPT's virtual-memory paging model; Anthropic's long-context summarization capability
- **Gap addressed:** Mangler has a hard `MAX_TURNS = 12` cap. When reached, the conversation ends abruptly with no user recourse. For ongoing project management sessions this is a critical friction point.
- **User benefit:** Conversations persist indefinitely. The agent summarizes the oldest N turns into a compressed block when the context approaches the turn limit, then continues. No context loss; no hard wall.
- **Approach:** Before each turn, if `messages.length >= SUMMARIZE_THRESHOLD`, call Claude with the oldest M messages and a summarization prompt. Replace those messages with a single synthetic `assistant` message containing the summary. Re-inject into the history array. Optionally store the summary in the DB alongside the conversation.
- **Affected files:** `src/server/agents/mangler.ts`, `src/server/db/chat.ts`
- **Complexity:** Medium (requires a second LLM call per threshold crossing; must preserve tool-call message structure)
- **Risk:** Summarization can lose detail; tool-call `id` pairing constraints mean only text-only message segments are safe to summarize

---

#### [MA-002] Prompt Caching for Mangler System Prompt and Definitions
- **Date:** 2026-06-07
- **Status:** Done
- **Enabling advancement:** Anthropic prompt caching (cache reads at 0.1× input price; 90% discount; workspace-isolated since Feb 2026)
- **Gap addressed:** Every Mangler turn re-sends the full system prompt + definitions content as fresh input tokens. The system prompt (`DEFAULT_MANGLER_SYSTEM` + `manglerDefinitionsPrompt()`) is static within a session and across many turns. This is pure wasted spend.
- **User benefit:** 60–90% cost reduction on the stable prefix (system prompt + definitions) for every active user on every Mangler turn. No behavioral change. Negligible implementation risk.
- **Research support:** ProjectDiscovery measured 59% overall cost reduction using prompt caching. Anthropic engineering guidance states caching is mandatory for agentic systems running >3–5 steps.
- **Affected files:** `src/server/agents/mangler.ts`
- **Complexity:** Low (add `cache_control: {type: "ephemeral"}` blocks to the system parameter array; Anthropic SDK supports it natively)
- **Risk:** Databricks path uses OpenAI-compatible API and does not support prompt caching — must guard the cache_control application to Anthropic-only calls

---

#### [MA-003] Adaptive Extended Thinking Budget
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Adaptive thinking on Claude Sonnet 4.6 and Opus 4.6 (auto-skips expensive extended thinking for simple requests; no manual budget needed)
- **Gap addressed:** Mangler currently uses a flat model call without extended thinking. Delegation decisions (whether to create a ticket vs. delegate a run) benefit from deeper reasoning; simple listing queries do not.
- **User benefit:** Higher-quality decisions on complex planning without paying extended-thinking tokens on trivial responses.
- **Affected files:** `src/server/agents/mangler.ts`, `src/server/agents/anthropic.ts`
- **Complexity:** Low-Medium (add `thinking: {type: "enabled", budget_tokens: N}` to messages.create options; parse thinking blocks out of the response before broadcasting)
- **Risk:** Thinking blocks must be stripped before sending to the client (they are not part of the output text); adds latency on complex turns

---

### Component: Orchestrated Agent Runs

---

#### [OR-001] Per-Run Token and Cost Tracking
- **Date:** 2026-06-07
- **Status:** Planned (Run 2 — 2026-06-21)
- **Enabling advancement:** OpenTelemetry GenAI semantic conventions; Anthropic SDK `usage` field on every message response
- **Gap addressed:** `agent_events` stores text events but no token counts, latency, or cost. Users have no visibility into what a run costs.
- **User benefit:** Run detail view shows "12,400 input tokens · 3,200 output tokens · ~$0.037" per run. Enables cost attribution per project/ticket.
- **Approach:** In `orchestrator.ts`, capture `usage` from each `SDKMessage` that carries it; emit a `run.usage` event type; aggregate and store totals in a new `agent_runs` column or in the existing `summary` field.
- **Affected files:** `src/server/agents/orchestrator.ts`, `src/server/db/schema.ts`, `src/server/db/runs.ts`, `src/client/components/RunListDetail.tsx`
- **Complexity:** Low-Medium (schema migration + UI addition)
- **Risk:** SDK message format for usage metadata must be verified against current SDK version

---

#### [OR-002] Failed Run Resume via Stored Session ID
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Claude Agent SDK stores `session_id` on the `system.init` message; already captured in `agent_runs.sdk_session_id`
- **Gap addressed:** When an orchestrated run fails (network error, model error, manual stop), the user must re-delegate from scratch. The session ID needed for resume is already stored but unused.
- **User benefit:** One-click "Retry" on a failed run resumes from the last session checkpoint, preserving completed file edits and the agent's accumulated context.
- **Approach:** Add `resumeSessionId` option to `startOrchestratedRun`; pass it as `resume: {session_id: ...}` in the `query()` options (verify SDK support); add a POST `/api/runs/:id/retry` endpoint.
- **Affected files:** `src/server/agents/orchestrator.ts`, `src/server/api/runs.ts`, `src/client/components/RunListDetail.tsx`
- **Complexity:** Medium (depends on Claude Agent SDK resume support; requires UI affordance)
- **Risk:** Session resume semantics in the SDK may not guarantee idempotency on partially-completed tool calls; must test edge cases

---

#### [OR-003] Granular Post-Plan Tool Approval
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** `canUseTool` callback in Claude Agent SDK already intercepts every tool call; current implementation only gates `ExitPlanMode`
- **Gap addressed:** After plan approval, all subsequent tool calls are auto-allowed (`autoApproved = true`). This means the human approver has no way to block a risky Bash command that wasn't in the plan.
- **User benefit:** Users who want fine-grained control can configure a "paranoid mode" that presents individual tool calls (especially `Bash` and filesystem writes) for approval after the plan is accepted.
- **Affected files:** `src/server/agents/orchestrator.ts`, `src/server/db/permissions.ts`, `src/client/components/OrchestratedRunView.tsx`
- **Complexity:** Medium (gating logic is already in place; needs UI for per-tool decisions and a run setting to opt in)
- **Risk:** Frequent approval prompts for long runs could be disruptive; needs a "trust this tool for this run" option to prevent alert fatigue

---

### Component: Real-time Hub

---

#### [RT-001] Client Reconnection with Server-Side Event Replay
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Durable sessions pattern (Ably, ElectricSQL Jan 2026); agent events are already durably stored in `agent_events` table per run
- **Gap addressed:** The hub broadcasts events to all connected clients with no buffering. A browser refresh or network blip during a long orchestrated run causes the client to miss all intermediate events (tool calls, file edits, results). The user sees a partial or blank run view.
- **User benefit:** Clients can reconnect and request "events since sequence X" for any active run. The live view is immediately reconstructed from DB-stored events, then real-time streaming resumes. No lost state.
- **Approach:** Assign a monotonic `seq` counter to each hub broadcast. On WS connection, client sends `{type: "subscribe_run", runId, sinceSeq: N}`. Server replays `agent_events` rows with `seq > N` from SQLite, then switches to live broadcast. The `agent_events` table already stores all events in order.
- **Affected files:** `src/server/realtime/hub.ts`, `src/shared/ws.ts`, `src/client/lib/ws.ts`, `src/client/components/OrchestratedRunView.tsx`
- **Complexity:** Medium (sequence numbering, replay endpoint, client reconnect logic with exponential backoff)
- **Risk:** Hub seq and DB event seq must stay in sync; replay must not re-emit events to other subscribers; memory pressure from buffering high-frequency runs is low (replay comes from DB, not in-memory)

---

### Component: Scheduling

---

#### [SC-001] Schedule Failure Tracking with Exponential Backoff
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Inngest/Temporal durable-execution patterns; standard retry-with-backoff for LLM pipelines
- **Gap addressed:** `fireSchedule` wraps the Mangler run in a try/finally but stores no error information. A failing schedule silently skips its run and reschedules normally, giving the user no signal that anything went wrong.
- **User benefit:** Schedules display last error, consecutive failure count, and backoff status in the UI. Users can see at a glance which schedules are failing and why.
- **Approach:** Add `last_error TEXT`, `error_count INTEGER DEFAULT 0`, `backoff_until INTEGER` columns to the `schedules` table. On `fireSchedule` exception, increment `error_count`, set `last_error`, and compute `backoff_until = now + min(2^error_count * 30s, 1h)`. Reset `error_count` to 0 on success. The scheduler's `tick()` skips schedules where `backoff_until > now`.
- **Affected files:** `src/server/scheduler.ts`, `src/server/db/schema.ts`, `src/server/db/schedules.ts`, `src/client/pages/SchedulesPage.tsx`
- **Complexity:** Low (schema migration + small scheduler change + UI badge)
- **Risk:** Minimal; purely additive

---

#### [SC-002] Event-Driven Agent Triggers
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Inngest event-driven pipeline pattern; Trigger.dev webhook triggers; chokidar file watching
- **Gap addressed:** Agent runs can only be started manually (via Mangler delegation) or on a cron schedule. There is no way to trigger a run when a file changes, a git commit happens, or an external webhook fires.
- **User benefit:** Power users can configure triggers like "run the test-fixer agent whenever the test suite fails" or "summarize new commits to the main branch every push." Turns Mangled Agents into a reactive CI assistant.
- **Approach:** New `triggers` entity in DB with `kind` (`webhook` | `file_watch` | `git_hook`), `project_id`, and `prompt_template`. Webhook kind exposes a secret-signed `/api/triggers/:id/fire` endpoint. File-watch kind uses `chokidar` to watch a path glob within the project CWD. Git-hook kind writes a `post-commit` hook script to the project's `.git/hooks/`.
- **Affected files:** New `src/server/db/triggers.ts`, `src/server/api/triggers.ts`, `src/server/agents/triggerRunner.ts`, `src/client/pages/` (new TriggersPage)
- **Complexity:** High (new entity, three trigger kinds, security considerations for webhooks)
- **Risk:** File watchers on large repos can be CPU-intensive; git hook installation modifies user's project repo (requires explicit opt-in)

---

#### [SC-003] Missed-Run Detection on Server Start
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Temporal's "no backfill by default" pattern; durable execution patterns for scheduled tasks
- **Gap addressed:** `startScheduler()` intentionally skips missed runs while the server was down. This is correct for many use cases but users have no awareness that runs were skipped, and there is no option to catch up.
- **User benefit:** On startup, the server logs (and surfaces in the UI) which schedules missed their fire windows, with a count. An optional "run now" button lets the user manually trigger a catch-up.
- **Affected files:** `src/server/scheduler.ts`, `src/server/db/schedules.ts`, `src/client/pages/SchedulesPage.tsx`
- **Complexity:** Low (compare expected next_run_at at shutdown vs. startup; store missed count)
- **Risk:** Minimal

---

### Component: Memory

---

#### [ME-001] Local Embedding-Based Memory Store (Honcho-Free)
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Mem0's hybrid vector/graph/KV architecture; Anthropic `embeddings` API endpoint for local-first vector search
- **Gap addressed:** Honcho memory is off by default and requires an external SaaS account and API key. The majority of users have zero persistent memory for Mangler across conversations. Conversation history grows unbounded in `messages` table with no summarization or retrieval.
- **User benefit:** All users get basic persistent memory (user preferences, project context, ongoing priorities) stored locally in SQLite with vector embeddings. No external account needed. Mangler recalls relevant context at the start of each turn.
- **Approach:** Store embeddings in a new `memory_entries` SQLite table (text, embedding blob as JSON float array, scope: `user` | `project:<id>`). On each turn end, extract key facts via a brief LLM call; embed them; upsert deduplicated entries. At turn start, embed the current user message; retrieve top-K similar memories by cosine similarity (computed in JS, ~O(n) over small sets). Inject as a brief context block. Use Anthropic `embeddings` API (or a small local model via `@xenova/transformers` for zero-latency).
- **Affected files:** New `src/server/db/memory.ts`, `src/server/agents/mangler.ts`, `src/server/db/schema.ts`
- **Complexity:** High (embeddings storage, similarity search, fact extraction LLM call, deduplication)
- **Risk:** SQLite is not a purpose-built vector store; cosine similarity over large memory sets degrades; Anthropic embeddings API adds latency and cost per turn

---

#### [ME-002] Per-Project Memory Scoping
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** Mem0's three-tier memory scopes (user / session / agent); Honcho workspace segmentation
- **Gap addressed:** Current Honcho integration stores all memories under a single `user` peer with no project segmentation. Mangler may surface memories from Project A when the user is discussing Project B.
- **User benefit:** Project-specific context (tech stack, coding conventions, team members) is recalled only when that project is active. Reduces cross-contamination of context.
- **Approach:** Pass the active project ID to `recallUserMemory` and `recordTurn`; namespace Honcho sessions by `project_id` in addition to `conversation_id`.
- **Affected files:** `src/server/honcho.ts`, `src/server/agents/mangler.ts`
- **Complexity:** Low (mostly a configuration/parameter change in existing Honcho calls)
- **Risk:** Requires Honcho to be enabled; not useful for users on the free/local memory path

---

### Component: Definitions

---

#### [DF-001] Definition Version History via Git
- **Date:** 2026-06-07
- **Status:** Proposed
- **Enabling advancement:** `src/server/git.ts` already exposes `commit` and `push` functions
- **Gap addressed:** Rules and skills under `.claude/<kind>/` can be edited from the Definitions page but there is no history. An accidental edit to a production rule that breaks agent behavior has no easy rollback.
- **User benefit:** Every save of a definition creates a git commit in the data directory. The Definitions page shows a diff of recent changes and allows one-click rollback to any prior version.
- **Affected files:** `src/server/defs.ts`, `src/server/api/defs.ts`, `src/client/pages/DefinitionsPage.tsx`, `src/client/components/DiffViewer.tsx` (already exists)
- **Complexity:** Medium (git integration is present; needs read of git log, diff rendering, and revert API)
- **Risk:** Requires the data directory to be a git repo (or a sub-repo); some users may not have git available

---

### Component: Local SDK Agents

---

#### [AG-001] Local Agent Chat Tool Call Visibility
- **Date:** 2026-06-21
- **Status:** Proposed
- **Enabling advancement:** McKinsey State of AI 2026 (trace-level visibility is #1 agent adoption blocker); Gartner 60%-by-2028 observability adoption prediction; the `mangler.tool` WS event pattern already exists in `mangler.ts`
- **Gap addressed:** `runLocalAgentTurn()` in `agentRun.ts` broadcasts only text blocks from SDK assistant messages. Tool-use blocks (`type === "tool_use"`) are silently consumed. Users chatting with a task agent that makes 10 MCP calls see a reply but have no idea what tools ran, what inputs were provided, or what they returned. This makes audit and trust impossible.
- **User benefit:** Each tool invocation by a local agent becomes visible in the chat UI (tool name, start/done events, optional brief summary). Users can see "agent searched Slack for 3 items → ran SQL query → returned results" rather than a bare reply.
- **Approach:** In `runLocalAgentTurn()`, after extracting text blocks, also inspect `tool_use` and `tool_result` blocks from the SDK message stream. Emit `agent.tool` WS events (mirroring the `mangler.tool` pattern). No schema changes; only `agentRun.ts` and `src/shared/ws.ts` (add the new event type) require changes. The client component rendering local agent chat must render `agent.tool` events the same way Mangler chat renders `mangler.tool`.
- **Affected files:** `src/server/agents/agentRun.ts`, `src/shared/ws.ts`, client component for local agent chat
- **Complexity:** Low (the complete pattern is already implemented in `mangler.ts`; this is a careful copy-adapt)
- **Risk:** SDK local agent chat loop (`for await (const msg of q)`) surfaces `system`, `assistant`, and `result` messages but NOT intermediate `user` messages (tool results go directly back to the model). Tool output summaries must be constructed from the assistant's content blocks rather than the tool_result messages. This is the same constraint as in Mangler.

---

### Component: MCP Integration

---

#### [MCP-001] MCP Tools List TTL Caching
- **Date:** 2026-06-21
- **Status:** Proposed
- **Enabling advancement:** New MCP specification (RC locked May 21 2026, final July 28 2026) introduces `ttlMs` freshness hint on `tools/list` responses. Practical need: `listTools()` is called on every Mangler turn despite the connection being cached.
- **Gap addressed:** `loadMcpToolset()` in `mcp.ts` calls `client.listTools()` on every invocation. `loadMcpToolset()` is called at the top of every Mangler turn (line 151 of `mangler.ts`). For remote HTTP/SSE MCP servers, each call incurs a full network round-trip even when the toolset is unchanged. For 10 messages in a session with 3 remote servers, that's 30 redundant `listTools()` network calls.
- **User benefit:** Mangler turns start noticeably faster when MCP servers are configured. No behavioral change — the toolset is still refreshed when a server's config changes (via `invalidateMcpServer()`) or when the TTL expires.
- **Approach:** Add a `toolsCache` Map to `mcp.ts` alongside the connection `cache`, keyed by server id, storing `{ tools: Anthropic.Tool[], cachedAt: number, ttlMs: number }`. In `ensureConnected` → after calling `listTools()`, store results with `ttlMs` from the response if available, else default to 60 000 ms. Before calling `listTools()`, check if a cached entry exists and `Date.now() - cachedAt < ttlMs`; if so, use it. `invalidateMcpServer()` must also clear the tools cache entry for that server.
- **Affected files:** `src/server/agents/mcp.ts`
- **Complexity:** Low (additive cache layer; 20–30 lines of new code)
- **Risk:** If a server adds or removes tools (e.g., installed a new integration), the stale tools list persists until TTL expiry. Default 60 s TTL is conservative; users can trigger an immediate refresh by disabling/re-enabling the server. Acceptable trade-off.

---

#### [MCP-002] MCP Server Health Status Endpoint and UI Badge
- **Date:** 2026-06-21
- **Status:** Proposed
- **Enabling advancement:** Agent observability research (Gartner, Braintrust 2026); existing `invalidateMcpServer()` eviction hook; existing `testMcpServer()` function in `mcp.ts`
- **Gap addressed:** When an MCP server fails to connect or `listTools()` throws, `mcp.ts` logs to `stderr` and skips the server. The user has no UI signal that any of their configured MCP servers are down. They discover this only when a Mangler tool call fails or returns an empty result.
- **User benefit:** The MCP Servers settings page shows a live health badge (Connected / Disconnected / Unknown) per server. A health check can be triggered on-demand, and the last error message is displayed when status is Disconnected.
- **Approach:** Add a `serverHealth` Map in `mcp.ts` storing `{ status: "connected" | "error", error?: string, checkedAt: number }` per server id. Update it in `ensureConnected()` and `loadMcpToolset()`. Expose `GET /api/mcp-servers/health` that returns the current health map. The client polls this endpoint when the MCP servers page is open (or subscribes to a `mcp.health` WS event).
- **Affected files:** `src/server/agents/mcp.ts`, `src/server/api/mcpServers.ts`, client MCP Servers page
- **Complexity:** Low-Medium (in-memory health store is trivial; UI badge and API endpoint add moderate scope)
- **Risk:** Health status is stale by definition (reflects last attempted connection). It does not guarantee current reachability. Must label as "last known status" rather than "live status." Polling from the client adds a minor load.

---

### Component: GitHub Sources

---

#### [GH-001] GitHub Sources Periodic Auto-Sync
- **Date:** 2026-06-21
- **Status:** Proposed
- **Enabling advancement:** `src/server/cron.ts` `nextRun()` utility already in use by the scheduler; `syncAll()` in `github/sync.ts` is already SHA-aware (skips unchanged sources)
- **Gap addressed:** `syncAll()` is called once at server startup (`src/server/index.ts` line 68). If the server runs for hours or days without a restart, GitHub sources drift. An update pushed to a monitored repo branch is not reflected in Mangler's definitions until the next server restart.
- **User benefit:** GitHub-sourced rules and skills stay current automatically, matching the user's expectation that "sync from GitHub" means continuously up to date, not "synced at last restart."
- **Approach:** In `startScheduler()` (or a new `startGithubSync()` in `src/server/index.ts`), add a `setInterval` that calls `syncAll()` every 30 minutes (configurable via `MANGLED_GITHUB_SYNC_INTERVAL_MIN` env var; default 30). Because `syncAll()` compares the current branch SHA to `last_synced_sha`, unchanged sources complete in one GitHub API call with no writes. The interval cost is negligible.
- **Affected files:** `src/server/index.ts` (or `src/server/scheduler.ts`), optionally `src/server/env.ts` for the env var
- **Complexity:** Low (3–5 lines; the sync function already exists and is idempotent)
- **Risk:** GitHub rate limits unauthenticated callers to 60 requests/hour; `syncAll()` makes one `getHeadSha()` call per source per sync. With the current GitHub client (likely unauthenticated), >30 sources syncing every 30 min could approach the limit. Must add a note in docs. For most users (1–5 sources), this is not a concern.

---

## 4. Improvement Selection

### Selected: [MA-002] — Prompt Caching for Mangler System Prompt and Definitions

**Justification against product objective:**

The product's core value proposition is Mangler as a persistent, intelligent workspace assistant. Every Mangler turn re-sends 500–2,000 tokens of stable, session-invariant content (the system prompt + all injected definitions). At even moderate usage (10 turns/day across multiple projects), this represents a material and entirely unnecessary cost.

Prompt caching eliminates 90% of the cost on that stable prefix with a **single structural change** to the messages array construction in `mangler.ts`. It requires no new dependencies, no DB migrations, no client changes, and no behavioral testing beyond verifying the `usage` field in API responses. It is the highest ROI improvement per line of code changed in the entire idea log.

The research consensus (Anthropic engineering guidance; ProjectDiscovery's 59% real-world cost reduction) directly validates this. The risk surface is negligible: the Databricks path is already conditionally branched, so the cache_control blocks apply only to Anthropic calls.

**Ideas excluded:**
- MA-001 (Summarization): Higher complexity, higher regression risk — appropriate as a follow-on after caching is confirmed working.
- RT-001 (Reconnection): High value but medium complexity; the `agent_events` table already provides data for DB-backed replay. Appropriate for the next run.
- OR-001 (Token tracking): Also high value but requires schema migration and UI work; good follow-on.

---

## 5. Implementation Plan: [MA-002] Prompt Caching

**Objective:** Reduce Mangler's per-turn input token cost by 60–90% by applying Anthropic prompt caching to the stable system prompt + definitions prefix.

### 5.1 How Anthropic Prompt Caching Works

The Anthropic Messages API accepts `system` as an array of typed content blocks. Blocks marked with `"cache_control": {"type": "ephemeral"}` are cached for 5 minutes after the first call. Subsequent calls that send the identical marked prefix read from cache at 0.1× the input token price. Cache writes cost 1.25× input price; on any session lasting 2+ turns, this pays back immediately.

The SDK (`@anthropic-ai/sdk ^0.100.1`, already a dependency) exposes `cache_control` on `TextBlockParam` natively.

### 5.2 Affected Files

| File | Change |
|------|--------|
| `src/server/agents/mangler.ts` | Restructure `system` parameter from a plain string into a content-block array with `cache_control` markers |

No other files require modification. The Databricks streaming path (`streamDatabricks`) does not use the Anthropic SDK's `system` array format; the guard already exists via the `if (env.provider === "databricks")` branch.

### 5.3 Implementation Approach

**Current code pattern (in `mangler.ts`):**
```typescript
const system = manglerSystemPrompt() + manglerDefinitionsPrompt();
// ... passed as: system: string
```

**Target pattern:**
```typescript
const basePrompt = manglerSystemPrompt();
const definitionsAddon = manglerDefinitionsPrompt();

// Build system as a content block array to enable prompt caching.
// The base prompt is always present and stable within a session.
// The definitions addon changes only if the user edits definitions mid-session,
// which is rare enough that a cache miss is acceptable.
const system: Anthropic.TextBlockParam[] = [
  {
    type: "text",
    text: basePrompt,
    cache_control: { type: "ephemeral" },
  },
];
if (definitionsAddon) {
  system.push({
    type: "text",
    text: definitionsAddon,
    cache_control: { type: "ephemeral" },
  });
}
```

Pass `system` to `messages.create()`. The Anthropic SDK accepts `TextBlockParam[]` for the `system` parameter.

**Important:** Cache is invalidated automatically when the content changes (e.g., user edits a definition). No manual cache invalidation needed.

### 5.4 Dependencies

- `@anthropic-ai/sdk ^0.100.1` — already installed; `TextBlockParam` with `cache_control` is supported
- No new npm packages
- No DB schema changes
- No environment variable changes

### 5.5 Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Databricks path receives `cache_control` blocks → API error | Low | Existing branch guards Anthropic-only calls; verify guard covers `system` construction |
| SDK version does not support `cache_control` on `system` array | Low | Verify against `@anthropic-ai/sdk` release notes; the field is documented in Anthropic API docs |
| Cache TTL (5 min) expires mid-session for inactive users | Low | First call after expiry is a cache write, slightly more expensive; no functional impact |
| Response format changes with caching enabled | Very Low | Cache hits return identical content to cache misses; `usage.cache_read_input_tokens` appears in response |

### 5.6 Validation Strategy

1. **Unit test:** Mock `getAnthropic().messages.create()` and assert the `system` parameter is an array of `TextBlockParam` with `cache_control` set. Add to `src/server/agents/mangler.test.ts`.
2. **Integration test (manual):** Start the dev server; send two Mangler turns; inspect the Anthropic response `usage` object:
   - Turn 1: `cache_creation_input_tokens > 0`, `cache_read_input_tokens === 0`
   - Turn 2: `cache_creation_input_tokens === 0`, `cache_read_input_tokens > 0`
3. **Regression test:** Run `npm test` to confirm existing Mangler unit tests pass unchanged.
4. **Cost verification:** Compare `input_tokens` across turns 1 and 2 — turn 2 should show input tokens reduced by the size of the cached prefix.
5. **Behavioral verification:** Confirm Mangler responses remain correct; no tool-call or streaming regressions.

### 5.7 Success Criteria

- Cache read tokens confirmed on turn 2+ via `usage` field in dev
- All existing tests pass
- No observable behavioral change in Mangler responses
- Typecheck (`npm run typecheck`) passes
- Lint (`npm run lint`) passes

---

## 4b. Improvement Selection — Run 2 (2026-06-21)

### Selected: [OR-001] — Per-Run Token and Cost Tracking

**Justification against product objective:**

The product's core loop is: user delegates work to an agent → agent runs → user reviews results. Today there is zero visibility into what that delegation costs. Run 1 logged OR-001 as high-value but deferred it pending research; Run 2's frontier research (section 2.9) provides the exact SDK API needed to implement it in a single session.

The case is stronger now:
- The `SDKResultMessage.total_cost_usd` field is purpose-built and already available in `@anthropic-ai/claude-agent-sdk ^0.3.158`, which is already installed.
- `handleMessage()` in `runEngine.ts` already intercepts `result` messages and writes to the `agent_runs` table. Adding cost capture is three additional lines in the existing branch.
- The DB migration pattern (`PRAGMA table_info` + `ALTER TABLE ADD COLUMN`) is already established in `db/index.ts` with four precedents.
- Both orchestrated runs (`orchestrator.ts`) and local SDK agent runs (`agentRun.ts`) flow through the shared `runEngine.ts`, so one change covers both run types.
- The gap compounds: every run by every orchestrated agent loses its cost data forever. Implementing this now preserves data that cannot be retroactively recovered.

**Ideas excluded this run:**
- AG-001 (Local agent tool visibility): High value but requires client-side component changes across multiple files; OR-001 has higher impact and cleaner scope.
- MCP-001 (Tools-list caching): Low complexity but narrow user-visible impact (latency only). Good follow-on.
- GH-001 (Periodic GitHub sync): Very low complexity — three lines. Should be selected on a lower-effort run or combined with another small change.
- MA-001 (Summarization): Still medium complexity; appropriate after cost tracking confirms agent session patterns.
- RT-001 (Reconnection): Medium complexity; the `agent_events` table already provides the data — appropriate next high-value pick.

---

## 5b. Implementation Plan: [OR-001] Per-Run Token and Cost Tracking — Run 2

**Objective:** Capture the estimated token usage and USD cost from the Claude Agent SDK's `SDKResultMessage` at the end of each orchestrated and agent run, persist them in `agent_runs`, and surface them in the run detail view.

### 5b.1 What the SDK provides

From the official `Track cost and usage` documentation (code.claude.com, 2026):

```typescript
// SDKResultMessage (msg.type === "result") — emitted once per query() call
msg.total_cost_usd        // number — estimated total cost in USD
msg.usage.input_tokens    // number — cumulative input tokens across all steps
msg.usage.output_tokens   // number — cumulative output tokens
msg.usage.cache_creation_input_tokens  // number — tokens written to cache
msg.usage.cache_read_input_tokens      // number — tokens read from cache (discounted)
msg.modelUsage            // Record<string, { costUSD, inputTokens, outputTokens, ... }>
```

The `result` message is emitted for both `success` and `error` subtypes — failed runs that consumed tokens still report cost. `total_cost_usd` is a client-side estimate; it must not be used for billing and must be labeled accordingly in the UI.

### 5b.2 Affected Files

| File | Change |
|------|--------|
| `src/server/db/schema.ts` | Add four columns to `agent_runs` DDL: `cost_usd REAL`, `input_tokens INTEGER`, `output_tokens INTEGER`, `cache_read_tokens INTEGER` |
| `src/server/db/index.ts` | Add four idempotent `ALTER TABLE agent_runs ADD COLUMN` migration checks |
| `src/server/db/runs.ts` | Add `costUsd`, `inputTokens`, `outputTokens`, `cacheReadTokens` to `RunRow`; extend `toRun()`; add `setCostData()` method |
| `src/shared/types.ts` | Extend `AgentRun` Zod schema with four nullable number fields |
| `src/server/agents/runEngine.ts` | In `handleMessage()`, when `msg.type === "result"`, call `runsRepo.setCostData()` |
| `src/client/` (run detail component) | Display cost and token data when available on a completed run |

### 5b.3 Implementation Details

**Schema addition (`schema.ts`)** — add to the `agent_runs` CREATE TABLE:
```sql
cost_usd       REAL,
input_tokens   INTEGER,
output_tokens  INTEGER,
cache_read_tokens INTEGER
```

**Migration (`db/index.ts`)** — following the existing pattern:
```typescript
const runCols = db.prepare("PRAGMA table_info(agent_runs)").all() as { name: string }[];
if (!runCols.some((c) => c.name === "cost_usd"))
  db.exec("ALTER TABLE agent_runs ADD COLUMN cost_usd REAL");
if (!runCols.some((c) => c.name === "input_tokens"))
  db.exec("ALTER TABLE agent_runs ADD COLUMN input_tokens INTEGER");
if (!runCols.some((c) => c.name === "output_tokens"))
  db.exec("ALTER TABLE agent_runs ADD COLUMN output_tokens INTEGER");
if (!runCols.some((c) => c.name === "cache_read_tokens"))
  db.exec("ALTER TABLE agent_runs ADD COLUMN cache_read_tokens INTEGER");
```
Note: the `runCols` variable is already declared in `db/index.ts` from the `cli` column migration. Reuse it; do not re-declare.

**Repository method (`runs.ts`):**
```typescript
setCostData(id: string, data: { costUsd: number | null; inputTokens: number | null; outputTokens: number | null; cacheReadTokens: number | null }): void {
  db().prepare(
    "UPDATE agent_runs SET cost_usd = ?, input_tokens = ?, output_tokens = ?, cache_read_tokens = ? WHERE id = ?"
  ).run(data.costUsd, data.inputTokens, data.outputTokens, data.cacheReadTokens, id);
}
```
Also extend `RunRow` and `toRun()` to map the new columns.

**`runEngine.ts` `handleMessage()` — result branch:**
```typescript
if (msg.type === "result") {
  const summary = msg.subtype === "success" ? msg.result : `ended: ${msg.subtype}`;
  emit(runId, "result", { subtype: msg.subtype, text: summary });
  runsRepo.setSummary(runId, String(summary).slice(0, 800));
  runsRepo.setStatus(runId, msg.subtype === "success" ? "done" : "failed");
  // Capture cost/usage — present on both success and error subtypes
  runsRepo.setCostData(runId, {
    costUsd: msg.total_cost_usd ?? null,
    inputTokens: msg.usage?.input_tokens ?? null,
    outputTokens: msg.usage?.output_tokens ?? null,
    cacheReadTokens: msg.usage?.cache_read_input_tokens ?? null,
  });
  return true;
}
```

**`AgentRun` Zod type (`types.ts`):**
```typescript
export const AgentRun = z.object({
  // ... existing fields ...
  costUsd: z.number().nullable(),
  inputTokens: z.number().nullable(),
  outputTokens: z.number().nullable(),
  cacheReadTokens: z.number().nullable(),
});
```

**UI:** In the run detail component, when `run.costUsd` is non-null, display:
```
~$0.0042 est. · 8,400 in / 1,200 out (320 cached)
```
The `~` prefix and "est." suffix are required per the SDK documentation warning that `total_cost_usd` is a client-side estimate.

### 5b.4 Dependencies

- `@anthropic-ai/claude-agent-sdk ^0.3.158` — already installed; `SDKResultMessage.total_cost_usd` and `.usage` are confirmed in the SDK docs
- No new npm packages
- No new API endpoints (cost data is embedded in the existing run object returned by `GET /api/runs`)

### 5b.5 Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| `total_cost_usd` drifts from actual billing | High (by design) | Label as "~$X est." in UI; document the caveat in a tooltip |
| SDK type for `SDKResultMessage` does not export `total_cost_usd` at the installed version | Low | Check the installed SDK's TypeScript types before writing runEngine.ts change; fall back to `(msg as any).total_cost_usd` if needed with a `// TODO` comment |
| PTY runs never emit a result message; columns stay null | Expected | `null` cost is handled correctly by the UI "when non-null" guard |
| `runCols` variable name collision in `db/index.ts` | Low | The existing `runCols` declaration on line 32 covers all future `agent_runs` column checks; do not redeclare |

### 5b.6 Validation Strategy

1. **Unit tests:** Add to `src/server/db/runs.test.ts` — test that `setCostData()` persists all four fields; test `null` inputs are handled; test `toRun()` maps the new fields.
2. **Integration test (manual):** Start the dev server; create a short orchestrated run (or agent run). After it completes, query SQLite directly: `SELECT cost_usd, input_tokens, output_tokens FROM agent_runs ORDER BY created_at DESC LIMIT 1` — confirm non-null values.
3. **Regression:** Run `npm test` — confirm all existing run-related tests pass.
4. **Migration:** Test against a pre-existing DB by renaming `data.db` to simulate an upgrade — `initDb()` must add the new columns without errors.
5. **UI:** Verify cost line appears in the run detail view only for completed orchestrated/agent runs and is absent for PTY runs.
6. **Typecheck + lint:** `npm run typecheck && npm run lint` — zero errors.

### 5b.7 Success Criteria

- `agent_runs.cost_usd` is non-null for every completed orchestrated or agent run
- Run detail view shows `~$X est.` with token breakdown
- PTY runs show no cost line (null gracefully hidden)
- All existing tests pass; typecheck and lint clean
- DB migration is idempotent (safe to run twice against the same database)

---

*End of Run 1 — 2026-06-07*

---

*End of Run 2 — 2026-06-21*
