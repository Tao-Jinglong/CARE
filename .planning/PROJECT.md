# CARE: A Multi-Agent Customer Support Workbench with RAG

## What This Is

CARE is a configurable multi-agent customer support workbench for support agents and supervisors. It ingests or creates support tickets, routes them through an auditable handling pipeline, retrieves supporting knowledge with RAG, invokes business tools, drafts compliant replies, and escalates uncertain or risky cases to humans. The product is designed as a domain-agnostic demo framework with a default e-commerce after-sales configuration that can be shown end-to-end.

## Core Value

Every ticket should produce a trustworthy, auditable resolution path that balances automation with human control in risky situations.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Provide a configurable multi-agent workflow for ticket intake, triage, retrieval, tool use, drafting, risk evaluation, and handoff.
- [ ] Ship a default demo configuration for e-commerce after-sales support with matching knowledge sources and business tools.
- [ ] Expose an operator-facing workbench for agents and supervisors with evidence, risk rationale, and execution trace visibility.
- [ ] Support configurable approval policies, including "always review" and "review only high-risk" modes.

### Out of Scope

- Native integrations with production helpdesk systems in v1 — simulated/imported tickets are enough to validate the workflow first.
- Fully domain-specific customization packs beyond the default demo domain in v1 — the platform should be configurable, but only one polished starter template is required initially.
- Autonomous handling of all risky or policy-sensitive cases — human control is mandatory for refunds, payouts, compliance issues, and low-confidence decisions.

## Context

The initial users are frontline support agents plus supervisors or QA leads who need to inspect why the system took a given action. v1 ticket sources are offline ticket import using public datasets and a web form for manually creating new tickets with fields like customer question, order number, and channel. The desired ticket pipeline is: import/create ticket, preprocess and validate fields, triage, retrieve evidence via RAG, call business tools, generate a reply draft, evaluate risk, then either auto-send or route to manual review before closure or handoff.

The product should remain domain-agnostic at the framework level, but it needs a strong default demo experience. The default demo will focus on e-commerce after-sales support because it naturally supports FAQ handling, order lookups, logistics status, refunds, partial refunds, and policy-driven escalation. The system must visualize agent orchestration steps, retrieved evidence snippets, tool parameters and results, risk scores and reasons, final reply drafts, and the reason for human takeover when escalation occurs.

The success bar for v1 is ambitious but concrete: automate roughly 80% of common low-risk inquiries while producing an auditable trace for every case. Customers should also be able to request a human directly. The business emphasis is not just on multi-agent coordination as a technical demo, but on a realistic support operations loop with governance and reviewability.

## Constraints

- **Product**: Domain-agnostic core with one default e-commerce demo pack — the framework must stay reusable while the demo remains easy to understand.
- **Workflow**: Ticket sources start as import plus web form creation — external helpdesk integrations are explicitly deferred from v1.
- **Risk**: Evidence gaps, refund or compensation requests, missing information, tool failures, compliance concerns, and emotional escalation must trigger higher scrutiny — these are the core unsafe paths.
- **Governance**: Approval policy must be configurable — users need both "always review" and "review high-risk only" modes.
- **UX**: Agents and supervisors need clear evidence and reasoning, not just model outputs — auditability is the primary differentiator.
- **Demo Scope**: Default knowledge and tools must align to the same domain pack — the RAG corpus and tool simulations cannot feel disconnected.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Use a domain-agnostic platform with a bundled default demo domain | The project should showcase a reusable framework while still being easy to demo end-to-end | — Pending |
| Start with imported tickets and manual web-form ticket creation | This avoids blocking on external integrations while still exercising the core workflow | — Pending |
| Default demo domain is e-commerce after-sales support | It provides common support intents, policy-heavy workflows, and toolable actions like order lookup and refund review | — Pending |
| Prioritize auditability over raw autonomy | The main product value is trustworthy handling with visible evidence and risk reasoning | — Pending |
| Allow configurable approval policies including auto-send for low-risk FAQ cases | The workbench needs to demonstrate both automation and operational control | — Pending |

---
*Last updated: 2026-03-20 after initialization*
