# Project Research Summary

**Project:** CARE: A Multi-Agent Customer Support Workbench with RAG
**Domain:** Configurable AI customer support workbench with default e-commerce after-sales pack
**Researched:** 2026-03-20
**Confidence:** HIGH

## Executive Summary

CARE should be built as an audit-first support operations product, not as a generic chatbot. The research points toward a modular monolith with a web workbench, a typed orchestration API, a persisted agent graph, and one transactional data store that holds tickets, traces, policies, approvals, and starter RAG content. The default e-commerce after-sales pack is the right initial domain because it naturally exercises knowledge grounding, order lookups, refund gating, and human escalation.

The recommended approach is to separate product layers cleanly: domain-agnostic workflow engine and config packs in the core, then a default demo pack that supplies intents, knowledge, tools, and policy thresholds. The main risks are unverifiable answers, unsafe tool execution, and traces that look impressive but do not support review. Those risks should drive both the roadmap order and the acceptance criteria.

## Key Findings

### Recommended Stack

Use a two-app architecture: Next.js for the operator workbench and FastAPI + LangGraph for the workflow backend. Keep PostgreSQL as the primary system of record and add pgvector for the starter retrieval experience. This stack is pragmatic for a demo that still needs durable state, approval checkpoints, and rich introspection.

**Core technologies:**
- Next.js + React — operator workbench, ticket intake, review queue, trace explorer
- FastAPI + Pydantic — typed APIs, policy evaluation, orchestration entrypoints
- LangGraph — durable multi-agent case workflow with human-in-the-loop pauses
- PostgreSQL + pgvector — tickets, traces, approvals, policies, and starter RAG retrieval

### Expected Features

The product has a narrow but strong MVP: a ticket goes through validation, triage, retrieval, tool usage, drafting, risk scoring, and either auto-send or manual review. The differentiator is not just multi-agent execution; it is that every step is inspectable and policy-aware.

**Must have (table stakes):**
- Ticket intake from import and manual creation
- Triage and routing
- Knowledge-backed reply drafting
- Tool-assisted support actions
- Risk scoring and escalation
- Human review queue
- Auditable trace timeline

**Should have (competitive):**
- Config packs for domain defaults
- Replayable multi-agent trace
- Configurable approval thresholds
- Customer-requested human takeover

**Defer (v2+):**
- Native helpdesk integrations
- Production financial side effects
- Rich collaboration workflow beyond approval and escalation

### Architecture Approach

Model each ticket as a persisted workflow state. The web UI reads and acts on that state; the workflow backend advances it; the RAG layer supplies evidence; the tool layer performs controlled business actions; and the audit store records each transition. This ordering keeps policy enforcement and explainability inside the system rather than buried in prompts.

**Major components:**
1. Workbench UI — inbox, review queue, ticket detail, evidence panel, trace viewer
2. Workflow backend — validation, triage, retrieval, tool use, drafting, risk scoring, approval routing
3. Config-pack system — domain prompts, policies, starter knowledge, tool registration
4. Data layer — ticket records, trace events, citations, approvals, and retrieval index

### Critical Pitfalls

1. **Answers without verifiable evidence** — require citations and explicit fallback when evidence is weak
2. **Unsafe tool execution** — distinguish read vs write tools and gate risky actions by policy
3. **Opaque risk decisions** — emit stable reason codes and short rationales, not just scores
4. **Pretty but useless traces** — persist structured events first, then render the UI from them
5. **Hardcoded demo coupling** — keep domain specifics in config packs from the start

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Foundation and Config Packs
**Rationale:** Domain-agnostic boundaries must exist before the default demo pack is added.
**Delivers:** Monorepo structure, shared ticket schema, config-pack contract, seeded demo data
**Addresses:** Ticket normalization, configurable platform promise
**Avoids:** Hardcoded demo coupling

### Phase 2: Knowledge and Tooling Backbone
**Rationale:** Retrieval and tools are prerequisites for grounded drafting and realistic support flows.
**Delivers:** Knowledge ingestion, retrieval service, citation model, tool registry, simulation-capable default tools
**Uses:** PostgreSQL, pgvector, typed backend contracts
**Implements:** RAG subsystem and tool adapter boundaries

### Phase 3: Orchestration and Risk Engine
**Rationale:** Once evidence and tools exist, the actual multi-agent flow can be built safely.
**Delivers:** Workflow graph, node persistence, draft generation, risk scoring, approval checkpoints
**Uses:** LangGraph and backend policy rules
**Implements:** Ticket handling pipeline end to end

### Phase 4: Agent/Supervisor Workbench
**Rationale:** Audit-first value appears only when operators can inspect and act on cases.
**Delivers:** Ticket inbox, review queue, evidence panel, trace explorer, reason-code display
**Implements:** User-facing control plane for agents and supervisors

### Phase 5: Approval Modes and End-to-End Resolution
**Rationale:** The product claim includes both low-risk auto-send and manual-review modes.
**Delivers:** Configurable review policies, closure/handoff actions, customer-requested human takeover
**Delivers:** Complete workflow outcomes with governance

### Phase 6: Demo Hardening and Evaluation
**Rationale:** The project should prove the 80% low-risk handling goal with observable metrics.
**Delivers:** Seed scenarios, evaluation harness, trace quality checks, end-to-end verification
**Avoids:** Shipping a visually compelling but unvalidated demo

### Phase Ordering Rationale

- Retrieval and tool boundaries must exist before drafting and risk logic can be trustworthy.
- Audit data must be modeled before the trace UI is built, otherwise the UI becomes decorative.
- Approval policies should be layered onto a working orchestration path, not used to paper over missing structure.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2:** Retrieval chunking strategy and evidence ranking for policy-heavy documents
- **Phase 3:** Risk threshold calibration and human-in-the-loop node design
- **Phase 6:** Evaluation methodology for "80% common inquiries" claim

Phases with standard patterns (skip research-phase):
- **Phase 1:** Standard monorepo and schema foundation
- **Phase 4:** Internal workbench patterns are straightforward once trace/event models exist

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Core stack choices verified against official docs and align with the product shape |
| Features | HIGH | Derived directly from the requested workflow and common support operations expectations |
| Architecture | HIGH | Strong fit between persisted workflow graph and audit-first support operations |
| Pitfalls | HIGH | Closely tied to the user's stated risk categories and governance goals |

**Overall confidence:** HIGH

### Gaps to Address

- LLM provider choice is intentionally open — choose during implementation based on deployment constraints
- The default e-commerce corpus still needs a specific open dataset and policy document bundle
- Evaluation thresholds for low-risk auto-send should be validated with seeded scenarios before claiming production readiness

## Sources

### Primary (HIGH confidence)
- `.planning/PROJECT.md` — product intent and constraints
- https://nextjs.org/blog/next-16 — web application baseline
- https://react.dev/blog/2024/12/05/react-19 — UI runtime baseline
- https://fastapi.tiangolo.com/release-notes/ — backend API baseline
- https://docs.langchain.com/oss/python/releases/langgraph-v1 — workflow orchestration baseline
- https://www.postgresql.org/docs/17/index.html — data platform baseline
- https://github.com/pgvector/pgvector/releases — vector retrieval baseline

### Secondary (MEDIUM confidence)
- Internal synthesis from common AI support workbench patterns and the requested product behavior

---
*Research completed: 2026-03-20*
*Ready for roadmap: yes*
