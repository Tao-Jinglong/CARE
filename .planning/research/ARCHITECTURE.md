# Architecture Research

**Domain:** Configurable AI customer support workbench with default e-commerce after-sales pack
**Researched:** 2026-03-20
**Confidence:** HIGH

## Standard Architecture

### System Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                       │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ Ticket Inbox │  │ Review Queue │  │ Trace Inspector  │   │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘   │
│         │                 │                   │             │
├─────────┴─────────────────┴───────────────────┴─────────────┤
│                  Application / Workflow Layer               │
├─────────────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Ticket Workflow API + LangGraph Orchestrator         │  │
│  │ validation → triage → retrieve → tool → draft → risk │  │
│  └───────────────┬───────────────────────┬───────────────┘  │
│                  │                       │                  │
│      ┌───────────▼───────────┐  ┌───────▼──────────┐       │
│      │ Policy / Approval     │  │ Config Pack      │       │
│      │ Engine                │  │ Registry          │       │
│      └───────────┬───────────┘  └───────┬──────────┘       │
├──────────────────┴──────────────────────┴──────────────────┤
│                  Data + Integration Layer                   │
│  ┌────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │ PostgreSQL │  │ pgvector RAG │  │ Tool Adapters      │   │
│  │ tickets    │  │ chunks       │  │ order/refund/etc.  │   │
│  └────────────┘  └──────────────┘  └────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Workbench UI | Displays queues, evidence, decisions, and trace history | Next.js app with ticket list, review screens, and detail panes |
| Workflow API | Accepts ticket events and manages case lifecycle | FastAPI endpoints over typed request/response models |
| Orchestrator | Runs the multi-step handling graph and records step outputs | LangGraph workflow with durable state per ticket |
| Policy Engine | Applies approval rules and blocks unsafe actions | Typed backend rules over risk categories and action types |
| RAG Subsystem | Ingests docs, retrieves evidence, and stores citation metadata | PostgreSQL + pgvector with chunk metadata and source references |
| Tool Registry | Encapsulates business actions behind stable contracts | Backend adapter layer with simulation and approval gates |
| Audit Store | Persists every step, reason, tool result, and human action | Append-heavy tables in PostgreSQL |

## Recommended Project Structure

```text
apps/
├── web/                    # Next.js operator workbench
│   ├── app/                # Routes and server actions
│   ├── components/         # Ticket, queue, trace, evidence UI
│   └── lib/                # Client/server helpers
├── api/                    # FastAPI application
│   ├── care_api/           # HTTP routes and startup wiring
│   ├── workflows/          # LangGraph definitions
│   ├── policies/           # Risk and approval rules
│   ├── tools/              # Business tool adapters
│   ├── rag/                # Ingestion and retrieval logic
│   └── models/             # Pydantic schemas
packages/
├── config-packs/           # Domain packs: prompts, policies, tools, corpora
├── shared-contracts/       # JSON schemas / TS types generated from backend contracts
└── demo-data/              # Sample tickets, docs, and seed data
infra/
└── docker/                 # Local services and deployment helpers
```

### Structure Rationale

- **`apps/web/`:** Keeps operator UX close to route-level data fetching and trace rendering.
- **`apps/api/`:** Separates orchestration, retrieval, policy, and tool concerns while still shipping as one service.
- **`packages/config-packs/`:** Prevents default domain details from leaking into the domain-agnostic framework.
- **`packages/shared-contracts/`:** Reduces drift between backend event shapes and frontend viewers.

## Architectural Patterns

### Pattern 1: Stateful Agent Graph

**What:** Model each ticket as a persisted workflow state that advances through named nodes.
**When to use:** Always, because support handling includes retries, approvals, and branches.
**Trade-offs:** More explicit than a prompt chain, but much easier to debug and audit.

**Example:**
```typescript
ticket_created
  -> validate_fields
  -> classify_ticket
  -> retrieve_evidence
  -> run_tools
  -> draft_reply
  -> assess_risk
  -> approve_or_escalate
```

### Pattern 2: Tool Adapters with Approval Envelopes

**What:** Every business tool declares its input, side-effect level, approval needs, and failure semantics.
**When to use:** For anything beyond read-only lookups.
**Trade-offs:** Slightly slower to build than direct function calls, but necessary once risk and audit matter.

**Example:**
```typescript
{
  "tool": "refund_preview",
  "mode": "simulation",
  "requiresApproval": true,
  "riskCategories": ["refund", "financial"]
}
```

### Pattern 3: Event-Sourced Trace Timeline

**What:** Persist each workflow step as an immutable event with inputs, outputs, and reasoning metadata.
**When to use:** For all orchestrator steps and human interventions.
**Trade-offs:** Requires schema discipline, but it is what makes the trace replayable and supervisor-friendly.

## Data Flow

### Request Flow

```text
[Ticket Import / Web Form]
    ↓
[Validation] → [Triage] → [RAG Retrieval] → [Tool Calls]
    ↓               ↓            ↓               ↓
[Ticket Store]  [Route Tags] [Evidence Set]  [Tool Outputs]
    ↓
[Reply Draft] → [Risk Assessment] → [Auto-send or Review Queue]
    ↓
[Trace Timeline + Final Outcome]
```

### State Management

```text
[PostgreSQL Ticket State]
    ↓
[Workflow API] ←→ [LangGraph Nodes] → [Trace Events]
    ↓
[Next.js Screens] ←→ [User Actions: approve / escalate / close]
```

### Key Data Flows

1. **Case handling flow:** Ticket enters the graph, accumulates evidence and tool results, then exits through auto-send, review, or human transfer.
2. **Supervisor review flow:** Reviewer opens the stored trace, inspects evidence and risk reasons, then approves, edits, or escalates.
3. **Config-pack resolution flow:** Domain-specific prompts, tools, and policies are loaded by pack ID so the core workflow stays reusable.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-1k tickets/day | Modular monolith is enough; one web app, one API service, one PostgreSQL instance |
| 1k-20k tickets/day | Split background ingestion and embedding jobs from request path; add caching for retrieval and tool reads |
| 20k+ tickets/day | Consider separate workflow workers, dedicated retrieval infrastructure, and partitioned trace storage |

### Scaling Priorities

1. **First bottleneck:** Retrieval and trace reads on large cases — fix with indexed metadata, pagination, and precomputed summaries.
2. **Second bottleneck:** Tool latency and external retry storms — fix with queueing, idempotency keys, and backoff policies.

## Anti-Patterns

### Anti-Pattern 1: Prompt Soup Workflow

**What people do:** Stuff ticket text, knowledge, tool results, and policy rules into one opaque prompt.
**Why it's wrong:** Failures become impossible to localize, and supervisors cannot understand why a reply happened.
**Do this instead:** Keep retrieval, tool execution, drafting, and risk scoring as separate persisted steps.

### Anti-Pattern 2: Demo Data Mixed into Core Logic

**What people do:** Hardcode e-commerce intents, policy strings, and tool names directly into orchestration nodes.
**Why it's wrong:** The "configurable framework" promise collapses immediately.
**Do this instead:** Put domain-specific assets behind config packs and stable contracts.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| LLM provider | Backend adapter with provider-specific SDK | Keep model choice outside the workflow graph definition. |
| Embedding model | Ingestion-time adapter | Store embedding metadata alongside chunk source metadata. |
| Helpdesk platform (future) | Import/sync connector | Defer until the v1 workflow is stable. |
| Business system tools | Adapter layer with simulation and approval modes | Start with demo-safe stubs for order lookup, shipment tracking, and refund preview. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| `web ↔ api` | HTTP/JSON with generated contracts | Keeps the workbench independent from backend internals. |
| `workflow ↔ tools` | Typed tool interface | Necessary for simulation, retries, and auditability. |
| `workflow ↔ policies` | Function calls over normalized state | Policies should evaluate structured facts, not raw prompts. |
| `rag ↔ workflow` | Retrieval request/response objects | Store citations and chunk IDs, not just answer text. |

## Sources

- `.planning/PROJECT.md` — project goals and constraints
- https://docs.langchain.com/oss/python/releases/langgraph-v1 — workflow and human-in-the-loop model
- https://nextjs.org/blog/next-16 — web application architecture baseline
- https://fastapi.tiangolo.com/release-notes/ — backend service baseline
- https://www.postgresql.org/docs/17/index.html — data platform baseline

---
*Architecture research for: configurable AI customer support workbench*
*Researched: 2026-03-20*
