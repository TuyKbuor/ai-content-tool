# AI Content Tool — Build in Public

AI Content Tool is being built in public by **Tuy Kbuôr (Trần Đăk Tuy Kbuôr)**.

The Build in Public series is not treated as a stream of unrelated posts.

Each post should document a real problem, system decision, experiment, failure, improvement or operating principle discovered while building the project.

The purpose of this page is to connect:

**Public content → Product decisions → System concepts → Evidence**

---

## Build in Public model

```mermaid
flowchart LR

    A[Real problem] --> B[Build / Experiment]
    B --> C[Observation]
    C --> D[System decision]
    D --> E[Public post]
    E --> F[Evidence]
    F --> B
```

The content series therefore acts as a public record of how the product and its operating model evolve over time.

---

## Content map

```text
AI Content Tool
      │
      ├── Problem
      │     └── AI makes tasks faster,
      │         but workflow can remain slow
      │
      ├── Architecture
      │     └── Content Trees
      │         Structured context
      │
      ├── Knowledge
      │     └── Product Truth
      │         Source-of-truth thinking
      │
      ├── Quality
      │     └── Validation
      │         Quality gates
      │
      ├── Operations
      │     └── Lifecycle
      │         State
      │         Recovery
      │
      ├── Human Control
      │     └── Approval
      │         Lock / Freeze
      │         Editorial decisions
      │
      ├── Scale
      │     └── Versioning
      │         Dependencies
      │
      └── Measurement
            └── SEO
                Performance feedback
                Content opportunities
```

---

## Published and planned posts

| # | System area | Topic | Status | Canonical post | Public evidence |
| --- | --- | --- | --- | --- | --- |
| 01 | Problem / Evolution | Why I started building an AI Content Tool | Published | [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7495038194904739840/) | [System Overview](SYSTEM-OVERVIEW.md) |
| 02 | Workflow | AI can speed up tasks without fixing the workflow | Published | [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7495389061767921664/) | [Article Workflow](../assets/screenshots/article-workflow.png) |
| 03 | Evolution / Architecture | I wasn't trying to build just an AI Content Tool | Published | [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7496136467669245952/) | [System Overview](SYSTEM-OVERVIEW.md) |
| 04 | Architecture | Content Trees / seeing content as a tree | Published | [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7496472417649823744/) | System model / visual pending |
| 05 | Knowledge / Context | When more input does not necessarily make the tool better | Planned / next | — | Documentation pending |
| 06 | Quality | Validation and quality gates | Planned | — | Workflow evidence pending |
| 07 | Operations | Lifecycle, state and recovery | Planned | — | [Article Workflow](../assets/screenshots/article-workflow.png) |
| 08 | Knowledge / Governance | Product Truth / source-of-truth thinking | Planned | — | Documentation pending |
| 09 | Scale | Versioning and dependencies | Planned | — | Documentation pending |
| 10 | Measurement | SEO data should feed back into content operations | Planned | — | [SEO Command Center](../assets/screenshots/seo-dashboard.png) |
| 11 | Editorial Operations | Content planning as an operating system | Planned | — | [Editorial Calendar](../assets/screenshots/editorial-calendar.png) |

> Canonical LinkedIn URLs will be added to this table as posts are published and indexed.

---

## Evidence already connected to the series

### Editorial operations

![Editorial Calendar](../assets/screenshots/editorial-calendar.png)

The Editorial Calendar provides public evidence for content planning, channel coordination and lifecycle management.

Relevant Build in Public areas:

- Content operations
- Editorial state
- Planning
- Scheduling
- Multi-channel workflows

---

### Content lifecycle

![Article Workflow](../assets/screenshots/article-workflow.png)

The Article Workflow demonstrates that the project extends beyond content generation.

The workflow connects:

```text
Content
  ↓
Slug / State
  ↓
Approval
  ↓
Freeze / Lock
  ↓
SEO Metadata
  ↓
Featured Media
  ↓
WordPress
  ↓
Scheduling / Publishing
```

Relevant Build in Public areas:

- Workflow bottlenecks
- Human approval
- State management
- Quality control
- Publishing lifecycle
- Recovery and controlled execution

---

### SEO feedback loop

![SEO Dashboard](../assets/screenshots/seo-dashboard.png)

The SEO Command Center connects Google Search Console data back into content operations.

Relevant Build in Public areas:

- Measurement
- SEO / GEO
- Performance signals
- Content opportunities
- Data-driven content operations

---

## Publishing rule

A Build in Public post should ideally document something that actually happened while building the system.

Good post inputs include:

### A real problem

Example:

> Individual AI tasks became faster, but the complete workflow did not.

### A system decision

Example:

> Generated content should be frozen after approval instead of being freely regenerated.

### A failed approach

Example:

> Adding more context did not automatically improve output quality.

### An operational bottleneck

Example:

> The bottleneck moved from drafting to review and publishing.

### A new system concept

Examples:

- Content Trees
- Product Truth
- Quality Gates
- Workflow State
- Recovery
- Versioning

### New evidence

Examples:

- Product screenshot
- Workflow diagram
- Architecture model
- Performance dashboard
- Before / after system state

---

## Post structure

A useful Build in Public post generally follows:

```text
Observation
     ↓
Problem
     ↓
What I tried
     ↓
What happened
     ↓
What changed
     ↓
System lesson
```

The objective is not to make every post a product announcement.

The objective is to document **how the system is being understood and improved**.

---

## Relationship to the project

Build in Public content is a supporting evidence layer.

```text
AI Content Tool
      │
      ├── Product
      │     └── Private production implementation
      │
      ├── Public Evidence
      │     ├── Screenshots
      │     ├── System documentation
      │     └── Evidence Pack
      │
      └── Build in Public
            ├── Problems
            ├── Decisions
            ├── Experiments
            ├── Failures
            └── Lessons
```

This allows public content to explain **why the system exists and how it evolves**, while the repository provides more persistent evidence of the project itself.

---

## Current evidence

See:

- [Evidence Pack](EVIDENCE-PACK.md)
- [System Overview](SYSTEM-OVERVIEW.md)
- [Public / Private Boundary](PUBLIC-BOUNDARY.md)
- [Editorial Calendar](../assets/screenshots/editorial-calendar.png)
- [Article Workflow](../assets/screenshots/article-workflow.png)
- [SEO Command Center](../assets/screenshots/seo-dashboard.png)

---

## Builder

AI Content Tool is an ongoing project by **Tuy Kbuôr**.

Full name: **Trần Đăk Tuy Kbuôr**

B2B Marketing & Marketing Operations at SV Telecom, with a growing focus on AI, automation and content systems.

- LinkedIn: https://www.linkedin.com/in/tuy-kbuor
- GitHub: https://github.com/TuyKbuor
