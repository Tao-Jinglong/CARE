# Roadmap: CARE: A Multi-Agent Customer Support Workbench with RAG

## Overview

CARE will be built as an audit-first support workbench in six phases. The sequence starts by defining the reusable platform contract and demo pack boundaries, then adds knowledge retrieval and tool execution, then the multi-agent orchestration core, then the operator-facing review and trace experience, then configurable approval outcomes, and finally demo validation. This order ensures the product's core claim remains intact: automation should only happen when evidence, governance, and human override paths are visible and trustworthy.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation and Config Packs** - Set up the reusable platform contract, ticket schema, and default demo pack
- [ ] **Phase 2: Knowledge and Tooling Backbone** - Build grounded retrieval and approval-aware business tool boundaries
- [ ] **Phase 3: Orchestration Core** - Implement the persisted multi-agent ticket handling flow
- [ ] **Phase 4: Review and Trace Workbench** - Expose case review, evidence inspection, and audit timelines for agents and supervisors
- [ ] **Phase 5: Approval Modes and Resolution Outcomes** - Add configurable auto-send, manual review, and human handoff behaviors
- [ ] **Phase 6: Demo Validation and Hardening** - Seed scenarios, verify core paths, and measure outcome quality

## Phase Details

### Phase 1: Foundation and Config Packs
**Goal**: Establish the repo structure, normalized ticket lifecycle, and domain-pack contract that keeps the product configurable while shipping a polished default demo.
**Depends on**: Nothing (first phase)
**Requirements**: [TICK-01, TICK-02, TICK-03, TICK-04, CONF-01, CONF-02]
**Success Criteria** (what must be TRUE):
  1. User can import sample tickets and create tickets from a web form into one normalized schema.
  2. Ticket records persist lifecycle state from intake onward.
  3. The system can load the default e-commerce pack through the same config-pack interface future domains will use.
  4. Required-field validation blocks malformed tickets before orchestration begins.
**Plans**: 3 plans

Plans:
- [ ] 01-01: Create monorepo/app structure, shared schemas, and local infrastructure baseline
- [ ] 01-02: Implement ticket intake paths for dataset import and manual creation
- [ ] 01-03: Define config-pack contracts and seed the default e-commerce after-sales pack

### Phase 2: Knowledge and Tooling Backbone
**Goal**: Build the evidence and tool layers the workflow depends on, with safe defaults and traceable outputs.
**Depends on**: Phase 1
**Requirements**: [RAG-01, RAG-02, RAG-03, TOOL-01, TOOL-02, TOOL-03]
**Success Criteria** (what must be TRUE):
  1. Admin can ingest starter knowledge content with source metadata into the retrieval index.
  2. The system retrieves ticket-relevant evidence snippets and stores citations.
  3. Read-only support tools and simulated high-risk tools can be invoked through one typed registry.
  4. Tool inputs, results, and failures are persisted as structured case events.
**Plans**: 3 plans

Plans:
- [ ] 02-01: Implement knowledge ingestion, chunk metadata, and retrieval service
- [ ] 02-02: Build tool registry with read-only and simulated high-risk adapters
- [ ] 02-03: Persist evidence and tool events for downstream drafting and review

### Phase 3: Orchestration Core
**Goal**: Implement the durable multi-agent case handling graph from validation through drafting and outcome branching.
**Depends on**: Phase 2
**Requirements**: [FLOW-01, FLOW-02, FLOW-03]
**Success Criteria** (what must be TRUE):
  1. A ticket can move through validation, triage, retrieval, tool use, drafting, and risk assessment without manual stitching.
  2. Operators can see the routing rationale for the ticket classification.
  3. Reply drafts are grounded in retrieved evidence and any tool outputs gathered during the run.
**Plans**: 2 plans

Plans:
- [ ] 03-01: Define LangGraph state model and workflow nodes for the ticket lifecycle
- [ ] 03-02: Implement triage, grounded drafting, and persisted workflow execution

### Phase 4: Review and Trace Workbench
**Goal**: Deliver the operator experience that makes the system auditable and controllable for agents and supervisors.
**Depends on**: Phase 3
**Requirements**: [RISK-01, RISK-02, REVW-01, AUD-01, AUD-02, AUD-03]
**Success Criteria** (what must be TRUE):
  1. Agents and supervisors can open a ticket and inspect workflow steps, evidence, tool results, and reply drafts.
  2. High-risk reasons are visible as named categories with human-readable explanations.
  3. Reviewers can approve, edit, or escalate a case from the workbench.
  4. Every automated and human action is recorded in an immutable audit trail.
**Plans**: 3 plans

Plans:
- [ ] 04-01: Implement risk model, reason codes, and escalation triggers
- [ ] 04-02: Build inbox, review queue, and ticket detail screens
- [ ] 04-03: Render audit timeline, evidence viewer, and structured event inspection

### Phase 5: Approval Modes and Resolution Outcomes
**Goal**: Complete the policy-driven resolution loop for low-risk automation and explicit human takeover.
**Depends on**: Phase 4
**Requirements**: [CONF-03, REVW-02, REVW-03]
**Success Criteria** (what must be TRUE):
  1. Supervisors can switch between always-review and high-risk-only approval modes.
  2. Low-risk FAQ cases can auto-send only when the active policy allows it.
  3. Cases can be handed off directly to a human when requested by the customer.
**Plans**: 2 plans

Plans:
- [ ] 05-01: Implement configurable approval policies and low-risk auto-send behavior
- [ ] 05-02: Add human handoff, closure outcomes, and operator controls for final resolution

### Phase 6: Demo Validation and Hardening
**Goal**: Prove the demo works end to end across representative low-risk and high-risk scenarios.
**Depends on**: Phase 5
**Requirements**: [EVAL-01, EVAL-02]
**Success Criteria** (what must be TRUE):
  1. The team can run seeded scenarios covering FAQ, order status, refund review, missing information, and human takeover cases.
  2. Scenario runs record whether the system auto-sent, requested review, escalated, or handed off.
  3. The demo has a clear readiness signal for the "80% common low-risk inquiries" goal instead of an anecdotal claim.
**Plans**: 2 plans

Plans:
- [ ] 06-01: Seed scenario corpus and end-to-end verification flows
- [ ] 06-02: Add evaluation summaries, readiness checks, and demo polish

## Progress

**Execution Order:**
Phases execute in numeric order: 2 → 2.1 → 2.2 → 3 → 3.1 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation and Config Packs | 0/3 | Not started | - |
| 2. Knowledge and Tooling Backbone | 0/3 | Not started | - |
| 3. Orchestration Core | 0/2 | Not started | - |
| 4. Review and Trace Workbench | 0/3 | Not started | - |
| 5. Approval Modes and Resolution Outcomes | 0/2 | Not started | - |
| 6. Demo Validation and Hardening | 0/2 | Not started | - |
