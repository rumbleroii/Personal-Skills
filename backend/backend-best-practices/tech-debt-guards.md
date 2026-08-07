# Tech-debt guards (elaborated)

Use this when implementing or reviewing features. Each section: **why**, **good**, **bad**, **how to fix**.

---

## 1. Thin routers

### Why
Routers tied to HTTP details become untestable and unreusable. Business rules duplicated across endpoints rot quickly. Mobile and web clients should hit the same service methods.

### Good
```python
@router.post("/items", response_model=ItemRead, status_code=201)
async def create_item(
    body: ItemCreate,
    user: CurrentUserDep,
    svc: ItemServiceDep,
):
    return await svc.create(actor=user, data=body)
```

### Bad
```python
@router.post("/items")
async def create_item(body: ItemCreate, db: SessionDep, user: CurrentUserDep):
    # authz + SQL + S3 + validation sprawl inside the route
    if not user.is_admin and body.org_id != user.org_id:
        ...
    row = Item(...); db.add(row); await db.commit()
    await s3.put(...)
    ...
```

### How to fix
- Move workflow into `ItemService.create`  
- Keep route as wire-up only  
- Unit-test the service with fake ports  

### Smell test
If you need to mock `Request` to test a business rule, the rule is in the wrong layer.

---

## 2. No heavy API processing

### Why
API workers are sized for concurrency and short latency. One fat PDF/LLM request blocks capacity for everyone, triggers gateway timeouts, and makes retries unsafe (client double-posts).

### Good
```python
# API service
job = await jobs.create(type="process_file", payload={"object_key": key, "file_id": file_id})
await queue.enqueue(job_id=job.id, type=job.type)
return AcceptedJob(job_id=job.id)  # HTTP 202
```

### Bad
```python
@router.post("/files/{id}/process")
async def process_now(id: UUID):
    raw = await storage.get(...)
    text = run_ocr(raw)          # blocks event loop / worker
    summary = call_llm(text)     # 30–120s
    return {"summary": summary}
```

### How to fix
- Return `202` immediately  
- Put work in `async-job-processor` handler  
- Client polls `GET /jobs/{id}` or receives webhook later  

### “Just this once” policy
There is no once. Temporary sync processing becomes permanent and multiplies. If product needs sync UX, simulate it on the client with polling/spinner — do not block the API.

---

## 3. Small queue payloads

### Why
Brokers have message size limits; large messages kill throughput, memory, and replay ergonomics. The queue is a **signal**, not storage.

### Good
```json
{ "job_id": "0f3e…", "type": "process_file", "request_id": "a1b2…" }
```
Job row payload:
```json
{ "file_id": "…", "object_key": "prod/files/…/input.pdf" }
```

### Bad
```json
{
  "type": "process_file",
  "pdf_base64": "<5MB string>",
  "options": { "...": "huge nested config dump" }
}
```

### How to fix
- Upload bytes to S3 first  
- Persist params on `jobs.payload` in Postgres if needed  
- Queue only ids needed to load that state  

### Rule of thumb
If you wouldn’t put it in a URL query param conceptually, don’t put the blob in the queue message.

---

## 4. Postgres owns relationships

### Why
Graphs need constraints, transactions, and clear joins: membership, ownership, parent/child, “who can see what”. Mongo documents are great for flexible artifacts but weak as the only home for edges that must stay consistent.

### Good
- Postgres: `users`, `orgs`, `org_members`, `files(id, owner_id, object_key)`, `jobs`  
- Mongo: `file_artifacts{ job_id, file_id, pages[], extraction }`  
- Postgres `files.artifact_doc_id` nullable reference  

### Bad
- Mongo-only: `{ patientId, dependents: [{...}], encounters: [...] }` as the sole system of record  
- Duplicating membership arrays in Mongo that can diverge from Postgres  

### How to fix
- Model entities/edges in Postgres first  
- Store extracts/notes/processing JSON in Mongo  
- Read path: API loads graph from Postgres, joins artifact refs as needed  

### Domain-agnostic wording
Whatever your “primary entities and relationships” are — **SQL owns them**. Document stores own **variable payloads** hanging off those entities.

---

## 5. Dead-letter visibility

### Why
Failed jobs without a terminal visible state become “the upload that never finished” with no owner. Retries mask bugs until `dead`; without metrics/alerts, nobody notices.

### Good lifecycle
```text
queued → running → succeeded
                 → failed → retry → …
                 → dead  → alert + dashboard + replay runbook
```

### Good practices
- Persist `error` (safe, truncated, no secrets)  
- Metric increment on `dead`  
- Alert: `increase(jobs_dead_total[5m]) > 0` or rate threshold  
- Admin/replay: requeue sets `queued`, resets error, keeps history  

### Bad
- Swallow exceptions in worker (`except: pass`)  
- Infinite retries with no `dead`  
- Only log failure at DEBUG  
- Status stuck in `running` forever after worker crash (need reclaim/timeout)  

### How to fix
- Max attempts → `dead`  
- Watchdog: `running` older than N minutes → fail/retry  
- Alert channel wired in staging/prod  
- Document replay steps in worker README  

---

## 6. Shared contracts

### Why
API enqueues `process_file` while worker registers `processFile` → silent no-handler failures. Duplicated Enums/Pydantic models diverge by one field and waste hours.

### Good
```text
packages/contracts/
  jobs.py     # JobType, JobStatus, QueueMessage, ProcessFilePayload
  __init__.py
```
Both services depend on the package (monorepo path dep or published version).

### Acceptable MVP alternative
- `contracts/jobs.md` + identical `jobs.py` generated/copied by script  
- CI check that API and worker enum values match  

### Bad
- Hand-maintained string literals in 4 files  
- API payload uses `file_id`; worker expects `fileId`  
- Status `success` vs `succeeded` mismatch  

### How to fix early
As soon as the second service exists, extract JobType/Status/QueueMessage. Do it before the third job type lands.

---

## 7. Observability coupling

### Why
Without ids, you cannot prove whether a user failure was auth, enqueue, or OCR.

### Minimum per feature
- API logs include `request_id`  
- Job row stores `request_id` when created from HTTP  
- Worker logs include `job_id` + `request_id`  
- Failures increment metrics / hit Sentry with those tags  

Details: `backend-observability` skill.

---

## 8. Secrets / env coupling

### Why
A feature that “works on my machine” with a hardcoded key becomes an incident in prod.

### Minimum per feature
- New config → Settings field  
- Matching `.env.example` entry  
- No secret in git, logs, or client errors  

Details: `secrets-env-discipline` skill.

---

## Quick placement guide

| Change | Primary home |
|---|---|
| New REST endpoint | `fastapi-backend` routers/services |
| New auth rule | API service + deps |
| New file pipeline step | `async-job-processor` handler/service |
| New entity relationship | Postgres model/migration |
| New extraction shape | Mongo artifact schema (worker writes, API reads) |
| New env var | Settings + `.env.example` both services if shared |
| New failure mode for jobs | dead-letter + metric + alert |
