# Stack Research

**Domain:** Configurable AI customer support workbench with a default e-commerce after-sales demo
**Researched:** 2026-03-20
**Confidence:** HIGH

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Next.js | 16.x | Agent and supervisor workbench, ticket creation UI, review queue, trace viewer | The App Router + React Server Components model fits a data-heavy internal console well and keeps the demo deployable as a single web app. |
| React | 19.x | Interactive trace explorer, review controls, streaming status UI | React 19 gives modern form and async primitives that match audit-heavy operator flows without forcing custom state plumbing everywhere. |
| FastAPI | 0.125.x | Typed backend API, orchestration entrypoints, admin and ingestion endpoints | FastAPI remains the cleanest Python service layer for AI-heavy backends because request validation, async APIs, and OpenAPI generation are straightforward. |
| LangGraph | 1.x | Stateful multi-agent orchestration with checkpoints and human-in-the-loop pauses | A ticket workflow is not a single prompt; it is a resumable graph with branching, retries, approvals, and traceability. LangGraph matches that model directly. |
| PostgreSQL | 17.x | System of record for tickets, approvals, traces, policies, and demo data | The workbench needs transactional records more than exotic infra. PostgreSQL keeps ticket state, audit events, and policy configs in one reliable store. |
| pgvector | 0.8.x | Vector search for starter RAG without introducing a second data platform | For a v1 demo with curated corpora, pgvector is simpler than introducing a dedicated vector database on day one. |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Tailwind CSS | 4.x | Internal console styling and design tokens | Use for the workbench shell, queues, evidence panels, and trace cards without maintaining a heavy bespoke CSS stack. |
| Pydantic | 2.11.x | Strongly typed agent state, tool payloads, and approval policies | Use anywhere agent messages or tool calls need validation before execution. |
| TanStack Table | 8.x | Dense ticket lists, review queues, and sortable supervisor tables | Use for operator-facing data grids where filtering and manual triage matter more than marketing visuals. |
| Playwright | 1.x | End-to-end verification of ticket flows and approval gates | Use for validating creation, orchestration, human review, and trace rendering across the main happy/risky paths. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| `uv` | Python dependency and virtual environment management | Keeps the FastAPI/LangGraph side reproducible and fast to bootstrap. |
| `pnpm` | JavaScript package management in a monorepo | Good fit if the repo grows into `apps/` and `packages/` layout. |
| Docker Compose | Local dependency orchestration | Start PostgreSQL and optional observability tooling together for deterministic demos. |

## Installation

```bash
# Web
pnpm add next react react-dom tailwindcss @tanstack/react-table

# API / orchestration
uv add fastapi pydantic langgraph psycopg[binary] pgvector uvicorn

# Testing
pnpm add -D playwright
uv add --dev pytest
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| FastAPI + LangGraph | Next.js API routes for all backend logic | Acceptable only for a much smaller single-process prototype with no durable workflow requirements. |
| PostgreSQL + pgvector | Qdrant or another dedicated vector store | Switch when the corpus size, retrieval latency targets, or hybrid search needs justify a separate retrieval service. |
| Next.js workbench | Standalone SPA + separate BFF | Use when frontend and backend teams need hard deployment separation. |
| Typed policy engine in backend code | Pure prompt-only governance | Never use prompt-only governance for side-effectful support actions; keep enforceable policy checks in code. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| A single giant prompt that triages, retrieves, decides, and replies in one shot | It hides failure modes, makes auditing weak, and prevents precise human takeover points | A graph of explicit steps with stored intermediate state |
| Frontend-only orchestration for business actions | Tool execution, approval checks, and audit events become easy to bypass | A backend workflow engine with signed tool boundaries |
| A dedicated microservice per agent in v1 | It adds operational overhead before the product proves value | A modular monolith with clear internal boundaries |
| Auto-executing refund or compensation tools without policy gating | This creates the exact high-risk failure mode the product is supposed to control | Approval-aware tool wrappers with reversible simulation by default |

## Stack Patterns by Variant

**If the goal is a polished demo first:**
- Keep a monorepo with `apps/web`, `apps/api`, and shared packages for schemas and config packs.
- Because the biggest risk is workflow drift between UI, orchestration, and demo data.

**If enterprise integrations become phase-two work:**
- Break tool adapters into isolated modules or workers behind stable contracts.
- Because external systems will have their own latency, auth, and retry behavior.

**If retrieval scale grows past the starter corpus:**
- Keep PostgreSQL as system of record, but move embeddings/search to a dedicated vector service.
- Because audit state and retrieval state optimize for different workloads.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `next@16.x` | `react@19.x` | Verified in the official Next.js 16 upgrade path and React 19 support guidance. |
| `fastapi@0.125.x` | `pydantic@2.11.x` | FastAPI's recent releases target the Pydantic v2 model layer. |
| `postgres@17.x` | `pgvector@0.8.x` | pgvector supports modern PostgreSQL versions and fits a single-database starter deployment. |

## Sources

- https://nextjs.org/blog/next-16 — Next.js 16 release and upgrade guidance
- https://react.dev/blog/2024/12/05/react-19 — React 19 features and recommended usage
- https://fastapi.tiangolo.com/release-notes/ — FastAPI current release line
- https://docs.pydantic.dev/latest/ — Pydantic v2 reference
- https://docs.langchain.com/oss/python/releases/langgraph-v1 — LangGraph v1 release guidance
- https://www.postgresql.org/docs/17/index.html — PostgreSQL 17 documentation
- https://github.com/pgvector/pgvector/releases — pgvector release line
- https://tailwindcss.com/blog/tailwindcss-v4 — Tailwind CSS 4 release
- https://tanstack.com/table/latest — TanStack Table latest docs
- https://playwright.dev/ — Playwright documentation

---
*Stack research for: configurable AI customer support workbench*
*Researched: 2026-03-20*
