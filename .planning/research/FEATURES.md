# Feature Research

**Domain:** Configurable AI customer support workbench with default e-commerce after-sales pack
**Researched:** 2026-03-20
**Confidence:** HIGH

## Feature Landscape

### Table Stakes (Users Expect These)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Ticket intake from import and manual creation | A support demo without tickets is not a support product | LOW | Covers v1 data sources without blocking on external helpdesk APIs. |
| Triage and intent classification | Agents expect the system to tell them what kind of case they are handling | MEDIUM | Needs visible labels, confidence, and routing rationale. |
| Knowledge-backed answer drafting | AI support products are expected to cite policies or help content, not improvise | HIGH | Retrieval quality and evidence display matter as much as model quality. |
| Tool-assisted case handling | Order lookup, shipment checks, and refund review are core support actions | HIGH | For v1 these can be simulated, but they must look and behave like real tools. |
| Human review and handoff queue | Supervisors need to intervene when risk is high or evidence is thin | MEDIUM | Must support both auto-send and always-review modes. |
| Auditable execution trace | The product's credibility depends on showing what happened and why | HIGH | This is table stakes for an internal workbench even if consumer chatbots hide it. |
| Risk scoring with reason codes | Teams need explicit reasons for escalation, not just "AI was unsure" | MEDIUM | Reason codes should be stable enough to drive queue filters and QA. |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Config packs for domains, tools, and approval policies | Makes the product reusable beyond one demo script | HIGH | The platform stays domain-agnostic while shipping a polished default pack. |
| Evidence-first reply drafting | Separates "answer generation" from "evidence collection" so trust is inspectable | HIGH | Strong fit with audit-first positioning. |
| Replayable multi-agent trace | Lets supervisors inspect orchestration step by step and debug failures | HIGH | Strong demo differentiator compared with black-box copilots. |
| Configurable automation thresholds | Teams can run always-review or low-risk auto-send without rewriting flows | MEDIUM | Critical for showing operational flexibility. |
| Customer-requested human takeover | Keeps the product grounded in realistic support expectations | LOW | Important UX safeguard and trust feature. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Fully autonomous refunds or compensation in v1 | Looks impressive in demos | Side effects are hard to contain before policy and audit layers are proven | Simulate tool execution by default, require approval for risky actions |
| Production omnichannel integrations in MVP | Feels more "real" | Expands scope into auth, rate limits, mapping, and sync bugs before core workflow is stable | Use ticket import plus web-form ticket creation |
| Unlimited user-defined agent builders in v1 | Sounds flexible | Creates a platform design problem before the support workflow is validated | Ship curated config packs and structured extension points |
| Real-time collaboration everywhere | Common enterprise ask | Adds complexity without proving the core case-handling loop | Start with refreshable queues and event timelines |

## Feature Dependencies

```text
Ticket intake
    └──requires──> Ticket schema + validation

Triage
    └──requires──> Normalized ticket fields

Knowledge-backed drafting
    └──requires──> RAG ingestion + retrieval

Tool-assisted handling
    └──requires──> Tool registry + policy checks

Risk scoring
    └──requires──> Evidence quality + tool outcomes + reply draft

Human review queue
    └──requires──> Risk scoring + stored trace

Replayable trace
    └──enhances──> Human review queue

Config packs
    └──enhances──> Triage + RAG + tools + approvals
```

### Dependency Notes

- **Triage requires normalized ticket fields:** Imported and manually created tickets must share a common schema before routing becomes reliable.
- **Knowledge-backed drafting requires retrieval:** Draft quality depends on citations being available before the LLM writes a response.
- **Tool-assisted handling requires policy checks:** Business actions should only execute behind explicit guardrails.
- **Human review requires stored trace:** Review without reasons and evidence turns into guesswork.

## MVP Definition

### Launch With (v1)

- [ ] Import historical tickets and create new tickets by web form — enough to exercise the workbench without external integrations
- [ ] Run a configurable workflow for validation, triage, retrieval, tool calls, drafting, risk scoring, and escalation — this is the product core
- [ ] Show evidence, tool outputs, risk reasons, and final draft in a supervisor-friendly trace UI — core differentiator
- [ ] Ship a default e-commerce after-sales config pack with FAQ/policy knowledge and tool simulations — necessary for a convincing demo
- [ ] Support both always-review and high-risk-only approval modes — proves operational control

### Add After Validation (v1.x)

- [ ] Corpus management UI for uploading/editing knowledge packs — add once the core loop is stable
- [ ] More domain packs beyond e-commerce — add when the platform boundaries prove reusable
- [ ] Side-by-side evaluation and replay for prompt/policy changes — add when iteration speed matters

### Future Consideration (v2+)

- [ ] Native integrations with Zendesk, Salesforce, Intercom, or custom CRMs — defer until the core workflow is trusted
- [ ] Real production tool execution for refunds and payouts — defer until approval, rollback, and policy systems are hardened
- [ ] Rich collaboration features such as comments, assignments, and SLA workflows — defer until teams use the core case loop consistently

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Ticket intake and schema validation | HIGH | LOW | P1 |
| Triage and routing | HIGH | MEDIUM | P1 |
| Knowledge-backed drafting | HIGH | HIGH | P1 |
| Tool registry and simulated business tools | HIGH | HIGH | P1 |
| Risk scoring and escalation | HIGH | MEDIUM | P1 |
| Audit trace and evidence UI | HIGH | HIGH | P1 |
| Config packs | HIGH | HIGH | P1 |
| Knowledge management UI | MEDIUM | MEDIUM | P2 |
| Evaluation/replay sandbox | MEDIUM | MEDIUM | P2 |
| Native helpdesk integrations | MEDIUM | HIGH | P3 |

**Priority key:**
- P1: Must have for launch
- P2: Should have, add when possible
- P3: Nice to have, future consideration

## Competitor Feature Analysis

| Feature | Traditional Helpdesk Copilot | Generic Agent Builder | Our Approach |
|---------|------------------------------|-----------------------|--------------|
| Ticket handling loop | Usually centers on draft suggestions | Usually centers on task automation | End-to-end support resolution workflow with explicit review points |
| Auditability | Often partial, hidden in provider logs | Often technical, not operator-friendly | Trace designed for agents and supervisors |
| Domain reuse | Usually tied to one support stack | Flexible but under-opinionated | Configurable framework with a strong default demo pack |
| Risk governance | Often limited to confidence hints | Often left to workflow authors | First-class approval policy and reasoned escalation |

## Sources

- `.planning/PROJECT.md` — product direction and user intent
- Research synthesis from current support AI market patterns and internal product framing

---
*Feature research for: configurable AI customer support workbench*
*Researched: 2026-03-20*
