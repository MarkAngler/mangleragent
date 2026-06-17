# FEATURE IMPROVEMENT ANALYSIS

> **Persistent ledger for nightly improvement runs.**
> Never delete prior entries. Append new ideas under their component, using the stable ID format below.
> Status values: `Proposed` | `Planned` | `Done`

---

## Run Log

| Run | Date | Ideas Added | Idea Selected |
|-----|------|-------------|---------------|
| 1 | 2026-06-07 | MA-001, MA-002, MA-003, OR-001, OR-002, OR-003, RT-001, SC-001, SC-002, SC-003, ME-001, ME-002, DF-001 | MA-002 |
| 2 | 2026-06-17 | MCP-001, MCP-002, KB-001, GH-001, DR-001 | RT-001 |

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
- **Status:** Planned (Run 2 — 2026-06-17; see Section 5 of Run 2)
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

## Run 2 — 2026-06-17

---

### 2.7 Frontier Research: MCP Ecosystem (Run 2)

**Key advances (2025–2026):**

- **MCP has three primitives**: tools (actions), resources (read-only context), and prompts (reusable templates). The current Mangled Agents implementation (`src/server/agents/mcp.ts`) only exposes **tools**. Resources and prompts are fully specified in the MCP SDK (`client.listResources()`, `client.readResource()`, `client.listPrompts()`) but are never called.
  - Sources: [MCP Architecture Deep Dive — getknit.dev](https://www.getknit.dev/blog/mcp-architecture-deep-dive-tools-resources-and-prompts-explained); [MCP Specification 2025-06-18 — Prompts](https://modelcontextprotocol.io/specification/2025-06-18/server/prompts)
- **MCP server ecosystem** hit 15,926 GitHub repositories with the `mcp-server` topic (May 2026). Anthropic's 2026 roadmap focuses on enterprise OAuth 2.1 auth, multi-agent coordination (agent-to-agent tool calling via MCP), and an official MCP Registry (curated, verified servers with security ratings).
  - Sources: [MCP Adoption Statistics 2026 — digitalapplied.com](https://www.digitalapplied.com/blog/mcp-adoption-statistics-2026-model-context-protocol); [MCP 97M Downloads — digitalapplied.com](https://www.digitalapplied.com/blog/mcp-97-million-downloads-model-context-protocol-mainstream)
- **Security gap**: Many deployed MCP servers lack authentication as of early 2026; prompt injection through tool descriptions is an active research area (Palo Alto Unit42).
  - Sources: [MCP Attack Vectors — Unit42, Palo Alto Networks](https://unit42.paloaltonetworks.com/model-context-protocol-attack-vectors/)

**Conflicts / caveats:** Resource and prompt support varies by server; not all MCP servers implement all three primitives.

---

### 2.8 Frontier Research: Agent Orchestration Patterns (Run 2)

**Key advances (2025–2026):**

- **Sequential pipeline pattern** (also called prompt chaining or linear delegation): each agent processes the output of the previous one. Best for document processing, multi-stage approval, and linear code-review→fix→re-review workflows. Key constraint: error propagation — bad output in stage 1 cascades unless each stage validates its input.
  - Sources: [6 Multi-Agent Orchestration Patterns — beam.ai](https://beam.ai/agentic-insights/multi-agent-orchestration-patterns-production); [Prompt Chaining Patterns 2026 — buildmvpfast.com](https://www.buildmvpfast.com/blog/prompt-chaining-patterns-production-ai-sequential-parallel-conditional-2026); [MCP Agent Orchestration — getknit.dev](https://www.getknit.dev/blog/advanced-mcp-agent-orchestration-chaining-and-handoffs)
- **Agentic kanban** (2026): Tools like vibe-kanban expose themselves as MCP servers so other agents can create tasks, move cards, and read board state. Patterns include a "planning ticket" that instructs an agent to decompose work and generate downstream cards automatically.
  - Sources: [Vibe-Kanban — VirtusLab](https://virtuslab.com/blog/ai/vibe-kanban); [AI Kanban Agents — DEV Community](https://dev.to/lainagent_ai/i-built-a-kanban-board-where-ai-agents-are-actual-team-members-l1c)

---

### 2.9 Frontier Research: AI Code Review on Agent Diffs (Run 2)

**Key advances (2025–2026):**

- **Diffx** (2026): A local code review tool designed for the coding agent workflow. Renders AI-generated diffs in a GitHub PR-like UI, allows inline comments, then feeds comments back to the agent for fix iterations.
  - Source: [Diffx — GitHub](https://github.com/wong2/diffx)
- **Diffity** (2026): GitHub-style diff viewer for reviewing code changes from Claude Code, Cursor, and other AI tools.
  - Source: [Diffity — GitHub](https://github.com/nilbuild/diffity); [Agent Skill Exchange — Diffity](https://agentskillexchange.com/skills/review-ai-generated-code-changes-with-diffity/)
- **Codegen PR Review Agent** (2026): Produces inline comments with actionable security, code-quality, and architectural feedback; reads the intent behind the work (ticket/issue) before reviewing the diff, so context informs the review. 70% auto-fix rate when comments are handed back to the agent.
  - Source: [AI Code Review Tools — Codegen Blog](https://codegen.com/ai-code-review-tools/)
- **Pattern**: The review→comment→fix loop is the emerging standard for agentic coding. The diff context (file, line, patch) is what enables precise inline anchoring.

---

### 2.10 Frontier Research: Local Vector Memory via sqlite-vec (Run 2)

> **Relevance to ME-001**: Run 1's ME-001 proposed storing embeddings as JSON float arrays in SQLite with O(n) JS cosine similarity. `sqlite-vec` eliminates that limitation.

- **sqlite-vec** is a SQLite extension adding KNN vector search with SIMD acceleration, native `vec_f32` type, and a minimal dependency footprint. Works directly with `better-sqlite3` (Mangled Agents' existing DB driver) via `db.loadExtension()`.
  - Sources: [sqlite-vec Node.js guide — alexgarcia.xyz](https://alexgarcia.xyz/sqlite-vec/js.html); [sqlite-vec DEV — stephenc222](https://dev.to/stephenc222/how-sqlite-vec-works-for-storing-and-querying-vector-embeddings-2g9b); [Local-First RAG — sitepoint.com](https://www.sitepoint.com/local-first-rag-vector-search-in-sqlite-with-hamming-distance/)
- **Hybrid search**: Combine `sqlite-vec` KNN with SQLite's native FTS5 + BM25 for mixed semantic/keyword retrieval. Handles tens of thousands of embeddings efficiently on a single machine.
  - Source: [memweave — Towards Data Science](https://towardsdatascience.com/memweave-zero-infra-ai-agent-memory-with-markdown-and-sqlite-no-vector-database-required/)
- **Implication for ME-001**: Replace the proposed JSON float array approach with `sqlite-vec`. This changes ME-001's complexity from High to Medium and removes the "degrades on large memory sets" risk.

---

### 2.11 Frontier Research: GitHub Issues Sync (Run 2)

- **GitHub Agentic Workflows** entered technical preview February 13, 2026: natural-language CI/CD authoring compiled to GitHub Actions YAML.
  - Source: [GitHub Agentic Workflows — DEV Community](https://dev.to/htekdev/github-agentic-workflows-a-hands-on-guide-to-ai-powered-cicd-255e)
- **Bidirectional issue sync** patterns (Exalate, Agentic Sync) map GitHub Issue labels, assignees, and status to internal task systems, with status updates flowing back via GitHub API.
  - Sources: [Jira GitHub Integration — Exalate](https://exalate.com/blog/jira-github-issues-integration/); [Agentic Sync — GitHub](https://github.com/Next-AI-Labs-Inc/Agentic-Sync)
- The existing `src/server/github/client.ts` already wraps GitHub API calls (`getFile`, `getHeadSha`, `listDir`). The issues API would be a natural extension.

---

## New Ideas — Run 2

---

### Component: MCP Server System

---

#### [MCP-001] MCP Resources as Passive Mangler Context Blocks
- **Date:** 2026-06-17
- **Status:** Proposed
- **Enabling advancement:** MCP `resources` primitive (one of three MCP primitives alongside tools and prompts); `client.listResources()` / `client.readResource()` in `@modelcontextprotocol/sdk`
- **Gap addressed:** The MCP integration in `src/server/agents/mcp.ts` only loads and calls **tools**. Resources — typed, read-only data a server exposes (documentation, project metadata, API schemas) — are never fetched. Users who connect a documentation MCP server expect Mangler to know that content; instead Mangler must use a tool call every turn to retrieve it.
- **User benefit:** Mangler gains passive, low-latency access to all MCP resource content. Resources are injected as a static context block in the system prompt, so Mangler knows the content without a round-trip tool call. With prompt caching (MA-002, Done), this block is cached after the first turn.
- **Approach:** In `loadMcpToolset()`, after listing tools, call `client.listResources()` for each connected server; read each resource with `client.readResource(uri)`; accumulate text blocks; return them alongside the `tools` array. In `mangler.ts`, inject resource content as a new context block below the definitions prompt. Cap total resource bytes (e.g., 8,000 tokens) to avoid context bloat; skip binary or non-text resources.
- **Affected files:** `src/server/agents/mcp.ts`, `src/server/agents/mangler.ts`
- **Complexity:** Medium (requires resource listing, reading, and text injection; content size limit logic)
- **Risk:** Large or binary resources could bloat context; server capability negotiation may show `false` for resources — must check `capabilities.resources` before calling; adds per-turn latency if many resources are present and not cached

---

#### [MCP-002] MCP Server Health Dashboard
- **Date:** 2026-06-17
- **Status:** Proposed
- **Enabling advancement:** Existing `cache` map in `mcp.ts`; `testMcpServer()` already tests connectivity; `invalidateMcpServer()` fires on every failed call
- **Gap addressed:** When an MCP server fails to connect or crashes, it silently falls out of Mangler's toolset with a console error only. Users have no way to see which servers are healthy, how many tools each exposes, or what the last error was — without reading server logs.
- **User benefit:** The MCP Servers settings page shows a live health badge per server (Connected / Error / Connecting) with tool count and last error message. One-click "test" button re-runs the connection check and updates the badge immediately.
- **Approach:** Add a `GET /api/mcp-servers/:id/health` endpoint that calls `testMcpServer()` and returns `{ status, toolCount, error }`. Store `lastError` in memory in `mcp.ts` (updated on `invalidateMcpServer`). Add a health column to the MCP Servers list; poll `/health` on demand (not continuously). Optionally broadcast a `mcp.server.status` WS event when a server is invalidated.
- **Affected files:** `src/server/agents/mcp.ts`, `src/server/api/mcpServers.ts`, client MCP settings page
- **Complexity:** Low-Medium (no schema change; mostly UI + one new API endpoint)
- **Risk:** `testMcpServer()` spawns a fresh connection — avoid calling it too frequently for stdio servers (child-process overhead)

---

### Component: Kanban Board

---

#### [KB-001] AI-Powered Ticket Decomposition via Mangler
- **Date:** 2026-06-17
- **Status:** Proposed
- **Enabling advancement:** Agentic kanban "planning ticket" pattern (2026); Mangler already has full `ticketsRepo` access via `list_tickets` / `create_ticket` tools
- **Gap addressed:** Mangler can create one ticket per request, but cannot automatically decompose a complex feature description into an ordered sequence of implementation tickets. Users must manually plan every sprint.
- **User benefit:** User tells Mangler "break down ticket X into implementation tasks." Mangler proposes a decomposition, user approves, and the child tickets are created in one shot — ordered and positioned in the backlog. Turns a 10-minute planning session into a 30-second one.
- **Approach:** Add a `decompose_ticket` Mangler tool. Input: `ticketId`, optional `count` hint. The handler reads the target ticket's title + body, makes a structured LLM call asking for N ordered sub-tickets (title + one-sentence body each), then calls `ticketsRepo.create()` for each with ascending `position` values and labels inherited from the parent. The parent ticket gets a label `has-subtasks`. No new DB schema needed.
- **Affected files:** `src/server/agents/manglerTools.ts`
- **Complexity:** Low-Medium (one new tool function; one structured LLM call; N `ticketsRepo.create()` calls)
- **Risk:** LLM decomposition quality varies with ticket description quality; guard against generating too many tickets (cap at 10) or duplicating existing tickets

---

### Component: GitHub Integration

---

#### [GH-001] GitHub Issues Bidirectional Sync
- **Date:** 2026-06-17
- **Status:** Proposed
- **Enabling advancement:** Bidirectional issue sync patterns (Agentic Sync, Exalate, 2026); existing `src/server/github/client.ts` already wraps GitHub API; `src/server/github/sync.ts` has per-source sync infrastructure
- **Gap addressed:** The existing GitHub integration only pulls rules and skills from repos. There is no connection to GitHub Issues. Teams that track work in GitHub Issues must manually mirror tickets into Mangled Agents — or vice versa.
- **User benefit:** A project can be linked to a GitHub repo's Issues. The Scheduler (or manual sync) pulls open issues into the kanban board as tickets, mapping GitHub labels to kanban columns. When a ticket is moved to `done`, the integration closes the corresponding GitHub Issue via API. Eliminates dual-entry of work items.
- **Approach:** Extend `github_sources` with an `issues` selection kind (alongside `rule` and `skill`). Add `listIssues()` and `closeIssue()` to `github/client.ts`. In `syncSource()`, handle the issues kind: upsert tickets in a target project using a `github_issue_number` label for deduplication. Store `github_issue_number` as a ticket label; a ticket move hook checks for this label and calls `closeIssue()` if moving to `done`.
- **Affected files:** `src/server/github/client.ts`, `src/server/github/sync.ts`, `src/server/db/tickets.ts`, `src/shared/types.ts`
- **Complexity:** High (new GitHub API surface, bidirectional mapping, deduplication, webhook or polling for issue state changes)
- **Risk:** GitHub API rate limits (60 req/hr unauthenticated, 5,000 req/hr authenticated); label/column mapping requires user configuration; closing issues on ticket move requires confirmation to avoid accidental closes

---

### Component: Orchestrated Agent Runs

---

#### [DR-001] AI Diff Review with Inline Comments on Completed Runs
- **Date:** 2026-06-17
- **Status:** Proposed
- **Enabling advancement:** `RunDiff` / `FileDiff` with `patch` field already computed per run (`src/server/api/runs.ts`); Diffx / Diffity pattern (2026); Codegen review agent with 70% auto-fix rate
- **Gap addressed:** After an orchestrated run completes, the user sees a file diff (additions/deletions/patch per file) but receives no quality signal about the changes. There is no review step between agent output and developer acceptance.
- **User benefit:** A "Review" button on a completed run invokes a code review sub-agent that reads the full diff + the original ticket/prompt context and returns a list of inline comments (file path, line number, severity, message). Comments are displayed in a new panel alongside the diff. If the user approves a comment, a follow-up run is spawned to address it — closing the review→fix loop entirely within Mangled Agents.
- **Approach:** New `POST /api/runs/:id/review` endpoint: reads the run's diff via `getDiff()`, reads the originating ticket or prompt, calls `getAnthropic().messages.create()` with a structured review prompt requesting JSON output `{file, line, severity, message}[]`. Stores results in a new `run_reviews` table (runId, payload JSON). Broadcasts `run.review.done` WS event. Client adds a "Review" tab to the run detail view rendering the comments inline on the diff.
- **Affected files:** New `src/server/agents/diffReview.ts`, `src/server/api/runs.ts`, `src/server/db/schema.ts` (new `run_reviews` table), `src/shared/ws.ts` (new event type), client run-detail components
- **Complexity:** Medium (one LLM call; schema migration; UI addition; no new dependencies)
- **Risk:** LLM review quality is proportional to diff size and context clarity; large diffs may require chunking; the inline comment UI requires careful mapping of patch line numbers to display line numbers

---

## 4. Improvement Selection — Run 2

### Selected: [RT-001] — Client Reconnection with Server-Side Event Replay

**Justification against product objective:**

The product's core value loop is: delegate a long-running coding task to an orchestrated agent → monitor its progress in real time → approve or deny its actions → inspect the result. The WebSocket connection is the nerve of this loop. A network blip, browser refresh, or tab switch during a 5–20 minute agent run currently leaves the user with a blank or partial run view and no way to reconstruct what happened.

Run 1 identified RT-001 as the next candidate after MA-002 (now Done). The infrastructure that makes this feasible without new dependencies is already entirely in place:
- `agent_events` table stores every run event in order with per-run `seq` numbers (verified: `eventsRepo.add()` computes `MAX(seq) + 1` per run)
- `eventsRepo.listByRun(runId)` already returns all events in order
- The client `WsClient` already auto-reconnects after 1.2 s (`setTimeout(() => this.connect(), 1200)` in `ws.ts`)
- The hub already sends `{ type: "run.event", event: AgentEvent }` messages carrying the `seq` field

The only missing pieces are: (1) a client message to request replay, (2) server-side handling to query and replay the gap, and (3) the client tracking its last-seen seq per run. These are small, self-contained changes across four files.

**Ideas excluded (Run 2):**
- MCP-001 (Resources): Valuable but requires per-turn resource fetching; should be paired with MCP-002 (health) in a single MCP-focused run.
- KB-001 (Ticket Decomposition): High Mangler value but lower urgency than core reliability.
- DR-001 (Diff Review): Medium complexity but depends on UI work; better as a follow-on to OR-001 (cost tracking).
- GH-001 (GitHub Issues): High complexity; appropriate for a dedicated integration sprint.

---

## 5. Implementation Plan: [RT-001] Client Reconnection with Server-Side Event Replay

**Objective:** When a client reconnects to `/ws` after a disconnect, it can request all missed `run.event` messages for any active run it was watching, with zero lost events and no run restart.

### 5.1 Root Cause and Repair Summary

The `WsClient` singleton reconnects after 1.2 s, but sends no "catch-up" request — so the server treats it as a brand-new, stateless client. The `agent_events` table is a durable, ordered log keyed by `(runId, seq)` that the client never queries on reconnect. The fix is a round-trip: client sends `{ type: "subscribe_run", runId, sinceSeq }` → server replays events `seq > sinceSeq` to that socket → live stream resumes.

### 5.2 Affected Files

| File | Change |
|------|--------|
| `src/shared/ws.ts` | Add `subscribe_run` variant to `ClientMsg` |
| `src/server/realtime/hub.ts` | Parse incoming client messages; handle `subscribe_run` with DB replay |
| `src/client/lib/ws.ts` | Track active run subscriptions; send `subscribe_run` on connect and reconnect |
| Run detail client component | Call `wsClient.subscribeRun(runId, lastSeenSeq)` on mount |

No schema migration. No new npm packages. No changes to `eventsRepo`.

### 5.3 Detailed Changes

#### `src/shared/ws.ts`

Add to `ClientMsg`:
```typescript
export const ClientMsg = z.discriminatedUnion("type", [
  z.object({ type: z.literal("ping") }),
  z.object({ type: z.literal("subscribe_run"), runId: z.string(), sinceSeq: z.number().int().min(0) }),
]);
```

#### `src/server/realtime/hub.ts`

In the `eventsWss.on("connection", ...)` handler, add a `message` listener that parses `ClientMsg` and replays on `subscribe_run`:
```typescript
import { eventsRepo } from "../db/events";
import { ClientMsg } from "../../shared/ws";

eventsWss.on("connection", (ws) => {
  clients.add(ws);
  sendTo(ws, { type: "hello", serverTime: new Date().toISOString() });
  ws.on("close", () => clients.delete(ws));
  ws.on("error", () => clients.delete(ws));

  // NEW: handle client messages (replay requests)
  ws.on("message", (data) => {
    const parsed = ClientMsg.safeParse(JSON.parse(String(data)));
    if (!parsed.success) return;
    const msg = parsed.data;
    if (msg.type === "subscribe_run") {
      const events = eventsRepo.listByRun(msg.runId).filter((e) => e.seq > msg.sinceSeq);
      for (const event of events) sendTo(ws, { type: "run.event", runId: msg.runId, event });
    }
  });
});
```

`eventsRepo` import is additive; no existing code changes.

#### `src/client/lib/ws.ts`

Add `subscribeRun` / `unsubscribeRun` to `WsClient`:
```typescript
// Active run subscriptions: runId → last seen seq. Re-sent on every (re)connect.
private runSubscriptions = new Map<string, number>();

connect(): void {
  if (this.socket) return;
  // ... existing setup ...
  socket.onopen = () => {
    this.setConnected(true);
    // Replay any active run subscriptions on reconnect
    for (const [runId, sinceSeq] of this.runSubscriptions) {
      this.send({ type: "subscribe_run", runId, sinceSeq });
    }
  };
  // ... rest unchanged ...
}

// Call on each run.event receipt to advance the cursor.
updateRunSeq(runId: string, seq: number): void {
  const current = this.runSubscriptions.get(runId);
  if (current === undefined || seq > current) this.runSubscriptions.set(runId, seq);
}

subscribeRun(runId: string, sinceSeq = 0): () => void {
  this.runSubscriptions.set(runId, sinceSeq);
  if (this.connected) this.send({ type: "subscribe_run", runId, sinceSeq });
  return () => this.runSubscriptions.delete(runId);
}

private send(msg: ClientMsg): void {
  if (this.socket?.readyState === WebSocket.OPEN) this.socket.send(JSON.stringify(msg));
}
```

#### Run detail client component

On mount, call `wsClient.subscribeRun(runId)` and return the cleanup. On each `run.event` message for the active run, call `wsClient.updateRunSeq(runId, event.seq)` to advance the cursor so the next reconnect replays only truly missed events.

### 5.4 Sequencing and Edge Cases

| Scenario | Behavior |
|----------|----------|
| Client reconnects mid-run | `subscribeRun` re-fires on `onopen`; server replays gap from last seen seq; live stream resumes |
| Run completes while client is offline | Client reconnects; replays all events including terminal event; run shows correct final state |
| Client opens a run after reconnect (no prior sinceSeq) | Sends `subscribe_run` with `sinceSeq: 0`; replays entire event history from DB |
| Multiple clients subscribe to same run | Each client manages its own cursor independently; server replays independently to each |
| Very long run with thousands of events | `eventsRepo.listByRun()` returns from SQLite in a single scan; no memory pressure from buffering |

### 5.5 Dependencies

- No new npm packages
- No DB schema changes
- `eventsRepo` unchanged; `listByRun` already handles the query
- `ClientMsg` is only imported server-side and in `ws.ts` client parse — both already import from `shared/ws`

### 5.6 Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Client sends `subscribe_run` for a run it doesn't own | Low | Events are keyed by runId; no sensitive data in events beyond code/tool output |
| Replay of thousands of events floods the socket | Low | Events are serialized JSON; even 500 events at ~200 bytes each is 100 KB, well within WS frame limits |
| `ClientMsg` parse fails for old client sending unknown types | Very Low | `safeParse` silently ignores unknown message types |
| `runSubscriptions` map leaks for completed runs | Low | `subscribeRun()` returns a cleanup; components call it on unmount |

### 5.7 Validation Strategy

1. **Unit test** (`src/server/realtime/hub.test.ts` — new file or extend existing): mock `eventsRepo.listByRun`; assert that a `subscribe_run` message causes replay events to be sent to the requesting socket only, not broadcast to others.
2. **Integration test (manual)**:
   - Start a long orchestrated run
   - Close the browser tab mid-run; reopen it to the run detail view
   - Confirm the run event list is fully reconstructed (no gaps, correct ordering)
   - Confirm `sinceSeq` advances correctly and a second disconnect replays only the delta
3. **Regression test:** Run `npm test` to confirm existing hub and WS tests pass unchanged.
4. **Edge case:** Kill and restart the server mid-run; confirm client replays correctly from seq 0.

### 5.8 Success Criteria

- Browser refresh during an active run restores full event history within 1 s of reconnect
- `sinceSeq` cursor advances correctly: second disconnect replays only new events, not the full history
- No duplicate events delivered to a continuously connected client
- All existing tests pass (`npm test`)
- Typecheck (`npm run typecheck`) and lint (`npm run lint`) pass

---

*End of Run 2 — 2026-06-17*
