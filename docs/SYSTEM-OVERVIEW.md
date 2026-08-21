# AI Content Tool — System Overview

This document provides a **high-level public view of how AI Content Tool is designed to operate**.

It is not production architecture documentation. The goal is to explain the system model, workflow relationships and design principles without exposing private implementation details, credentials or sensitive infrastructure.

## High-level operating model

```mermaid
flowchart TD

    A[Inputs & Context] --> B[Planning & Editorial State]
    B --> C[AI-assisted Production]
    C --> D[Validation & Quality Gates]
    D --> E[Review & Human Decisions]
    E --> F[Publishing]
    F --> G[SEO & Performance Signals]
    G --> H[Iteration & Optimization]
    H --> B

    A1[Briefs] --> A
    A2[Product / Service Context] --> A
    A3[SEO Inputs] --> A
    A4[Editorial Requirements] --> A

    B --> B1[Editorial Calendar]
    B --> B2[Content Tree]
    B --> B3[Channel / Content Type]
    B --> B4[Workflow State]

    C --> C1[Research]
    C --> C2[Outline]
    C --> C3[Content Generation]
    C --> C4[SEO Metadata]

    D --> D1[Validation]
    D --> D2[Quality Checks]
    D --> D3[Source-of-Truth Constraints]

    E --> E1[Approval]
    E --> E2[Human Review]
    E --> E3[Lock / Freeze]

    F --> F1[WordPress]
    F --> F2[Scheduling]
    F --> F3[Other Content Channels]

    G --> G1[Google Search Console]
    G --> G2[Keyword Performance]
    G --> G3[Landing Pages]
    G --> G4[Alerts & Opportunities]

    S[(Workflow State & Data Layer)]
    X[Automation Layer]

    B --- S
    C --- S
    D --- S
    E --- S
    F --- S
    G --- S

    X --> C
    X --> D
    X --> E
    X --> F
    X --> G
```

## Operating principle

The system is designed around a **controlled content lifecycle rather than a single AI generation step**.

Content begins with structured context and editorial requirements, moves through planning and AI-assisted production, and then passes through validation, human review and publishing.

After publication, SEO and performance signals feed back into planning and optimization.

The result is a continuous operating loop:

```text
Context
  ↓
Plan
  ↓
Produce
  ↓
Validate
  ↓
Review
  ↓
Publish
  ↓
Measure
  ↓
Improve
  ↺
```

The central idea is that **AI is one component inside the workflow, not the workflow itself**.

## Main system concerns

### 1. Context

Reliable output depends on reliable context.

Before generation begins, the system may need to understand:

- briefs and editorial goals
- outlines and content requirements
- product or service knowledge
- SEO inputs
- channel and content type
- existing content relationships

This is one reason the project increasingly explores structured knowledge concepts such as **Content Trees** and source-of-truth information.

### 2. State

Content is not just a block of text.

Each item can exist in different operational states such as:

- idea
- draft
- generated
- review
- approved
- locked
- scheduled
- published

Managing these states helps prevent uncontrolled regeneration, duplicated work and unclear handoffs.

It also gives the system enough context to determine **what is allowed to happen next**.

### 3. Automation

AI calls are only one part of the workflow.

Automation coordinates:

- when work should begin
- what data should be passed between steps
- what conditions must be satisfied
- what should happen after generation
- where results should be stored
- when human intervention is required

The objective is to turn isolated AI-assisted actions into **repeatable operational workflows**.

### 4. Quality

Faster generation is not useful if output becomes less reliable.

The system therefore treats quality as a separate concern from generation.

Quality control may include:

- structural validation
- SEO requirements
- source-of-truth constraints
- completeness checks
- content rules
- approval gates
- human review

The long-term direction is to make quality controls part of the workflow itself rather than something checked manually only at the end.

### 5. Human decisions

The project does not assume every step should be automated.

Some decisions are intentionally kept human-controlled, particularly where context, business judgment or publishing responsibility matters.

Examples include:

- final approval
- editorial judgment
- exceptional workflow cases
- content freezing or locking
- publication decisions

The goal is not full automation.

The goal is to automate repetitive coordination while preserving meaningful human control.

### 6. Recovery

A production workflow must be able to answer questions such as:

- What happened when a step failed?
- Which step completed successfully?
- What state should be preserved?
- Can a failed action be safely retried?
- Should generation run again?
- Does the workflow need human intervention?

This makes **state, recovery and idempotency** important system concerns as the project becomes more operational.

### 7. Measurement

Publishing is not the end of the content lifecycle.

Search and performance data can provide signals for future decisions.

The project therefore explores how information such as:

- keyword visibility
- ranking changes
- landing-page performance
- impressions
- clicks
- CTR
- alerts and opportunities

can feed back into content planning and optimization.

This connects **content production with content performance** rather than treating them as separate systems.

## System evolution

AI Content Tool has gradually moved through several stages:

```text
Individual AI-assisted tasks
          ↓
Content generation
          ↓
Workflow automation
          ↓
Editorial lifecycle management
          ↓
Validation & quality control
          ↓
Structured context & content architecture
          ↓
SEO / performance feedback
          ↓
Content Operating System direction
```

The important change is the question being asked.

Early stage:

> How can AI generate content faster?

Current direction:

> How should content move through a reliable operating system before, during and after AI is involved?

## Public architecture boundary

The production implementation remains private.

This public documentation intentionally focuses on:

- system concepts
- workflow relationships
- selected product capabilities
- design decisions
- operating principles
- non-sensitive technology categories

It does **not** publish:

- production source code
- credentials or API keys
- private infrastructure configuration
- customer or company-sensitive data
- security-sensitive implementation details
- private automation credentials
- internal operational secrets

The diagrams in this repository therefore represent the **public operating model**, not a literal map of production infrastructure.

## Related evidence

See the supporting project documentation:

- [Evidence Pack](EVIDENCE-PACK.md)
- [Build in Public](BUILD-IN-PUBLIC.md)
- [Public / Private Boundary](PUBLIC-BOUNDARY.md)

Product screenshots are available in:

- `assets/screenshots/editorial-calendar.png`
- `assets/screenshots/article-workflow.png`
- `assets/screenshots/seo-dashboard.png`

---

**AI Content Tool** is an ongoing project by **Tuy Kbuôr (Trần Đăk Tuy Kbuôr)** exploring practical AI, automation and content systems for marketing operations.
