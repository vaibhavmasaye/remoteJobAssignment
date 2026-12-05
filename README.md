# 🔄 Reliable Multi-Source Sync Pipeline

> **One service that keeps HubSpot, Stripe and Google Calendar data in sync with PostgreSQL. It survives failures: it pages through every source, resumes from checkpoints, retries only the errors worth retrying, and keeps one broken integration from stopping the rest.**

![Node](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-5-000000?logo=fastify)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?logo=postgresql&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-unit%20tests-6E9F18?logo=vitest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Render-2496ED?logo=docker&logoColor=white)

| | |
|---|---|
| **Owner** | Vaibhav Masaye |
| **Status** | Deployed on Render (free tier) |
| **Live API** | https://remotejobassignment.onrender.com · [health](https://remotejobassignment.onrender.com/health/live) |
| **Sources** | HubSpot contacts · Stripe customers, payment intents, events · Google Calendar events |

---

## 📑 Contents

1. [Problem statement](#1-problem-statement) · 2. [Goals and non-goals](#2-goals-and-non-goals) · 3. [Users](#3-users) · 4. [Features](#4-features) · 5. [Architecture](#5-system-architecture) · 6. [Working logic](#6-working-logic) · 7. [Error handling and retries](#7-error-classification-and-retries) · 8. [Data model](#8-data-model) · 9. [API](#9-api-reference) · 10. [Security](#10-security) · 11. [Requirements](#11-functional-requirements) · 12. [NFRs](#12-non-functional-requirements) · 13. [Tech stack](#13-tech-stack) · 14. [Project structure](#14-project-structure) · 15. [Run locally](#15-run-locally) · 16. [Deploy](#16-deploy-on-render) · 17. [Testing](#17-testing-and-verification) · 18. [Limitations and roadmap](#18-tradeoffs-limitations-and-roadmap) · 19. [Submission](#19-submission-links-and-demo) · 20. [References and AI disclosure](#20-references-and-ai-disclosure)

---

## 1. Problem statement

Teams keep customer, payment and scheduling data in separate SaaS tools. Copying that data into one database looks simple, but real integrations fail in messy ways:

- APIs return data **page by page**, each with a different cursor style.
- Rate limits (`429`), timeouts and `5xx` errors happen randomly.
- Sync tokens **expire** (Google Calendar returns `410 Gone`).
- One broken credential must not stop every other source.
- Re-running a sync must **not create duplicates**.

**Outcome:** a single API-triggered pipeline that syncs all sources in parallel, records exactly what happened per source, and resumes safely from the last checkpoint.

## 2. Goals and non-goals

| ✅ Goals | 🚫 Non-goals (current version) |
|---|---|
| Full sync on first run, incremental afterwards | Bi-directional sync (writing back to sources) |
| Cursor pagination for every source with page limits | Multi-tenant connection management |
| Classify errors and retry only the retryable ones | Durable background queue / worker fleet |
| Per-source failure isolation | Webhook ingestion routes (helpers exist, routes do not) |
| Idempotent writes: no duplicate raw records | Field-level change detection / versioned updates |
| Auditable runs: parent run + per-source child runs | UI dashboard |

## 3. Users

| Persona | Need | How the pipeline helps |
|---|---|---|
| **Ops engineer** | Trigger a sync and see what failed | `POST /api/v1/sync`, then `GET /api/v1/sync-runs/:runId` |
| **Data analyst** | Query consistent, normalised records | `normalized_data` table with one shape per entity type |
| **Platform / SRE** | Know whether the service and the database are up | `/health/live` and `/health/ready` probes |

## 4. Features

| Area | Feature |
|---|---|
| 🔌 Adapters | Common async-generator interface for HubSpot, Stripe and Google Calendar |
| 📄 Pagination | HubSpot `after`, Stripe `starting_after`, Google `pageToken` / `syncToken`; capped by `SYNC_MAX_PAGES` |
| ⏱️ Incremental sync | Checkpoint cursor + watermark per connection and object type, with an overlap window |
| 🔁 Retries | Exponential backoff with jitter, respects `Retry-After` |
| 🧯 Isolation | `Promise.allSettled` across sources; each source has its own run record |
| 🧾 Persistence | Raw records, normalised records, failed records, checkpoints, runs |
| 🔐 Security | Bearer admin key, rate limiting, security headers, body-size limit, Zod validation |
| 💓 Health | Liveness that works without the DB, and readiness that checks the DB |
| 📦 Delivery | Dockerfile, `docker-compose.yml`, `render.yaml` |

## 5. System architecture

```mermaid
flowchart LR
    Client["👤 Operator / curl"] -->|Bearer key| API

    subgraph Service["Fastify service (Node 22)"]
        API["Routes<br/>/api/v1/*  /health/*"]
        MW["Middleware<br/>auth · rate limit · headers · Zod · errors"]
        ORCH["SyncOrchestrator"]
        subgraph Adapters["Source adapters (async generators)"]
            HS["HubSpot"]
            ST["Stripe"]
            GC["Google Calendar"]
        end
        EC["Error classifier"]
        RT["Retry / backoff"]
        IW["Idempotent writer"]
        REPO["Prisma repositories"]
    end

    API --> MW --> ORCH
    ORCH --> HS & ST & GC
    HS & ST & GC --> EC --> RT
    HS & ST & GC --> IW --> REPO
    ORCH --> REPO
    REPO --> DB[("PostgreSQL")]

    HS -.HTTPS.-> HubSpotAPI["HubSpot CRM API"]
    ST -.HTTPS.-> StripeAPI["Stripe API"]
    GC -.OAuth2.-> GoogleAPI["Google Calendar API"]
```

### Deployment view

```mermaid
flowchart LR
    U["Internet"] --> R["Render Web Service<br/>Docker · 0.0.0.0:$PORT"]
    R -->|internal URL| P[("Render PostgreSQL")]
    R --> H["HubSpot"]
    R --> S["Stripe (test mode)"]
    R --> G["Google Calendar"]
    RHC["Render health check"] -->|/health/live| R
```

## 6. Working logic

### 6.1 One sync request, end to end

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant API as Fastify
    participant O as Orchestrator
    participant A as Adapter (per source)
    participant W as Idempotent writer
    participant DB as PostgreSQL

    Op->>API: POST /api/v1/sync (Bearer, Idempotency-Key)
    API->>API: verify key · rate limit · validate body
    API->>O: triggerSync(connections, options)
    O->>DB: create SyncRun (correlationId)
    par HubSpot / Stripe / Google, isolated with allSettled
        O->>DB: create SourceSyncRun
        O->>DB: get or create checkpoint
        alt no cursor and no watermark, or mode=full
            O->>A: fullSync(ctx)
        else
            O->>A: incrementalSync(checkpoint, ctx)
        end
        loop each page (≤ SYNC_MAX_PAGES)
            A-->>O: { records, nextCursor }
            O->>A: normalize(record)
            O->>W: writeBatch(normalized)
            W->>DB: skip existing externalId, insert new raw + normalized rows
        end
        O->>DB: advance checkpoint (cursor, watermark = now)
        O->>DB: SourceSyncRun = SUCCESS / FAILED
    end
    O->>DB: finalizeSyncRun (aggregate status)
    API-->>Op: runId
```

### 6.2 Choosing full or incremental sync

```mermaid
flowchart TD
    S(["Source sync starts"]) --> C["Load checkpoint<br/>(connection, objectType)"]
    C --> Q{"mode = full<br/>OR no cursor and no watermark?"}
    Q -- yes --> F["fullSync(): page from the beginning"]
    Q -- no --> I["incrementalSync(): from watermark − overlap<br/>or the stored sync token"]
    F --> P["Process pages"]
    I --> P
    P --> OK{"All pages OK?"}
    OK -- yes --> ADV["Advance checkpoint"]
    OK -- no --> ST{"Stale cursor?<br/>(e.g. Google 410)"}
    ST -- yes --> CLR["Clear checkpoint →<br/>next run does a full sync"]
    ST -- no --> FAIL["Mark source FAILED<br/>keep old checkpoint"]
```

The checkpoint **only advances after every page succeeds**. A crash in the middle of a run means the next run repeats work, which the idempotent writer absorbs, rather than skipping data.

### 6.3 Per-record handling

```mermaid
flowchart LR
    R["Raw record"] --> N{"normalize() ok?"}
    N -- no --> FR["failed_records<br/>(error + stack)"]
    N -- yes --> E{"externalId already stored<br/>for this connection and type?"}
    E -- yes --> SK["skipped++"]
    E -- no --> W["insert external_records<br/>+ normalized_data"]
```

## 7. Error classification and retries

| `ErrorType` | Typical signal | Retried? | Behaviour |
|---|---|:---:|---|
| `AUTH_FAILURE` | 401 / 403 from source | ❌ | Fail the source; other sources continue |
| `RATE_LIMITED` | 429 | ✅ | Wait for `Retry-After`, otherwise use backoff |
| `RETRYABLE` | 5xx, network error, timeout | ✅ | Exponential backoff with jitter |
| `PERMANENT` / `VALIDATION_ERROR` | other 4xx, bad payloads | ❌ | Record the failure; no endless loops |
| `STALE_CURSOR` | Google Calendar 410 | ❌ | Clear checkpoint; next run does a full sync |

**Backoff formula** (`src/sync/retry.ts`):

```text
if Retry-After header → wait that many seconds
delay  = base × 2^min(attempt, 5)          (base = SYNC_RETRY_BASE_DELAY_MS = 500 ms)
delay  = min(delay, SYNC_RETRY_MAX_DELAY_MS = 10 s)
delay ±= random jitter × delay × jitterFactor
delay  = max(100 ms, delay)
```

## 8. Data model

```mermaid
erDiagram
    SOURCE_CONNECTIONS ||--o{ SYNC_CHECKPOINTS : has
    SOURCE_CONNECTIONS ||--o{ EXTERNAL_RECORDS : stores
    SOURCE_CONNECTIONS ||--o{ FAILED_RECORDS : logs
    SOURCE_CONNECTIONS ||--o{ SOURCE_SYNC_RUNS : runs
    SYNC_RUNS ||--o{ SOURCE_SYNC_RUNS : contains
    EXTERNAL_RECORDS ||--o{ NORMALIZED_DATA : produces

    SOURCE_CONNECTIONS { string id PK
        string source
        string status
        string encrypted_credentials }
    SYNC_CHECKPOINTS { string connection_id FK
        string object_type
        string cursor
        datetime watermark }
    EXTERNAL_RECORDS { string connection_id FK
        string object_type
        string external_id
        json data }
    NORMALIZED_DATA { string source
        string entity_type
        json entity_data }
    SYNC_RUNS { string id PK
        string correlation_id
        string status
        json summary }
    SOURCE_SYNC_RUNS { string sync_run_id FK
        string source
        string mode
        string status
        int record_count }
    FAILED_RECORDS { string external_id
        string error_message
        int retry_count }
```

Key uniqueness rules: `(source, accountExternalId)` per connection, `(connectionId, objectType)` per checkpoint, and `(connectionId, objectType, externalId)` per raw record. The last rule is what makes re-runs duplicate-free. A `webhook_events` table is reserved for future webhook ingestion.

## 9. API reference

| Method | Path | Auth | Purpose |
|---|---|:---:|---|
| `GET` | `/health/live` | — | Process liveness (works even if the DB is down) |
| `GET` | `/health/ready` | — | Database readiness (`503` if the DB is unavailable) |
| `GET` | `/api/v1/status` | — | Version, environment, uptime |
| `POST` | `/api/v1/sync` | 🔒 | Run enabled source syncs |
| `GET` | `/api/v1/sync-runs` | 🔒 | List recent runs (`?limit=`) |
| `GET` | `/api/v1/sync-runs/:runId` | 🔒 | One run with its per-source results |
| `GET` | `/api/v1/records` | 🔒 | Inspect a specific external record |

```bash
curl "$BASE_URL/health/live"
curl "$BASE_URL/health/ready"

curl -X POST "$BASE_URL/api/v1/sync" \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Idempotency-Key: demo-$(date +%s)"

curl "$BASE_URL/api/v1/sync-runs?limit=10" \
  -H "Authorization: Bearer $ADMIN_API_KEY"
```

Full details: [doc/API.md](doc/API.md).

> Never put the real admin key in this README, a demo description or a recorded terminal command.

## 10. Security

| Control | Detail |
|---|---|
| Admin auth | Bearer API key (≥ 32 chars) on all `/api/v1/*` operations routes; missing → `401`, wrong → `403` |
| Rate limiting | `RATE_LIMIT_MAX` (100) requests per `RATE_LIMIT_WINDOW_MS` (60 s), per process |
| Headers | Security headers middleware on every response |
| Input | Zod validation of environment and request bodies; 1 MB body limit |
| Credentials | `CREDENTIAL_ENCRYPTION_KEY` for encrypted stored credentials; `.env` never committed |
| Webhooks | Signature verification helpers ready for future routes |

## 11. Functional requirements

| ID | Requirement | Status |
|---|---|:---:|
| F1 | Sync HubSpot contacts | ✅ |
| F2 | Sync Stripe customers, payment intents and events | ✅ |
| F3 | Sync Google Calendar events (OAuth refresh token) | ✅ |
| F4 | Full sync first, incremental after, via persisted checkpoints | ✅ |
| F5 | Paginate with bounded page counts and timeouts | ✅ |
| F6 | Classify errors; retry only retryable ones | ✅ |
| F7 | Isolate failures per source | ✅ |
| F8 | Store raw, normalised and failed records | ✅ |
| F9 | Record parent and per-source run history | ✅ |
| F10 | Authenticated operations API + health probes | ✅ |
| F11 | Persist `Idempotency-Key` as a unique job key | ⏳ |
| F12 | Webhook ingestion and replay | ⏳ |

## 12. Non-functional requirements

| Category | Target |
|---|---|
| Reliability | No checkpoint advance on partial failure; duplicate-safe re-runs |
| Observability | Pino structured logs with run ID and correlation ID; per-source counts and durations |
| Performance | Page size 50 (Google 100); request timeout 10 s; max 1,000 pages per source run |
| Availability | Liveness independent of the DB, so Render doesn't restart a healthy process during a DB blip |
| Portability | Docker image on Node 22; listens on `0.0.0.0:$PORT` |

## 13. Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 22, TypeScript |
| HTTP | Fastify 5, undici |
| Data | Prisma ORM 6, PostgreSQL 15+ |
| Validation | Zod 4 |
| Logging | Pino, pino-http |
| Tests | Vitest |
| Delivery | Docker, docker-compose, Render (`render.yaml`) |

## 14. Project structure

```text
src/
├── server.ts / app.ts           Fastify bootstrap
├── config/env.ts                Zod-validated environment
├── routes/sync.routes.ts        /api/v1/* endpoints
├── middleware/                  error handler, rate limit, validation, security headers
├── security/                    admin auth, webhook signature verification
├── sync/
│   ├── orchestrator.ts          parallel, isolated source runs + checkpoints
│   ├── adapters/                base, hubspot, stripe, google-calendar
│   ├── error-classifier.ts      RETRYABLE / RATE_LIMITED / AUTH_FAILURE / PERMANENT / STALE_CURSOR …
│   ├── retry.ts                 backoff + jitter + Retry-After
│   └── idempotent-writer.ts     duplicate-safe batch writes
├── db/repositories/             checkpoint, external, normalised, failed, run, webhook
└── observability/logger.ts
prisma/schema.prisma             data model
tests/unit/                      error classifier, rate limit
doc/                             architecture, API, deployment, setup, AI disclosure
```

## 15. Run locally

**Requirements:** Node.js 22, npm, PostgreSQL 15+ (local, Docker or hosted).

```bash
git clone https://github.com/vaibhavmasaye/remoteJobAssignment.git
cd remoteJobAssignment
npm ci
cp .env.example .env
```

Minimum `.env`:

```dotenv
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
ADMIN_API_KEY=a-random-secret-with-at-least-32-characters
CREDENTIAL_ENCRYPTION_KEY=another-random-value-with-at-least-32-characters
```

Source credentials (add only the ones you want to run):

```dotenv
HUBSPOT_ACCESS_TOKEN=...
STRIPE_SECRET_KEY=sk_test_...
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REFRESH_TOKEN=...
```

```bash
npm run db:push      # create / update schema
npm run dev          # start on :3000 (PORT=3001 npm run dev if busy)
curl http://localhost:3000/health/live
curl http://localhost:3000/health/ready
```

Other commands: `npm run build`, `npm test`, `npm run type-check`, `npm run lint`, `npm run db:studio`. A `docker-compose.yml` and `setup-local.sh` are also included; see [doc/LOCAL_SETUP.md](doc/LOCAL_SETUP.md).

## 16. Deploy on Render

1. Create a free Render PostgreSQL database.
2. Create a **Web Service** from this repo and choose **Docker** (`./Dockerfile`, context `.`).
3. Set the health-check path to `/health/live`.
4. Add the variables from `.env.example`. Use the internal DB URL for `DATABASE_URL` when both services share a region.
5. Run `npm run db:push` once against the Render DB from a trusted machine, or set it as the pre-deploy command.
6. Deploy and confirm both `/health/live` and `/health/ready`.

Rotate any credential that has ever appeared in code, logs, screenshots or Git history. More in [doc/DEPLOYMENT.md](doc/DEPLOYMENT.md).

## 17. Testing and verification

```text
Prisma schema validation: passed
TypeScript build: passed
Unit tests: 51 passed (error classification, rate limiting)
```

Live check on 29 July 2026 (IST): `/health/live`, `/health/ready` and `/api/v1/status` returned 200. `/api/v1/sync-runs` without credentials returned the expected 401. The authenticated sync trigger still needs to be recorded after the latest deploy.

### Edge cases covered

- Missing or invalid bearer → `401` / `403`
- `429` and transient `5xx`/network errors → retried with backoff
- Permanent client errors → not retried indefinitely
- Google `410` stale sync token → checkpoint cleared, full sync next time
- Failure in one source → stored on that source run; others still complete
- Page limits and timeouts stop runaway integrations
- Repeated external IDs → skipped, no duplicate raw records
- DB down → `/health/live` still 200, `/health/ready` 503

## 18. Tradeoffs, limitations and roadmap

| Current tradeoff | Production next step |
|---|---|
| `prisma db push` for simple free-tier deploys | Reviewed migrations + `prisma migrate deploy` |
| Jobs run inside the web process | Durable queue (BullMQ / pg-boss) with workers |
| One configured connection per source | Multi-tenant connections with encrypted credential storage |
| In-memory rate limiter (per process) | Redis-backed shared limiter |
| `Idempotency-Key` echoed only | Persist as a unique job key |
| Existing external IDs are skipped | Content hash / version comparison to update changed records |
| Unit tests only | Contract and integration tests against sandbox accounts |
| Webhook helpers only | Webhook routes with durable replay |

```mermaid
timeline
    title Roadmap
    Now : Paginated full + incremental sync
        : Error classification, retries, isolation
        : Render deploy with health probes
    Next : Persisted idempotency keys
         : Queue + worker for long jobs
         : Prisma migrations
    Later : Webhook ingestion + replay
          : Multi-tenant connections
          : Change detection by content hash
```

## 19. Submission links and demo

- Live API: https://remotejobassignment.onrender.com
- Health check: https://remotejobassignment.onrender.com/health/live
- Demo video (maximum five minutes): **TODO: add public video URL**
- GitHub repository: https://github.com/vaibhavmasaye/remoteJobAssignment
- AI chat history/export: **TODO: add the shared Codex/ChatGPT conversation URL**

> Do not submit until the `TODO` entries above are replaced.

**Five-minute demo outline**

1. **0:00–0:35:** problem and architecture (this README).
2. **0:35–1:05:** Render service, `/health/live`, `/health/ready`.
3. **1:05–2:45:** `POST /api/v1/sync`, then `/api/v1/sync-runs/:runId` with per-source results.
4. **2:45–3:40:** protected call without a token → `401`; optionally one bad source credential while the others succeed.
5. **3:40–4:30:** checkpoints, error classification, failed records, stale-token handling.
6. **4:30–5:00:** tradeoffs and next steps.

Record in an incognito window and hide the Render Environment page.

## 20. References and AI disclosure

**Primary sources:** [Render Docker](https://render.com/docs/docker) · [Render web services](https://render.com/docs/web-services) · [Render health checks](https://render.com/docs/health-checks) · [Prisma schema](https://docs.prisma.io/docs/orm/prisma-schema/overview) · [Prisma db push](https://www.prisma.io/docs/cli/db/push) · [Fastify hooks](https://fastify.dev/docs/latest/Reference/Hooks/) · [HubSpot Contacts API](https://developers.hubspot.com/docs/api-reference/latest/crm/objects/contacts/guide) · [Stripe pagination](https://docs.stripe.com/api/pagination?lang=curl) · [Google Calendar incremental sync](https://developers.google.com/workspace/calendar/api/guides/sync) · [Node.js releases](https://nodejs.org/en/about/previous-releases)

No Stack Overflow answer or copied blog implementation was required.

**AI usage:** AI tools (Claude, OpenAI Codex/ChatGPT) were used substantially for requirements analysis, code generation, debugging, the Prisma migration, Render troubleshooting, tests and documentation. Every change was reviewed through local builds, Prisma validation, unit tests, Git diffs and deployment logs. Details: [doc/AI_DISCLOSURE.md](doc/AI_DISCLOSURE.md).

## License

ISC
