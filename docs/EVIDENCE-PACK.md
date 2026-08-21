# AI Content Tool — Evidence Pack

This document organizes the public evidence around **AI Content Tool**, a project by **Tuy Kbuôr (Trần Đăk Tuy Kbuôr)** exploring how AI, automation and content systems can improve real marketing operations.

> **Public/private boundary:** production source code, credentials, private business data and operational configuration are intentionally kept private. This repository documents the problem, system direction, selected capabilities, design decisions and public evidence.

## 1. Core thesis

AI can make individual tasks faster without making the overall workflow better.

The bottleneck can simply move elsewhere: context, handoffs, validation, approvals, publishing, data consistency, recovery or measurement.

AI Content Tool started as a way to generate content more efficiently and gradually evolved into an experiment in building a more controlled **content operating workflow**.

## 2. Problems being explored

1. **Fragmented context** — product, service, SEO and editorial information often live in different places.
2. **Manual handoffs** — work moves between research, drafting, review, publishing and measurement through repetitive steps.
3. **Weak lifecycle control** — generated content needs status, ownership, locking, review and recovery rather than a one-shot output.
4. **Quality inconsistency** — more input or more AI calls do not automatically produce more reliable output.
5. **Disconnected measurement** — content creation and SEO/performance data are often treated as separate workflows.

## 3. Capability areas explored

### Content planning and editorial operations
- Editorial calendar workflows
- Multiple content/channel types
- Idea, draft, review, scheduled and published states
- Calendar/list/kanban-oriented planning concepts

### AI-assisted content generation
- Brief- and outline-driven generation
- Structured article content
- SEO metadata generation
- Controlled generation states rather than unlimited regeneration
- Workflow checks before generation or publishing

### Marketing automation
- API/webhook-driven workflows
- Database-backed workflow state
- Automation orchestration for content tasks
- Reusable flows instead of isolated prompt execution

### SEO and performance workflows
- Search performance monitoring
- Keyword/page-level views
- Ranking change and alert concepts
- Using performance data as an input to content operations

### Content systems and knowledge structure
- Content Trees
- Structured product/service context
- Product Truth / source-of-truth thinking
- Validation and quality gates
- Workflow state, recovery, versioning and dependencies

## 4. Visual evidence

### Editorial operations

![Editorial Calendar](../assets/screenshots/editorial-calendar.png)

**Editorial Calendar** shows content planning across multiple channels and workflow views, including calendar, list and Kanban. It provides a shared operational view of planned, in-progress, scheduled and published content.

### Article workflow and publishing lifecycle

![Article Workflow](../assets/screenshots/article-workflow.png)

**Article Workflow** connects content approval, slug control, content preview, featured media, SEO metadata and WordPress publishing state in one operating flow.

This reflects a shift from one-shot AI generation toward controlled content lifecycle management.

### SEO and performance workflow

![SEO Dashboard](../assets/screenshots/seo-dashboard.png)

**SEO Command Center** connects Google Search Console data with content operations.

The dashboard tracks keyword visibility, Top 3 / Top 10 positions, landing pages, impressions, clicks and CTR, while also allowing SEO findings to feed back into content creation workflows.

## 5. Evolution

```text
AI-assisted tasks
      ↓
Content generation tool
      ↓
Workflow automation
      ↓
Editorial + lifecycle control
      ↓
Quality / validation / structured context
      ↓
Content system / operating-system direction
```

The key shift is from asking **“How can AI generate this content?”** to asking **“What system should this content move through before and after AI is involved?”**

## 6. Evidence matrix

| Claim | Evidence type | Public status |
| --- | --- | --- |
| AI Content Tool is an active project by Tuy Kbuôr | GitHub repository + profile mapping | Public |
| The project focuses on AI, automation and content systems | README + documentation | Public |
| The project is connected to marketing operations | Project framing + builder profile | Public |
| The project has evolved beyond one-shot generation | Evolution/system documentation | Public |
| Editorial calendar and lifecycle concepts are part of the project | Documentation | Public description; screenshots pending |
| SEO/performance workflows are part of the project | Documentation | Public description; screenshots pending |
| Workflow automation is part of the project | Documentation | Public description; architecture visual pending |
| Production implementation exists | Private production repository | Intentionally private |
| Build decisions and lessons are shared publicly | LinkedIn Build in Public series | Public; post index pending |

## 7. Evidence still to add

The next public-proof layer should be visual rather than more prose:

- Selected product screenshots with private data removed
- High-level architecture diagram
- Editorial Calendar screenshot
- Article workflow / lifecycle screenshot
- SEO dashboard screenshot
- Content Tree / system model visual
- Links to selected Build in Public posts
- Milestone/changelog page

## 8. Builder

**Tuy Kbuôr**  
Full name: **Trần Đăk Tuy Kbuôr**

B2B Marketing & Marketing Operations at SV Telecom, with a growing focus on AI, automation and content systems.
