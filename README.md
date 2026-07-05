# Amori SMM Platform

AI-assisted editorial workflow for SMM specialists and marketers: from a short
factual brief to branded copy, a visual, human review, a content calendar, and
controlled Telegram delivery.

> This repository is the public product and architecture overview. The
> commercial application source, prompts, deployment configuration, and
> customer data are maintained privately and are not distributed here.

## The Problem

Creating a post is rarely just writing text. A real SMM workflow also requires:

- a stable brand voice and factual restrictions;
- reusable content scenarios instead of one-off prompts;
- visual preparation and media storage;
- revisions and collaboration without accidental overwrites;
- an editorial queue and calendar;
- approval before publication;
- reliable scheduled delivery;
- access control, diagnostics, and an audit trail.

A general AI chat produces an answer. Amori SMM Platform manages the repeatable
process around that answer.

## Product Flow

```mermaid
flowchart LR
    Brief[Short factual brief] --> Draft[Brand-aware draft]
    Draft --> Visual[Generated or uploaded visual]
    Visual --> Studio[Editorial studio]
    Studio --> Check[Technical readiness checks]
    Check --> Human{Human decision}
    Human -->|Edit| Studio
    Human -->|Publish now| Telegram[Telegram channel]
    Human -->|Schedule| Queue[(Persistent schedule)]
    Queue --> Telegram
    Telegram --> Audit[Audit and operational analytics]
```

AI prepares the material; a person remains responsible for facts, promises,
tone, timing, and the final send.

## Core Scenarios

| Scenario | What the user provides | What the platform prepares |
|---|---|---|
| Single post | News, idea, event, or offer | Copy, visual, preview, review checklist |
| Content series | Campaign objective | Ordered plan and connected drafts |
| Weekly production | Recurring rule | New plan and draft pack on schedule |
| Brand calibration | Real channel examples | Measurable style signals and editable rules |
| Editorial operations | Existing content flow | Queue, calendar, materials, audit, health |

Recurring automation creates plans and drafts only. It never bypasses the
editorial decision and never silently publishes content.

## Interface Structure

```mermaid
flowchart TB
    Today[Today<br/>priorities and decisions]
    Publications[Publications<br/>list and Kanban]
    Studio[Editorial studio<br/>copy, visual, revisions]
    Calendar[Calendar<br/>week and month]
    Automations[Automations<br/>templates and recurring rules]
    Materials[Materials<br/>images, ideas, drafts]
    Analytics[Analytics<br/>editorial throughput]
    Brand[Brand<br/>voice and restrictions]
    System[System<br/>health, users, audit]

    Today --> Publications
    Publications --> Studio
    Studio --> Calendar
    Automations --> Publications
    Brand --> Studio
    Studio --> Materials
    Publications --> Analytics
    System --> Today
```

### Today

One operational screen for the current schedule, decisions, work in progress,
errors, recent drafts, and suggested next actions.

### Publications

List and Kanban views with search, status filters, cancellation before delivery
begins, and clear separation between drafts, approvals, scheduled posts,
published posts, and errors.

### Editorial Studio

- brand-aware copy generation;
- server-side autosave and revision conflicts;
- concise AI editing actions and free-form instructions;
- bold/italic formatting supported by Telegram;
- local or external image generation;
- validated JPEG/PNG/WebP upload;
- realistic preview without invented views or reactions.

### Calendar And Automations

Week/month planning uses actual scheduled artifacts, detects conflicts and
missing visuals, and recommends the nearest free slot. Daily or weekly rules
prepare new draft packs while publication remains human-controlled.

### Brand And Analytics

The brand profile stores positioning, audience, tone, emoji guidance, CTA
patterns, forbidden claims, and visual direction. Analytics reports only
measured editorial throughput and delivery outcomes; channel engagement is not
fabricated when no source is connected.

## Architecture

The commercial local-box implementation follows this component model:

```mermaid
flowchart LR
    Browser[Responsive web workspace] -->|Signed session + CSRF| Lead[Orchestrator API]
    Lead -->|Authenticated agent protocol| Copy[Copy agent]
    Lead -->|Authenticated agent protocol| SMM[SMM agent]
    Lead --> DB[(PostgreSQL + row-level security)]
    Copy --> Models[Cloud and local model fallback]
    Copy --> Media[(Tenant media storage)]
    SMM --> Scheduler[Persistent due-time worker]
    Scheduler --> Channel[Allowlisted social channel]
    Automation[Recurring draft worker] --> Lead
    Lead --> Audit[(Audit events)]
```

The browser talks only to the orchestrator. Specialized agents and persistence
stay behind the internal service boundary.

## Content Lifecycle

```mermaid
stateDiagram-v2
    state "input-required" as input_required
    [*] --> submitted
    submitted --> working
    working --> completed: draft ready
    working --> input_required: irreversible action
    input_required --> working: approved
    input_required --> rejected: rejected
    working --> scheduled: durable future send
    scheduled --> completed: delivery succeeded
    scheduled --> failed: delivery failed
    scheduled --> canceled: canceled before claim
```

Scheduled delivery is claimed atomically. Once a worker begins delivery, the
job cannot be canceled concurrently. Ambiguous in-flight sends are surfaced for
operator review instead of being automatically retried and potentially
duplicated.

## Security Model

```mermaid
flowchart TB
    Role[Owner / Operator / Viewer] --> Session[Signed HttpOnly session]
    Session --> CSRF[CSRF validation]
    CSRF --> API[Role-checked API]
    API --> Tenant[Tenant from session]
    Tenant --> RLS[Database row-level security]
    API --> Internal[Authenticated internal agent calls]
    API --> Approval[Human approval boundary]
    Approval --> Allowlist[Configured destination only]
```

Design principles:

- passwords are stored as modern password hashes;
- mutating browser requests require CSRF validation;
- actor and tenant identity come from the trusted session;
- internal agent calls require service authentication;
- side effects are capability-gated and audited;
- irreversible publication requires human approval;
- the destination is configuration-allowlisted, not task-controlled;
- source URLs and uploaded media are validated and size-limited;
- support diagnostics exclude secrets;
- public analytics never substitute synthetic engagement for missing data.

## Reliability Principles

- Persistent task, artifact, audit, automation, and schedule state
- Idempotency for tool effects and generated child tasks
- Atomic claims for scheduled delivery and recurring automation
- Explicit failed states instead of silent background errors
- Provider provenance on generated content
- Local deterministic fallbacks when external generation is unavailable
- Backup, restore, diagnostics, and release gates for the local box

## Technology Profile

The private implementation currently uses:

- Python 3.12, FastAPI, Pydantic v2
- PostgreSQL 16 with row-level security
- Docker Compose
- JSON-RPC/SSE-compatible agent communication
- cloud and local LLM fallback
- local branded rendering or an external image generation API
- responsive HTML/CSS/JavaScript editorial workspace

This overview describes architecture, not a distributable SDK or hosted
service. Technology choices may evolve without changing the product contract.

## Current Scope

The first commercial profile focuses on one local SMM team and one controlled
social destination.

Included:

- brief-to-draft and content-series workflows;
- brand context and visual preparation;
- revision-safe editorial review;
- immediate and scheduled human-approved publication;
- roles, audit, diagnostics, and operational analytics.

Not claimed in the current profile:

- cloud multi-tenancy and billing;
- white-label packaging;
- automatic ad-spend or SEO execution;
- social reach/engagement ingestion;
- public access to the commercial source code.

## Product Principles

1. **Useful before autonomous.** Save routine SMM time without hiding decisions.
2. **Facts before fluency.** A polished post is not treated as verified truth.
3. **Workflow before chat.** The durable queue and calendar are the product.
4. **Human control before side effects.** No silent publication.
5. **Honest metrics.** Missing data is shown as missing, not simulated.
6. **Local-first operations.** The first box remains understandable and
   supportable by a small team.

## Commercial Availability

The commercial product is under active development for Amori. This public
repository is intended for product evaluation, architecture discussion, and
partnership conversations.

For access, deployment, or integration discussions, open a GitHub issue in
this repository without including credentials, customer data, or private
channel information.

## License

Copyright (c) 2026 Denis Kolesnikov. All rights reserved.

The documentation in this repository is publicly viewable but is not an
open-source license grant. See [LICENSE](LICENSE).
