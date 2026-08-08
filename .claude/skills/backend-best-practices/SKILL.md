---
name: backend-best-practices
description: >-
  Enforce backend architecture best practices and tech-debt guards for FastAPI
  API + async worker systems: thin routers, no heavy processing in API, small
  queue payloads, Postgres as relational source of truth, dead-job alerts,
  shared contracts, observability, and secrets discipline. Use whenever
  developing or reviewing backend features, APIs, workers, jobs, or data models.
---

# Backend Best Practices

Living guardrails for this stack (`fastapi-backend` + `async-job-processor` + adapters).

When developing **any** backend feature, apply this skill end-to-end — do not treat these as optional niceties.

Also apply companions:

- `backend-observability` — logs, metrics, ids, alerts  
- `secrets-env-discipline` — env/secrets hygiene  
- `hipaa-compliance` — when handling PHI/ePHI (US healthcare)  

Deep dives: [tech-debt-guards.md](tech-debt-guards.md).

## Always-on checklist

Copy into the task and tick as you go:

```
Backend best-practices:
- [ ] Routers thin; logic in services
- [ ] No heavy/file/AI processing in API process
- [ ] Queue payloads = ids/keys only
- [ ] Relational graph ownership in Postgres (not Mongo)
- [ ] Jobs have status + dead-letter path + alert hook
- [ ] Shared contracts used (no silent API/worker drift)
- [ ] Observability fields present (request_id / job_id)
- [ ] Secrets/env discipline respected
```

---

## 1. Business logic stays out of routers

**Routers are controllers**, not the app.

Routers may:

- parse/validate HTTP via schemas  
- call deps (`CurrentUser`, services)  
- map service results to status codes / response schemas  

Routers must not:

- run SQL/Mongo/S3 calls directly  
- implement authorization beyond declaring deps  
- branch through multi-step business workflows  
- transform files or call LLMs  

**Services** own use-cases and authz (ownership checks, role rules).  
If a router function is longer than ~20–30 lines or has nested conditionals, push logic down.

**Auth note:** Prefer **Supabase Auth** for customer identity (see `fastapi-backend` / `auth.md`). DIY password/JWT login is extra debt for customer-data MVPs. Your API still owns authorization.

**Realtime note:** WebSockets push status only — do not run file/AI work on the socket. Authorize every channel subscribe. Use Redis pub/sub when the API has more than one replica (see `fastapi-backend` / `websockets.md`).

See [tech-debt-guards.md](tech-debt-guards.md#1-thin-routers).

---

## 2. No processing sneaking back into the API

The API process stays **request-shaped**.

Forbidden in API (even “just for MVP” / “just this once”):

- OCR, PDF parse, LibreOffice, ffmpeg  
- multi-minute LLM chains  
- bulk reindex / re-embed  
- CPU-heavy loops over file bytes  

Required pattern instead:

1. validate + authorize  
2. ensure object in S3  
3. insert job `queued`  
4. enqueue `{ job_id, type }`  
5. return **`202`** + `job_id`  

If someone proposes in-request processing, **push back** and use `async-job-processor`.

See [tech-debt-guards.md](tech-debt-guards.md#2-no-heavy-api-processing).

---

## 3. Queue messages stay small

Queue body = **pointer**, not payload.

Allowed: `job_id`, `type`, optional `attempt` / `request_id`  
Forbidden: file bytes, base64 PDFs, huge HTML, full extraction JSON  

Large data lives in S3 / Postgres / Mongo; worker loads by id/key.

See [tech-debt-guards.md](tech-debt-guards.md#3-small-queue-payloads).

---

## 4. Postgres owns relationships; Mongo does not

Mongo is for **documents/artifacts**, not the relational graph.

Postgres owns: users, orgs, memberships, patient/entity links, job rows, permissions, anything with referential integrity.  
Mongo owns: variable extracts, processing artifacts, nested blobs of evolving shape.

Never:

- store the only copy of a critical relationship only in Mongo  
- treat Mongo as dual source of truth for the same graph edge  

Cross-store: Postgres row holds `mongo_id` / `object_key` references.

See [tech-debt-guards.md](tech-debt-guards.md#4-postgres-owns-relationships).

---

## 5. Dead jobs must not die quietly

Every job type has a lifecycle to `succeeded | failed | dead`.

Requirements:

- `attempts` + `max_attempts`  
- failures retry with backoff  
- after max → status `dead` with error text  
- metric `jobs_dead_total` + **alert**  
- ops path: replay/requeue documented  

A `dead` row with no alert is silent production failure.

See [tech-debt-guards.md](tech-debt-guards.md#5-dead-letter-visibility) and `backend-observability`.

---

## 6. Shared contracts early (no copy-paste drift)

API and worker must agree on:

- job `type` strings  
- status enum  
- queue message shape  
- payload schema (ids/keys)  
- result_ref shape  

Prefer one of:

1. tiny shared package (`contracts` / `shared`) imported by both  
2. or single schema doc generated/checked in CI  

Do not maintain divergent duplicated enums/models that “mostly match.”

See [tech-debt-guards.md](tech-debt-guards.md#6-shared-contracts).

---

## 7. Observability is part of the feature

No feature is done without:

- `request_id` on API path  
- `job_id` / `request_id` on worker path when jobs involved  
- success/failure logs at boundaries  
- no secrets/PII dumped into logs  

Use `backend-observability` for wiring details.

---

## 8. Secrets & env discipline is part of the feature

No feature is done when it adds undeclared env vars or hardcodes credentials.

- Settings only via pydantic-settings  
- `.env.example` updated  
- secrets never committed or logged  

Use `secrets-env-discipline`.

---

## PR / review gate

Reject or revise changes that:

| Smell | Action |
|---|---|
| SQL/OCR/LLM in router | move to service / worker |
| API waits on long processing | change to `202` + job |
| Huge Redis/SQS message | store blob; pass key |
| New relationship only in Mongo | add Postgres ownership |
| Job failure with no dead/alert path | add lifecycle + metric |
| Duplicated job enums in api & worker | extract contract |
| New secret not in `.env.example` | add + document |
| No request/job id in new logs | add correlation fields |

## Hard rules

1. Elaborate and enforce these guards on every backend task — do not skip for speed.  
2. Prefer correct placement over clever shortcuts.  
3. When unsure where code belongs, use the API-vs-worker boundary in `async-job-processor` / `boundary.md`.  
4. Cross-link companions rather than reinventing logging/secrets guidance here.

## Additional resources

- [tech-debt-guards.md](tech-debt-guards.md) — elaborated examples and anti-patterns  
- `fastapi-backend`, `async-job-processor`, `backend-observability`, `secrets-env-discipline`
