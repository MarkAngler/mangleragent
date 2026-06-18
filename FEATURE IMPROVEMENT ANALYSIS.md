# FEATURE IMPROVEMENT ANALYSIS

> **Persistent ledger for nightly improvement runs.**
> Never delete prior entries. Append new ideas under their component, using the stable ID format below.
> Status values: `Proposed` | `Planned` | `Done`

---

## Run Log

| Run | Date | Ideas Added | Idea Selected |
|-----|------|-------------|---------------|
| 1 | 2026-06-07 | MA-001, MA-002, MA-003, OR-001, OR-002, OR-003, RT-001, SC-001, SC-002, SC-003, ME-001, ME-002, DF-001 | MA-002 |
| 2 | 2026-06-18 | MA-004, OR-004, KB-001, MCP-001 | OR-001 |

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
- **Status:** Planned (plan attached in Run 2, 2026-06-18)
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

---

# RUN 2 — 2026-06-18

---

## 1. Product Comprehension Update (Run 2)

MA-002 (Prompt Caching) is confirmed implemented in `src/server/agents/mangler.ts:180` — `system: [{ type: "text", text: system, cache_control: { type: "ephemeral" } }]`. Status correctly marked Done.

Observation: the caching implementation merges `manglerSystemPrompt() + manglerDefinitionsPrompt() + manglerAgentsPrompt()` into a single string before caching. The Run 1 plan proposed separate blocks for the static base vs. dynamic definitions; the merged approach is functionally valid (cache invalidates when any part changes) but slightly less optimal. This is a low-priority follow-on at most.

### Additional Components (not captured in Run 1 inventory)

| # | Component | Primary Files | Maturity | Key Gaps |
|---|-----------|--------------|----------|----------|
| 10 | **Agent Builder** | `src/server/db/agents.ts`, `src/server/agents/agentRun.ts`, `src/client/pages/AgentBuilderPage.tsx` | Medium | No per-agent run history or cost attribution; no agent A/B capability; tool approval configured per-agent but no override at run time |
| 11 | **GitHub Sync** | `src/server/github/sync.ts`, `src/server/db/githubSources.ts`, `src/client/pages/GithubSyncPage.tsx` | Low-Medium | `last_error` stored but not prominently surfaced; no webhook trigger for auto-sync on push; no conflict detection when a synced definition diverges from local edits |
| 12 | **MCP Server Management** | `src/server/agents/mcp.ts`, `src/server/db/mcpServers.ts`, `src/client/pages/McpServersPage.tsx` | Low-Medium | `loadMcpToolset()` called on every Mangler turn with no caching; no health monitoring or per-server latency metrics; tool capability list not diffed when a server updates |

---

## 2. Frontier Research Findings (Run 2 additions)

### 2.7 Claude Agent SDK: Session Resume and Dynamic Workflows

**Confirmed findings (as of June 2026):**

- **Session resume is production-supported**: `resume: {session_id}` in `query()` options picks up exactly where a session left off. Sessions persist under `~/.claude/projects/<encoded-cwd>/*.jsonl`. Primary use case: recover from `error_max_turns` or `error_max_budget_usd` without re-executing completed file edits.
  - Source: [Work with sessions — Claude Code Docs](https://code.claude.com/docs/en/agent-sdk/sessions), June 2026
- **Dynamic Workflows (research preview)**: Orchestrator scripts can now break work into subtasks, dispatch them in parallel to separate agent instances, and validate results before presenting a final answer. Not yet production-stable as of June 2026.
  - Source: [Claude Code Adds Dynamic Workflows — InfoQ, June 2026](https://www.infoq.com/news/2026/06/dynamic-workflows-claude-code/)
- **Agent Teams**: One session acts as team lead; teammates work in isolated context windows and communicate directly with each other and the lead.
  - Source: [Orchestrate teams of Claude Code sessions — Claude Code Docs](https://code.claude.com/docs/en/agent-teams)
- **Relevance to OR-002**: `resume` API is confirmed production-supported, removing the main uncertainty flag from Run 1. The `sdk_session_id` column in `agent_runs` already stores the value needed.

**Conflicts / caveats:** Dynamic Workflows are still research preview; production stability is unconfirmed as of June 2026.

### 2.8 MCP Tasks Extension and 2026 Spec RC

**Confirmed findings (as of June 2026):**

- **Tasks primitive (stable in 2025-11-25 spec)**: Any MCP tool call can return a task handle instead of blocking. Client drives the async lifecycle via `tasks/get`, `tasks/update`, `tasks/cancel`. Enables non-blocking agent workflows for long-running operations.
  - Source: [MCP Async Tasks: Building long-running workflows — WorkOS](https://workos.com/blog/mcp-async-tasks-ai-agent-workflows)
- **MCP 2026 Release Candidate (target: July 28, 2026)**: Adds `ttlMs` and `cacheScope` fields to `tools/list` responses (clients know exactly how long a tool list is fresh), stateless HTTP core, OAuth 2.1 authorization alignment, and formal deprecation policy.
  - Source: [The 2026-07-28 MCP Specification Release Candidate — MCP Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/)
- **Gap in Mangled Agents**: `loadMcpToolset()` in `mangler.ts:150` is called on every Mangler turn, serializing tool discovery across all enabled servers with no caching. With N enabled servers, each turn pays N × server_latency before the LLM call can start.

### 2.9 Adaptive Thinking API Change — `budget_tokens` Deprecated

**Confirmed findings (as of June 2026):**

- **`budget_tokens` is deprecated** on Claude Sonnet 4.6 and Opus 4.6; will be removed in a future model release.
  - Source: [Adaptive thinking — Claude API Docs](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking); [block/goose issue #7293](https://github.com/block/goose/issues/7293)
- **New `effort` parameter**: Four levels — `low`, `medium`, `high` (default), `max`. Model self-calibrates thinking depth per request. On Opus 4.8+, `budget_tokens` is not accepted.
  - Source: [Claude 4.6 Adaptive Thinking — AgentMarketCap, April 2026](https://agentmarketcap.ai/blog/2026/04/14/claude-4-6-adaptive-thinking-effort-agent-pipeline-cost-quality-2026)
- **MA-003 impact**: MA-003 proposed `thinking: {type: "enabled", budget_tokens: N}` — this is the deprecated API form. MA-004 (below) supersedes MA-003's implementation approach with `effort`.

### 2.10 Kanban as Agent-Native API

**Confirmed findings (as of June 2026):**

- **Vibe Kanban / Agent Kanban pattern**: Exposing a kanban board as an MCP server lets orchestrated agents directly create tickets, move cards, and read board state without going through a chat-mediated LLM call. The board becomes a coordination primitive between agents.
  - Source: [vibe-kanban — VirtusLab, 2026](https://virtuslab.com/blog/ai/vibe-kanban); [Agent Kanban](https://agent-kanban.io/)
- **Context Engineering (arXiv 2603.09619)**: Agents perform better when they can directly read and write structured task state rather than relying solely on natural-language descriptions injected at the start of a run.
- **Gap in Mangled Agents**: Orchestrated coding runs receive their context as a plain-text prompt. They cannot pull updated ticket body, check linked notes, or mark sub-tasks complete without a round-trip through a Mangler chat turn.

---

## 3. Idea Log additions (Run 2)

### Component: Mangler Chat Agent

---

#### [MA-004] Adaptive Thinking via `effort` Parameter
- **Date:** 2026-06-18
- **Status:** Proposed
- **Note:** Supersedes the implementation approach of MA-003. MA-003 proposed `thinking: {type: "enabled", budget_tokens: N}`, which is now the deprecated API form on Sonnet 4.6 and Opus 4.6.
- **Enabling advancement:** New `effort` parameter (`low` / `medium` / `high` / `max`) on Sonnet 4.6+; `budget_tokens` deprecated (API removal forthcoming)
- **Gap addressed:** MA-003's proposed implementation would require changes again when `budget_tokens` is removed. Updating to `effort` future-proofs the code and simplifies it (no manual budget arithmetic, no thinking-token count tuning).
- **User benefit:** Same quality benefit as MA-003 (deeper reasoning on complex planning, cheaper on simple queries) with a cleaner, forward-compatible API. Adaptive mode stops thinking early on moderately complex requests — a task that previously consumed 15 K thinking tokens might only need 8 K when the model self-calibrates.
- **Approach:** In `mangler.ts`, add `thinking: {type: "enabled", effort: "high"}` to the `messages.stream()` call for the Anthropic path. Add a filter on the response content to strip `{type: "thinking"}` blocks before storing messages and broadcasting `mangler.delta`. Databricks path must remain unmodified.
- **Affected files:** `src/server/agents/mangler.ts`
- **Complexity:** Low
- **Risk:** Thinking blocks increase per-turn latency; if `effort: "high"` is always on, simple queries pay an unnecessary overhead. A follow-on could set `effort` based on detected query complexity.

---

### Component: Orchestrated Agent Runs

---

#### [OR-004] Parallel Sub-Task Fan-Out via Dynamic Workflows
- **Date:** 2026-06-18
- **Status:** Proposed
- **Enabling advancement:** Claude Agent SDK Dynamic Workflows (research preview, June 2026); Agent Teams coordination primitive
- **Gap addressed:** Each `delegate_ticket` creates a single sequential run with `MAX_TURNS = 60`. Complex multi-part tickets (implement + test + docs) are serialized in one context window, which grows with each step and eventually degrades response quality.
- **User benefit:** Mangler can decompose a complex ticket into parallel sub-tasks, each as an independent orchestrated run with a fresh context window. Sub-tasks run concurrently, reducing wall-clock time on large tickets. A parent run tracks completion and synthesizes the final summary.
- **Approach:** Add a `delegate_parallel_tasks` tool to `manglerTools.ts` that accepts a list of subtask prompts and a parent `runId`. Create N child `AgentRun` rows linked by a `parent_run_id` column. Each child runs via `startOrchestratedRun`. The parent monitors child statuses by polling DB and emits a synthesis event when all children reach terminal state.
- **Affected files:** `src/server/agents/manglerTools.ts`, `src/server/agents/orchestrator.ts`, `src/server/db/schema.ts` (add `parent_run_id TEXT`), `src/client/components/RunListDetail.tsx`
- **Complexity:** High
- **Risk:** Dynamic Workflows are in research preview; API stability unconfirmed. Human-approval overhead multiplies (N approval dialogs for N sub-tasks). Recommend `approver: "agent"` as default for fan-out runs.

---

### Component: Kanban Board

---

#### [KB-001] Expose Board as an MCP Server for Agent-Native Access
- **Date:** 2026-06-18
- **Status:** Proposed
- **Enabling advancement:** Vibe Kanban / Agent Kanban pattern (2026); MCP Tasks extension for async mutations; Context Engineering evidence (arXiv 2603.09619)
- **Gap addressed:** Orchestrated coding agents receive task context as a static plain-text prompt. They cannot pull updated ticket details, check dependent tickets, or mark a ticket Done mid-run without going back through a Mangler turn.
- **User benefit:** Orchestrated agents can call `get_ticket`, `list_tickets`, and `move_ticket` directly as MCP tools during their coding run. Ticket-driven context is always fresh. An agent completing a feature can mark the ticket Done without a separate conversation turn.
- **Approach:** Implement a local MCP server (stdio transport) in `src/server/mcp/boardServer.ts` that exposes: `get_project`, `list_tickets`, `get_ticket`, `move_ticket`, `add_note`. Start it alongside the main server in `src/server/index.ts`. Register it in orchestrated run options (or project-level MCP config). No new DB schema needed; reuse existing `ticketsRepo` / `notesRepo`.
- **Affected files:** New `src/server/mcp/boardServer.ts`; `src/server/agents/orchestrator.ts`; `src/server/index.ts`
- **Complexity:** Medium
- **Risk:** Agents moving their own tickets mid-run could produce confusing board state if a run is retried or stopped. Needs idempotent `move_ticket` semantics and a guard against moving to states the ticket hasn't reached in Mangler's model.

---

### Component: MCP Server Management

---

#### [MCP-001] MCP Tool-List Cache with TTL Support
- **Date:** 2026-06-18
- **Status:** Proposed
- **Enabling advancement:** MCP 2026 RC adds `ttlMs` / `cacheScope` to `tools/list` responses; MCP 2025-11-25 spec defines capability negotiation
- **Gap addressed:** `loadMcpToolset()` (`mangler.ts:150`) is awaited on every Mangler turn, serializing tool discovery across all enabled MCP servers. With multiple registered servers, each turn adds N × server_latency before the LLM call can begin. The tools list for a given server almost never changes between turns.
- **User benefit:** Mangler turns start faster. MCP server latency spikes (cold starts, network hiccups) no longer impose a per-turn penalty. Servers that advertise `ttlMs` are respected; others default to a 5-minute session cache.
- **Approach:** In `src/server/agents/mcp.ts`, wrap the `tools/list` call with an in-process `Map<serverId, {tools, expires}>` cache. Cache entries expire at `Date.now() + (ttlMs ?? 300_000)`. Invalidate on server restart (acceptable for local-first). Add a manual "refresh" action in `McpServersPage.tsx` that calls a new `POST /api/mcp-servers/:id/refresh` endpoint to clear the cache entry.
- **Affected files:** `src/server/agents/mcp.ts`; optionally `src/server/api/mcpServers.ts`, `src/client/pages/McpServersPage.tsx`
- **Complexity:** Low (in-process Map with TTL; single function change; no new dependencies)
- **Risk:** A MCP server that updates its tool list mid-session (e.g. schema migration in a DB MCP server) will serve stale tools until TTL expires or manual refresh. Mitigation: manual refresh button; short default TTL (300 s).

---

## 4. Improvement Selection (Run 2)

### Selected: [OR-001] — Per-Run Token and Cost Tracking

**Justification against product objective:**

The product objective is to help a staff engineer manage projects and delegate coding tasks efficiently. Every orchestrated run consumes tokens that translate directly to money, but the current system provides zero visibility into this cost. A run that consumed 80,000 tokens (≈$0.24 on Sonnet 4.6) is indistinguishable from one that consumed 8,000 tokens in the current UI. Over dozens of delegated runs across multiple projects, this is invisible waste.

**Why OR-001 over the other proposed ideas:**

- **Over RT-001** (Reconnection/Replay): The `OrchestratedRunView` component already uses `useQuery` against `GET /runs/:id/events` (REST), with WS messages serving only as cache-invalidation signals. On page refresh or reconnect, `useQuery` automatically refetches the complete event history. The true reconnection gap is narrower than Run 1 estimated — it primarily affects live Mangler streaming text, not run event history. OR-001 delivers clearer, non-overlapping value.
- **Over OR-002** (Failed Run Resume): High value, but requires verifying the exact `resume` API contract against the installed SDK version before committing a plan. OR-001 is fully derivable from existing code.
- **Over MA-004** (Adaptive Thinking): Cosmetic improvement to an already-working code path; not urgent.
- **Over MCP-001** (Tool Cache): Developer-experience optimization; does not directly surface value to the user managing projects and runs.
- **OR-001 unblocks OR-002**: Once token counts are stored per run, the "retry failed run" modal can surface cost context ("this run spent 45 K tokens before failing; a resume will likely need 10–20 K more to complete"), making OR-002 substantially more informative.

**OR-001 status updated: Proposed → Planned.**

---

## 5. Implementation Plan: [OR-001] Per-Run Token and Cost Tracking

**Objective:** Capture cumulative input/output token counts from each orchestrated (and agent) run, persist them against the `agent_runs` row, and display them in the run detail view. Raw token counts are the source of truth; cost is a derived display value.

### 5.1 Where the SDK Surfaces Usage Data

The `@anthropic-ai/claude-agent-sdk` emits `SDKMessage` objects. The `assistant` variant wraps the raw Anthropic `Message` response at `msg.message`. The Anthropic `Message` type (from `@anthropic-ai/sdk`) always includes:

```typescript
msg.message.usage = {
  input_tokens: number;
  output_tokens: number;
  cache_creation_input_tokens?: number;
  cache_read_input_tokens?: number;
}
```

Each orchestrated run consists of multiple LLM turns (up to `MAX_TURNS = 60`). Token counts must be **accumulated** across all turns. In `runEngine.ts::handleMessage`, the `assistant` branch already accesses `msg.message.content`; `msg.message.usage` sits at the same level.

### 5.2 Affected Files

| File | Change |
|------|--------|
| `src/server/db/schema.ts` | Add `input_tokens INTEGER NOT NULL DEFAULT 0`, `output_tokens INTEGER NOT NULL DEFAULT 0` to `agent_runs` |
| `src/server/db/runs.ts` | Add `addTokens(id, input, output)` method; add columns to `RunRow` interface and `toRun()` mapping |
| `src/shared/types.ts` | Add `inputTokens: z.number().default(0)`, `outputTokens: z.number().default(0)` to `AgentRun` Zod schema |
| `src/server/agents/runEngine.ts` | In `handleMessage`, extract `msg.message.usage` on assistant messages; call `runsRepo.addTokens()` |
| `src/client/components/OrchestratedRunView.tsx` | Display token totals and estimated cost in the run header |

### 5.3 Implementation Approach

**Schema migration** (`src/server/db/schema.ts`): Inspect `src/server/db/index.ts` first to understand how schema changes are applied on startup (the existing pattern likely applies `ALTER TABLE` migrations guarded by a version check or `IF NOT EXISTS`). Add:
```sql
ALTER TABLE agent_runs ADD COLUMN input_tokens INTEGER NOT NULL DEFAULT 0;
ALTER TABLE agent_runs ADD COLUMN output_tokens INTEGER NOT NULL DEFAULT 0;
```
`ALTER TABLE ... ADD COLUMN ... DEFAULT 0` is backward-compatible in SQLite; existing rows automatically get `0`.

**DB method** (`src/server/db/runs.ts`):
```typescript
addTokens(id: string, inputTokens: number, outputTokens: number): void {
  db()
    .prepare("UPDATE agent_runs SET input_tokens = input_tokens + ?, output_tokens = output_tokens + ? WHERE id = ?")
    .run(inputTokens, outputTokens, id);
}
```
Add `input_tokens` / `output_tokens` to the `RunRow` interface, to `toRun()`, and to the `AgentRun` return type.

**Token accumulation** (`src/server/agents/runEngine.ts`), inside the `assistant` branch of `handleMessage`:
```typescript
if (msg.type === "assistant") {
  // ... existing block extraction ...
  const usage = (msg.message as { usage?: { input_tokens?: number; output_tokens?: number } }).usage;
  if (usage) runsRepo.addTokens(runId, usage.input_tokens ?? 0, usage.output_tokens ?? 0);
}
```

**Type update** (`src/shared/types.ts`): The `AgentRun` Zod schema currently has no token fields. Add them with `.default(0)` to maintain backward compatibility with existing DB rows (which will return `0` after migration) and with any in-flight runs that predate the migration.

**UI display** (`src/client/components/OrchestratedRunView.tsx`): Add a token chip to the existing run header area. Display format:
```
12,400 in · 3,200 out  (~$0.047)
```
Cost formula (Sonnet 4.6 pricing as of June 2026): `(inputTokens / 1_000_000) * 3 + (outputTokens / 1_000_000) * 15`. Label as "~$X.XX" to communicate it is an estimate. Only display for `kind !== "pty"` — PTY runs have no programmatic token visibility.

### 5.4 Dependencies

- No new npm packages
- `@anthropic-ai/claude-agent-sdk ^0.3.158` (already installed) — confirm `SDKMessage` with `type: "assistant"` exposes `message.usage`
- `@anthropic-ai/sdk ^0.100.1` (already installed) — provides the `Message` type with `usage` field
- SQLite `ALTER TABLE` (safe, backward-compatible)

### 5.5 Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| `msg.message.usage` is undefined on some SDK message subtypes | Low | Wrap in `if (usage)` guard; missing usage is silently skipped, not thrown |
| Schema migration breaks existing DB files on startup | Low | `ADD COLUMN ... DEFAULT 0` is non-destructive in SQLite; existing rows receive 0 |
| Cost formula becomes stale when Anthropic changes pricing | Medium | Store raw tokens as the canonical value; cost is display-only and can be updated in the UI formula without a migration |
| PTY runs (kind = `'pty'`) have no SDK messages → tokens remain 0 | N/A | Show `—` for pty kind runs in the UI |
| Agent-review LLM calls in `reviewPlan` and `reviewToolCall` use tokens not attributed to the run | Low | Acceptable scope limitation; note as a follow-on. These calls are small (max_tokens 300–400) |

### 5.6 Validation Strategy

1. **Unit test (runEngine):** Mock `runsRepo.addTokens`; construct a mock `SDKMessage` with `type: "assistant"` and `message.usage = {input_tokens: 500, output_tokens: 100}`; assert `addTokens("runId", 500, 100)` is called.
2. **Unit test (DB):** Start an in-memory DB; call `runsRepo.addTokens(id, 500, 100)` twice; assert the run's `inputTokens === 1000`, `outputTokens === 200`.
3. **Integration test (manual):** Start dev server; delegate a ticket to an orchestrated run; after completion, inspect: `SELECT input_tokens, output_tokens FROM agent_runs ORDER BY created_at DESC LIMIT 1;` — values should be non-zero.
4. **UI test:** Verify the token chip appears in the run header after run completion with plausible values; verify `—` appears for a PTY run.
5. **Regression:** `npm test` passes; `npm run typecheck` passes; `npm run lint` passes.

### 5.7 Success Criteria

- `agent_runs.input_tokens` and `agent_runs.output_tokens` accumulate correctly across multi-turn runs
- Token totals and estimated cost display in the run detail view
- Existing runs (pre-migration) show `0 in · 0 out` or `—` gracefully; no runtime errors
- All existing tests pass; no new type errors; no lint warnings

---

*End of Run 2 — 2026-06-18*
