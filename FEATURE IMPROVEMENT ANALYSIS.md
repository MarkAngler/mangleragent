# FEATURE IMPROVEMENT ANALYSIS

> **Persistent ledger for nightly improvement runs.**
> Never delete prior entries. Append new ideas under their component, using the stable ID format below.
> Status values: `Proposed` | `Planned` | `Done`

---

## Run Log

| Run | Date | Ideas Added | Idea Selected |
|-----|------|-------------|---------------|
| 1 | 2026-06-07 | MA-001, MA-002, MA-003, OR-001, OR-002, OR-003, RT-001, SC-001, SC-002, SC-003, ME-001, ME-002, DF-001 | MA-002 |
| 2 | 2026-06-20 | MCP-001, LA-001, GH-001, MA-004 | MA-004 |

---

## 1. Product Comprehension

### Vision

Mangled Agents is a local-first, single-package full-stack TypeScript workspace for a staff engineer to manage software projects and orchestrate Claude Code agents. The user talks to **Mangler** — a persistent chat agent — to track work, create kanban tickets, and delegate coding tasks to isolated sub-agents that edit files and execute commands on the local machine. Everything runs bound to `127.0.0.1`; there is no cloud dependency beyond the Anthropic API.

### Core Component Inventory (as of 2026-06-07)

| # | Component | Primary Files | Maturity | Key Gaps |
|---|-----------|--------------|----------|----------|
| 1 | **Mangler Chat Agent** | `src/server/agents/mangler.ts`, `manglerTools.ts` | High | 12-turn hard cap with no summarization; no prompt caching; full message history sent each turn |
| 2 | **Orchestrated Agent Runs** | `src/server/agents/orchestrator.ts` | High | Plan approval unlocks all tools globally; no token/cost metrics stored; no run resume after failure |
| 3 | **PTY Terminal** | `src/server/agents/pty.ts`, `pty.serialize.ts` | Medium | No automatic reconnection; sessions marked stopped on server restart |
| 4 | **Kanban Board** | `src/server/db/tickets.ts`, `src/shared/board.ts` | Medium | No ticket→run linking; no blocking relationships or story-point estimates |
| 5 | **Real-time Hub** | `src/server/realtime/hub.ts` | Low-Medium | No sequence numbers; no event buffering; client disconnect = all live events lost |
| 6 | **Definitions System** | `src/server/defs.ts`, `src/server/api/defs.ts` | Medium | No versioning; no diff history; no validation of definition schema |
| 7 | **Scheduling** | `src/server/scheduler.ts`, `src/server/cron.ts` | Low | 30 s polling; no retry on failure; no error column; missed runs silently skipped |
| 8 | **External Agent Chat** | `src/server/agents/externalAgentChat.ts`, `genie.ts` | Early | No streaming parity with Mangler; no tool-call transparency |
| 9 | **Memory (Honcho)** | `src/server/honcho.ts` | Low | Off by default; requires external SaaS; no local fallback; conversation history grows unbounded |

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
- **Status:** Proposed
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

*End of Run 1 — 2026-06-07*

---

## Run 2 — 2026-06-20

---

### 1.1 Component Inventory Update (as of 2026-06-20)

Three components present in the codebase were not captured in Run 1. They are mature, production-wired, and generate their own improvement opportunities.

| # | Component | Primary Files | Maturity | Key Gaps |
|---|-----------|--------------|----------|----------|
| 10 | **Local Agents (task/coding)** | `src/server/agents/agentRun.ts`, `src/server/db/agents.ts` | High | No fan-out parallelism; chat context grows unbounded across resume turns; no token budget per session |
| 11 | **GitHub Sources** | `src/server/github/sync.ts`, `src/server/db/githubSources.ts` | Medium | Sync errors are stored in `last_error` but never surfaced to the UI; no notification on failure |
| 12 | **MCP Server Management** | `src/server/agents/mcp.ts`, `src/server/db/mcpServers.ts` | Medium | No live health status in the UI; silent failures (logged to server console only); no circuit breaker or reconnect backoff |

**Confirmed from source reading:**
- `mangler.ts:75` — `MAX_TURNS = 12` hard cap is unchanged. All 12 turns send the full `messages` array with no compression.
- `hub.ts` — Pure broadcast set, no sequence numbering, no buffering. RT-001 gap confirmed.
- `agentRun.ts:135` — `runLocalAgentTurn` passes `resume` (SDK session ID) for continuity, but the in-memory history passed to `query()` is the full conversation history from the DB.
- `mcp.ts:135-172` — `loadMcpToolset` logs errors and skips failed servers; nothing reaches the client.

---

### 2.7 Multi-Agent Fan-Out and Parallelism

**Key advances (2025–2026):**

- **Claude Agent SDK sub-agents and Agent Teams** (2026): Fan-out to parallel sub-agents cuts independent multi-file work by 50–70%. The "split-and-merge" pattern decomposes a task into N independent chunks, dispatches each to a sub-agent with its own context window, and the parent merges results. Production studies found 36–50% wall-clock reduction on content and research workflows.
  - Sources: [Zylos Research — Parallel Concurrency in Production AI Agents, Apr 2026](https://zylos.ai/research/2026-04-26-parallel-concurrency-agent-execution/); [MindStudio — Claude Code Sub-Agents Guide 2026](https://www.mindstudio.ai/blog/claude-code-sub-agents-guide); [MindStudio — Split-and-Merge Pattern, 2026](https://www.mindstudio.ai/blog/claude-code-split-and-merge-pattern-sub-agents)
- **Key caution:** Slowest agent determines total latency ("straggler problem"). Unbounded fan-out against rate-limited APIs is a leading cause of multi-agent production outages.
  - Source: [Digital Applied — Multi-Agent Orchestration Patterns 2026](https://www.digitalapplied.com/blog/multi-agent-orchestration-5-patterns-that-work)
- The Agent Teams feature (agents communicating via mailbox) is distinct from fire-and-forget sub-agents; teams are for tasks requiring coordination, not just parallel independent work.
  - Sources: [laozhang.ai — Agent Teams, 2026](https://blog.laozhang.ai/en/posts/claude-code-agent-teams); [Shipyard — Multi-agent orchestration Claude Code 2026](https://shipyard.build/blog/claude-code-multi-agent/)

**Conflicts / caveats:** Parallel fan-out requires careful handling of shared SQLite writes; concurrent `runsRepo` updates from N goroutines must not collide. SQLite WAL mode (likely already on) serializes writers, so correctness is maintained at the cost of some throughput.

---

### 2.8 MCP Server Health, Governance, and Error Recovery

**Key advances (2025–2026):**

- **MCP-native health checks**: The correct health signal for an MCP server is a successful `list_tools` call, not a TCP ping. A server that accepts a TCP connection but hangs on `list_tools` is effectively dead. Production patterns call `list_tools` on a short timeout (2 s) and cache the result for 30 s to avoid hammering servers.
  - Sources: [MCPcat — Connection Health Checks, 2026](https://mcpcat.io/guides/implementing-connection-health-checks/); [MCPcat — Error Handling Best Practices, 2026](https://mcpcat.io/guides/error-handling-custom-mcp-servers/)
- **Circuit breaker pattern**: After N consecutive failures, mark the server as "open circuit" and stop attempting connections for a backoff window. Reset to half-open on next health check. This prevents a single dead server from adding latency to every Mangler turn.
  - Source: [MCPcat — Error Handling Best Practices, 2026](https://mcpcat.io/guides/error-handling-custom-mcp-servers/)
- **MCP OAuth 2.1**: Remote MCP servers are moving to OAuth 2.1 + PKCE with tool-level scope granularity. Relevant for `http`/`sse` transport servers that use the `headers` field for auth today.
  - Sources: [WorkOS — Everything about MCP in 2026](https://workos.com/blog/everything-your-team-needs-to-know-about-mcp-in-2026); [Maxim — Top 5 Enterprise MCP Gateways 2026](https://www.getmaxim.ai/articles/top-5-enterprise-mcp-gateway-solutions-in-2026/)
- Enterprise MCP registries with security audits and SLA commitments are planned for Q4 2026 by the Agentic AI Foundation. A curated marketplace of pre-audited servers is approaching.
  - Source: [Toloka — Future of MCP 2026 roadmap](https://toloka.ai/blog/the-future-of-mcp-enterprise-adoption/)

---

### 2.9 Cascaded Context Compression for Long-Running Agent Conversations

**Key advances (2025–2026):**

- **Multi-layer cascade** is the production consensus: compress tool outputs first (cheapest), apply sliding-window to drop oldest turns second, invoke LLM summarization only as a last resort.
  - Source: [Medium — Multi-Layered Approach for Context Summarization in Long-Running AI Agents, 2026](https://medium.com/@kevaljagani1/multi-layered-approach-for-context-summarization-in-long-running-ai-agents-2a7826fc3a5f)
- **Do not compress too aggressively**: A 99.3% token reduction increases total cost because agents re-fetch forgotten information. Summaries should retain 60–80% of the semantic content of what they replace.
  - Source: [Medium — Automatic Context Compression in LLM Agents, 2026](https://medium.com/the-ai-forum/automatic-context-compression-in-llm-agents-why-agents-need-to-forget-and-how-to-help-them-do-it-43bff14c341d)
- **LangChain Deep Agent context management** (Feb 2026): Compress only completed tool-call exchanges (user + assistant + tool_result round-trips), never split an in-flight tool chain. The canonical conversation record is kept in full on disk; only the working context is compressed.
  - Source: [LangChain — Context Management for Deep Agents, 2026](https://www.langchain.com/blog/context-management-for-deepagents)
- **HiMeS (Hippocampus-inspired Memory System, Jan 2026)**: Three-tier model — short-term (recent turns), mid-term (compressed summaries), long-term (vector-retrieved facts). The short-term/mid-term boundary is the most practical target for an in-product implementation.
  - Source: [arXiv:2601.06152 — HiMeS, Jan 2026](https://arxiv.org/pdf/2601.06152)

---

### 2.10 GitHub Integration for AI Coding Agents

**Key advances (2025–2026):**

- **Agentic code review shipped March 2026** (GitHub Copilot): Review agent gathers full project context before suggesting changes, then passes suggestions directly to a coding agent to generate fix PRs automatically.
  - Source: [NxCode — GitHub Copilot 2026 guide](https://www.nxcode.io/resources/news/github-copilot-complete-guide-2026-features-pricing-agents)
- **PR volume up 29% YoY** in 2026 as AI-assisted coding accelerates authoring faster than manual review can absorb. Human review remains essential (30% suggestion acceptance rate in enterprise deployment).
  - Source: [Qodo — GitHub AI Code Review 2026](https://www.qodo.ai/blog/github-ai-code-review/)
- **Greptile** posts structured review comments on GitHub PRs automatically; **Qodo** maintains multi-repo persistent context for governance-aligned review. Both demonstrate that PR review automation is an LLM-amenable task with clear user value.
  - Source: [Manus.im — Best AI Code Review Tools 2026](https://manus.im/blog/best-ai-tools-for-code-review)

---

## 3. New Ideas (Run 2)

---

### Component: MCP Server Management

---

#### [MCP-001] MCP Server Live Health Probe
- **Date:** 2026-06-20
- **Status:** Proposed
- **Enabling advancement:** MCP-native health check pattern (call `list_tools` on a short timeout, not a TCP ping); circuit breaker with exponential backoff (MCPcat, 2026)
- **Gap addressed:** When an MCP server is unreachable, `loadMcpToolset` logs the error to the server console and silently skips the server. The user's UI shows no health status per server; they discover failures only when Mangler doesn't offer expected tools.
- **User benefit:** The Settings → MCP Servers page shows a live health badge (green/amber/red) per server. Users can see at a glance which servers are connected, how many tools they expose, and the last error message. A "Test connection" button triggers an on-demand probe.
- **Approach:** Add a `GET /api/mcp-servers/:id/health` endpoint that calls the existing `testMcpServer(server)` function and returns `{ connected: boolean, toolCount: number, latencyMs: number, error?: string }`. Cache the result in a process-level `Map<serverId, HealthResult>` for 30 s to avoid hammering servers. On `loadMcpToolset` failure, update the cache with the error. Client calls the health endpoint on page load and after any edit. Add a simple circuit-breaker flag per server: after 3 consecutive failures in `loadMcpToolset`, skip the server entirely until the next health check passes.
- **Affected files:** `src/server/agents/mcp.ts`, `src/server/api/mcpServers.ts`, client MCP server settings component
- **Complexity:** Low-Medium (endpoint is thin; existing `testMcpServer` does the work; circuit-breaker state is process-level memory)
- **Risk:** `testMcpServer` spawns a new client connection outside the cache; for stdio servers this creates a child process. Short-lived but adds latency to the health probe — timeout it at 5 s.

---

### Component: Local Agents (task/coding)

---

#### [LA-001] Parallel Agent Fan-Out via `delegate_parallel` Mangler Tool
- **Date:** 2026-06-20
- **Status:** Proposed
- **Enabling advancement:** Claude Agent SDK fan-out sub-agent pattern; production measurements showing 36–50% wall-clock reduction for independent tasks (Zylos Research, Apr 2026)
- **Gap addressed:** Mangler can delegate tasks only one at a time. When a user says "run the linter fixer on all three projects," Mangler dispatches three sequential runs. With independent tasks, this wastes wall-clock time proportional to N.
- **User benefit:** Users can instruct Mangler to parallelize independent work. The new `delegate_parallel` tool accepts an array of `{agentId, projectId, prompt}` items, fires all runs concurrently, and returns a list of run IDs. Expected 36–50% wall-clock reduction on N-way independent task batches.
- **Approach:** Add `delegate_parallel` to `manglerTools.ts`. The tool calls `Promise.allSettled(items.map(item => startAgentRun(...)))` — but since `startAgentRun` is long-running, the tool must fire the runs without awaiting completion, returning the run IDs immediately (fire-and-forget, consistent with the existing `delegate_ticket` pattern). Mangler informs the user which runs were launched and that they're running in parallel. Cap fan-out at 5 to avoid overwhelming the system.
- **Affected files:** `src/server/agents/manglerTools.ts`, potentially `src/server/api/agents.ts`
- **Complexity:** Medium (the core is a loop over existing `startAgentRun` calls; the hard part is describing the result clearly in the tool output and preventing user-confusing outcomes if one run fails to start)
- **Risk:** Rate limits from Claude API under concurrent runs; straggler problem means the slowest run sets the total wall-clock time; concurrent SQLite writes to `agent_events` require WAL mode (likely already on)

---

### Component: GitHub Sources

---

#### [GH-001] GitHub Sync Error Surface in UI
- **Date:** 2026-06-20
- **Status:** Proposed
- **Enabling advancement:** Existing `last_error` column in `github_sources` table; existing `broadcast` hub already sends `github.sources.updated` event
- **Gap addressed:** GitHub source sync failures are stored in `last_error` and `last_synced_at` in the DB but the Definitions page shows no visual signal when a source last failed. A developer who adds a GitHub source with a typo in the branch name discovers the failure only by inspecting the DB directly.
- **User benefit:** The Definitions → GitHub Sources list shows a red error badge with the last error message inline when `last_error` is set and `last_synced_at` is `null` or older than `last_error_at`. On each sync, the badge clears on success. No polling needed — the hub's existing `github.sources.updated` event triggers the client refetch.
- **Approach:** Return `lastError` and `lastSyncedAt` from `GET /api/github` (already in the DB row). In the client list component, render a conditional badge: if `source.lastError && source.lastSyncedAt < errorAt`, show the error string in an amber callout. On manual "Sync now" action, clear the badge optimistically.
- **Affected files:** `src/server/db/githubSources.ts` (ensure `last_error` is returned), client GitHub Sources component
- **Complexity:** Low (UI-only change; data is already stored; event is already emitted)
- **Risk:** Minimal

---

### Component: Mangler Chat Agent

---

#### [MA-004] Cascaded In-Memory Context Compression
- **Date:** 2026-06-20
- **Status:** Planned
- **Enabling advancement:** Multi-layer cascade pattern (tool-output truncation → sliding window → LLM summarization); LangChain deep-agent context management guidance (Feb 2026); HiMeS three-tier memory model (arXiv:2601.06152, Jan 2026)
- **Gap addressed:** Mangler has a `MAX_TURNS = 12` hard cap and no compression. Every turn re-sends the full DB conversation history. In a 12-turn session with tool calls, the messages array can carry 15–25 `MessageParam` objects and tens of thousands of tokens. The conversation ends abruptly at turn 12 with no user recourse (MA-001 identified this; this idea supersedes it with a concrete multi-layer approach).
- **User benefit:** Mangler conversations continue indefinitely without hitting a hard wall. Compression is invisible to the user — the assistant maintains awareness of session intent, artifacts created, and next steps. The canonical conversation record in the DB is never modified; only the working context passed to the API is compressed.
- **Approach:** See Section 6 (Implementation Plan) below.
- **Affected files:** `src/server/agents/mangler.ts`
- **Complexity:** Medium (no new dependencies; no DB migration; pure in-memory transformation of the messages array before each API call)
- **Risk:** Tool-call ID pairing constraint: a `tool_use` block in an `assistant` message must be paired with a `tool_result` block in the immediately following `user` message. Compression must never split this pair.

---

## 4. Improvement Selection (Run 2)

### Selected: [MA-004] — Cascaded In-Memory Context Compression

**Justification against product objective:**

Mangler is the product's primary interface: the user talks to it, it tracks work, and it delegates coding tasks. The hard 12-turn cap is the most visible limitation in daily use — a planning session that discovers complexity mid-way, or a delegation conversation that requires back-and-forth, hits the wall and terminates. The user must start a new conversation and re-establish context manually.

MA-004 removes this constraint permanently and invisibly. The change is localized to a single file (`mangler.ts`), requires no new dependencies, no DB schema changes, and no client modifications. The multi-layer cascade approach from LangChain and HiMeS research is concrete, battle-tested, and safe: compress tool outputs (lossless in practice), then drop oldest complete exchange pairs (low loss), then LLM-summarize only if still over threshold (rare). The canonical DB record is untouched.

MA-001 (from Run 1) identified the same gap but proposed only the LLM summarization layer. MA-004 supersedes it with a full multi-layer approach that is cheaper (layer 1 and 2 have zero additional API cost), safer (avoids aggressive compression that causes re-fetching), and more specific in implementation.

**Ideas excluded this run:**
- MCP-001 (Health Probe): High value, but the current MCP failures are non-blocking (Mangler still works, just without the downed server). MA-004 affects every single Mangler session.
- LA-001 (Fan-Out): High potential but the straggler problem and concurrent SQLite write risks require more design before planning.
- GH-001 (Sync Errors): Low complexity but also low daily impact — GitHub sync is infrequent.

---

## 6. Implementation Plan: [MA-004] Cascaded In-Memory Context Compression

**Objective:** Allow Mangler conversations to continue indefinitely by compressing the working context before it exceeds a practical token threshold, without modifying the DB record and without splitting tool-call pairs.

### 6.1 Design Constraints

1. **Never modify DB records.** `messagesRepo.list()` returns the canonical history; we compress a copy in memory only.
2. **Never split a tool-call pair.** An `assistant` message whose final content block is `type: "tool_use"` must always be followed by the `user` message carrying the corresponding `tool_result`. These two messages travel together as an atomic unit.
3. **Preserve at least the last 4 complete turns** (8 messages) uncompressed so the model always has fresh context.
4. **Layer 1 before Layer 2.** Tool-output truncation is lossless and has zero API cost; always run it first.
5. **Layer 2 before Layer 3.** Sliding-window drop is free; LLM summarization costs a second API call.

### 6.2 Three Compression Layers

**Layer 1 — Tool-result content truncation**

Tool results (the `content` string inside a `tool_result` block) can be thousands of tokens — e.g., a `list_tickets` call returning 50 tickets, or a `run_command` returning a long build log. Cap each tool result's `content` at 2,000 characters and append `[…${n} chars omitted]` when truncated. This preserves the structural shape of the conversation (all messages remain) while dramatically reducing token count.

Trigger: always. This is a pre-processing pass on every call, not a threshold response.

**Layer 2 — Sliding window: drop oldest complete exchange pair**

When the working `messages` array exceeds `COMPRESS_THRESHOLD = 16` items (8 turns), drop the oldest "complete exchange" — defined as:
- one `user` message that is NOT a `tool_result`-only message, plus
- its following `assistant` message(s), plus
- any `user` tool-result messages immediately following (to clear the tool-call chain)

Repeat until `messages.length <= COMPRESS_THRESHOLD`.

This is O(n) over the array and costs nothing.

**Layer 3 — LLM summarization (last resort)**

If after Layer 2 the array still exceeds `HARD_THRESHOLD = 20` items (can occur if a single turn generated many tool calls), summarize the first 8 messages into a single synthetic assistant message:

```
[Earlier context summary]
The user's session began with: <intent>. Key actions taken: <bullet list of tool calls and outcomes>. Artifacts created: <list>. Current state: <brief>.
```

Replace those 8 messages with the synthetic message. This uses a cheap, short LLM call with `max_tokens: 300` and the existing `getAnthropic()` client.

Layer 3 is expected to fire rarely (only when a single turn produced >4 tool calls, which is unusual).

### 6.3 Affected Files

| File | Change |
|------|--------|
| `src/server/agents/mangler.ts` | Add `compressMessages()` function; call it at the top of the turn loop before each API call |

No other files. The function is pure (takes `MessageParam[]`, returns `MessageParam[]`) and can be tested in isolation.

### 6.4 Implementation Sketch

```typescript
const COMPRESS_THRESHOLD = 16;  // items → Layer 2 activates
const TOOL_RESULT_CAP = 2000;   // chars → Layer 1 always active
const LAYER3_THRESHOLD = 20;    // items → Layer 3 activates (rare)

function truncateToolResults(messages: Anthropic.MessageParam[]): Anthropic.MessageParam[] {
  return messages.map((m) => {
    if (m.role !== "user" || !Array.isArray(m.content)) return m;
    const content = m.content.map((block) => {
      if (block.type !== "tool_result" || typeof block.content !== "string") return block;
      if (block.content.length <= TOOL_RESULT_CAP) return block;
      return { ...block, content: block.content.slice(0, TOOL_RESULT_CAP) + `\n[…${block.content.length - TOOL_RESULT_CAP} chars omitted]` };
    });
    return { ...m, content };
  });
}

// Returns the index of the first complete droppable exchange pair in `messages`,
// or -1 if none. A droppable block starts at a user message that is NOT purely tool_results
// and ends just before the next such user message (or the last PRESERVE_TAIL messages).
function findDroppableBlock(messages: Anthropic.MessageParam[], preserve: number): { start: number; end: number } | null {
  // Keep at least `preserve` messages at the tail.
  const dropWindow = messages.slice(0, messages.length - preserve);
  for (let i = 0; i < dropWindow.length; i++) {
    const m = dropWindow[i];
    if (m.role !== "user") continue;
    const isToolResultOnly = Array.isArray(m.content) && m.content.every((b) => b.type === "tool_result");
    if (isToolResultOnly) continue;  // part of a prior tool chain; skip
    // Find the end: next non-tool-result user message, or end of dropWindow
    let end = i + 1;
    while (end < dropWindow.length) {
      const next = dropWindow[end];
      const nextIsToolResultOnly = next.role === "user" && Array.isArray(next.content) && next.content.every((b) => b.type === "tool_result");
      if (next.role === "user" && !nextIsToolResultOnly) break;
      end++;
    }
    return { start: i, end };
  }
  return null;
}

async function compressMessages(messages: Anthropic.MessageParam[]): Promise<Anthropic.MessageParam[]> {
  // Layer 1: always truncate oversized tool results
  let working = truncateToolResults(messages);

  // Layer 2: sliding window
  const PRESERVE_TAIL = 8;
  while (working.length > COMPRESS_THRESHOLD) {
    const block = findDroppableBlock(working, PRESERVE_TAIL);
    if (!block) break;
    working = [...working.slice(0, block.start), ...working.slice(block.end)];
  }

  // Layer 3: LLM summarization (rare; only when layer 2 can't compress enough)
  if (working.length > LAYER3_THRESHOLD) {
    const toSummarize = working.slice(0, 8);
    try {
      const res = await getAnthropic().messages.create({
        model: DEFAULT_MANGLER_MODEL,
        max_tokens: 300,
        system: "Produce a concise structured summary of the following conversation segment. Include: the user's intent, key tool calls made and their outcomes, and any artifacts created. 3–5 bullet points maximum.",
        messages: toSummarize as Anthropic.MessageParam[],
      });
      const summaryText = res.content.find((b) => b.type === "text");
      const summary: Anthropic.MessageParam = {
        role: "assistant",
        content: `[Earlier context summary]\n${summaryText && "text" in summaryText ? summaryText.text : "(summary unavailable)"}`,
      };
      working = [summary, ...working.slice(8)];
    } catch {
      // If summarization fails, proceed with the un-summarized (over-threshold) array.
      // The API call will still work; it just carries more tokens than ideal.
    }
  }

  return working;
}
```

In `runMangler`, at the top of the turn loop:

```typescript
for (let turn = 0; turn < MAX_TURNS; turn++) {
  if (controller.signal.aborted) break;
  partial = "";
  messages = await compressMessages(messages);  // ← insert here
  // ... rest of turn
}
```

Note: `MAX_TURNS = 12` is kept as a safety ceiling, but with compression the practical session length is no longer limited by it — the model sees a manageable context on every turn.

### 6.5 Dependencies

- No new npm packages
- No DB schema changes
- No client changes
- `getAnthropic()` already available in `mangler.ts`

### 6.6 Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Drop block splits a tool-call pair | Low | `findDroppableBlock` skips tool-result-only user messages; logic verified by unit test |
| Layer 3 LLM call fails mid-session | Low | Caught silently; session continues with uncompressed (over-threshold) context — no crash |
| Layer 3 summary omits a critical earlier fact | Medium | Layer 3 only fires when >20 messages — the most recent 8+ are always preserved uncompressed |
| `COMPRESS_THRESHOLD` is too aggressive for short sessions | Low | Layer 1 always runs; Layer 2 only fires when >16 messages (>8 turns already sent) |
| Databricks path receives a compressed array | None | Compression is applied to the `messages` array before the `if (provider === "databricks")` branch; both paths benefit equally |

### 6.7 Validation Strategy

1. **Unit tests** (add to `src/server/agents/mangler.test.ts`):
   - `truncateToolResults`: assert a 5,000-char tool result is capped at 2,000 with the truncation suffix
   - `findDroppableBlock`: assert it returns `null` when only tool-result messages remain in the drop window
   - `compressMessages` with a 20-message array: assert output length ≤ `COMPRESS_THRESHOLD`
   - `compressMessages` preserves the last 8 messages unchanged
   - `compressMessages` never separates a `tool_use` assistant message from its `tool_result` user message

2. **Integration test (manual)**:
   - Start dev server; hold a conversation past 12 turns by making 8+ tool calls (e.g., `list_projects`, `list_tickets` x3, `create_ticket` x3, `move_ticket` x2)
   - Verify Mangler does not terminate at turn 12 and continues responding coherently
   - Inspect server logs for compression activity

3. **Regression**: `npm test` — all existing `mangler.test.ts` cases must pass unchanged.

4. **Cost check**: Compare `usage.input_tokens` on turn 10 before and after the change; after, it should plateau rather than growing linearly.

### 6.8 Success Criteria

- Mangler conversation continues past turn 12 without error
- `truncateToolResults`, `findDroppableBlock`, and `compressMessages` unit tests pass
- Full test suite passes (`npm test`)
- `npm run typecheck` passes with zero errors
- `npm run lint` passes with zero errors
- No observable behavioral regression in Mangler responses in the first 12 turns

---

*End of Run 2 — 2026-06-20*
