# Saturn — Architecture Case Study

**Saturn** is the full stack platform I designed and built: a **multi-tenant AI education platform** where users subscribe to courses and content collections and work through them with an **AI assistant** that answers questions over that content using **retrieval-augmented generation (RAG)**. I built and run it myself; it is **self-hosted** on a single-node Kubernetes cluster and stays up continuously.

This repository is a **case study**, not the code. It documents _how_ the system is structured, _why_ the key decisions were made, and _how I worked_ — built almost entirely with **agentic coding (Claude Code)** — so a reader can verify the shape and rigor of the work without me publishing the implementation.

> **Why a docs-only repo?** The product and its code are private. What I _can_ share, and what I'm proudest of, is the architecture and the engineering discipline around it. Everything here is real and as-built; where I generalize (e.g. business details, host names, exact commit IDs) it's marked or obvious, and the patterns are the point.

---

## At a glance

|||
|---|---|
|**What**|Multi-tenant AI education platform: Rust backend services + React frontend, with a RAG-powered assistant over ingested course content|
|**Backend**|Rust (axum, sqlx, tokio, tonic)|
|**Frontend**|React 18 + Vite SPA · 400+ frontend tests · Playwright E2E (mock + live suites)|
|**Product surface**|Public landing page (pre-auth root, zero API calls) · floating assistant **chat widget** (root-mounted, persists across routes, full-screen on mobile) · study tools · staff admin UI|
|**Style**|8 domain microservices + 2 gateway-side services, behind an API gateway|
|**How it got here**|Migrated off a ~1,400-line FastAPI monolith to Rust services, **one at a time** (strangler-fig)|
|**Data**|PostgreSQL (one schema per service, least-priv roles) · Redis (streams, cache, rate-limit) · Qdrant (vectors)|
|**AI**|A self-hosted, OpenAI-compatible LLM (vLLM) + a local embedding model (384-d cosine)|
|**Scaling**|Async work path (202 + poll) with **KEDA queue-depth autoscaling** on the hot service|
|**Ops**|Self-hosted single-node k3s · Prometheus/Grafana/Loki/Jaeger/OTel · Alloy tails all fifteen workloads · nightly off-box backups · **QA-first promotion** with digest-pinned images|
|**Security**|A **blocking CI security stage**: SAST, SCA, dependency audit, DAST, plus an **IDOR/BOLA regression gate** and **LLM cost-cap tests**|
|**Built with**|Claude Code — every code change ships with a validation record (see `agentic-workflow/`)|

The shape at a glance — clients through the edge to the gateway, the domain services, and the data + AI tier:

```mermaid
flowchart TB
    WEB["Web SPA"]

    subgraph EDGE["Edge"]
        CF["Cloudflare<br/>CDN · WAF · DDoS"]
        NG["nginx<br/>TLS termination"]
    end

    subgraph GW["API gateway — Traefik"]
        TV["Traefik<br/>routing · X-Request-ID · identity stamp"]
        JV["jwt-validator<br/>stateless HS256"]
        RL["edge-rate-limiter<br/>per-IP · fail-closed"]
    end

    subgraph APP["Domain Services + RAG (Rust · axum)"]
        SVC["API services"]
        WK["Async worker pool<br/>(KEDA · queue depth)"]
    end

    subgraph DATA["Data + AI tier"]
        PG[("PostgreSQL<br/>one schema per service")]
        RD[("Redis<br/>streams · cache · rate-limit")]
        QD[("Qdrant<br/>vectors")]
        LLM["vLLM<br/>self-hosted LLM"]
    end

    WEB --> CF --> NG --> TV
    TV -. "forwardAuth" .-> JV
    TV -. "forwardAuth" .-> RL
    TV --> SVC

    SVC --> PG
    SVC -->|"enqueue (202 + job_id)"| RD
    RD -->|"worker claims"| WK
    WK --> QD
    WK --> LLM
    WK --> PG
    RL --> RD
```

---

## The one-paragraph story

It started as a single FastAPI app. As it grew, one feature — the **AI assistant** — became the compute hot spot (an LLM call per question), and the monolith became the bottleneck. I migrated it to Rust microservices **incrementally**: each new service went live behind the gateway while the old app kept serving everything else, until the monolith had no traffic left and was retired. The assistant path is **asynchronous** (submit → poll) so it can scale independently on queue depth, and the whole thing runs on one self-hosted node with full observability and a hardened CI security gate.

The interesting parts — and the ones I'll document — are the **event bus** (idempotent consumers over Redis Streams; a durable outbox already shipping on the delete path for vector purges, and a staged design to close the last ACID gap on the bus itself), **auth + security** (stateless gateway token validation, the spoof-header defense, and a security-test strategy that gates on the bugs scanners can't find), and the **agentic workflow** that produced all of it with a paper trail.

---

## What's in this repo

```
saturn-architecture/
├── README.md                     ← you are here
├── architecture/
│   ├── system-overview.md        ← services, data flow, the async Q&A path, scaling
│   ├── event-bus.md              ← Redis Streams, idempotent consumers, the durable-outbox design
│   └── auth-and-security.md      ← token model, the spoof gate, the blocking CI security strategy
├── decisions/                    ← short ADRs: why strangler-fig, schema-per-service, Redis Streams, async Q&A, KEDA, the outbox, the purge outbox, the landing route, the token-swap recolor
│   └── README.md
├── agentic-workflow/
│   ├── process.md                ← how I direct Claude Code and verify its output
│   └── sample-validation-record.md  ← one sanitized change-validation record, end to end
├── ops/
│   └── restore-runbook-sample.md ← a representative backup-validation + restore runbook
└── screenshots/                  ← product UI, captured from the frontend in mock mode (no real data)
```

Read `architecture/system-overview.md` first; it orients you to the rest.

---

## The product, in pictures

The four landing-page shots are captured from the **production deployment** — the real
build, real styling, no mock badge. The in-app shots below are captured from the frontend
dev server in **mock mode** — in-browser fakes and a demo account created for those shots,
**no real data**; logged-in screens against prod are deliberately not published until the
owner decides how real user data should appear. Two honest artifacts of the mock shots:
the dev-only mode badge ("All mock", bottom of the app) which never renders in a
production build, and the professor's reply in the chat conversation, which the mock layer
labels `[Mock professor]` rather than faking a live answer.

### Landing page — the public pre-auth root

The root route a logged-out visitor gets: hero with the **offline chat demo** (canned
Q&A, zero API calls), the catalogue, and the honest pricing model. Light and dark are the
v4.1 "Flight Plan" palettes (warm daylight + petrol / graphite night + amber) — see
[`decisions/0009`](./decisions/0009-token-swap-recolor.md).

| Light · desktop | Dark · desktop |
|---|---|
| ![Landing page, light palette, desktop](screenshots/landing-light-desktop.png) | ![Landing page, dark palette, desktop](screenshots/landing-dark-desktop.png) |
| Light · phone | Dark · phone |
| ![Landing page, light palette, phone](screenshots/landing-light-mobile.png) | ![Landing page, dark palette, phone](screenshots/landing-dark-mobile.png) |

### The authenticated shell

| | |
|---|---|
| ![App shell: dashboard with enrolled courses](screenshots/app-shell-dashboard.png) | ![Study tools page](screenshots/study-tools.png) |
| **Dashboard** — enrollments, cap pill, per-course actions | **Study tools** — live tools and the roadmap |

### The floating chat widget

Mounted once at the app root, so its open state and conversation **survive route changes**;
on narrow viewports the panel becomes a full-screen takeover instead of a corner card.
History ("My Chats") carries the **permanent delete** control — the endpoint behind it is
the resilient-purge story in [`decisions/0007`](./decisions/0007-resilient-vector-purge-on-delete.md).

| Widget history | Open conversation |
|---|---|
| ![Chat widget history list with a conversation row and its delete control](screenshots/chat-widget-history.png) | ![Open conversation: question and the mock professor's reply](screenshots/chat-widget-conversation.png) |
| Mobile: full-screen takeover | Mobile: hamburger navigation |
| ![Chat widget as a full-screen takeover on a phone](screenshots/mobile-chat-takeover.png) | ![Hamburger menu open on a phone](screenshots/mobile-hamburger-menu.png) |

---

## Scale

This is a **real production service that I run and use daily**: a single-node, self-hosted deployment, not a company at "millions of requests/day" scale. The engineering is the same kind you'd see on a larger platform (idempotent event consumers, least-priv data access, a hardened CI security gate, queue-depth autoscaling, off-box backups with restore tests), and the repo is about that rigor, with business details, host names, and exact identifiers genericized to keep the product private.

---

_Last updated: December 2026 · Bryan Nix · [LinkedIn](https://www.linkedin.com/in/bryan-nix-03b9244b)_