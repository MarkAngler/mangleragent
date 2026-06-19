# FEATURE IMPROVEMENT ANALYSIS

> **Persistent ledger for nightly improvement runs.**
> Never delete prior entries. Append new ideas under their component, using the stable ID format below.
> Status values: `Proposed` | `Planned` | `Done`

---

## Run Log

| Run | Date | Ideas Added | Idea Selected |
|-----|------|-------------|---------------|
| 1 | 2026-06-07 | MA-001, MA-002, MA-003, OR-001, OR-002, OR-003, RT-001, SC-001, SC-002, SC-003, ME-001, ME-002, DF-001 | MA-002 |
| 2 | 2026-06-19 | LA-001, LA-002, MC-001, MA-004, MA-005, GH-001 | LA-001 |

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

## Run 2 — 2026-06-19

---

### 1. Product Comprehension Update

#### Component Inventory Additions (new since Run 1)

Four new production components have been shipped since 2026-06-07:

| # | Component | Primary Files | Maturity | Key Gaps |
|---|-----------|--------------|----------|----------|
| 10 | **Local SDK Agents** | `src/server/agents/agentRun.ts`, `src/server/db/agents.ts` | Medium | Tool calls in agent chat invisible to UI; no streaming tool transparency; agent-approval LLM calls uncached |
| 11 | **MCP Servers** | `src/server/agents/mcp.ts`, `src/server/db/mcpServers.ts` | Medium | `listTools()` called every Mangler turn (no per-session cache); tools array never prompt-cached; no discovery mechanism |
| 12 | **GitHub Sources** | `src/server/github/sync.ts`, `src/server/github/client.ts` | Medium | Sync is manual-only or on server start; no scheduled resync; no webhook receiver |
| 13 | **Commit Message AI** | `src/server/agents/commitMessage.ts` | Low-Medium | No prompt caching; no UX for rejection and regeneration |

#### Amendments to Existing Component Assessments (as of 2026-06-19)

- **Mangler Chat Agent (1)**: MA-002 is marked `Done`. Inspection confirms `system` is now a single `TextBlockParam` with `cache_control: { type: "ephemeral" }`. However, the entire system string—including the volatile `manglerAgentsPrompt()` + `memory` suffix—is merged into one block, so cache is busted whenever the agents list or Honcho memory changes. Additionally, the `tools` array (15+ built-in tools + MCP tools) is **never cached**, leaving tokens on the table given the strict caching hierarchy: tools → system → messages.
- **Scheduling (7)**: Schedules can now target a `localAgentId` directly, bypassing Mangler. The `agent_id` FK exists in the schema. SC-001 (failure tracking) remains unimplemented.

---

### 2. Frontier Research Findings (Run 2)

#### 2.7 Anthropic Prompt Caching — Tools Array

**Key findings:**

- Anthropic's prompt caching hierarchy is strict: **tools → system → messages**. Changing a tool invalidates all subsequent cache levels (system + messages).
- `cache_control: { type: "ephemeral" }` may be placed on **individual tool objects** in the `tools` array. All tools up to and including the marked tool are cached as a single prefix.
- Standard pattern: mark the last tool in the stable built-in list; dynamic/MCP tools appended beyond the breakpoint are not cached but do not bust the breakpoint.
- Up to 4 total `cache_control` breakpoints per request (tools, system, and up to 2 in messages).
- SDK: `Anthropic.ToolParam` accepts an optional `cache_control` field natively.
  - Sources: [Anthropic — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching); [StartDebugging — Adding prompt caching, Apr 2026](https://startdebugging.net/2026/04/how-to-add-prompt-caching-to-an-anthropic-sdk-app-and-measure-the-hit-rate/); [Technspire — Prompt caching comparison 2026](https://technspire.com/en/blog/prompt-caching-2026-real-cost-wins)

**Current gap in Mangled Agents:** `manglerTools.ts` exports `anthropicTools` as a plain `Anthropic.Tool[]` with no `cache_control` markers. The 15+ built-in tools are resent as fresh input tokens on every Mangler turn. At 2,000–5,000 tool-definition tokens per turn, this is a clear waste.

#### 2.8 AG-UI Agent-User Interaction Protocol

**Key findings:**

- **AG-UI** is an open, event-driven protocol (launched early 2026) that standardizes real-time communication between AI agent backends and user interfaces over HTTP streaming or WebSocket. Adopted by AWS Bedrock AgentCore Runtime (March 2026) and Microsoft Agent Framework.
  - Sources: [AG-UI events docs](https://docs.ag-ui.com/concepts/events); [Nerova.ai — What is AG-UI, 2026](https://nerova.ai/guides/what-is-ag-ui-agent-user-interaction-protocol-2026); [DataCamp — AG-UI overview](https://www.datacamp.com/tutorial/ag-ui)
- **Key event types for tool transparency:** `ToolCallStart` (tool name, id), `ToolCallArgs` (streaming arguments delta), `ToolCallEnd` (final state), `TextMessageContent` (text delta), `RunCompleted`, `RunError`.
- **UX verdict from 2026 research:** "As agents become more capable, UIs will focus on control and transparency over speed. Users want to see what the agent did." Frameworks that expose intermediate tool execution win user trust.
  - Source: [Fuselab Creative — Agent UX 2026](https://fuselabcreative.com/ui-design-for-ai-agents/)
- **Relevance:** `runLocalAgentTurn` in `agentRun.ts` currently suppresses all tool call activity in the agent chat path. The `assistant` SDK messages containing `tool_use` blocks are filtered to text-only. Users of task agents (which work entirely through MCP tools) see a blank screen while the agent is running.

**Conflict note:** AG-UI is an HTTP-streaming protocol designed for stateless agents; Mangled Agents' WS hub is already a superset for stateful streaming. The AG-UI event taxonomy is the useful artifact, not the transport.

#### 2.9 MCP Server Discovery (2026 Roadmap)

**Key findings:**

- The MCP roadmap for H2 2026 includes **MCP Server Cards**: structured metadata documents exposed via `.well-known/mcp.json` or `.well-known/mcp/server-card.json`, enabling registry crawlers and clients to discover servers without a full handshake (SEP-1649, SEP-2127).
  - Sources: [MCP Blog — 2026 Roadmap](https://blog.modelcontextprotocol.io/posts/2026-mcp-roadmap/); [Ekamoira — MCP Server Discovery guide, 2026](https://www.ekamoira.com/blog/mcp-server-discovery-implement-well-known-mcp-json-2026-guide); [GitHub MCP Registry announcement](https://github.blog/ai-and-ml/github-copilot/meet-the-github-mcp-registry-the-fastest-way-to-discover-mcp-servers/)
- MCP server ecosystem: 97 million monthly SDK downloads as of March 2026; 200+ community servers for GitHub, Slack, PostgreSQL, Stripe, Figma, Docker, Kubernetes.
- **Assessment:** Server Cards are in SEP (specification enhancement proposal) status, not yet stable. Implementing discovery in Mangled Agents is premature.

#### 2.10 Semantic Agent Routing

**Key findings:**

- **EvolveRouter** (arxiv, April 2026): co-evolves routing policy and prompt together; outperforms static routing by 12–18% on intent match.
- **CASTER** (2026): combines semantic embeddings with structural meta-features for dynamic model/agent selection; self-optimizes via on-policy negative feedback.
- **Semantic routing platforms** (GetMaxim, 2026): classify incoming requests by intent via embedding similarity, then route to the matching specialist model/agent.
  - Sources: [EvolveRouter, arxiv 2604.05149](https://arxiv.org/pdf/2604.05149); [CASTER — Ant Colony Routing, arxiv 2603.12933](https://arxiv.org/html/2603.12933); [GetMaxim — Top 5 Semantic Routing Platforms](https://www.getmaxim.ai/articles/top-5-semantic-routing-platforms-for-llm-applications/)
- **Current state in Mangled Agents:** Mangler's `delegate_to_agent` tool depends entirely on LLM judgment to pick the right agent from the `manglerAgentsPrompt()` listing. As the number of local agents grows, routing accuracy degrades with no feedback loop.

---

### 3. Idea Log (Run 2 additions)

---

### Component: Local SDK Agents

---

#### [LA-001] Tool Call Transparency in Local Agent Chat
- **Date:** 2026-06-19
- **Status:** Planned
- **Enabling advancement:** AG-UI protocol (ToolCallStart / ToolCallEnd events); existing `mangler.tool` WS event pattern already in the codebase
- **Gap addressed:** `runLocalAgentTurn` in `agentRun.ts` processes SDK messages but only extracts and broadcasts text. The `tool_use` blocks in `assistant` messages and `tool_result` blocks in `user` messages are silently discarded. Task agents that work entirely through MCP tools produce no visible output until the text reply arrives — users see a frozen chat for the duration.
- **User benefit:** Agent chat surfaces each tool invocation (name + brief input summary) and its result in real time, matching the transparency Mangler already provides via `mangler.tool` events. Users know their task agent is working; they see what it queried and what came back.
- **Approach:** Extend the `for await` loop in `runLocalAgentTurn`:  
  1. On `msg.type === "assistant"` with `tool_use` blocks: broadcast `agent.tool` with `phase: "start"` for each.  
  2. On `msg.type === "user"` with `tool_result` blocks: broadcast `agent.tool` with `phase: "done"` and a truncated result summary.  
  The `handleMessage` function in `runEngine.ts` handles the identical pattern for orchestrated runs; this is a port of that logic to the chat path. Add `agent.tool` to the `ServerMsg` discriminated union in `ws.ts`.
- **Affected files:** `src/server/agents/agentRun.ts`, `src/shared/ws.ts`, `src/client/lib/ws.ts`, and the agent chat UI component
- **Complexity:** Low-Medium (pattern already established in codebase; main work is WS type addition and client rendering)
- **Risk:** SDK `user` messages carrying tool results may contain large content; truncation already implemented in `runEngine.ts:truncate()` and can be reused

---

#### [LA-002] Per-Run Token Usage Visibility for Agent Runs
- **Date:** 2026-06-19
- **Status:** Proposed
- **Enabling advancement:** Claude Agent SDK `result` message includes subtype and summary; token usage not currently exposed by the SDK at this level, but run duration is capturable and the pattern for OR-001 (orchestrated runs) generalises
- **Gap addressed:** Agent runs (kind: "agent") have no visibility into how many turns they took, how long they ran, or any cost proxy. The `summary` field is stored on `agent_runs` but `endedAt` is never set for agent-kind runs.
- **User benefit:** Run detail view shows duration and turn count. Enables users to identify runaway agent loops.
- **Affected files:** `src/server/agents/agentRun.ts`, `src/server/db/runs.ts`
- **Complexity:** Low (record `endedAt` on completion; count turns in the loop)
- **Risk:** Minimal; purely additive

---

### Component: MCP Servers

---

#### [MC-001] MCP Tool List Per-Session Cache
- **Date:** 2026-06-19
- **Status:** Proposed
- **Enabling advancement:** Process-wide MCP connection cache already in `mcp.ts`; same TTL pattern used for fingerprint-based connection reuse
- **Gap addressed:** `loadMcpToolset()` is called at the start of every Mangler turn (`runMangler` line 151). Inside it, `client.listTools()` is called for every enabled server, every turn — even when nothing has changed. For MCP servers with many tools (e.g., a Slack server with 40 tools), this is 40+ round-trips per turn. The connection is cached but the tool listing is not.
- **User benefit:** Mangler turns start faster when MCP servers are configured. The first turn after server change remains accurate; subsequent turns skip the listing overhead.
- **Approach:** In `mcp.ts`, cache the `listTools()` result alongside the connection (same `Cached` entry). Invalidate the tool list in `invalidateMcpServer`. Add a 60-second TTL to handle server restarts gracefully.
- **Affected files:** `src/server/agents/mcp.ts`
- **Complexity:** Low (add `tools` and `toolsAt` fields to the `Cached` interface; TTL check before calling `listTools()`)
- **Risk:** Stale tool list if a server adds/removes tools without being restarted; TTL mitigates this; `invalidateMcpServer` provides manual escape hatch

---

### Component: Mangler Chat Agent

---

#### [MA-004] Tools Array Prompt Caching
- **Date:** 2026-06-19
- **Status:** Proposed
- **Enabling advancement:** Anthropic prompt caching hierarchy: tools → system → messages; `cache_control` accepted on individual `ToolParam` objects; verified in Anthropic SDK types
- **Gap addressed:** MA-002 cached the system block. The `tools` array is sent uncached on every Mangler turn. Mangler's 15+ built-in tools have detailed schemas amounting to an estimated 2,000–5,000 tokens per turn. Per the caching hierarchy, the tools prefix is processed before the system prefix and is a natural cache candidate.
- **User benefit:** Compounding savings on top of MA-002: tool definitions plus system prompt are both served from cache on turns 2+. Estimated total cached prefix: 3,000–8,000 tokens per turn.
- **Approach:** In `manglerTools.ts`, add `cache_control: { type: "ephemeral" }` to the last entry in the `anthropicTools` export. MCP tools appended beyond the breakpoint in `runMangler` are not cached but do not bust the breakpoint. Guard: only applies when provider is `anthropic` (Databricks path doesn't use the tools array in the same format — already branched in `runMangler`).
- **Affected files:** `src/server/agents/manglerTools.ts`
- **Complexity:** Very Low (2-3 lines; single breakpoint on last built-in tool)
- **Risk:** Anthropic SDK `Tool` type must accept `cache_control` field; confirmed by API docs. No behavioral impact — caching is transparent to the model.

---

#### [MA-005] System Prompt Cache Prefix Splitting
- **Date:** 2026-06-19
- **Status:** Proposed
- **Enabling advancement:** Anthropic supports up to 4 `cache_control` breakpoints per request; multi-block `system` arrays already supported (MA-002 established the array form)
- **Gap addressed:** The single cached `system` block in `runMangler` concatenates `manglerSystemPrompt() + manglerDefinitionsPrompt() + manglerAgentsPrompt() + memory`. The agents list changes when users build new agents; memory changes each turn that Honcho is active. Any change busts the entire cache including the stable base prompt and definitions.
- **User benefit:** The stable prefix (base prompt + definitions — potentially 500–2,000 tokens) remains cached even when the volatile suffix (agents list + memory — tens to hundreds of tokens) changes. Better cache hit rate; lower per-turn cost on active workspaces.
- **Approach:** Split into two `system` blocks:
  1. `{ type: "text", text: manglerSystemPrompt() + manglerDefinitionsPrompt(), cache_control: { type: "ephemeral" } }` — stable, always cached
  2. `{ type: "text", text: agentsList + memory }` — volatile, no cache_control
- **Affected files:** `src/server/agents/mangler.ts`
- **Complexity:** Very Low (restructure one variable assignment into two array elements)
- **Risk:** Order of blocks must match exactly on every turn for cache hit; the split is deterministic, so this is safe.

---

### Component: Definitions / GitHub Sources

---

#### [GH-001] Periodic GitHub Definition Sync via Scheduler
- **Date:** 2026-06-19
- **Status:** Proposed
- **Enabling advancement:** `syncAll()` in `github/sync.ts` is already SHA-gated (no-op if HEAD SHA unchanged); `scheduler.ts` already drives recurring work via `tick()`
- **Gap addressed:** GitHub definition sources are synced once on server start and on manual user trigger. A push to the tracked branch is not reflected until the server restarts or the user manually forces a sync. Users maintaining shared rule/skill libraries expect definitions to stay fresh automatically.
- **User benefit:** Rules and skills from tracked GitHub repositories stay up-to-date on every sync cycle (e.g., every 30 minutes) without user intervention. SHA gating means the actual file I/O only happens on real branch changes.
- **Approach:** In `src/server/scheduler.ts` or `src/server/index.ts`, register a fixed interval (e.g., `setInterval(syncAll, 30 * 60 * 1000)`) alongside or inside the existing scheduler tick. Alternatively, add a dedicated system `Schedule` entry that fires `syncAll()` as a side-effect when its cron fires. The simplest path is a direct `setInterval` in the server entry point.
- **Affected files:** `src/server/index.ts` (preferred) or `src/server/scheduler.ts`
- **Complexity:** Very Low (2-3 lines; `syncAll` is already idempotent)
- **Risk:** GitHub API rate limits for unauthenticated callers (60 requests/hour); `syncAll` already calls `getHeadSha` once per source per sync cycle and exits early if SHA is unchanged — rate impact is minimal

---

### 4. Improvement Selection (Run 2)

### Selected: [LA-001] — Tool Call Transparency in Local Agent Chat

**Justification against product objective:**

The product's core proposition is delegating work to agents — Mangler as orchestrator, local SDK agents as specialists. As of Run 2, Local SDK Agents (`agentRun.ts`) are a shipping feature with task and coding agent types, MCP-server binding, and per-turn gating. The chat interface (`runLocalAgentTurn`) is the primary way users interact with task agents conversationally.

The critical gap: task agents work entirely through MCP tools (Slack, GitHub, databases, etc.). When running, they produce no visible output until the final text reply. A user asking a task agent "which tickets were updated today?" will see a spinner for 10–30 seconds with no indication of what the agent is doing. This is the #1 adoption blocker for task agents: users abandon them, assume they're broken, and fall back to Mangler.

The fix is bounded and the pattern is proven: `mangler.tool` events already deliver this transparency for Mangler (lines 201–206 of `mangler.ts`). `handleMessage` in `runEngine.ts` does the same for orchestrated runs. The implementation is a port of the existing event extraction logic to the `runLocalAgentTurn` path, plus a new `agent.tool` variant in the `ServerMsg` union (4 lines in `ws.ts`).

**Ideas excluded:**
- **MA-004 / MA-005** (prompt caching improvements): High ROI but zero user-visibility. Appropriate as a follow-on after LA-001 ships.
- **MC-001** (MCP tool list caching): Real latency win, but entirely invisible to the user. Good for a maintenance run.
- **GH-001** (GitHub sync schedule): Low effort, but affects only users with GitHub Sources configured. Narrower audience than LA-001.
- **LA-002** (run duration/turn count): Additive and low effort, but not addressing a trust/adoption blocker.

---

### 5. Implementation Plan: [LA-001] Tool Call Transparency in Local Agent Chat

**Objective:** Surface agent tool calls (name, phase, brief result summary) in real time during local agent chat turns, so users know what their task agents are doing and can trust the output.

---

#### 5.1 Context: How the Existing Pattern Works

`mangler.ts` already provides the model: when Mangler calls a tool, it broadcasts:
```typescript
broadcast({ type: "mangler.tool", conversationId, tool: block.name, phase: "start" });
// ... tool executes ...
broadcast({ type: "mangler.tool", conversationId, tool: block.name, phase: "done", summary: "…" });
```

`runEngine.ts:handleMessage` does the equivalent for orchestrated SDK runs by translating `assistant` messages with `tool_use` blocks into `run.event` broadcasts.

`runLocalAgentTurn` bypasses both: it only forwards text chunks from `assistant` SDK messages.

---

#### 5.2 Affected Files

| File | Change |
|------|--------|
| `src/shared/ws.ts` | Add `agent.tool` to `ServerMsg` discriminated union (mirrors `mangler.tool`) |
| `src/server/agents/agentRun.ts` | Extend `runLocalAgentTurn` to extract and broadcast `tool_use` and `tool_result` blocks |
| `src/client/lib/ws.ts` | Add `agent.tool` to client-side message handler (mirrors `mangler.tool` handling) |
| Agent chat UI component (client) | Render tool call events inline in the chat stream |

---

#### 5.3 Step-by-Step Changes

**Step 1 — `src/shared/ws.ts`: Add `agent.tool` message type**

```typescript
// After the existing agent.delta / agent.done / agent.error entries:
z.object({
  type: z.literal("agent.tool"),
  conversationId: z.string(),
  tool: z.string(),
  phase: z.enum(["start", "done"]),
  summary: z.string().optional(),
}),
```

This is identical in structure to `mangler.tool`, enabling the same client-side renderer to be shared.

**Step 2 — `src/server/agents/agentRun.ts`: Extend `runLocalAgentTurn`**

Replace the current assistant-only extraction in the `for await` loop with full block handling:

```typescript
// Inside the for await loop, replace the current else-if (msg.type === "assistant") block:

} else if (msg.type === "assistant") {
  const content = msg.message.content as ContentBlock[];
  for (const block of content) {
    if (block.type === "text" && block.text) {
      const chunk = reply ? `\n${block.text}` : block.text;
      reply += chunk;
      broadcast({ type: "agent.delta", conversationId, text: chunk });
    } else if (block.type === "tool_use") {
      broadcast({ type: "agent.tool", conversationId, tool: block.name ?? "", phase: "start" });
    }
  }
} else if (msg.type === "user") {
  const content = msg.message.content;
  if (Array.isArray(content)) {
    for (const block of content as ContentBlock[]) {
      if (block.type === "tool_result") {
        const summary = truncate(stringify(block.content));
        broadcast({ type: "agent.tool", conversationId, tool: "", phase: "done", summary });
      }
    }
  }
}
```

`ContentBlock`, `truncate`, and `stringify` are already defined in `runEngine.ts` and can be imported or inlined. The `tool` field in the `done` phase is empty because `tool_result` in the SDK user message carries `tool_use_id` rather than the tool name; the client pairs them by conversation order (same approach Mangler uses).

**Step 3 — `src/client/lib/ws.ts` and chat UI component**

Mirror the `mangler.tool` client-side handling: accumulate tool events in local state and render them as inline activity lines (e.g., `⚙ mcp__slack__list_channels · querying...` → `⚙ mcp__slack__list_channels · 12 channels returned`).

---

#### 5.4 Dependencies

- No new npm packages
- No DB schema changes
- No environment variable changes
- Imports from `runEngine.ts` (`truncate`, `stringify`, `ContentBlock`) are already available within the server module boundary

---

#### 5.5 Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| `tool_result` content is large (raw API response) | Medium | `truncate()` already caps at 600 chars; same cap as orchestrated runs |
| `tool_use_id`/`tool` pairing mismatch in UI | Low | Client can display "tool call" without specific name on done phase; pairs by sequence naturally |
| Databricks/external agent paths unaffected | N/A | `runLocalAgentTurn` only serves local SDK agents; external agents use `invokeAgent.ts` / `genie.ts` |

---

#### 5.6 Validation Strategy

1. **Unit test:** In `agentRun.ts` tests, assert that a mock SDK message sequence with `tool_use` and `tool_result` blocks causes the correct `agent.tool` broadcasts.
2. **Integration (manual):** Create a task agent with an MCP server attached; send a chat message; verify `agent.tool start` and `done` events appear in the network tab (WS frames) and are rendered in the chat UI.
3. **Regression:** Confirm existing `agent.delta` / `agent.done` / `agent.error` paths are undisturbed. Run `npm test`.
4. **Typecheck:** `npm run typecheck` must pass (new Zod union member in `ws.ts` propagates to `ServerMsg` type).
5. **Lint:** `npm run lint` must pass.

---

#### 5.7 Success Criteria

- Task agent chat shows a tool activity line for every MCP tool call made during a turn
- `agent.tool start` event arrives before the tool completes; `agent.done` event arrives after the final text reply
- All existing tests pass; typecheck and lint clean
- No regression in Mangler chat, orchestrated runs, or PTY terminal paths

---

*End of Run 2 — 2026-06-19*
