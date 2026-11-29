# Open AGI Stack - Semantics

### The Semantic Intelligence Layer for Enterprise AI
*From AI that Sounds Right to AI that Truly Understands*

[![Live Site](https://img.shields.io/badge/Live-Semantics-ea580c?style=flat&logo=google-chrome)](https://semantics.openagistack.com/)
[![GitHub Pages](https://img.shields.io/badge/Site-GitHub%20Pages-1e293b?style=flat&logo=github)](https://openagistack-org.github.io/)

---

## 🔍 Overview

Enterprise AI stalls on **meaning**, not model capability. **Open AGI Stack Semantics** translates human-curated policies, business glossaries, and domain schemas into executable semantic intelligence that autonomous AI agents can **verify, cite, and run**.

By decoupling slow, human-governed business meaning from high-speed, validated operational facts, Semantics provides deterministic SHACL validation, tamper-proof PROV-O audit trails, and closed-loop feedback for enterprise AI agents.

### The Four-Plane Operating Architecture & Continuous Feedback Loop

```text
┌────────────────────────────────────────────────────────────────────────┐
│  [4] AGENT PLANE       Grounding & Execution                           │
│  resolve concepts · broker context · check plans · MCP / SPARQL        │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  [3] POLICY PLANE      Security & Audit                                │
│  RBAC / ABAC · semantic labels · real-time action log · PROV-O audit   │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  [2] FACTS PLANE       Fast, Validated                                 │
│  map & ingest · ABox store · SHACL validation gates · audit stamps     │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  [1] MEANING PLANE     Slow, Governed                                  │
│  author · validate (TBox) · evaluate · version · pin                   │
└────────────────────────────────────────────────────────────────────────┘
        ▲                                                          │
        └──────────── Continuous Feedback Backlog ◄────────────────┘
        (failures & unmapped queries return as draft change sets)
```

| # | Plane | Character | Core Responsibility |
|:-:|:------|:----------|:--------------------|
| **1** | **Meaning Plane** | *Slow, Governed* | **The authoritative repository of business meaning.** Curated by domain archivists and stewards, where concepts are authored, schema-validated (TBox), evaluated, and pinned before release. |
| **2** | **Facts Plane** | *Fast, Validated* | **High-throughput operational data ingestion.** Maps raw enterprise data into instances (ABox), materializes them, and gate-checks data against deterministic SHACL schemas before applying cryptographic audit stamps. |
| **3** | **Policy Plane** | *Security & Audit* | **Fine-grained security, regulatory boundaries, and immutable execution logging.** Enforces RBAC/ABAC perimeters, manages semantic labels, and generates tamper-proof PROV-O receipts for every read, write, and inference. |
| **4** | **Agent Plane** | *Grounding & Execution* | **Runtime interface where agents converse and act.** Resolves ambiguous input (lexical + vector), brokers context within token budgets, validates plan evidence, and exposes SPARQL and Model Context Protocol (MCP) endpoints. |
| **🔄** | **Continuous Feedback Loop** | *Closed-Loop Learning* | **Turns execution hurdles into versioned vocabulary.** Unmapped user queries and agent execution failures route back to curators as draft change proposals—never leaving machines to guess semantic truth. |

---

### Detailed Service Blocks per Plane

#### 1. 🏛️ Meaning Plane — *Slow, Governed*
- **Official Archivist & Stewardship**: Domain archivists and stewards who curate and approve business meaning.
- **Authoring & Change Service**: Environment where concepts are authored and changes (including draft change sets) are proposed.
- **Registry & Release Service**: Versions concepts and publishes pinned, immutable releases.
- **Reasoning (TBox) & Validation**: Formally validates schema-level (TBox) definitions of domain meaning.
- **Evaluation & Consistency Service**: Evaluates new and changed concepts for semantic consistency before pinning.

#### 2. ⚡ Facts Plane — *Fast, Validated*
- **Mapping & Ingestion Service**: Maps raw enterprise data streams and records into formal instance data (ABox).
- **ABox Instance Store (Asserted & Inferred)**: High-performance persistence for both asserted and inferred operational instances.
- **Quarantine & Provenance Isolation**: Isolates data failing validation along with its origin provenance from trusted facts.
- **Materializer Engine**: Materializes and prepares instance graphs for immediate validation and querying.
- **SHACL Validator & Audit Stamping**: Gate-checks data against strict SHACL shapes, applying verifiable audit stamps.

#### 3. 🛡️ Policy Plane — *Security & Audit*
- **Policy & Access Service (RBAC / ABAC)**: Fine-grained access control restricting agents to authorized data slices.
- **Semantic Labels & Security Bundles**: Metadata labels attached to meaning and data, bundled for policy enforcement.
- **Action Layer & Real-time Action Log**: Regulated execution boundary recording every agent action as it occurs.
- **Audit & PROV-O Receipt Service**: Produces tamper-proof W3C PROV-O audit receipts for reads, writes, and inferences.

#### 4. 🤖 Agent Plane — *Grounding & Execution*
- **Resolution Service (Lexical + Vector)**: Resolves user/agent natural language inputs into canonical governed URIs.
- **Context Broker & Token Budgeter**: Assembles optimal context payloads strictly tailored to LLM token budgets.
- **Grounding (Evidence & Plan Checks)**: Verifies that answers are backed by citations and plans hold up before execution.
- **API Gateway, SPARQL & MCP Endpoints**: Standardized integration points for agents, tools, and enterprise applications.
- **Continuous Feedback Backlog**: Captures resolution misses and returns them as draft change proposals.

---

## ⚖️ Stochastic LLMs vs. Open AGI Stack Semantics

| Traditional Ad-Hoc LLM / RAG | Open AGI Stack Semantics |
|:-----------------------------|:-------------------------|
| Guesses statistical text patterns from uncurated prompts | Grounded in authoritative, human-governed business meaning (TBox) |
| Ingests raw data without structural schema validation | Deterministic SHACL validation gates block invalid or dirty data |
| Opaque black-box responses with unverified sources | Immutable PROV-O provenance receipts on every read, write, and inference |
| Silent semantic drift as business jargon evolves | Closed-loop feedback transforms unmapped queries into curated change sets |
| Unbounded prompt stuffing leading to hallucination & context loss | Strict token-budgeted context broker with verified plan checks |
| Fragile prompt-based safety instructions | Policy Plane enforcing deterministic RBAC/ABAC boundaries |

---

## 🏛️ Semantics Design Principles

- **🎯 Slow, Governed Meaning**: Humans define and approve vocabulary once; machines never guess semantic truth.
- **⚡ Fast, Validated Facts**: Real-time data ingestion enforced by deterministic SHACL constraints and validation gates.
- **🛡️ Security & Audit**: Every read, write, and inference is bounded by policy and leaves an immutable PROV-O receipt.
- **🔄 Continuous Feedback**: Execution failures and unmapped queries feed back to curators as draft change proposals.
- **📌 Traceable & Versioned**: Every concept, rule, and fact pin is versioned. Models can change, but meaning never drifts.

---

## 🌐 Live Web Experience

This repository hosts the standalone interactive web application for **Open AGI Stack Semantics**, including:
- Interactive 4-plane operating architecture with reactive SVG visualization
- Continuous feedback loop visual flow and interactive change-set pathway
- Deep-dive drilldown views for every plane with comprehensive service block breakdowns
- Light / Dark adaptive theme switching with real-time SVG re-rendering
- Architectural specifications for enterprise AI governance, SHACL validation gates, and PROV-O audit receipts

---

### 👤 Author & Maintainer
Created by **[Dr. Amit Puri](https://go.amitpuri.com/home)** · Open AGI Stack  
*Your Codes Reflect!*
