# System Overview

The shape of Saturn as it runs today: what's in front of the services, what the
services are, how data moves, and why the AI path is the thing that scales.

## Layers (top → bottom)

1. **Clients** — a web SPA (React/Vite), and a staff admin UI in the same SPA. The SPA's
   pre-auth root is a **public landing page** (a route, not a second site: zero API calls
   pre-auth, an offline chat demo, honest pricing — see `../decisions/0008`). Inside the
   authenticated shell, the **AI assistant is a floating chat widget** mounted once at the
   app root, so its open state and conversation survive route changes; on narrow
   viewports the panel becomes a full-screen takeover rather than a corner card.
2. **Edge** — a commercial CDN/WAF (DDoS/edge filtering) → `nginx` for TLS termination →
   the API gateway.
3. **API gateway** — **Traefik**. Routes by path prefix, validates JWTs *statelessly*
   (a small `jwt-validator` service it calls via `forwardAuth`), enforces per-IP rate
   limits on the auth surface (an `edge-rate-limiter` service), and stamps the
   validated identity onto the backend request after a strip-middleware blanks any
   client-supplied identity first. Injects `X-Request-ID` for tracing.
4. **Services** — eight domain microservices, plus the two gateway-side services above.
5. **Data & external** — PostgreSQL, Redis, Qdrant, and the self-hosted LLM.
6. **Cross-cutting** — observability (Prometheus, Grafana, Loki, Jaeger, OpenTelemetry,
   Grafana Alloy) and **KEDA** queue-depth autoscaling. The log collector (**Alloy**, a
   promtail replacement) tails the container log files of **all fifteen workloads** on the
   node — the app and gateway services, the data tier, and the migrate job — and ships
   them to Loki; tracing exports OTLP to a Jaeger that now runs on the **host** rather
   than in-cluster (the December monitoring migration). Because those endpoints were moved
   out-of-band, the repo's k8s manifests were re-synced against a read-only prod capture
   and verified with a zero-diff
   `kubectl diff` — the discipline being that **manifests in git match prod**, so a
   future whole-file apply can't silently kill trace export or log shipping (tracing is
   fail-open: nothing errors, the data just stops).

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

## The services

Ten services in all: **eight domain services** and **two that live at the gateway**.

The domain services are split along **bounded contexts**, not by technology: identity and
the token; the **AI assistant path** (the async RAG Q&A engine, the local embedding
model, and per-user history); and the rest of the product's content/learning domain.
Each service is its own process that owns its own Postgres schema and its own
least-priv database role, so a compromise in one service cannot reach another's tables.
The services that do heavy or batch work run a **dedicated worker** on a durable queue
instead of doing it in the request path, and the embedding model is internal-only —
never exposed at the edge. The **AI assistant path** is the compute hot spot and the
scaling target (the next section is all about it).

The two gateway-side services are called by **Traefik, not by clients**: a **stateless
token validator** (so the gateway can authorize without a per-request hop back to
identity) and a **per-IP edge rate limiter** that fails closed. Both are introduced in
the Layers above and detailed in `auth-and-security.md`.

> The service names and boundaries here are **genericized** — what matters
> architecturally is the split: one service per bounded context, each owning one schema
> and one role, with heavy work pushed onto dedicated workers.

## The primary scaling path — the async AI endpoint

The **Assistant** service is the only path with a per-request LLM call, so it is
**asynchronous** and the thing KEDA scales:

```
client ──POST /api/questions──►  202 Accepted + job_id   (returns immediately)
client ──GET  /api/questions/{job_id}/status──►  pending | processing | completed(answer) | failed

worker pool (KEDA 1→N on job-queue lag) claims a job, then:
   embed(question) ─► Qdrant search (fail-open) ─► fetch user prefs (fail-open)
   ─► LLM with context (vLLM) ─► save answer + persist history + emit a domain event
```

- **202 + poll**, not server-sent streaming to the client, so the connection doesn't
  hold an LLM-bound request open and the worker pool can scale on *queue depth* rather
  than *open connections*.
- **"Fail-open"** on the retrieval legs: if the embedding or vector lookup is
  unavailable, the worker falls back to a no-context LLM call rather than failing the
  question. A RAG dependency hiccup degrades answer quality; it never takes the endpoint
  down.
- **Cost caps** on every LLM call (`max_tokens`) plus a per-user daily budget and a
  global fleet ceiling (see `auth-and-security.md`). The async design is what makes those
  caps the real brake instead of a polite suggestion.

## Data architecture

- **PostgreSQL — one schema per service.** A single instance (plus a read replica, fronted
  by PgBouncer) hosts seven schemas, one per owning service. Every service connects as its
  **own least-priv role** granted only on its own schema, so a compromised service can
  touch only its own tables. Migrations run as a single versioned `migrate` Job — the one
  component that holds the superuser.
- **Redis — four jobs.** (1) the **event bus** (streams with consumer groups), (2) the
  **job queue** for the async worker, (3) **rate limiting** (fixed-window counters), and
  (4) general **cache / sorted sets**. It is deliberately the *single* most important
  stateful dependency, so it runs AOF + noeviction (see availability in
  `auth-and-security.md`).
- **Qdrant — vectors.** Two collections: the RAG corpus (owned by the ingestion service) and per-user
  chat history (owned by the Assistant). Both are written/read fail-open. The one place a
  Qdrant write is *not* allowed to fail open is **delete**: permanently deleting a
  conversation purges its chat-history vectors (so deleted exchanges stop resurfacing in
  retrieval) via in-request retry plus a durable purge outbox with a background drain
  worker — the delete never waits on, or fails because of, Qdrant (see
  `../decisions/0007-resilient-vector-purge-on-delete.md`).

## Inter-service communication

- **Sync, in-request:** ordinary HTTP (REST) between services and to the embedding
  endpoint. A small gRPC surface exists for the auth token check as a fallback path.
- **Async, across requests:** **Redis Streams** — a domain **event bus** (`…events`) with
  consumer groups for cross-service effects, plus the **job queue** for the async worker
  (see `event-bus.md`).
- The rule of thumb: **if it's needed for this response, call it; if it's a consequence
  of a state change, emit an event and let a consumer apply it.**

## Scaling strategy

- **KEDA** scales the Assistant worker pool **on job-queue lag** (1→5) and the ingestion
  worker on its pending queue (1→8) — i.e. on *work in the queue*, not on CPU, which is
  the honest signal for an async worker pool. See `../decisions/` (queue-depth
  autoscaling).
- Everything else runs at one replica; this is a single-node self-hosted cluster, so
  availability is bought with *process-level* resilience (probes, self-healing consumer
  groups, fail-open paths, off-box backups) rather than multi-replica HA.

## How a change reaches prod (QA-first promotion)

The deployment path is a **pipeline, not a push**:

1. **A disposable QA cluster** — a throwaway kind cluster on a second machine that runs
   the *same* `infra/k8s` manifests with literal, scripted rewrites (storage class,
   registry host, Traefik/KEDA install). The prod manifests stay the single source of
   truth; nothing is hand-edited for QA. The loop is one command: build → deploy →
   **smoke test with a real LLM round-trip** → report.
2. **Digest-pinned images.** Every app image in the manifests is pinned `@sha256:` — QA
   and prod pull from the *same* registry under the *same* tag scheme, so without pins an
   unvalidated QA build could drift into prod on the next pull (a KEDA scale-up, an OOM
   restart, a node reboot) with no deploy and no record. A registry push cannot move prod
   until the pin line is re-pinned and applied.
3. **QA validates the exact digests.** The QA run overrides the pin *only* for images
   built that run; services not rebuilt keep prod's pin, so a bare QA run reproduces prod
   exactly. After a passing smoke test the validated digests are stamped into
   `infra/k8s/*.yaml` in a commit — the deploy script never edits manifests itself.
4. **Prod promotion is per-command and owner-approved.** The agent's cluster access is
   non-prod only; each prod `kubectl` step runs as its own approved command, verified
   read-only between steps (the conversation-delete feature shipped as six such steps,
   each confirmed before the next). The promotion's pre-flight diffs are also what keeps
   the **manifest-sync** discipline honest: prod-vs-repo drift found there gets fixed in
   the repo, not papered over.

## How it got here (strangler-fig)

The system began as one FastAPI app. Rather than a big-bang rewrite, I moved capability
to a new Rust service, put it behind the gateway, cut that traffic over, and left the
monolith serving the rest — repeating until the monolith had nothing left. That let every
service go live independently, with the old app as a fallback at each step. See
`../decisions/` (strangler-fig migration) for the tradeoffs.
