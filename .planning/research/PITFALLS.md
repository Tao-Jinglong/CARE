# Pitfalls Research

**Domain:** Configurable AI customer support workbench with default e-commerce after-sales pack
**Researched:** 2026-03-20
**Confidence:** HIGH

## Critical Pitfalls

### Pitfall 1: Answers Without Verifiable Evidence

**What goes wrong:**
The system drafts confident replies even when the retrieval step found weak, stale, or conflicting evidence.

**Why it happens:**
Teams optimize for fluent answers before they build evidence quality checks and citation display.

**How to avoid:**
Require every drafted answer to carry citation metadata, evidence confidence, and a fallback path when support is insufficient.

**Warning signs:**
Responses contain broad policy language with no source links, or agents approve answers without opening the evidence panel.

**Phase to address:**
Phase 2

---

### Pitfall 2: Side-Effectful Tools Running Before Risk Gating

**What goes wrong:**
Refund, compensation, or account-changing tools execute before policy rules and approvals are evaluated.

**Why it happens:**
Tool integration is often treated like "just another model step" instead of a controlled business action.

**How to avoid:**
Differentiate read-only tools from write-capable tools and wrap write-capable tools in approval-aware envelopes with simulation mode.

**Warning signs:**
Tool outputs appear in the trace with no approver, no policy record, or no reversible preview.

**Phase to address:**
Phase 3

---

### Pitfall 3: Risk Scores With No Human-Readable Reasoning

**What goes wrong:**
The system labels a case as high-risk, but supervisors cannot tell whether the trigger was compliance, emotion, missing data, or finance.

**Why it happens:**
Teams log a numeric confidence score and skip stable reason codes.

**How to avoid:**
Emit structured risk categories, threshold decisions, and short rationale snippets that map directly to queue filters and QA review.

**Warning signs:**
Reviewers ask "why was this escalated?" and the product can only show model probability.

**Phase to address:**
Phase 4

---

### Pitfall 4: Trace Timelines That Are Pretty but Not Actionable

**What goes wrong:**
The UI shows a step list, but operators cannot inspect inputs, outputs, evidence IDs, or approval transitions.

**Why it happens:**
Trace design is treated as a visualization problem rather than a data model problem.

**How to avoid:**
Persist immutable step events with structured payload references, timestamps, actors, and user-visible summaries.

**Warning signs:**
The same ticket cannot be replayed or debugged from stored data alone.

**Phase to address:**
Phase 4

---

### Pitfall 5: Platform Claims That Collapse Into a Single Hardcoded Demo

**What goes wrong:**
The project says it is domain-agnostic, but the workflow, prompts, tools, and policies are all coupled to one e-commerce script.

**Why it happens:**
Demo velocity pressures teams to hardcode defaults into the core path.

**How to avoid:**
Define config-pack boundaries early and make the default demo pack consume the same extension points future packs will use.

**Warning signs:**
Adding a second domain would require editing orchestrator nodes instead of supplying configuration.

**Phase to address:**
Phase 1

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Hardcoding one policy document into prompts | Faster demo | Makes policy versioning and citations impossible | Never |
| Storing only rendered trace text | Easy UI rendering | Loses replay/debug capability | Never |
| Using one broad tool for all business actions | Fewer wrappers | Impossible to gate high-risk actions precisely | Never |
| Manual chunk loading scripts with no metadata discipline | Quick ingestion | Retrieval quality degrades as corpus grows | Only for throwaway exploration, not product code |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| LLM provider | Burying provider-specific message shapes inside workflow nodes | Isolate provider adapters behind normalized draft and reasoning interfaces |
| Embedding pipeline | Dropping source IDs or policy version metadata during chunking | Persist chunk provenance so evidence can be shown and invalidated |
| Business tools | Treating tool failure as "model uncertainty" | Record tool errors explicitly and feed them into risk scoring |
| Future helpdesk connectors | Importing raw external payloads directly into orchestration | Normalize all tickets into one internal schema first |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Recomputing embeddings on every edit | Slow ingestion and wasted cost | Cache by content hash and keep chunk metadata versioned | Breaks once corpora or policy updates become frequent |
| Rendering full traces with every nested payload at once | Slow ticket detail pages | Paginate timeline events and lazy-load heavy payloads | Breaks on long multi-step tickets |
| Running all tool calls serially | Long handling latency | Parallelize independent read-only tools where safe | Breaks on cases needing multiple lookups |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Exposing raw PII in trace events and screenshots | Sensitive customer data leaks to reviewers or logs | Redact fields by policy and store raw values in restricted records only |
| Letting prompts decide authorization | High-risk tools can be abused or misfired | Enforce authorization and approval checks in code |
| Mixing demo credentials with production-shaped adapters | Accidental live side effects | Separate simulation mode and real mode with explicit environment gating |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Showing only a final answer | Reviewers do not trust or learn from the system | Show evidence, tool results, and reason codes alongside the answer |
| Hiding escalation triggers | Supervisors cannot tune policies | Surface the exact thresholds and factors that triggered review |
| Overloading the trace with raw JSON only | Operators get lost in implementation detail | Pair structured payload inspection with concise human-readable summaries |

## "Looks Done But Isn't" Checklist

- [ ] **RAG:** Often missing source provenance — verify every evidence snippet links back to a stored source
- [ ] **Tooling:** Often missing approval boundaries — verify write-capable tools cannot run without policy evaluation
- [ ] **Risk engine:** Often missing stable categories — verify reasons map to named risk codes, not freeform text only
- [ ] **Trace UI:** Often missing replayability — verify a stored case can be reconstructed from database events
- [ ] **Config packs:** Often missing isolation — verify the default demo pack can be swapped without editing core workflow code

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Evidence-less answers | MEDIUM | Disable auto-send, backfill citation requirements, reprocess affected tickets |
| Unsafe tool execution | HIGH | Switch tools to simulation-only mode, audit affected tickets, tighten policy gates |
| Opaque escalations | LOW | Backfill reason codes from existing state and update queue filters |
| Non-actionable trace model | HIGH | Introduce immutable event tables and migrate old traces into normalized events |
| Hardcoded demo coupling | MEDIUM | Extract domain assets into config packs and add contract tests around pack loading |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Platform claims collapse into hardcoded demo | Phase 1 | A second pack can be stubbed without changing orchestration code |
| Answers without verifiable evidence | Phase 2 | Every draft links to stored evidence objects |
| Side-effectful tools run before risk gating | Phase 3 | Write tools require approval or simulation mode |
| Risk scores lack human-readable reasons | Phase 4 | Review queue filters by explicit reason codes |
| Trace timelines are pretty but not actionable | Phase 4 | A ticket can be replayed from stored events |

## Sources

- `.planning/PROJECT.md` — product constraints and risk model
- LangGraph human-in-the-loop and workflow guidance from official docs
- General customer support operations constraints inferred from the requested product behavior

---
*Pitfalls research for: configurable AI customer support workbench*
*Researched: 2026-03-20*
