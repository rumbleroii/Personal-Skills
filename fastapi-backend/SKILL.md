---
name: fastapi-backend
description: >-
  Scaffold and configure a thin FastAPI API backend (routes + simple services)
  with pluggable adapters for Postgres, MongoDB, S3, Elasticsearch/OpenSearch,
  Redis, WebSockets (realtime), Supabase Auth (default) or local JWT, and job
  enqueue. Use when starting a new API, wiring backend infrastructure, realtime
  push, or MVP API setup. Heavy file processing belongs in the
  async-job-processor skill, not this API process.
---

# FastAPI Backend

Thin **API entry** service: routes, authz, simple services, **WebSockets**, and **enqueue** for heavy work.

**Authentication default: Supabase Auth** (customer identity). Your API verifies Supabase JWTs and owns authorization + domain data.

Uses an **MVC-style split**: routers → services → models + schemas, with ports/adapters and auth middleware.

**Does not** run OCR, PDF pipelines, LLM batches, or other long file processing in-process. That is the separate `async-job-processor` skill/service.

## When to use

- New FastAPI service / MVP API (HTTP edge)
- CRUD, validation, short sync use-cases
- Supabase Auth integration (verify JWT, `/me`, roles in Postgres)
- Accept uploads (presign/S3) + start jobs (`202` + `job_id`)
- WebSockets for job progress / live push (notify only; processing stays in worker)
- Wiring Postgres/Mongo/S3/ES/Redis adapters for request-path needs
- Not for heavy background processing (use `async-job-processor`)

## Defaults (opinionated, overridable)

| Concern | Default | Swap via |
|---|---|---|
| API | FastAPI + Uvicorn | — |
| Settings | `pydantic-settings` | — |
| Relational DB | Postgres + SQLAlchemy 2 async + Alembic | SQLite for local-only |
| Document DB | MongoDB + Beanie (PyMongo Async) | omit if unused |
| Object storage | S3-compatible (boto3 / aioboto3) | local filesystem adapter |
| Search | Elasticsearch or OpenSearch | omit if unused |
| Cache / queues | Redis (cache + **job enqueue** + WS pub/sub) | omit if unused |
| Realtime | **WebSockets** + ConnectionManager | SSE/polling if simpler |
| Auth | **Supabase Auth** (verify JWT in API) | `local_jwt` fallback only |
| Heavy processing | **Out of process** → `async-job-processor` | never inline in routes |
| Packaging | `uv` | poetry/pip |
| Lint/test | `ruff` + `pytest` + `httpx` | — |
| Runtime glue | Docker Compose for deps | — |

Read [stack.md](stack.md) for choose-when guidance. Read [layout.md](layout.md) for MVC map. Read [adapters.md](adapters.md) before implementing ports. Read [auth.md](auth.md) for Supabase Auth. Read [websockets.md](websockets.md) for realtime.

## API vs async job processor

| | **This API (`fastapi-backend`)** | **Worker (`async-job-processor`)** |
|---|---|---|
| Role | Public HTTP, auth, CRUD, enqueue | Execute long/retryable jobs |
| Deploy | Separate service, scale on RPS | Separate service, scale on queue depth |
| Work duration | Prefer < ~300ms | Seconds to minutes OK |
| Files | Presign / store metadata / point at S3 | Read S3, process, write artifacts |
| Heavy CPU/AI | **No** | **Yes** |
| Job status | Create `queued`, serve `GET /jobs/{id}` | `running` → `succeeded`/`failed`/`dead` |

**One-line rule:** must finish before the HTTP response → API. Can retry / take long / touch big files → processor.

Typical async flow from this API:

1. Authorize + validate  
2. Ensure object in S3  
3. Insert `jobs` row (`queued`)  
4. Enqueue `{ job_id, type }` on Redis  
5. Return **`202 Accepted`** `{ "job_id": "..." }`  
6. Client polls status (API reads Postgres only)

Full matrix lives with the worker skill: use `async-job-processor` / `boundary.md` when deciding placement.

## Workflow

Copy and track:

```
Backend scaffold:
- [ ] 1. Confirm enabled adapters
- [ ] 2. Create project layout
- [ ] 3. Settings + lifespan
- [ ] 4. Implement selected adapters behind ports
- [ ] 5. Auth + error model (if needed)
- [ ] 6. Health/ready endpoints
- [ ] 7. Docker Compose for selected deps
- [ ] 8. Smoke tests for wired adapters
```

### 1. Confirm enabled adapters

Ask (or infer) which of these are on for this app:

`postgres | mongo | s3 | elasticsearch | redis | websockets | supabase_auth`  
(optional fallback: `local_jwt` — not default for customer-data apps)

Only scaffold what is enabled. Keep unused ports as thin stubs or omit folders entirely—do not leave dead half-wired clients.

### 2. Create project layout (MVC map)

Use [layout.md](layout.md). Memorize:

| Put here | Folder | Examples |
|---|---|---|
| **Routers** (Controller) | `app/api/` | paths, status codes, `Depends` |
| **Schemas** (View/DTO) | `app/schemas/` | `UserCreate`, `UserRead` |
| **Models** (Model) | `app/models/` | SQLAlchemy tables, Beanie docs |
| **Services** | `app/services/` | business use-cases |
| **Ports** | `app/ports/` | `ObjectStorage`, `AuthTokenVerifier`, … |
| **Adapters** | `app/adapters/` | Postgres, Mongo, S3, ES, Redis, Supabase JWT, realtime bus |
| **WebSockets** | `app/api/ws.py` + `core/ws_manager.py` | realtime push (see [websockets.md](websockets.md)) |
| **Middleware** | `app/core/middleware.py` | CORS, request-id, security headers, optional auth context |

Routers never talk to vendors. Services never parse HTTP.

### 3. Settings + lifespan

- One `Settings` class (`pydantic-settings`), env-driven
- Feature flags / presence of URLs decide which adapters init
- Single shared clients for Mongo/ES/Redis/S3
- Init in FastAPI `lifespan`; close on shutdown
- Never create a new DB client per request

### 4. Ports first, then adapters

For each enabled system, define a small Protocol in `app/ports/`, implement in `app/adapters/`, bind in `app/deps.py` via `Depends`.

Minimum port surface (keep narrow):

| Port | Responsibilities |
|---|---|
| `RelationalStore` | session/engine access, health |
| `DocumentStore` | CRUD/query documents by collection key |
| `ObjectStorage` | put/get/delete/presign |
| `SearchIndex` | index / delete / search |
| `Cache` | get/set/delete/ttl |
| `AuthTokenVerifier` | verify access JWT (Supabase default) |
| `TokenService` | local_jwt fallback only (issue/verify) |
| `RealtimeBus` | publish/subscribe for WS fanout (memory or Redis) |

Details: [adapters.md](adapters.md), [auth.md](auth.md), [websockets.md](websockets.md).

### 5. Auth (Supabase-first) + errors

Default `supabase_auth` (details in [auth.md](auth.md)):

1. **Supabase Auth** — client signup/login/OAuth/password reset (not DIY in API)
2. **Adapter** — `adapters/auth/supabase_jwt.py` verifies Bearer JWT
3. **Middleware** — CORS, `X-Request-ID`, security headers; optional parse-only auth context
4. **Deps** — `get_current_user` / `require_roles` (enforce on protected routes)
5. **Postgres profile** — `users.auth_subject` = Supabase `sub`; roles/memberships in your tables
6. **Routes** — `GET /api/v1/me` (and profile updates you own); omit DIY `/login` unless local_jwt fallback

Rules:

- Supabase = **authentication**; your services = **authorization**
- Enforce with **Depends**, not by blocking every path in middleware
- Ownership/role checks in **services**, not only JWT claims
- Never ship Supabase **service role** key to clients

### 5b. WebSockets (optional realtime)

If `websockets` enabled (details in [websockets.md](websockets.md)):

1. `ConnectionManager` in `core/ws_manager.py` — local socket registry + heartbeat  
2. `RealtimeBus` — memory (single instance) or Redis pub/sub (multi-instance)  
3. `api/ws.py` — connect, auth via query token or first auth message (Supabase JWT)  
4. `services/realtime.py` — authorize channel subscribe (`jobs:{id}`, `user:{id}`, …)  
5. Job flow: `202` + `job_id` → client subscribes → worker/API publishes status events  

Rules: notify only (no heavy work on the socket); authz on every subscribe; cap connections per user.

Global error shape:

```json
{ "error": { "code": "not_found", "message": "...", "details": {} } }
```

Map domain exceptions → HTTP in `app/core/errors.py`.

### 6. Health endpoints

- `GET /health` → process up
- `GET /ready` → ping each enabled adapter (Postgres `SELECT 1`, Mongo ping, Redis ping, ES cluster health, S3 head-bucket if cheap)

Ready must fail if a required adapter is down.

### 7. Docker Compose

Compose only enabled services. Typical service names: `db`, `mongo`, `redis`, `elasticsearch`, `minio` (S3-compatible local).

App runs on host or in Compose; document both. Provide `.env.example` with every setting key used by adapters.

### 8. Smoke tests

- API route test with `httpx.AsyncClient` + FastAPI app
- Adapter tests marked/optional when Docker deps absent
- Prefer fakes implementing the same ports for unit tests

## Hard rules

1. **Thin API only** — no heavy file/AI processing in this process; enqueue instead.
2. **MVC homes are fixed** — routers/`api`, schemas/`schemas`, models/`models`, logic/`services`.
3. **No vendor imports in routers/services** — only ports (adapters implement them).
4. **Auth = Supabase + verify adapter + deps** — identity in Supabase; authz in services; local_jwt only as fallback.
5. **WebSockets notify only** — authorize channels; use Redis bus when scaling API replicas.
6. **Adapters are swappable** — local FS ↔ S3, ES ↔ OpenSearch, Postgres ↔ SQLite.
7. **Binary blobs go to object storage**, not Postgres/Mongo.
8. **IDs that cross stores** live in the relational (or primary) store; other stores store references.
9. **Async end-to-end** for I/O adapters.
10. **Secrets only via env** — never commit real credentials.
11. Keep this skill generic — domain modules belong in the app, not this skill.

## Scaffold command preferences

Prefer:

```bash
uv init
uv add fastapi uvicorn[standard] pydantic-settings
# then adapter extras as needed
uv add sqlalchemy[asyncio] asyncpg alembic          # postgres
uv add beanie pymongo                               # mongo (PyMongo Async)
uv add aioboto3                                     # s3
uv add elasticsearch[async]                         # elasticsearch
uv add redis                                        # redis + job enqueue
uv add arq                                          # enqueue to async-job-processor
uv add PyJWT                                        # verify Supabase (or local) JWT
# uv add pwdlib[argon2]                             # only if auth_provider=local_jwt
uv add --dev ruff pytest pytest-asyncio httpx
```

## Output expectations

When applying this skill, the agent should:

1. State which adapters are enabled
2. Create/update layout + settings keys
3. Add port + adapter stubs that compile
4. Wire lifespan + deps
5. Add `/health` + `/ready`
6. Add Compose + `.env.example` for enabled deps
7. Leave clear TODOs only where product domain starts

## Additional resources

- [layout.md](layout.md) — MVC map: routers / services / models / schemas
- [adapters.md](adapters.md) — ports, vendor adapters, middleware + deps
- [auth.md](auth.md) — Supabase Auth default + local_jwt fallback
- [websockets.md](websockets.md) — realtime WS, auth, Redis fanout, job events
- [stack.md](stack.md) — when to enable each system
- Companion: `async-job-processor` (`boundary.md`) — what must not run here
- Companion: `backend-best-practices` — always-on tech-debt guards
- Companion: `backend-observability`, `secrets-env-discipline`
