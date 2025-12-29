# GenAI PoC Collaboration Framework

> A structured approach for AI tech consultants to collaborate with business teams on validating GenAI use cases using Dify.

---

## Overview

This framework guides the validation journey from raw idea to Technical Solution Design (TSD). Each phase has clear deliverables, and Dify serves as the sandbox where ideas become testable artifacts.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      VALIDATION LAYER PIPELINE                          │
│                                                                         │
│   INTAKE → DISCOVERY → DESIGN → BUILD → EVALUATE → DOCUMENT            │
│     │         │          │        │         │          │                │
│     ▼         ▼          ▼        ▼         ▼          ▼                │
│   Form    Workshop    Sketch   Dify PoC   Test     TSD Doc              │
│                                            │                            │
│                                            ▼                            │
│                                      GO / NO-GO                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Time investment:** 2-5 days per use case (not weeks)

---

## Phase 1: Intake

### Goal
Capture the use case in enough detail to assess feasibility.

### Deliverable: Use Case Brief

| Field | Description | Example |
|-------|-------------|---------|
| **Use Case Name** | Short descriptive title | "Invoice Data Extraction" |
| **Business Owner** | Who owns this problem | Finance Team Lead |
| **Current Process** | How it's done today | Manual entry from PDFs, 2h/day |
| **Pain Point** | What's broken | Error-prone, slow, doesn't scale |
| **Desired Outcome** | What success looks like | 90% auto-extraction, human review for exceptions |
| **Volume** | Scale of the problem | 500 invoices/week |
| **Priority** | Business urgency | High / Medium / Low |

### Template Questions for Teams

```
1. What manual task are you trying to automate?
2. What inputs does this task receive? (documents, data, requests)
3. What outputs should it produce?
4. Who does this today, and how long does it take?
5. What happens when it goes wrong?
6. Do you have examples of good inputs and expected outputs?
```

---

## Phase 2: Discovery Workshop

### Goal
Deeply understand the process and gather concrete examples.

### Session Structure (60-90 min)

| Block | Duration | Activity |
|-------|----------|----------|
| **Context** | 15 min | Team walks through current process end-to-end |
| **Data Deep Dive** | 20 min | Examine real inputs, outputs, edge cases |
| **Golden Examples** | 20 min | Collect 5-10 representative examples |
| **Success Criteria** | 15 min | Define what "good enough" means |
| **Wrap-up** | 10 min | Agree on next steps and timeline |

### Discovery Artifacts

#### A. Process Map

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  INPUT   │───►│  STEP 1  │───►│  STEP 2  │───►│  OUTPUT  │
│          │    │          │    │          │    │          │
│ Invoice  │    │ Extract  │    │ Validate │    │ Struct.  │
│ PDF      │    │ fields   │    │ & enrich │    │ JSON     │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                     │               │
                     ▼               ▼
               Which fields?    What rules?
               - Vendor name    - Amount > 0
               - Amount         - Date valid
               - Date           - Vendor exists
               - Line items
```

#### B. Input/Output Schema

```yaml
# Capture the expected data shapes

inputs:
  - name: invoice_pdf
    type: file (PDF)
    source: email attachment / upload
    size: typically 1-5 pages
    
  - name: vendor_list
    type: reference data
    source: ERP system export

outputs:
  - name: extracted_data
    type: structured JSON
    schema:
      vendor_name: string
      invoice_number: string
      date: date (YYYY-MM-DD)
      total_amount: number
      currency: string (ISO 4217)
      line_items: array
      confidence_score: number (0-1)
```

#### C. Golden Dataset

Collect real examples that represent the range of inputs:

| Example ID | Input Description | Expected Output | Notes |
|------------|------------------|-----------------|-------|
| G-001 | Standard invoice, single page | Full extraction | Happy path |
| G-002 | Multi-page invoice with table | Full extraction | Complex layout |
| G-003 | Handwritten invoice | Partial extraction | Edge case |
| G-004 | Poor scan quality | Graceful failure | Known limitation |
| G-005 | Non-English invoice | Full extraction | Multi-language |

**Minimum:** 5 examples  
**Recommended:** 10-20 covering edge cases

---

## Phase 3: Solution Design (Sketch)

### Goal
Draft the workflow architecture before building.

### Workflow Sketch Template

```
┌─────────────────────────────────────────────────────────────┐
│                   WORKFLOW: [Use Case Name]                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  START                                                       │
│    │                                                         │
│    ▼                                                         │
│  ┌─────────────────┐                                         │
│  │ [Node 1]        │  Type: ___________                      │
│  │                 │  Purpose: ___________                   │
│  └────────┬────────┘                                         │
│           │                                                  │
│           ▼                                                  │
│  ┌─────────────────┐                                         │
│  │ [Node 2]        │  Type: ___________                      │
│  │                 │  Purpose: ___________                   │
│  └────────┬────────┘                                         │
│           │                                                  │
│           ▼                                                  │
│  ┌─────────────────┐                                         │
│  │ [Node 3]        │  Type: ___________                      │
│  │                 │  Purpose: ___________                   │
│  └────────┬────────┘                                         │
│           │                                                  │
│           ▼                                                  │
│    END                                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Node Types Available:
- LLM: Language model call with structured output
- Knowledge Retrieval: RAG from document base
- HTTP Request: External API call
- Code: Python/JS transformation
- If-Else: Conditional branching
- Iteration: Loop over items
- Tool: External tool invocation
```

### Design Decisions Log

| Decision | Options Considered | Choice | Rationale |
|----------|-------------------|--------|-----------|
| Extraction method | Vision LLM vs OCR+LLM | Vision LLM | Handles layout better |
| Output format | JSON vs CSV | JSON | Nested structure needed |
| Error handling | Fail fast vs best effort | Best effort | Partial results valuable |

---

## Phase 4: Build (Dify PoC)

### Goal
Create a working prototype that validates the concept.

### Setup Checklist

```
□ Access Dify sandbox (URL: _______________)
□ Team members invited with Editor role
□ Model providers configured (OpenAI/Azure/etc.)
□ Golden dataset files uploaded
□ Knowledge base created (if RAG needed)
```

### Build Session Structure

| Activity | Who | Duration |
|----------|-----|----------|
| Consultant builds initial workflow | Consultant | 1-2 hours |
| Demo to team, gather feedback | Joint | 30 min |
| Iterate based on feedback | Consultant | 1-2 hours |
| Team runs golden examples | Team | 30 min |
| Document observations | Joint | 30 min |

### Workflow Building Tips

1. **Start simple** — Get the happy path working first
2. **Use Debug mode** — Step through node by node
3. **Add Answer nodes** — Surface intermediate outputs for visibility
4. **Version control** — Export workflow JSON after each major change
5. **Name nodes clearly** — Future you will thank present you

### Capture Points

For each golden example run through the PoC:

| Example ID | Result | Quality | Issues Found | Notes |
|------------|--------|---------|--------------|-------|
| G-001 | ✅ Pass | High | None | As expected |
| G-002 | ⚠️ Partial | Medium | Missed 2nd page | Need iteration |
| G-003 | ❌ Fail | Low | Can't read handwriting | Known limitation |

---

## Phase 5: Evaluate

### Goal
Systematically assess PoC quality against success criteria.

### Evaluation Framework

#### A. Functional Evaluation

Run all golden examples and score:

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Accuracy (correct extractions / total) | ≥ 90% | __% | ✅/❌ |
| Completeness (fields extracted / expected) | ≥ 95% | __% | ✅/❌ |
| Error rate (failed runs / total) | ≤ 5% | __% | ✅/❌ |

#### B. LLM-as-Judge (Optional)

For subjective quality assessment, create an eval workflow:

```
Eval Prompt:
You are evaluating an AI extraction system.

Input: {{original_document}}
Expected Output: {{golden_output}}
Actual Output: {{poc_output}}

Rate the actual output on:
1. Correctness (0-10): Are the extracted values accurate?
2. Completeness (0-10): Were all expected fields extracted?
3. Format (0-10): Is the output properly structured?

Return JSON: {
  "correctness": X,
  "completeness": Y, 
  "format": Z,
  "overall_pass": true/false,
  "issues": ["list of problems found"]
}
```

#### C. Non-Functional Assessment

| Aspect | Observation |
|--------|-------------|
| **Latency** | Average response time: ___ seconds |
| **Cost** | Tokens per run: ___, Est. cost per run: $___ |
| **Reliability** | Failure rate in testing: ___% |
| **Explainability** | Can users understand why it produced this output? |

### Go / No-Go Decision

| Criteria | Weight | Score (1-5) | Weighted |
|----------|--------|-------------|----------|
| Meets accuracy target | 30% | | |
| Handles edge cases | 20% | | |
| Acceptable cost | 15% | | |
| Team can maintain | 15% | | |
| Clear path to production | 20% | | |
| **TOTAL** | 100% | | **/5** |

**Threshold:** Score ≥ 3.5 → Proceed to TSD  
**Below threshold:** Iterate, pivot, or archive

---

## Phase 6: Document (TSD)

### Goal
Produce a platform-agnostic Technical Solution Design for MVP.

### TSD Template

```markdown
# Technical Solution Design: [Use Case Name]

## Executive Summary
- Business problem solved
- Proposed solution (one paragraph)
- Key findings from PoC validation
- Recommendation: GO / NO-GO / CONDITIONAL

## Feasibility Assessment

### Validated ✅
- [Capability proven in PoC]
- [Performance within acceptable range]

### Limitations ⚠️
- [Known edge cases that fail]
- [Constraints discovered]

### Blockers ❌
- [Issues that must be resolved for MVP]

## Solution Architecture

### High-Level Flow
[Insert workflow diagram from Dify]

### Components
| Component | Purpose | Technology Options |
|-----------|---------|-------------------|
| Ingestion | Receive documents | API endpoint / Email parser |
| Extraction | Process with LLM | GPT-4o / Claude / Gemini |
| Validation | Business rules | Python / Dify Code node |
| Storage | Persist results | Database / S3 |

### Data Flow
[Input] → [Processing Steps] → [Output]

## Requirements

### Functional
- FR-001: System shall extract X fields from Y documents
- FR-002: System shall validate Z against business rules
- ...

### Non-Functional
- NFR-001: Response time < 30 seconds per document
- NFR-002: Availability 99.5% during business hours
- NFR-003: Cost < $0.10 per document processed

### Integration Points
| System | Direction | Data | Method |
|--------|-----------|------|--------|
| ERP | Inbound | Vendor list | API |
| Storage | Outbound | Extracted data | S3 |

## MVP Scope

### In Scope
- [Core functionality to build]

### Out of Scope (Future)
- [Deferred for later phases]

## Estimates

| Phase | Effort | Duration |
|-------|--------|----------|
| Development | X person-days | Y weeks |
| Testing | X person-days | Y weeks |
| Deployment | X person-days | Y weeks |

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| LLM accuracy degrades | Medium | High | Human review loop |
| API rate limits | Low | Medium | Queue + retry logic |

## Appendix

### A. PoC Workflow Export
[Attach Dify workflow JSON]

### B. Golden Dataset
[Link to test examples]

### C. Evaluation Results
[Summary of PoC testing]
```

---

## Collaboration Mechanics in Dify

### Workspace Setup

```
Dify Workspace: "AI Validation Lab"
│
├── Team A Use Case (App)
│   ├── Draft workflow
│   ├── Published (for testing)
│   └── Knowledge bases
│
├── Team B Use Case (App)
│   └── ...
│
└── Shared Resources
    ├── Common prompts
    └── Evaluation workflows
```

### Roles & Access

| Role | Dify Permission | Responsibilities |
|------|-----------------|------------------|
| Consultant | Admin | Build workflows, configure models |
| Team Lead | Editor | Run workflows, provide feedback |
| Stakeholder | Normal | View results, approve decisions |

### Collaboration Rituals

| Activity | Frequency | Participants | Duration |
|----------|-----------|--------------|----------|
| Discovery workshop | Once | Consultant + Team | 90 min |
| Build review | Daily during PoC | Consultant + Team Lead | 15 min |
| Demo & feedback | End of PoC | All stakeholders | 30 min |
| TSD review | Once | Consultant + Tech Lead | 60 min |

### Artifacts to Share

| Artifact | Format | Where |
|----------|--------|-------|
| Use Case Brief | Markdown/Notion | Team wiki |
| Golden Dataset | CSV/JSON files | Dify Knowledge / Shared drive |
| Workflow | Dify DSL (YAML) | Export from Dify |
| Evaluation Results | Spreadsheet | Dify Logs export + analysis |
| TSD | Markdown/Word | Deliverable to team |

---

## Quick Reference Card

### Consultant Checklist

```
□ INTAKE
  □ Use case brief completed
  □ Business owner identified
  □ Priority confirmed

□ DISCOVERY  
  □ Process walkthrough done
  □ Input/output schema defined
  □ Golden dataset collected (min 5 examples)
  □ Success criteria agreed

□ DESIGN
  □ Workflow sketched
  □ Node types identified
  □ Design decisions documented

□ BUILD
  □ Dify workspace ready
  □ Team access granted
  □ Initial workflow built
  □ Happy path working
  □ Edge cases tested

□ EVALUATE
  □ All golden examples tested
  □ Metrics captured
  □ Go/No-Go decision made

□ DOCUMENT
  □ TSD drafted
  □ Workflow exported
  □ Handoff complete
```

### Time Estimates

| Use Case Complexity | Discovery | Build | Evaluate | Document | Total |
|---------------------|-----------|-------|----------|----------|-------|
| Simple (3-5 nodes) | 2h | 4h | 2h | 2h | 1-2 days |
| Medium (5-10 nodes) | 4h | 8h | 4h | 4h | 3-4 days |
| Complex (10+ nodes, RAG) | 8h | 16h | 8h | 8h | 5-7 days |

---

## Anti-Patterns to Avoid

| ❌ Don't | ✅ Do Instead |
|----------|---------------|
| Skip discovery, jump to building | Invest in understanding the problem first |
| Build perfect solution in PoC | Build minimum to validate concept |
| Test only happy path | Test edge cases with golden dataset |
| Forget to capture learnings | Document as you go |
| Promise production-ready | Set clear PoC expectations |
| Work in isolation | Collaborate with team throughout |

---

*This framework is a living document. Adapt it to your context, team, and use cases.*

