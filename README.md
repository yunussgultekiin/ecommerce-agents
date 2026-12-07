# LangGraph E-Commerce Growth Agents

A multi-agent platform that automates competitor research, pricing, SEO listing content and product image generation for e-commerce sellers, built with LangGraph and Google Gemini 2.5 and deployed on Google Cloud Run.

> Developed as part of **BTK Hackathon 2026**, organized jointly by **BTK Akademi**, **Türkiye Girişimcilik Vakfı (TGVF)** and **Google Turkey**.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Highlights

- **Two LangGraph workflows.** A rival analysis graph and an SEO and image graph, with parallel fan-out inside each.
- **Microservice backend.** API gateway, auth, task, quota, broker and agent services, each on its own Cloud Run instance.
- **Asynchronous execution.** Redis task queue, retry with exponential backoff, live progress reporting and cancellation.
- **RAG-augmented SEO.** Platform-specific listing content grounded in a ChromaDB store of e-commerce SEO rules.
- **Automated CI/CD.** Per-service GitHub Actions deployments with keyless Workload Identity Federation.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Services](#services)
- [AI Layer](#ai-layer)
- [Data Flow](#data-flow)
- [Infrastructure and Cloud](#infrastructure-and-cloud)
- [CI/CD Pipeline](#cicd-pipeline)
- [Security](#security)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Development Process](#development-process)
- [License](#license)

## Overview

E-commerce sellers on platforms like **Trendyol**, **Amazon** and **Hepsiburada** spend a lot of time manually researching competitors, writing product titles and descriptions, and working out competitive pricing. Synapse automates all of this end to end with a multi-agent AI system.

A seller submits their product information (title, category, brand, target platform). The platform then runs two sequential AI workflows.

### 1. Rival Analysis Workflow

- **Competitor discovery.** Finds real competitor products on the target platform that match the seller's product.
- **Competitor research.** Deep-dives into each competitor: price, ratings, review count, key features and images.
- **Sentiment analysis.** Extracts positive and negative customer sentiment from competitor reviews.
- **Trend analysis.** Identifies market trends and seasonal demand patterns in the product category.
- **Market gap analysis.** Detects unmet customer needs that competitors fail to address.
- **Smart pricing.** Calculates an optimal price range and recommends a pricing strategy based on competitor overlap.

### 2. SEO and Image Workflow

Runs in parallel:

- **SEO optimizer.** Generates platform-specific listing content (title, description, bullet points, tags, meta keywords) in the selected tone (`casual`, `professional` or `premium`), augmented by a ChromaDB RAG store of e-commerce SEO best practices.
- **Image generation.** Generates a studio-quality white-background product image with Gemini, removes the background via the RemoveBG API, composites it onto a platform-sized canvas and uploads it to Google Cloud Storage.

Everything runs asynchronously on a task queue. The seller watches real-time progress in the browser and receives a full analytics dashboard when the analysis completes.

## Architecture

```mermaid
flowchart TD
    frontend["Frontend (Next.js 14)<br/>Port 3000 · SSR + client-side polling"]
    gateway["API Gateway (FastAPI)<br/>Port 8000 · JWT validation · CORS · SlowAPI rate limiting<br/>/auth → Auth · /analyze → Task + Quota · /upload → GCS"]
    auth["Auth Service :8001<br/>Cloud SQL + JWT"]
    task["Task Service :8002<br/>Cloud SQL + Memorystore"]
    quota["Quota Service :8003<br/>Memorystore · atomic Lua"]
    broker["Broker Worker :8004<br/>BLPOP · retry · exponential backoff"]

    subgraph agent["Agent Worker :8005 · Gemini 2.5 · ChromaDB RAG · GCS upload"]
        rival["Rival Graph (LangGraph)<br/>discover → research → sentiment ‖ trends<br/>→ market_gap ‖ pricing → finalize"]
        seo["SEO Graph (LangGraph)<br/>generate_seo ‖ generate_image → finalize"]
        rival -->|rival_json| seo
    end

    frontend -->|HTTPS| gateway
    gateway --> auth
    gateway --> task
    gateway --> quota
    task -->|push to Redis task queue| broker
    broker -->|HTTP POST /run| agent
```

Every service is a separate **Google Cloud Run** instance connected through a **VPC Connector** for private network communication.

## Services

### API Gateway (Port 8000)

The single public entry point for the entire platform. Every external HTTP request passes through here.

**Responsibilities:**

- **JWT middleware.** Validates Bearer tokens on every protected route by calling the Auth Service's internal `/validate` endpoint.
- **CORS middleware.** Allows the frontend origin and rejects all other cross-origin requests.
- **SlowAPI rate limiting.** Redis-backed token-bucket rate limiting to prevent API abuse.
- **`/analyze`.** Checks the quota (Quota Service), creates a task record (Task Service), pushes the task payload to the Redis queue and returns `task_id` to the caller.
- **`/analyze/{task_id}`.** Proxies task status and result retrieval from the Task Service.
- **`/auth`.** Reverse proxy to the Auth Service for login and registration.
- **`/upload`.** Generates Google Cloud Storage presigned URLs for multipart file uploads and handles `aiofiles` streaming.
- **`/health`.** Pings all downstream services and returns the aggregated health status.

**Technical choices:**

- `httpx.AsyncClient` with configurable timeout and connection pooling for all downstream calls.
- `slowapi` chosen over a custom middleware for FastAPI-native integration with a Redis backend.
- Token validation is a call to the Auth Service per request, with no shared secret lookup, which keeps the gateway stateless.

### Auth Service (Port 8001)

User identity and token management.

**Endpoints:**

- `POST /register`: creates a user with a bcrypt-hashed password (controllable via `REGISTRATION_ENABLED`).
- `POST /login`: validates credentials and returns an access token (30 min) and a refresh token (7 days).
- `POST /refresh`: exchanges a refresh token for a new access token.
- `POST /internal/validate`: called by the API Gateway; validates a token and returns the `user_id` claim.

**Technical choices:**

- `SQLAlchemy 2.x` async ORM with the `asyncpg` driver for fully non-blocking database I/O.
- `Alembic` for schema migrations, which run automatically on service startup.
- `PyJWT` with HS256. RS256 was considered, but the added operational complexity (key rotation, JWKS endpoint) was not justified for hackathon scope.
- `bcrypt` with work factor 12 for password hashing.
- In production, database connections go through `cloud-sql-python-connector` with IAM-based authentication, so there is no password in the connection string.

### Task Service (Port 8002)

Owns the full lifecycle of analysis tasks and stores their results.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running
    running --> completed
    running --> failed
    running --> cancelled
```

**Key design decisions:**

- Tasks are identified by UUIDs generated at creation time. The API Gateway returns this ID to the frontend immediately so it can begin polling.
- The task `payload` (all user input) is stored as JSONB in PostgreSQL, with no separate input tables.
- `seo_tone` is a first-class field on the task (`casual | professional | premium`) because it influences downstream SEO generation and is needed at multiple steps.
- `TaskResult` is a separate table (one-to-one with `Task`). This allows the main task table to be queried cheaply for status without loading large JSON result blobs.
- Progress is reported through two channels at once: `HSET task_progress:{task_id}` in Redis (for polling) and `PUBLISH progress:{task_id}` (for future WebSocket support).
- `PATCH /tasks/{id}/status` returns 409 if the task is already in a terminal state. The Broker Worker handles this gracefully by logging and continuing.

### Quota Service (Port 8003)

Per-user daily analysis quota enforcement.

**How it works:**

- On every `POST /analyze`, the API Gateway calls `POST /quota/check` before touching the task queue.
- The Quota Service runs a **Lua script** on Redis that atomically increments `quota:{user_id}`, sets an 86400-second TTL if the key is new and checks the value against `QUOTA_LIMIT`.
- If the limit is exceeded, it returns 429, and the API Gateway surfaces this to the frontend with a human-readable message.
- Lua is mandatory here: a non-atomic `INCR` + `EXPIRE` sequence would create a race condition under concurrent requests from the same user.

**Configuration:**

- `QUOTA_LIMIT`: default 10, easily raised for demo purposes.
- `QUOTA_TTL_SECONDS`: default 86400 (rolling 24-hour window per user).

### Broker Worker (Port 8004)

The asynchronous task dispatcher. It bridges the Redis queue to the Agent Worker with retry logic.

**Consumer loop:**

1. Runs a blocking `BLPOP` on `task_queue` in a **dedicated daemon thread**, which prevents the blocking call from interfering with the FastAPI event loop.
2. On receiving a message, it deserializes the JSON and calls `AgentClient.run(task_id, payload)`, which fires `POST /run` to the Agent Worker.
3. The Agent Worker responds with 202 Accepted, and the broker updates the Task Service to `running`.
4. If the Agent Worker returns 5xx or times out, it spawns a separate retry thread with **exponential backoff**: `delay = base_delay * 2^attempt` (default 2 s, 4 s, 8 s).
5. Retry state (attempt count, last error) is persisted in PostgreSQL and survives broker restarts.
6. After `MAX_RETRY_COUNT` (3) is exhausted, it calls the Task Service to mark the task `failed`.

**Why a dedicated thread for `BLPOP`:** `redis-py`'s blocking commands cannot be used inside an asyncio event loop without wrapping. Running `BLPOP` in a thread avoids `asyncio.run_in_executor` overhead and keeps the consumer code straightforward.

### Agent Worker (Port 8005)

The AI execution engine. It runs the LangGraph workflows and calls Google Gemini. See [AI Layer](#ai-layer) for full detail.

### Frontend (Port 3000)

A Turkish-localized Next.js 14 application.

**Page map:**

| Route | Purpose |
|---|---|
| `/` | Landing page: animated feature showcase, CTA |
| `/login` | JWT login form |
| `/register` | User registration |
| `/dashboard` | Overview of recent analyses |
| `/dashboard/analyze` | New analysis form (product info, platform, tone) |
| `/dashboard/analyze/[taskId]/progress` | Real-time progress tracking |
| `/dashboard/result/[taskId]` | Full result dashboard with charts |
| `/dashboard/history` | Paginated past analyses |

**Technical choices:**

- **Next.js 14 App Router.** Server components for the initial page load and client components for interactive parts, which avoids full SPA overhead.
- **Zustand.** Minimal global state (auth token, user info), chosen over Redux for its zero-boilerplate API.
- **shadcn/ui and Radix UI.** Accessible, headless component primitives styled with Tailwind CSS, much faster to customize than a pre-styled library.
- **Framer Motion.** Page transitions and micro-animations on the landing page and progress screen.
- **react-hook-form and zod.** Schema-driven form validation; the same zod schemas are reused for TypeScript types.
- **Polling vs. WebSocket.** The frontend polls `GET /tasks/{id}` every 2 seconds for progress updates. WebSocket was intentionally skipped: it would require a persistent connection layer in Cloud Run (which has request-based billing) and adds infrastructure complexity without a significant UX difference at this scale.
- **axios interceptor.** Transparently refreshes the access token on 401 responses and retries the original request.

## AI Layer

### LangGraph State Machines

Both workflows are implemented as LangGraph `StateGraph` instances. The state is a Python `TypedDict` that accumulates data across nodes, with no shared mutable state and no side-channel communication.

Every node is wrapped by `NodeRunner`, a lightweight middleware that:

1. Checks the Redis key `cancelled:{task_id}` before the node executes. If it is present, it returns `{"cancelled": True}` immediately and the graph routes to `END`.
2. Reports `(step_name, "running", pct%)` to Redis before invoking the node function.
3. Reports `(step_name, "completed", pct%)` after the node function returns successfully.

Progress events are written to two Redis structures at once:

- `HSET task_progress:{task_id}`: durable hash for late-joining pollers.
- `PUBLISH progress:{task_id}`: pub/sub channel for future real-time clients.

### Rival Graph

```mermaid
flowchart TD
    start([START])
    discover["discover_competitors · 10%<br/>Gemini 2.5 Flash Lite<br/>Input: platform, category, product title, brand<br/>Output: competitor names with similarity scores"]
    research["research_competitors · 25%<br/>Gemini 2.5 Flash Lite (parallelized per competitor)<br/>Input: competitor_names list<br/>Output: per-competitor price, rating, review_count, features, images<br/>Filter: relevance tiers (PRIMARY ≥ threshold, SECONDARY fallback, top-N emergency)"]
    sentiment["analyze_sentiment · 40%<br/>Gemini 2.5 Flash<br/>Positive / negative themes from competitor reviews"]
    trends["analyze_trends · 40%<br/>Gemini 2.5 Flash<br/>Category trend signals, seasonality, demand patterns"]
    gap["market_gap · 72%<br/>Gemini 2.5 Flash<br/>Unmet customer needs, opportunity areas"]
    pricing["pricing · 72%<br/>Optimal price range<br/>Competitor overlap scoring"]
    finalize["finalize · 55%<br/>Assembles the complete rival_json<br/>Hands off state to the SEO Graph"]
    stop([END])

    start --> discover --> research
    research --> sentiment
    research --> trends
    sentiment --> gap
    sentiment --> pricing
    trends --> gap
    trends --> pricing
    gap --> finalize
    pricing --> finalize
    finalize --> stop
```

**Parallel execution.** `analyze_sentiment` and `analyze_trends` run as a parallel fan-out (LangGraph handles the join). Similarly, `market_gap` and `pricing` run in parallel. This halves latency for these two phases.

**Relevance filtering in research.** After each competitor is researched, results are sorted by the `similarity_score` from the discovery step. The agent applies a primary threshold first, then a secondary threshold, and as a last resort takes the top N. This ensures that low-relevance competitors do not dilute the analysis.

### SEO Graph

```mermaid
flowchart TD
    start([START])
    seo["generate_seo · 80%<br/>Gemini 2.5 Flash<br/>Input: rival_json, seo_tone, ChromaDB top-6 RAG<br/>Output: title, description, bullets, tags, meta"]
    image["generate_image · 90%<br/>Gemini 2.5 Flash (image)<br/>Input: product title<br/>1. generate studio image<br/>2. remove background (RemoveBG)<br/>3. composite on platform canvas<br/>4. upload to GCS → signed URL"]
    finalize["finalize · 100%<br/>Merges seo_output + generated_image_url<br/>Saves the complete result to the Task Service"]
    stop([END])

    start --> seo
    start --> image
    seo --> finalize
    image --> finalize
    finalize --> stop
```

### Agent Tools

**Rival agent tools:**

| Tool | Model | Purpose |
|---|---|---|
| `competitor_discovery` | `gemini-2.5-flash-lite` | Identifies real competitors on the target platform; returns names with similarity scores |
| `competitor_research` | `gemini-2.5-flash-lite` | Structured deep-dive per competitor; run concurrently |
| `sentiment_analysis` | `gemini-2.5-flash` | Classifies positive / negative themes from reviews; surfaces top pain points and praised features |
| `trend_analysis` | `gemini-2.5-flash` | Extracts demand trends, seasonal patterns and emerging opportunities in the category |
| `market_gap_analyzer` | `gemini-2.5-flash` | Identifies gaps between what customers want and what competitors offer |
| `smart_pricing_engine` | `gemini-2.5-flash` | Suggests an optimal price band, discounting strategy and pricing recommendations based on competitor overlap |

**Model selection rationale.** Discovery and research are high-volume, structured extraction tasks with relatively simple prompts, so `gemini-2.5-flash-lite` gives the best cost / speed trade-off. The analytical nodes (sentiment, trends, gap, pricing) need deeper reasoning and produce JSON that feeds later nodes, so `gemini-2.5-flash` is used to maximize output quality.

All Gemini calls set `response_mime_type: "application/json"` and include JSON schema constraints in the prompt. Raw JSON parsing is used throughout, with no LangChain output parsers.

**SEO optimizer:**

- `gemini-2.5-flash` with `ChromaDB` RAG.
- A curated collection of e-commerce SEO rules is stored as chunks in ChromaDB (`CHROMA_COLLECTION_NAME=seo_chunks`).
- At runtime, the top-K (`CHROMA_TOP_K=6`) most relevant chunks are retrieved based on the product category and platform and injected into the system prompt.
- Platform-specific constraints (title character limits, bullet count, tag policies) are enforced through `json_prompt_rules.py`. Each platform has its own JSON schema that the model must fill.
- The output tone is controlled by the `seo_tone` parameter in the task payload.

**Image generation pipeline:**

```mermaid
flowchart TD
    gen["Gemini image generation<br/>Prompt: '{product_title} product on white background,<br/>studio lighting, professional e-commerce photo'<br/>Output: PIL Image (RGBA)"]
    bg["RemoveBG API (background_removal.py)<br/>Sends raw image bytes, receives a mask-applied PNG<br/>Falls back to the Gemini-generated image if RemoveBG fails"]
    canvas["Platform canvas composition (utils_image.py)<br/>Trendyol: 1200 × 1800 px, product at 78% of canvas height<br/>Amazon: 1600 × 1600 px, product at 76% of canvas height<br/>Hepsiburada: 1200 × 1200 px, product at 76% of canvas height<br/>Transparent padding cropped (4% margin preserved), product centered on white canvas"]
    gcs["Google Cloud Storage upload<br/>UUID-based filename in the configured GCS_BUCKET<br/>Returns a signed URL included in the task result JSON"]
    result["Task result"]

    gen --> bg --> canvas --> gcs --> result
```

**Image generation note.** Variant-based image selection (`select_variant()`) is currently inactive. `gemini-2.5-flash-image` does not fully support the structured generation constraints this feature requires, so the image pipeline bypasses variant selection and generates from the base product title. The `select_variant()` logic was also coupled to `competitor_variant_overlap` data from the pricing step, which depended on variant-aware tooling that was removed during development. The function is retained in the codebase for future development if variant support is revisited.

### Cancellation Mechanism

When a user cancels a running analysis:

1. The API Gateway writes `SET cancelled:{task_id} 1 EX 3600` to Redis.
2. Before each node executes, `NodeRunner` checks `EXISTS cancelled:{task_id}`.
3. If the key exists, the node function is skipped and `{"cancelled": True, "status": "cancelled"}` is returned.
4. The `_cancel_or()` conditional edge sees `cancelled=True` and routes to `END`.
5. `WorkflowErrorHandler` calls the Task Service with `status=cancelled`.
6. The frontend receives `status=cancelled` on the next poll and redirects to the dashboard.

### Inter-Service Authentication

All service-to-service HTTP calls use the shared `InternalHttpClient` (`services/shared/`):

- Issues JWTs with an `iss="internal-service"` claim, distinguishable from user tokens at validation time.
- **Token caching** with a 5-minute TTL and a 30-second pre-expiry refresh buffer, which minimizes JWT generation overhead on high-frequency inter-service calls.
- `asyncio.Lock` prevents concurrent refresh races in async contexts.
- A sync variant exists for the Broker Worker, which uses `threading` rather than asyncio.

## Data Flow

End-to-end flow of a new analysis request:

1. The user submits the form.
2. **API Gateway:**
   - validates the JWT (Auth Service `/internal/validate`)
   - checks the quota (Quota Service → Redis Lua atomic increment)
   - creates a task record (Task Service → Cloud SQL)
   - pushes `{task_id, payload}` to the Redis `task_queue` (`RPUSH`)
   - returns `{task_id}` to the frontend
3. The frontend starts polling `GET /tasks/{task_id}` every 2 seconds.
4. **Broker Worker** (background thread):
   - `BLPOP task_queue` receives the message
   - `PATCH /tasks/{id}/status` → `running` (Task Service)
   - `POST /run` to the Agent Worker
5. **Agent Worker** (async):
   - runs the Rival Graph (LangGraph); each node checks for cancellation, reports progress, executes the Gemini call and updates progress; `sentiment ‖ trends` and then `gap ‖ pricing` run in parallel
   - passes `rival_json` to the SEO Graph
   - the SEO Graph runs `generate_seo ‖ generate_image` in parallel: `generate_seo` uses ChromaDB RAG and Gemini for structured listing content, and `generate_image` runs Gemini → RemoveBG → canvas → GCS upload
6. **Agent Worker finalizes:**
   - `POST /tasks/{id}/result` (Task Service → Cloud SQL)
   - `PATCH /tasks/{id}/status` → `completed`
7. The frontend receives `status=completed` on the next poll and navigates to `/dashboard/result/{taskId}`.

## Infrastructure and Cloud

### Google Cloud Services

| Service | Purpose |
|---|---|
| **Cloud Run** | Serverless container hosting for all 7 services; scales to zero when idle |
| **Cloud SQL (PostgreSQL 15)** | Managed relational database used by the Auth, Task and Broker services |
| **Memorystore (Redis 7)** | Fully managed Redis: task queue, quota counters, progress events, cancellation signals |
| **Google Cloud Storage (GCS)** | Generated product image storage; returns signed URLs included in task results |
| **Artifact Registry (GAR)** | Private Docker image registry; all service images tagged with the commit SHA and `latest` |
| **VPC Connector** | Private network bridge between Cloud Run services and Memorystore / Cloud SQL |
| **Workload Identity Federation** | Keyless GitHub Actions → GCP authentication (no service account JSON files) |
| **Vertex AI / Gemini API** | Gemini 2.5 Flash and Flash-Lite model inference |

### Cloud SQL

- PostgreSQL 15 managed instance.
- The Auth and Task services connect via `cloud-sql-python-connector` with IAM authentication, so there are no plaintext passwords in connection strings.
- The Broker Worker uses `psycopg2` (synchronous) with the same Cloud SQL connector.
- Alembic migrations run automatically at service startup using the `DATABASE_URL` environment variable injected at deploy time.

### Memorystore (Redis)

- Fully managed Redis 7 instance within the VPC.
- Replaces self-hosted Redis entirely in production; there is no Redis container in Cloud Run.
- Used for the task queue (`RPUSH` / `BLPOP`), quota counters (atomic Lua), progress reporting (`HSET` + `PUBLISH`) and cancellation signals (`SET` with TTL).
- Accessible from Cloud Run only through the VPC Connector, not publicly reachable.

### Cloud Storage

- The bucket is configured via the `GCS_BUCKET` environment variable.
- The Agent Worker authenticates via the Cloud Run service account's IAM role, with no API key in the code.
- Generated images are uploaded with the `google-cloud-storage` SDK; the object name is a UUID to avoid collisions.
- Presigned (time-limited) URLs are returned to the frontend for direct image loading.

### Artifact Registry

- The repository hosts Docker images for all 7 services.
- Images are tagged with both `github.sha` (immutable, used in Cloud Run deployments) and `latest` (human-friendly reference).
- GAR is in the same region as Cloud Run to minimize image pull latency.
- Access is controlled via IAM: the GitHub deploy service account has `roles/artifactregistry.writer`, and the Cloud Run runtime service account has `roles/artifactregistry.reader`.

### IAM Service Accounts

Each Cloud Run service runs under a **dedicated service account** with only the permissions it needs:

| Service | Service account | Key permissions |
|---|---|---|
| API Gateway | `api-gateway-sa` | `run.invoker` on downstream services |
| Auth Service | `auth-service-sa` | `cloudsql.client` |
| Task Service | `task-service-sa` | `cloudsql.client` |
| Broker Worker | `broker-worker-sa` | `cloudsql.client`, `run.invoker` on Agent Worker |
| Agent Worker | `agent-worker-sa` | `storage.objectAdmin` on the GCS bucket, `aiplatform.user` (Gemini) |
| Quota Service | `quota-service-sa` | Memorystore access via VPC |
| Frontend | `frontend-sa` | `run.invoker` on API Gateway |

This least-privilege setup means a compromise of one service cannot escalate to control other GCP resources.

## CI/CD Pipeline

The platform has a **fully automated, end-to-end CI/CD pipeline** on GitHub Actions. Every push to the `main` branch triggers service-specific deploy workflows, and no manual deployment steps are required.

### Workflow Triggers

Each service has its own workflow file that triggers on:

- a push to the `main` branch **with changes in the service's directory** (path filtering)
- a manual `workflow_dispatch` for on-demand redeployment

Pushing a change to `services/agent-worker/` therefore redeploys only the Agent Worker; other services are untouched.

### Deployment Steps

For each service:

1. `actions/checkout@v4`
2. `google-github-actions/auth@v2` with Workload Identity Federation (OIDC token, no JSON key file)
3. `gcloud auth configure-docker {GAR_LOCATION}-docker.pkg.dev`
4. Multi-stage `docker build`, tagged `IMAGE:${{ github.sha }}` and `IMAGE:latest`
5. `docker push` of both tags to Artifact Registry
6. `gcloud run deploy` with:
   - `--image IMAGE:${{ github.sha }}` (immutable pinned tag)
   - `--region`, `--project`, `--service-account`
   - `--vpc-connector` (private Memorystore / SQL access)
   - `--set-env-vars` (all secrets injected from GitHub Secrets)
   - traffic immediately shifted to the new revision
7. A deployment summary, including the live Cloud Run service URL, is written to the GitHub Actions job summary.

### Workload Identity Federation

GitHub Actions authenticates to GCP without any JSON service account key files:

- A **Workload Identity Pool** is configured in GCP with a GitHub OIDC provider.
- The pool is bound to the deploy service account via a condition on the `repository` claim.
- `google-github-actions/auth@v2` exchanges the GitHub OIDC token for a short-lived GCP access token at runtime.
- No long-lived credentials are stored anywhere, and rotation is automatic.

### Bootstrap Deploy

`deploy-all.yml` is a manually triggered workflow that builds and deploys all 7 services sequentially. It is used for first-time setup or full platform resets.

## Security

### Secrets Management

**No sensitive values exist anywhere in the codebase.** All secrets are stored in **GitHub Actions Secrets** and injected as environment variables at deploy time via `--set-env-vars` in `gcloud run deploy`.

Secrets stored in GitHub include:

- `JWT_SECRET_KEY`: HMAC signing key for user tokens
- `REMOVEBG_API_KEY`: RemoveBG background removal API
- `GCP_PROJECT_ID`, `GCP_REGION`, `GAR_LOCATION`, `GAR_REPO`: GCP targeting
- `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT`: CI authentication
- `REDIS_URL`, `DATABASE_URL`: infrastructure connection strings
- all Gemini model names, ChromaDB configuration and the GCS bucket name
- Cloud SQL connection parameters

In-flight secrets never touch the filesystem; they live only as Cloud Run environment variables accessible to the running container.

### Additional Measures

- **Non-root Docker containers.** All Python service Dockerfiles create and switch to a non-root `appuser`.
- **Private networking.** Memorystore and Cloud SQL are not publicly accessible; they are reachable only via the VPC Connector from within Cloud Run.
- **Service isolation.** Each Cloud Run service has its own service account with minimal IAM roles, and no service can impersonate another.
- **Internal JWT claims.** Inter-service calls use `iss="internal-service"` tokens; user tokens are never forwarded between services.
- **SlowAPI rate limiting.** The API Gateway blocks brute-force and scraping attempts.
- **Atomic quota operations.** Lua scripts in the Quota Service prevent race conditions in concurrent quota checks.

## Tech Stack

### Backend

| Category | Technology | Notes |
|---|---|---|
| Language | Python 3.12 | All backend services |
| Web framework | FastAPI | API Gateway, Auth, Task, Quota, Broker |
| ASGI server | Uvicorn | Production-grade, async |
| Agent HTTP server | aiohttp | Agent Worker (avoids FastAPI overhead for long-running tasks) |
| AI orchestration | LangGraph | `StateGraph`-based workflow management |
| AI models | Google Gemini 2.5 Flash / Flash-Lite / Image | All inference via Vertex AI |
| Gemini SDK | `google-genai` | Direct SDK, not LangChain's wrapper |
| Vector database | ChromaDB | Local persistent store pre-warmed in the Docker build |
| ORM | SQLAlchemy 2.x (async) | Fully async, type-safe queries |
| DB driver | asyncpg | PostgreSQL async adapter |
| Sync DB driver | psycopg2 | Broker Worker (threading-based) |
| DB migrations | Alembic | Runs automatically on service startup |
| Cache / queue | Redis 7 (Memorystore) | Task queue, quotas, progress, cancellation |
| Object storage | Google Cloud Storage | Signed-URL image delivery |
| Image processing | Pillow | Canvas composition, alpha channel handling |
| HTTP client | httpx (async) | All inter-service calls |
| Auth | PyJWT + bcrypt | HS256 tokens, bcrypt work factor 12 |
| Rate limiting | SlowAPI | FastAPI-native, Redis-backed limiter |
| Validation | Pydantic v2 | Request / response schemas, settings |
| Logging | python-json-logger | Structured JSON logs for Cloud Logging |
| Cloud DB auth | cloud-sql-python-connector | IAM-based Cloud SQL access |

### Frontend

| Category | Technology | Notes |
|---|---|---|
| Framework | Next.js 14 | App Router, SSR + client components |
| Language | TypeScript 5 | Strict mode |
| UI layer | React 18 | — |
| Styling | Tailwind CSS 3 | Utility-first |
| Components | shadcn/ui + Radix UI | Accessible headless primitives |
| Animations | Framer Motion | Page transitions, micro-animations |
| State | Zustand | Auth state, lightweight |
| Forms | react-hook-form + zod | Schema-driven validation |
| HTTP | axios | Interceptor-based token refresh |
| Charts | recharts | Results dashboard visualizations |
| Icons | lucide-react | — |
| Dates | date-fns | — |

### Infrastructure

| Category | Technology |
|---|---|
| Containerization | Docker (multi-stage builds) |
| Local orchestration | Docker Compose |
| Production hosting | Google Cloud Run (serverless) |
| Database | Google Cloud SQL (PostgreSQL 15) |
| Cache / queue | Google Cloud Memorystore (Redis 7) |
| Image registry | Google Artifact Registry |
| Object storage | Google Cloud Storage |
| CI/CD | GitHub Actions |
| Auth (CI → GCP) | Workload Identity Federation (OIDC) |
| Private networking | VPC Connector |

## Getting Started

### Local Development

> **The codebase is configured for Google Cloud deployment and cannot be run fully locally without additional setup.**

The following components are cloud-bound:

- **Google Gemini / Vertex AI.** The Agent Worker calls Gemini via `GOOGLE_CLOUD_PROJECT` and Application Default Credentials. Running locally requires `gcloud auth application-default login` and valid Vertex AI quota in the configured project.
- **Google Cloud Storage.** Image generation uploads to GCS using the service account's IAM role. Local execution would require a service account key file (`GOOGLE_APPLICATION_CREDENTIALS`) and write access to the configured bucket.
- **RemoveBG API.** Requires a valid `REMOVEBG_API_KEY`; there is no local substitute.
- **Cloud SQL.** In production, connections use `cloud-sql-python-connector`. For local Docker Compose, `DATABASE_URL` must point to the local PostgreSQL container, not the Cloud SQL instance.
- **Memorystore.** The VPC-private Redis instance is unreachable outside GCP. For local development, use the Redis container in Docker Compose and set `REDIS_URL=redis://redis:6379/0`.

To run locally you would need to:

1. Replace all GCS upload calls with local filesystem writes.
2. Set up Application Default Credentials for Gemini.
3. Use a local Redis and PostgreSQL via Docker Compose.
4. Provide a valid `REMOVEBG_API_KEY`.

The platform is fully functional end to end in the deployed Google Cloud environment.

### Environment Variables

All variables are defined in `.env.example`. Copy it to `.env` for reference; in production, the actual values come from GitHub Secrets injected at deploy time.

**Infrastructure**

```dotenv
POSTGRES_USER=postgres
POSTGRES_PASSWORD=...
POSTGRES_DB=platform
DATABASE_URL=postgresql+asyncpg://...
BROKER_DATABASE_URL=postgresql+psycopg2://...
REDIS_URL=redis://...
```

**Service URLs**

```dotenv
AUTH_SERVICE_URL=http://auth-service:8080
TASK_SERVICE_URL=http://task-service:8080
QUOTA_SERVICE_URL=http://quota-service:8080
AGENT_WORKER_URL=http://agent-worker:8080
NEXT_PUBLIC_API_URL=http://localhost:8000
```

**Authentication**

```dotenv
JWT_SECRET_KEY=<strong-random-value>
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
REGISTRATION_ENABLED=true
```

**Quota**

```dotenv
QUOTA_LIMIT=10
QUOTA_TTL_SECONDS=86400
```

**Broker / retry**

```dotenv
TASK_QUEUE_NAME=task_queue
MAX_RETRY_COUNT=3
RETRY_BASE_DELAY=2.0
```

**AI models**

```dotenv
GOOGLE_CLOUD_PROJECT=<project-id>
GOOGLE_CLOUD_LOCATION=us-central1

RIVAL_DISCOVERY_MODEL=gemini-2.5-flash-lite
RIVAL_RESEARCH_MODEL=gemini-2.5-flash-lite
RIVAL_SENTIMENT_MODEL=gemini-2.5-flash
RIVAL_TRENDS_MODEL=gemini-2.5-flash
RIVAL_MARKET_GAP_MODEL=gemini-2.5-flash
RIVAL_PRICING_MODEL=gemini-2.5-flash
SEO_OPTIMIZER_MODEL=gemini-2.5-flash

GEMINI_IMAGE_MODEL=gemini-2.5-flash-image
REMOVEBG_API_KEY=<removebg-api-key>
GCS_BUCKET=<bucket-name>
```

**RAG**

```dotenv
CHROMA_COLLECTION_NAME=seo_chunks
CHROMA_TOP_K=6
```

**Google Cloud (production deploy)**

```dotenv
GCP_PROJECT_ID=...
GCP_REGION=us-central1
GAR_LOCATION=us-central1
GAR_REPO=...
CLOUD_SQL_INSTANCE=<project>:<region>:<instance>
VPC_CONNECTOR=...
GCP_WORKLOAD_IDENTITY_PROVIDER=projects/.../workloadIdentityPools/.../providers/...
GCP_SERVICE_ACCOUNT=github-deploy-sa@...iam.gserviceaccount.com
```

## Development Process

The team kept a **balanced task distribution** throughout the hackathon, with each member owning complete vertical slices (a service and its frontend integration) rather than horizontal layers. This avoided bottlenecks and allowed parallel progress across the stack.

Development followed a **two-environment model**:

- **`main` branch.** The production environment; it always reflects what is live on Google Cloud Run. Any push here triggers an automatic CI/CD deployment.
- **`dev` branch.** The shared integration environment, connected to the same Cloud SQL and Memorystore infrastructure. Developers push daily work here, and it serves as a staging layer that mirrors production data flows before promotion to `main`.

This setup let the team test real AI workflow runs, actual database writes and live quota enforcement on `dev` without risk to the demo environment on `main`.

## License

Released under the [MIT License](LICENSE).
