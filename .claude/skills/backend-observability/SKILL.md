---
name: backend-observability
description: >-
  Add structured logging, request/job correlation IDs, metrics, tracing, and
  error reporting to FastAPI APIs and async workers. Use when setting up
  observability, debugging production issues, adding Sentry/OpenTelemetry,
  or the user mentions logs, metrics, tracing, or alerting.
---

# Backend Observability

Make every request and job **findable** after the fact. Apply to both `fastapi-backend` and `async-job-processor`.

## Goals

1. One **correlation id** across API → queue → worker → DB writes  
2. Structured logs (JSON in prod) with stable fields  
3. Errors reported with context (Sentry or equivalent)  
4. Golden signals: latency, traffic, errors, saturation (+ queue lag)  
5. Alerts on what humans must act on (`dead` jobs, error spikes, lag)

## Workflow

```
Observability setup:
- [ ] 1. Correlation IDs (HTTP + jobs)
- [ ] 2. Structured logging
- [ ] 3. Exception reporting
- [ ] 4. Metrics (API + worker)
- [ ] 5. Optional tracing
- [ ] 6. Alerts (esp. dead jobs / lag)
```

### 1. Correlation IDs

**API middleware**

- Accept incoming `X-Request-ID` or generate UUID  
- Put on `request.state.request_id`  
- Echo in response header `X-Request-ID`  
- Bind into log context for the request lifetime  

**Jobs**

- When enqueueing, store `request_id` on the job row / payload meta  
- Worker logs must include `job_id`, `job_type`, `request_id`, `attempt`  
- Propagate the same ids into Sentry tags / OTel baggage when enabled  

Without this, API and worker logs cannot be stitched together.

### 2. Structured logging

Defaults:

| Env | Format | Level |
|---|---|---|
| `local` | human-friendly | DEBUG/INFO |
| `staging`/`prod` | JSON lines | INFO (DEBUG off) |

Required fields when present:

```text
timestamp, level, service, env, message,
request_id, job_id, job_type, user_id, path, method, status_code, duration_ms
```

Rules:

- Log **at boundaries**: request start/end, job start/end, adapter failures  
- Do **not** log secrets, raw tokens, passwords, full PHI/PII payloads  
- Prefer `logger.info("job_succeeded", extra={...})` style key-values  
- Use one logging setup module (`core/logging.py`) called from lifespan  

Library preference: stdlib `logging` + JSON formatter, or `structlog`. Pick one per repo and stay consistent.

### 3. Exception reporting

- Integrate Sentry (or similar) for API + worker  
- Tag: `service`, `env`, `request_id`, `job_id`  
- Scrub `Authorization`, cookies, password fields  
- API: capture unhandled exceptions in the global handler (after mapping domain errors)  
- Worker: capture handler failures before retry/dead transition  
- Expected client errors (`401`, `404`, validation) → **do not** flood error tracker  

### 4. Metrics (minimum)

**API**

- `http_requests_total{method,route,status}`  
- `http_request_duration_seconds` histogram  
- `http_requests_in_progress`  

**Worker**

- `jobs_started_total{type}`  
- `jobs_succeeded_total{type}`  
- `jobs_failed_total{type}`  
- `jobs_dead_total{type}`  
- `job_duration_seconds{type}`  
- `queue_depth` / `queue_lag_seconds` (from Redis/Postgres)  

Expose Prometheus `/metrics` on API and on worker health app (internal only).

### 5. Tracing (optional, add when debugging cross-service latency)

- OpenTelemetry SDK for FastAPI + httpx + asyncpg/redis if available  
- Export to Tempo/Jaeger/Grafana Cloud  
- Span names: `HTTP POST /api/v1/files`, `job.process_file`, `s3.get`, `mongo.insert`  
- Always attach `request_id` / `job_id` as attributes  

Skip full tracing on day one if logs + metrics + Sentry exist; add when hop latency is unclear.

### 6. Alerts that prevent silent debt

Must-have alerts:

| Condition | Why |
|---|---|
| `jobs_dead_total` increasing | processing permanently failing |
| Queue lag > threshold | workers underprovisioned / stuck |
| API 5xx rate spike | regressions |
| `/ready` failing | dependency outage |
| Error tracker spike | new bug |

Page on dead-job rate and sustained lag; ticket/notify on lesser noise.

## Service naming

Set clearly in settings:

```text
SERVICE_NAME=api | worker
ENV=local | staging | prod
```

Every log/metric/trace uses these.

## Health vs observability

| Endpoint | Meaning |
|---|---|
| `/health` | process up |
| `/ready` | critical deps reachable |
| `/metrics` | scrape metrics (internal) |

Do not overload `/health` with dependency checks — keep that on `/ready`.

## Hard rules

1. Every API request and every job attempt has an id in logs.  
2. JSON logs in shared envs; no printf debugging left in prod paths.  
3. Never log secrets or full sensitive payloads.  
4. Dead jobs and queue lag are **alerted**, not only stored.  
5. Same `request_id` flows API → job → worker logs.

## Additional resources

- [checklist.md](checklist.md) — concrete wiring checklist per service  
- Companion: `secrets-env-discipline`, `backend-best-practices`
