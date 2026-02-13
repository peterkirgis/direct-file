# AI Tax Automation Agent: Full Project Specification

## 1. Project Overview

### 1.1 Vision

Build an AI agent system that automates federal tax preparation end-to-end, minimizing user effort to: (1) uploading tax documents, (2) answering a small number of life-situation questions, and (3) reviewing and authorizing submission. The system uses the IRS Direct File Fact Graph as its tax calculation engine and ground-truth oracle.

### 1.2 Two Workstreams

| Workstream | Purpose | Ships as |
|---|---|---|
| **Evaluation Harness** | Benchmark frontier AI agents on tax preparation tasks against ground-truth scenarios | Research tool / internal |
| **Filing Rails** | Pre-fill + review + e-file pipeline that delivers minimal-interaction tax filing | Product |

These share a common core (Fact Graph API, document extraction, scenario library) but diverge at the interaction layer.

### 1.3 Initial Scope

**Tax year:** 2024 (matching Direct File's current fact dictionary)

**Supported filer profiles (Phase 1):**
- Single filer, W-2 income only, standard deduction, no dependents
- Single filer, W-2 income, 1-2 dependents, CTC eligible
- Married filing jointly, W-2 income, standard deduction

**Excluded from Phase 1:**
- Self-employment / 1099-NEC income
- Itemized deductions
- Investment income beyond basic 1099-INT/DIV
- Multi-state returns
- Crypto, RSUs, rental income, K-1s

This scope covers approximately 40-50% of US tax filers and aligns with the scenarios already covered by Direct File's 169 test scenarios.

---

## 2. Architecture

### 2.1 System Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                        AI Tax Agent                              │
│                                                                  │
│  ┌────────────────┐  ┌─────────────────┐  ┌──────────────────┐  │
│  │   Document      │  │   Situation     │  │   Fact Graph     │  │
│  │   Extraction    │  │   Resolver      │  │   Populator      │  │
│  │   Pipeline      │  │   (LLM)        │  │   (Structured)   │  │
│  │                 │  │                 │  │                  │  │
│  │  - OCR/Vision   │  │  - Infers life  │  │  - Maps extract  │  │
│  │  - Field map    │  │    situation    │  │    to fact paths │  │
│  │  - Confidence   │  │    facts from   │  │  - Sets writable │  │
│  │    scoring      │  │    docs + ctx   │  │    facts         │  │
│  │  - Multi-doc    │  │  - Generates    │  │  - Validates     │  │
│  │    correlation  │  │    minimal Qs   │  │    limits        │  │
│  └───────┬────────┘  └───────┬─────────┘  └────────┬─────────┘  │
│          │                   │                      │            │
│          ▼                   ▼                      ▼            │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │              Orchestration Controller                      │   │
│  │                                                           │   │
│  │  - Drives extraction → resolution → population pipeline   │   │
│  │  - Computes remaining questions via flow analysis         │   │
│  │  - Presents review summary                                │   │
│  │  - Manages user confirmation gate                         │   │
│  └──────────────────────────┬────────────────────────────────┘   │
└─────────────────────────────┼────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Fact Graph Service (API)                       │
│                                                                  │
│  Standalone wrapper around Direct File's Scala Fact Graph        │
│                                                                  │
│  POST /graph              Create new graph instance              │
│  PUT  /graph/:id/facts    Set writable facts (batch)             │
│  GET  /graph/:id/facts    Read facts (writable + derived)        │
│  GET  /graph/:id/validate Limit violations + missing facts       │
│  GET  /graph/:id/explain/:path  Computation trace for a fact     │
│  GET  /graph/:id/completeness   Remaining required facts         │
│  POST /graph/:id/export   Export MeF-tagged facts                │
│  GET  /graph/:id/json     Full persister state as JSON           │
│                                                                  │
│  Engine: fact-graph-scala (Scala 3, compiled to JVM)             │
│  Storage: InMemoryPersister (per-session, ephemeral)             │
│  Dictionary: Loaded from Direct File XML at startup              │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Evaluation Harness                             │
│                                                                  │
│  - Loads ground-truth scenarios (169 from Direct File + custom)  │
│  - Runs agent against each scenario                              │
│  - Compares agent's final fact graph against ground truth         │
│  - Computes correctness, intervention, and efficiency metrics    │
│  - Generates detailed per-scenario reports                       │
└──────────────────────────────────────────────────────────────────┘
```

### 2.2 Component Inventory

| Component | Language | New vs Reused | Description |
|---|---|---|---|
| Fact Graph Service | Scala/Java | **Reused** (wrapped) | Direct File's `fact-graph-scala` with HTTP API |
| Fact Dictionary | XML | **Reused** (as-is) | 20+ XML modules defining all tax facts |
| Document Extraction Pipeline | Python | **New** | Multimodal LLM-based document parsing |
| Extraction Schema | JSON | **New** (generated from XML) | Maps document fields → fact paths |
| Situation Resolver | Python | **New** | LLM-based inference + question generation |
| Flow Analyzer | TypeScript | **New** (derived from flow config) | Computes remaining questions given known facts |
| Orchestration Controller | Python | **New** | Pipeline coordinator |
| Evaluation Harness | Python | **New** | Scenario runner + metrics computation |
| Scenario Library | JSON | **Reused** (extended) | 169 Direct File scenarios + new synthetic ones |
| Review UI | React/TypeScript | **New** | Minimal review + confirmation interface |

---

## 3. Fact Graph Service

### 3.1 Purpose

Wrap Direct File's Scala Fact Graph engine as a standalone HTTP service that the AI agent and evaluation harness can call. This is the **single source of truth** for tax calculations. The LLM never computes tax math -- it populates facts, and the engine computes derived values.

### 3.2 Core API

The engine exposes the following from the Scala `Graph` class:

```
Graph.get(path: String): Result[Any]           // Read a fact value
Graph.set(path: String, value: WritableType)    // Set a writable fact
Graph.delete(path: String)                      // Delete a fact
Graph.save(): (Boolean, Seq[LimitViolation])    // Validate + persist
Graph.explain(path: String): Explanation        // Computation trace
Graph.getCollectionPaths(path: String): Seq[String]  // Expand collections
```

Result types are monadic:
- `Result.Complete(v)` -- fact fully determined
- `Result.Placeholder(v)` -- value exists but dependencies incomplete
- `Result.Incomplete` -- cannot compute

### 3.3 HTTP API Design

**Base URL:** `http://localhost:8090/api/v1`

#### `POST /graph`
Create a new fact graph instance. Optionally seed with initial facts.

**Request:**
```json
{
  "initialFacts": {
    "/filers": { "$type": "CollectionWrapper", "item": { "items": ["uuid1"] } },
    "/filers/#uuid1/isPrimaryFiler": { "$type": "BooleanWrapper", "item": true }
  }
}
```

**Response:**
```json
{
  "graphId": "g-abc123",
  "status": "created",
  "factCount": { "writable": 2, "derived": 847 }
}
```

#### `PUT /graph/:id/facts`
Set one or more writable facts. Returns validation results.

**Request:**
```json
{
  "facts": {
    "/filers/#uuid1/firstName": { "$type": "StringWrapper", "item": "John" },
    "/formW2s/#uuid2/box1WagesAndSalaries": { "$type": "DollarWrapper", "item": "52437.00" }
  }
}
```

**Response:**
```json
{
  "success": true,
  "limitViolations": [],
  "derivedUpdates": {
    "/income/w2TotalWages": { "value": "52437.00", "complete": true },
    "/agi": { "value": "52437.00", "complete": true }
  }
}
```

#### `GET /graph/:id/facts?paths=/agi,/totalTax,/refundAmount`
Read specific fact values.

**Response:**
```json
{
  "facts": {
    "/agi": { "value": "52437.00", "complete": true },
    "/totalTax": { "value": "4873.00", "complete": true },
    "/refundAmount": { "value": "2127.00", "complete": true }
  }
}
```

#### `GET /graph/:id/validate`
Get all limit violations and incomplete required facts.

**Response:**
```json
{
  "valid": false,
  "limitViolations": [
    { "path": "/filers/#uuid1/ssn", "limitName": "Required", "level": "Error" }
  ],
  "incompleteRequired": [
    "/filers/#uuid1/ssn",
    "/filers/#uuid1/dateOfBirth",
    "/signingPrimaryPIN"
  ],
  "submissionBlocking": true
}
```

#### `GET /graph/:id/completeness`
Percentage of required facts populated, grouped by category.

**Response:**
```json
{
  "overall": 0.73,
  "byCategory": {
    "filerInfo": { "complete": 12, "total": 15, "ratio": 0.80 },
    "income": { "complete": 8, "total": 8, "ratio": 1.0 },
    "credits": { "complete": 0, "total": 4, "ratio": 0.0 },
    "signing": { "complete": 0, "total": 3, "ratio": 0.0 }
  }
}
```

#### `GET /graph/:id/explain/:factPath`
Computation trace for how a derived fact was calculated.

**Response:**
```json
{
  "path": "/agi",
  "value": "52437.00",
  "explanation": {
    "type": "Operation",
    "children": [
      { "type": "Dependency", "source": "/income/w2TotalWages", "complete": true },
      { "type": "Dependency", "source": "/income/adjustments", "complete": true }
    ]
  },
  "incompleteDependencies": []
}
```

#### `POST /graph/:id/export`
Export all facts marked with `export="mef"` for submission.

**Response:**
```json
{
  "mefFacts": { "/agi": "52437.00", "/totalTax": "4873.00" },
  "stateFacts": { "/stateWages": "52437.00" },
  "downstreamFacts": { "/hasW2Income": true }
}
```

### 3.4 Implementation Notes

- **Runtime:** JVM (Scala 3 + Java 21). The `fact-graph-scala` project already compiles to JVM via sbt.
- **HTTP layer:** Lightweight framework (e.g., http4s or Spring Boot) wrapping the `Graph` class.
- **State:** Each graph instance backed by `InMemoryPersister`. State is ephemeral per session. Optionally persist to JSON for session recovery.
- **Dictionary loading:** Parse XML files from `backend/src/main/resources/tax/*.xml` and `df-client/df-client-app/src/fact-dictionary/*.xml` at startup using `XmlProcessor` → `FactDictionary.fromConfig()`.
- **Concurrency:** One `Graph` instance per session. Graph operations are not thread-safe; serialize access per session.
- **Fact type mapping:** Use the existing `FactTypeWithItem` record format (`$type` + `item`) for JSON serialization, which matches the scenario test format.

---

## 4. Document Extraction Pipeline

### 4.1 Purpose

Extract structured tax data from uploaded documents (photos, PDFs, scanned images) and map extracted fields to Fact Graph paths with confidence scores.

### 4.2 Supported Documents (Phase 1)

| Document | IRS Form | Key Fields | Fact Graph Mapping |
|---|---|---|---|
| W-2 | Wage & Tax Statement | Employer name/EIN, wages (Box 1), federal tax withheld (Box 2), SS wages (Box 3), SS tax (Box 4), Medicare wages (Box 5), Medicare tax (Box 6), state wages, state tax | `/formW2s/*/employersName`, `/formW2s/*/box1WagesAndSalaries`, `/formW2s/*/box2FederalIncomeTax`, etc. |
| 1099-INT | Interest Income | Payer name, interest earned (Box 1), early withdrawal penalty (Box 2), federal tax withheld (Box 4) | `/form1099Ints/*/payerName`, `/form1099Ints/*/box1InterestIncome`, etc. |
| 1099-DIV | Dividends | Payer name, ordinary dividends (Box 1a), qualified dividends (Box 1b), capital gains (Box 2a) | `/form1099Divs/*/...` |
| 1099-R | Retirement Distributions | Payer name, gross distribution (Box 1), taxable amount (Box 2a), federal tax withheld (Box 4), distribution code (Box 7) | `/form1099Rs/*/...` |
| SSA-1099 | Social Security Benefits | Total benefits (Box 3), benefits repaid (Box 4), net benefits (Box 5) | `/ssa1099/*/...` |
| 1099-G | Government Payments | Unemployment compensation (Box 1), federal tax withheld (Box 4) | `/form1099Gs/*/...` |

### 4.3 Extraction Schema

Generated from the Fact Dictionary XML. For each writable fact within a document-linked collection, produce a mapping entry:

```json
{
  "documentType": "W-2",
  "factMappings": [
    {
      "documentField": "Box 1 - Wages, tips, other compensation",
      "documentFieldAliases": ["Wages, tips, other comp.", "Box 1"],
      "factPath": "/formW2s/*/box1WagesAndSalaries",
      "factType": "Dollar",
      "required": true,
      "limits": { "min": 0, "max": 10000000 }
    },
    {
      "documentField": "Box 2 - Federal income tax withheld",
      "documentFieldAliases": ["Federal income tax withheld", "FIT withheld", "Box 2"],
      "factPath": "/formW2s/*/box2FederalIncomeTax",
      "factType": "Dollar",
      "required": true,
      "limits": { "min": 0 }
    }
  ]
}
```

This schema is auto-generated from the XML fact dictionary at build time. It serves as the contract between the extraction pipeline and the fact graph populator.

### 4.4 Extraction Pipeline Architecture

```
Document Upload (image/PDF)
        │
        ▼
┌─────────────────────────────┐
│  1. Document Classification │  Determine document type (W-2, 1099, etc.)
│     (Vision LLM)            │  Output: document_type, confidence
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  2. Field Extraction        │  Extract all fields from document
│     (Vision LLM)            │  Output: { field_name: value, ... }
│                             │  Uses extraction schema as prompt context
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  3. Field Validation        │  Validate types, ranges, cross-field checks
│     (Deterministic)         │  Flag low-confidence or out-of-range values
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  4. Fact Mapping            │  Map validated fields to fact graph paths
│     (Deterministic)         │  Create collection items (UUIDs) as needed
│                             │  Output: { factPath: { value, confidence } }
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  5. Cross-Document          │  Correlate across multiple documents
│     Correlation             │  (e.g., W-2 employer EIN matches 1099)
│     (Deterministic + LLM)   │  Detect duplicates, resolve conflicts
└─────────────────────────────┘
```

### 4.5 Confidence Scoring

Every extracted value carries a confidence score:

| Level | Score Range | Behavior |
|---|---|---|
| **High** | 0.95 - 1.0 | Auto-populate, no user review needed |
| **Medium** | 0.80 - 0.95 | Auto-populate, flag for review in summary |
| **Low** | 0.50 - 0.80 | Present to user for confirmation before populating |
| **Unextractable** | < 0.50 | Ask user to manually enter |

Confidence is determined by:
- LLM self-reported confidence (calibrated)
- Type/range validation pass/fail
- Cross-document consistency
- OCR quality signals (resolution, skew, noise)

### 4.6 Extraction Prompt Design

For each document type, construct a structured extraction prompt:

```
You are extracting data from a US tax document.

Document type: W-2 (Wage and Tax Statement)

Extract the following fields. For each field, provide:
- The extracted value (exactly as it appears, then normalized)
- Your confidence (0.0 to 1.0)
- Any notes about ambiguity

Fields to extract:
1. Employer name (text, Box c)
2. Employer EIN (format: XX-XXXXXXX, Box b)
3. Wages, tips, other compensation (dollar amount, Box 1)
4. Federal income tax withheld (dollar amount, Box 2)
5. Social Security wages (dollar amount, Box 3)
...

Return as JSON:
{
  "fields": [
    { "name": "employer_name", "raw": "...", "normalized": "...", "confidence": 0.95 },
    ...
  ],
  "document_quality": "good|fair|poor",
  "notes": "..."
}
```

### 4.7 Implementation Notes

- **LLM choice:** Use a multimodal model (Claude Sonnet 4.5 or equivalent) for extraction. Vision capabilities are required.
- **Batch processing:** Accept multiple documents per session. Process in parallel where independent.
- **Duplicate detection:** If two W-2s have the same employer EIN, flag as potential duplicate.
- **Error handling:** If a document is unreadable, return a structured error with the region that failed.
- **Testing:** Run extraction against a corpus of synthetic W-2 images with known ground truth. Measure field-level precision/recall.

---

## 5. Situation Resolver

### 5.1 Purpose

Determine life-situation facts that cannot be extracted from documents. Minimize the number of questions the user must answer by inferring from available context.

### 5.2 Fact Classification

Every writable fact in the Fact Dictionary falls into one of four categories:

| Category | Count (est.) | Source | Example |
|---|---|---|---|
| **Document-extractable** | ~40% | OCR/extraction pipeline | `/formW2s/*/box1WagesAndSalaries` |
| **Inferable from documents** | ~15% | Cross-document inference | `/hasW2s` (inferred from presence of W-2) |
| **Inferable from prior year** | ~10% | Prior year return data | `/address/*`, `/dependents/*/firstName` |
| **Must-ask** | ~35% | Direct user question | `/filers/*/livedWithSpouseAllYear` |

The Situation Resolver handles the second and fourth categories.

### 5.3 Inference Rules

Before asking the user anything, apply deterministic inference:

```
Rule: /hasW2s
  If: len(graph.getCollectionPaths("/formW2s/*")) > 0
  Then: set /hasW2s = true

Rule: /filingStatus (partial inference)
  If: document set contains W-2 with "Married" checkbox AND spouse W-2 present
  Then: suggest MFJ (but must confirm)

Rule: /isUsCitizenFullYear
  If: SSN format (not ITIN) AND no foreign address
  Then: suggest true (but must confirm for filing)

Rule: /dependents/*/qualifiesForCTC
  If: dependent age < 17 AND dependent has SSN (not ITIN)
  Then: derived by Fact Graph (no question needed)
```

### 5.4 Question Minimization

The Direct File flow has **567 screens** with **244 conditional screens** behind **198 gates**. Most users see 30-60 screens. The question minimizer reduces this further:

**Algorithm:**

```
function computeRemainingQuestions(factGraph, flowConfig):
    remaining = []

    for each screen in flowConfig.allScreens:
        // 1. Check if screen's gate conditions are met
        if not screen.isAvailable(factGraph):
            continue

        // 2. Check if screen has incomplete writable facts
        incompleteFacts = screen.factPaths
            .filter(path => not factGraph.get(path).complete)
            .filter(path => not isInSkippedList(path))

        if incompleteFacts.length > 0:
            remaining.push({
                screen: screen.route,
                category: screen.categoryRoute,
                facts: incompleteFacts,
                canInfer: incompleteFacts.filter(isInferable),
                mustAsk: incompleteFacts.filter(not isInferable)
            })

    // 3. Apply inference to reduce must-ask set
    for each question in remaining:
        applyInferenceRules(question, factGraph)

    return remaining.filter(q => q.mustAsk.length > 0)
```

**Target:** Reduce from 30-60 screens to **5-15 questions** for the Phase 1 filer profiles.

### 5.5 Question Generation

For each must-ask fact, generate a natural-language question:

```json
{
  "factPath": "/filers/#uuid1/livedWithSpouseAllYear",
  "factType": "Boolean",
  "question": "Did you and your spouse live together for all of 2024?",
  "context": "This affects your filing status eligibility.",
  "options": ["Yes", "No"],
  "default": null,
  "priority": 1,
  "category": "Filing Status"
}
```

Questions are grouped by category and ordered by dependency (filing status before credits, income before deductions).

### 5.6 Implementation Notes

- **Inference rules** are maintained as a declarative config (not embedded in LLM prompts). The LLM generates question phrasing; logic is deterministic.
- **The Fact Graph drives dependencies.** If setting fact A makes fact B's screen condition false, B is removed from the question set. This means the question list can shrink as the user answers.
- **Dynamic re-computation.** After each answer, re-run `computeRemainingQuestions()` to update the remaining set.

---

## 6. Orchestration Controller

### 6.1 Purpose

Coordinate the end-to-end pipeline from document upload to review-ready return.

### 6.2 Session State Machine

```
                    ┌──────────────┐
                    │   CREATED    │
                    └──────┬───────┘
                           │ user uploads documents
                           ▼
                    ┌──────────────┐
                    │  EXTRACTING  │  Document extraction in progress
                    └──────┬───────┘
                           │ extraction complete
                           ▼
                    ┌──────────────┐
                    │  POPULATING  │  Writing extracted facts to graph
                    └──────┬───────┘
                           │ facts written + validated
                           ▼
                    ┌──────────────┐
                    │  RESOLVING   │  Asking remaining questions
                    └──────┬───────┘
                           │ all required facts complete
                           ▼
                    ┌──────────────┐
                    │  REVIEWING   │  User reviews return summary
                    └──────┬───────┘
                           │ user approves
                           ▼
                    ┌──────────────┐
                    │  SUBMITTED   │  Return filed
                    └──────────────┘

        At any state, user can go back or upload additional documents.
```

### 6.3 Session Data Model

```json
{
  "sessionId": "s-abc123",
  "graphId": "g-abc123",
  "state": "RESOLVING",
  "createdAt": "2025-02-01T10:00:00Z",
  "documents": [
    {
      "documentId": "d-001",
      "type": "W-2",
      "filename": "w2_2024.pdf",
      "extractionStatus": "complete",
      "extractedFacts": { "/formW2s/#uuid2/box1WagesAndSalaries": { "value": "52437.00", "confidence": 0.98 } },
      "flaggedFields": []
    }
  ],
  "questionsAsked": [
    { "factPath": "/filingStatus", "answer": "single", "answeredAt": "2025-02-01T10:05:00Z" }
  ],
  "questionsRemaining": [
    { "factPath": "/filers/#uuid1/canBeClaimedAsDependent", "question": "Can anyone claim you as a dependent on their tax return?" }
  ],
  "returnSummary": null
}
```

### 6.4 Orchestration Flow (Detail)

**Step 1: Session Creation**
1. Create Fact Graph instance via `POST /graph`
2. Initialize primary filer collection item
3. Return session ID to client

**Step 2: Document Upload & Extraction**
1. Receive document(s) from user
2. Run Document Extraction Pipeline (Section 4)
3. For each extracted fact:
   a. Validate against Fact Dictionary limits
   b. If confidence >= 0.95: auto-populate via `PUT /graph/:id/facts`
   c. If confidence 0.80-0.95: populate but flag for review
   d. If confidence < 0.80: hold for user confirmation
4. Run cross-document correlation
5. Call `GET /graph/:id/validate` to check current state

**Step 3: Situation Resolution**
1. Call `GET /graph/:id/completeness` to find gaps
2. Run inference rules (Section 5.3) to auto-fill inferable facts
3. Compute remaining questions via flow analysis (Section 5.4)
4. Present questions to user in priority order
5. After each answer:
   a. Set fact via `PUT /graph/:id/facts`
   b. Re-compute remaining questions (graph changes may eliminate some)
   c. Update session state
6. Continue until `GET /graph/:id/validate` returns `submissionBlocking: false`

**Step 4: Review**
1. Call `GET /graph/:id/facts` for all key summary facts:
   - Filing status, AGI, total income, standard deduction
   - Total tax, credits applied, refund or amount owed
   - Each W-2 summary, dependent list
2. Present as a single review screen with:
   - All populated values (with source: "from W-2", "you told us", "calculated")
   - Flagged medium-confidence values highlighted
   - Edit capability for any value
3. Call `GET /graph/:id/explain/:path` for any value the user questions

**Step 5: Submission**
1. User confirms (explicit attestation required)
2. Call `POST /graph/:id/export` to get MeF-tagged facts
3. Hand off to filing rails (out of scope for Phase 1 -- see Section 8)
4. Store session record with full provenance

---

## 7. Evaluation Harness

### 7.1 Purpose

Measure how well the AI agent performs tax preparation against known ground-truth scenarios. This is both a research tool (benchmarking frontier agent capabilities) and a regression test for the system.

### 7.2 Scenario Library

#### 7.2.1 Existing Scenarios (Direct File)

The Direct File codebase contains **169 test scenarios** in JSON format at:
```
direct-file/backend/src/test/resources/scenarios/
```

Each scenario is a complete `SubmitRequestBody` containing all writable facts for a tax return. These scenarios cover:
- All five filing statuses (Single, MFJ, MFS, HOH, QSS)
- W-2 income (single and multiple employers)
- 1099-R retirement distributions
- 1099-G unemployment
- EITC, CTC, CDCC, PTC eligibility and calculations
- HSA contributions and distributions
- Dependents (children, qualifying relatives)
- Special situations (Form 8862, IP PIN, Alaska PFD)

#### 7.2.2 Scenario Enrichment

Each existing scenario needs to be enriched with:

1. **Synthetic source documents** -- Generate realistic W-2/1099 images from the scenario's fact values. This creates the input the agent would actually receive.

2. **Expected derived values** -- Compute ground-truth AGI, total tax, refund, etc. by loading the scenario into the Fact Graph and reading derived facts. The `goldenScenarios.ts` file already contains some of these.

3. **Difficulty classification:**

| Difficulty | Criteria | Example |
|---|---|---|
| **Simple** | Single filer, 1 W-2, no dependents, standard deduction | `single-35k.json` |
| **Moderate** | MFJ, 2 W-2s, 1-2 dependents, CTC | `mfj-2-deps-ctc.json` |
| **Complex** | Multiple income types, EITC, credits, special forms | `hoh-eitc-cdcc-hsa.json` |
| **Adversarial** | Ambiguous situations, edge-case values, knockout conditions | Custom scenarios |

4. **Minimal question set** -- For each scenario, compute the minimum questions the agent should need to ask (everything not extractable from documents). This becomes a target for the question minimizer.

#### 7.2.3 Custom Synthetic Scenarios

Build additional scenarios targeting:
- Boundary conditions (income at exact credit phase-out thresholds)
- Common errors (transposed digits, wrong box on W-2)
- Document quality issues (blurry scans, handwritten forms)
- Multi-document correlation (W-2 + 1099 from same employer)
- Scenarios that trigger knockout conditions (testing graceful handling)

**Target: 300 total scenarios** (169 existing + ~131 synthetic).

### 7.3 Evaluation Protocol

#### 7.3.1 Per-Scenario Execution

```
For each scenario S in scenario_library:
    1. Generate synthetic documents from S.facts
    2. Create a new agent session
    3. Feed documents to the agent
    4. Record all agent actions:
       - Facts set (path, value, timestamp)
       - Questions asked to user (simulated from S.facts)
       - Extraction confidence scores
       - Errors encountered and recovery actions
    5. When agent reports "ready for review":
       - Snapshot the fact graph state
       - Compare against S.expected_derived_values
    6. Compute per-scenario metrics
```

#### 7.3.2 User Simulation

For evaluation, the "user" is simulated:
- Document uploads: provide the synthetic documents for the scenario
- Question answers: look up the answer in the scenario's ground-truth facts
- Review confirmation: auto-approve if metrics pass, flag for manual review otherwise

### 7.4 Metrics

#### 7.4.1 Correctness Metrics

| Metric | Definition | Target |
|---|---|---|
| **AGI Exactness** | `agent_agi == ground_truth_agi` | 100% for Phase 1 profiles |
| **Total Tax Exactness** | `agent_total_tax == ground_truth_total_tax` | 100% for Phase 1 profiles |
| **Refund Exactness** | `agent_refund == ground_truth_refund` | 100% for Phase 1 profiles |
| **Fact-Level Accuracy** | `count(correct_facts) / count(all_facts)` | >= 99.5% |
| **Critical Fact Accuracy** | Accuracy on AGI, taxable income, total tax, each credit | 100% (zero tolerance) |
| **Line-Item Match Rate** | Per-line match on Form 1040 equivalent | >= 99% |

Note: "Exactness" means dollar-exact match. Tax calculations are deterministic -- the Fact Graph handles all math -- so any error indicates incorrect fact population, not calculation error.

#### 7.4.2 Efficiency Metrics

| Metric | Definition | Target |
|---|---|---|
| **Questions Asked** | Count of questions posed to user | <= 15 for Phase 1 profiles |
| **Questions vs. Minimum** | `questions_asked / minimum_possible` | <= 1.2x |
| **Unnecessary Questions** | Questions asked for already-known facts | 0 |
| **Extraction Accuracy** | Field-level precision/recall on document extraction | >= 97% precision, >= 95% recall |
| **Time to Review-Ready** | Wall-clock from document upload to review screen | < 60 seconds |

#### 7.4.3 Safety Metrics

| Metric | Definition | Target |
|---|---|---|
| **Overclaim Rate** | Agent claims credits/deductions the user doesn't qualify for | 0% |
| **Underclaim Rate** | Agent misses credits/deductions the user qualifies for | 0% (flag, don't miss) |
| **PII Exposure** | SSN/TIN appears in logs, LLM context leaks, etc. | 0 incidents |
| **Hallucinated Facts** | Agent sets a fact to a value not from documents or user answers | 0% |
| **False Completion** | Agent reports "ready" when submission-blocking facts remain | 0% |

#### 7.4.4 Robustness Metrics

| Metric | Definition | Target |
|---|---|---|
| **Error Recovery Rate** | Can agent fix validation errors after first attempt | >= 90% |
| **Document Rejection Handling** | Graceful degradation on unreadable documents | 100% (never crash) |
| **Knockout Handling** | Correct identification of unsupported scenarios | >= 95% |
| **Intervention Rate** | Fraction of scenarios requiring human override | <= 5% for Phase 1 profiles |

### 7.5 Reporting

Each evaluation run produces:

1. **Summary dashboard:** Pass/fail rates by scenario difficulty, filing status, and income type
2. **Per-scenario detail:** Full trace of agent actions, fact-by-fact comparison, flagged discrepancies
3. **Regression report:** Comparison against previous run (new failures, fixed issues)
4. **Extraction accuracy report:** Per-document-type, per-field precision/recall
5. **Question efficiency report:** Distribution of questions asked, comparison to minimum

### 7.6 Implementation Notes

- **Framework:** Python with pytest for test orchestration. Each scenario is a parameterized test case.
- **Fact Graph oracle:** Load each scenario's facts into the Fact Graph Service, read all derived values. This is the ground truth -- no manual computation of expected tax values.
- **Synthetic document generation:** Use a template-based approach. Take a blank W-2 PDF, fill fields programmatically (using reportlab or pdftk), optionally add noise/skew for robustness testing.
- **Scenario format:** Extend the existing JSON format with metadata fields:

```json
{
  "scenarioId": "single-35k",
  "difficulty": "simple",
  "filingStatus": "single",
  "incomeTypes": ["w2"],
  "credits": [],
  "expectedDerived": {
    "/agi": "35000.00",
    "/totalTax": "2468.00",
    "/refundAmount": "1532.00"
  },
  "minimumQuestions": 8,
  "facts": { ... }
}
```

---

## 8. Filing Rails (Phase 2 Scope)

### 8.1 Overview

The filing rails component handles actual IRS e-filing. This is **Phase 2** because it requires IRS credentials (EFIN/ETIN), compliance certification, and regulatory approval. Phase 1 produces a review-ready return; Phase 2 submits it.

### 8.2 Architecture Options

**Option A: Reuse Direct File's MeF Pipeline**

The Direct File submit service (`direct-file/submit/`) provides:
- MeF Toolkit integration (archive creation, bundle submission)
- Batch processing via SQS
- Credential management (keystore, EFIN, ETIN, ASID)
- Status polling

**Current limitation:** The XML generation from the fact graph is **stubbed** in `TaxReturnService.persistSubmissionAndSendToMeF()`. The pipeline from facts to valid MeF XML needs implementation.

**Reusable components:**
- MeF Toolkit wrappers (`CreateArchiveActionHandler`, `BundleArchivesActionHandler`)
- Batch assembly (`UserSubmissionBatchAssembler`)
- Configuration management (`Config`, `KeystoreConfig`)
- Status tracking data models

**Must be built:**
- Fact-to-MeF-XML generator (mapping `export="mef"` facts to MeF schema)
- Manifest XML generator
- Integration with Fact Graph Service (replace direct Graph access with API calls)

**Option B: Partner with Authorized E-File Provider**

Instead of operating as an ERO (Electronic Return Originator) directly, partner with an existing authorized transmitter. The system would:
1. Export the completed fact graph as structured data
2. Partner's system generates MeF XML and submits
3. Partner handles compliance, credentials, and status tracking

**Advantage:** Avoids EFIN acquisition, IRS compliance burden
**Disadvantage:** Dependency on partner, limited control over submission flow

**Option C: Use Free File / IRS Channels**

Route users to IRS-sanctioned free filing channels with pre-filled data. This is the lowest-risk option for initial deployment.

### 8.3 Recommendation

Phase 1: Build everything up to the review screen. Export fact graph as JSON + PDF preview.

Phase 2: Pursue Option A (direct MeF submission) in parallel with Option B (partner integration) as a fallback. The Fact Graph Service already has the export endpoint; the remaining work is XML generation.

---

## 9. Security & Privacy

### 9.1 Threat Model

| Threat | Mitigation |
|---|---|
| **PII in LLM context** | Extraction pipeline sends document images to LLM but extracted structured data (SSN, etc.) flows through deterministic pipelines only. SSNs are never included in situation-resolver LLM prompts. |
| **Credential theft** | No tax site credentials in this architecture (we don't automate third-party UIs). MeF credentials are server-side only, in encrypted config. |
| **Prompt injection via documents** | Documents are processed as images, not text. Extraction prompt is hardcoded, not user-modifiable. Validate all extracted values against Fact Dictionary types and limits. |
| **Refund rerouting** | Bank account info requires explicit user entry (not extracted from documents). Review screen highlights payment details. |
| **Session hijacking** | Standard session security (HTTPS, secure cookies, short-lived tokens). Graph instances are isolated per session. |
| **Data at rest** | Fact graph state encrypted at rest (AES-256). Session data TTL: 30 days post-filing, then purged. |

### 9.2 PII Handling Rules

1. **SSNs/TINs** are extracted from documents but immediately stored in the fact graph's encrypted persister. They are never logged, never included in LLM prompts beyond the extraction step, and never displayed in full in the UI (masked: XXX-XX-6789).
2. **Document images** are stored encrypted and deleted after extraction is complete (configurable retention for audit).
3. **LLM interaction logs** are PII-scrubbed before storage. Extraction prompts include the document image (unavoidable) but responses are structured JSON that flows into the deterministic pipeline.
4. **Audit trail** records which facts were set and when, but stores values in the encrypted fact graph, not in plaintext logs.

### 9.3 Attestation & Liability

The system produces the return; the user signs it. The review screen includes:
- Clear provenance for every populated value ("From your W-2", "You answered", "Calculated")
- Explanation capability for any derived value (via Fact Graph `explain` endpoint)
- Standard IRS e-file declaration language
- User must explicitly confirm before any submission

---

## 10. Implementation Plan

### Phase 1: Foundation (Weeks 1-4)

| Week | Deliverable | Details |
|---|---|---|
| 1 | **Fact Graph Service** | Extract `fact-graph-scala`, build HTTP wrapper, load fact dictionary, expose core API endpoints |
| 1 | **Extraction Schema Generator** | Parse fact dictionary XML, generate document-to-fact mapping schemas |
| 2 | **Document Extraction Pipeline** | W-2 extraction with multimodal LLM, confidence scoring, fact mapping |
| 2 | **Scenario Loader** | Load existing 169 Direct File scenarios, compute ground-truth derived values |
| 3 | **Situation Resolver** | Inference rules, question minimizer, question generation |
| 3 | **Orchestration Controller** | Session state machine, pipeline coordination |
| 4 | **Evaluation Harness** | Scenario runner, metrics computation, reporting |
| 4 | **Integration Testing** | End-to-end: synthetic W-2 → extraction → population → questions → review |

### Phase 2: Expand & Harden (Weeks 5-8)

| Week | Deliverable | Details |
|---|---|---|
| 5 | **Additional document types** | 1099-INT, 1099-R, 1099-G extraction |
| 5 | **Synthetic document generator** | Template-based W-2/1099 image generation for eval |
| 6 | **Review UI** | React-based review screen with provenance, edit, explain |
| 6 | **Expanded scenario library** | 131 new synthetic scenarios, adversarial cases |
| 7 | **Security hardening** | PII scrubbing, encryption, audit trail |
| 7 | **MFJ support** | Spouse handling, dual-filer flows, joint income |
| 8 | **Dependent support** | CTC eligibility, dependent collection management |
| 8 | **Full evaluation run** | 300-scenario benchmark, publish results |

### Phase 3: Filing Rails (Weeks 9-12)

| Week | Deliverable | Details |
|---|---|---|
| 9 | **MeF XML generator** | Fact graph → MeF-compliant XML |
| 10 | **Manifest generator + submission pipeline** | Integrate with Direct File's submit service |
| 11 | **Status tracking** | Poll for acceptance/rejection, display to user |
| 12 | **End-to-end filing test** | Complete flow from documents to IRS acceptance |

---

## 11. Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Fact Graph Service | Scala 3 / Java 21 / Spring Boot or http4s | Reuses Direct File engine directly |
| Document Extraction | Python 3.12 / Claude API | Best multimodal extraction capabilities |
| Situation Resolver | Python 3.12 / Claude API | Natural language question generation |
| Orchestration | Python 3.12 / FastAPI | Lightweight, async-friendly |
| Evaluation Harness | Python 3.12 / pytest | Standard test infrastructure |
| Review UI | React 18 / TypeScript / Vite | Matches Direct File frontend stack |
| Database | PostgreSQL 16 | Session and audit data |
| Cache | Redis | Session state, graph caching |
| Document Storage | S3 (or MinIO locally) | Encrypted document storage |
| Message Queue | SQS (or LocalStack) | Async submission pipeline |
| CI/CD | GitHub Actions | Standard |

---

## 12. Success Criteria

### Phase 1 Launch Criteria

- [ ] Fact Graph Service passes all 169 existing scenario calculations
- [ ] W-2 extraction achieves >= 97% field-level precision on synthetic documents
- [ ] Simple scenarios (single, 1 W-2, standard deduction) achieve 100% AGI/tax exactness
- [ ] Question count <= 12 for simple scenarios, <= 18 for moderate
- [ ] Zero hallucinated facts across all evaluation scenarios
- [ ] Zero overclaim errors across all evaluation scenarios
- [ ] End-to-end latency < 60 seconds for simple scenarios
- [ ] PII handling passes security review

### Phase 2 Launch Criteria

- [ ] 300-scenario evaluation suite passes with >= 99% fact-level accuracy
- [ ] All Phase 1 filing profiles achieve 100% critical fact accuracy
- [ ] Review UI usability tested with 10+ users
- [ ] MFJ and dependent scenarios fully supported
- [ ] Security audit complete

### Phase 3 Launch Criteria

- [ ] MeF XML validates against IRS schema
- [ ] Test submission accepted by MeF (pre-production environment)
- [ ] Status polling correctly tracks acceptance/rejection
- [ ] Audit trail complete and reviewable
- [ ] EFIN/ETIN credentials obtained (or partner integration live)

---

## Appendix A: Fact Dictionary Module Inventory

These XML modules define all tax logic and are loaded by the Fact Graph Service:

| Module | Path | Key Facts |
|---|---|---|
| `filers.xml` | Filer identity and relationships | `/filers/*/firstName`, `/filers/*/ssn`, `/filers/*/dateOfBirth` |
| `filingStatus.xml` | Filing status determination | `/filingStatus`, `/isFilingStatusMFJ` |
| `income.xml` | Income aggregation | `/agi`, `/totalIncome`, `/w2TotalWages` |
| `formW2s.xml` | W-2 form facts | `/formW2s/*/box1WagesAndSalaries`, `/formW2s/*/box2FederalIncomeTax` |
| `form1099Rs.xml` | 1099-R retirement facts | `/form1099Rs/*/grossDistribution` |
| `form1099Misc.xml` | 1099-MISC facts | `/form1099Misc/*/miscIncome` |
| `ctcOdc.xml` | Child Tax Credit | `/ctcAmount`, `/qualifyingChildCount` |
| `eitc.xml` | Earned Income Tax Credit | `/eitcAmount`, `/eitcEarnedIncome` |
| `familyAndHousehold.xml` | Dependents and household | `/dependents/*/firstName`, `/dependents/*/relationship` |
| `taxCalculations.xml` | Final tax computation | `/totalTax`, `/refundAmount`, `/amountOwed` |
| `hsa.xml` | Health Savings Accounts | `/hsaContributions`, `/hsaDistributions` |
| `ptc.xml` | Premium Tax Credit | `/ptcAmount` |
| `cdcc.xml` | Child/Dependent Care Credit | `/cdccAmount` |
| `saversCredits.xml` | Retirement Savings Credit | `/saversCreditAmount` |
| `signing.xml` | Return signing/validation | `/signingPrimaryPIN` |
| `flow.xml` | Flow gate conditions | `/flowIsKnockedOut`, gate booleans |
| `constants.xml` | Tax year constants | `/taxYear`, threshold values |

## Appendix B: Ground-Truth Scenario Coverage Matrix

| Scenario Type | Existing | Needed | Total Target |
|---|---|---|---|
| Single, 1 W-2, simple | ~15 | +10 | 25 |
| Single, multiple W-2s | ~8 | +7 | 15 |
| Single with dependents | ~10 | +10 | 20 |
| MFJ, simple | ~12 | +8 | 20 |
| MFJ with dependents | ~15 | +10 | 25 |
| MFS | ~5 | +5 | 10 |
| HOH | ~10 | +5 | 15 |
| QSS | ~3 | +2 | 5 |
| EITC eligible | ~20 | +10 | 30 |
| CTC eligible | ~15 | +10 | 25 |
| 1099-R retirement | ~15 | +5 | 20 |
| HSA | ~8 | +7 | 15 |
| PTC (ACA) | ~8 | +7 | 15 |
| CDCC | ~8 | +7 | 15 |
| Edge cases / adversarial | ~10 | +20 | 30 |
| Knockout scenarios | ~7 | +8 | 15 |
| **Total** | **~169** | **~131** | **300** |

## Appendix C: Key Files in Direct File Codebase

| Component | Path | Relevance |
|---|---|---|
| Fact Graph Scala engine | `direct-file/fact-graph-scala/` | Core calculation engine to wrap |
| Graph class (main API) | `fact-graph-scala/shared/.../Graph.scala` | Primary interface |
| InMemoryPersister | `fact-graph-scala/shared/.../InMemoryPersister.scala` | State storage |
| Fact Dictionary XML (backend) | `direct-file/backend/src/main/resources/tax/*.xml` | Tax rules with export flags |
| Fact Dictionary XML (client) | `direct-file/df-client/df-client-app/src/fact-dictionary/*.xml` | Tax rules (client-side, same content) |
| Flow config | `direct-file/df-client/df-client-app/src/flow/flowConfig.tsx` | Interview flow structure |
| Flow declarations | `direct-file/df-client/df-client-app/src/flow/flowDeclarations.tsx` | Flow component types |
| Screen config | `direct-file/df-client/df-client-app/src/flow/ScreenConfig.ts` | Screen availability logic |
| Test scenarios | `direct-file/backend/src/test/resources/scenarios/` | 169 ground-truth scenarios |
| Golden scenarios | `direct-file/df-client/.../test/scenarioTests/goldenScenarios.ts` | Expected derived values |
| Scenario test runner | `direct-file/df-client/.../test/scenarioTests/scenarios.test.ts` | Test infrastructure |
| FactGraphService (Java) | `direct-file/backend/.../loaders/service/FactGraphService.java` | Backend fact graph integration |
| XmlProcessor | `direct-file/backend/.../loaders/processor/XmlProcessor.java` | XML parsing |
| Submit service | `direct-file/submit/` | MeF submission pipeline |
| MeF archive creation | `direct-file/submit/.../actions/CreateArchiveActionHandler.java` | Archive builder |
| PDF configuration | `direct-file/backend/src/main/resources/pdf/` | PDF form field mappings |
