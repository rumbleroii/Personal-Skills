# API backend vs async job processor

Two deployable services. Same data stores. Different jobs.

```text
Client
  │
  ▼
fastapi-backend          ← thin API (this request/response process)
  │  enqueue job
  ▼
Queue (Redis / SQS)
  │
  ▼
async-job-processor      ← separate deploy, heavier infra
  │
  ├─► S3 (read/write files)
  ├─► Mongo (artifacts / extracts)
  ├─► Postgres (job status, links)
  └─► Elasticsearch (index results, optional)
```

## One-line rule

**If it must finish before the HTTP response, it stays in the API.  
If it can fail/retry/take seconds–minutes, it goes to the job processor.**

---

## What goes in `fastapi-backend` (main entry)

Keep this process **fast, horizontal for RPS, cheap to scale**.

| Do here | Examples |
|---|---|
| Routes + auth + validation | login, CRUD, permissions |
| Simple services | create record, update fields, fetch by id |
| Accept uploads the smart way | presign S3 PUT, or stream to S3 then return |
| Start async work | insert `jobs` row (`queued`) + push queue message |
| Expose job status | `GET /jobs/{id}` → read Postgres only |
| Short sync work | < ~300ms DB/cache reads, light JSON shaping |
| Webhooks that only **ack + enqueue** | validate signature, persist event, enqueue |

| Never do here | Why |
|---|---|
| OCR / PDF parse / LibreOffice | blocks workers, needs RAM/CPU |
| LLM batch / long model calls | timeouts, retries |
| Video/image heavy transforms | wrong sizing |
| Whole-file virus scan + deep parse in-request | request latency |
| Bulk ES reindex of large corpora | long-running |
| Tight CPU loops over big files | starves API |

API success pattern for heavy work:

1. Validate + authorize  
2. Ensure file is in object storage (or accept upload → S3)  
3. Create job (`queued`) in Postgres  
4. Enqueue `{ job_id, type, payload }`  
5. Return **`202 Accepted`** + `job_id`  
6. Client polls (or websocket/SSE later)

---

## What goes in `async-job-processor` (separate service)

Deploy as its **own instance** (more CPU/RAM, different autoscaling, no public user traffic).

| Do here | Examples |
|---|---|
| File processing pipelines | PDF→text, OCR, chunking, thumbnails |
| Enrichment | LLM extract, classify, embed |
| Downstream writes | Mongo artifacts, S3 outputs, ES index docs |
| Job lifecycle | `queued → running → succeeded/failed`, retries |
| Backpressure | concurrency caps, per-queue limits |
| Poison messages | dead-letter after N failures |

| Avoid here | Why |
|---|---|
| Public user-facing REST (except `/health`) | not the product API |
| Auth login/register | belongs on API |
| Random CRUD unrelated to jobs | keeps blast radius small |
| Direct browser uploads | API + S3 presign instead |

---

## Decision cheat sheet

Ask for each feature:

1. **Can the client wait < 300ms for the real result?** → API service  
2. **Does it touch large files / external AI / multi-step I/O?** → Job processor  
3. **Does it need retries on failure?** → Job processor  
4. **Does failure mid-way leave partial artifacts?** → Job processor (+ compensation)  
5. **Is it just reading/writing a few DB rows?** → API service  

| Feature | Place |
|---|---|
| `POST /files` metadata + presign | API |
| `POST /files/{id}/process` | API (enqueue only) |
| Extract text from PDF | **Processor** |
| Store extraction JSON | **Processor** → Mongo |
| `GET /files/{id}/extraction` | API (read Mongo/Postgres) |
| Re-embed all docs | **Processor** (batch job) |
| Search query | API → Elasticsearch |
| Send password reset email | API *or* tiny mail queue job (prefer processor if slow provider) |

---

## Shared vs owned

| Concern | Owner |
|---|---|
| Job row schema (`jobs` table) | **Shared contract** (API writes queued; processor updates status) |
| Queue message shape | **Shared contract** |
| S3 bucket | Shared; both use `ObjectStorage` port |
| User auth | API only |
| Processing code (OCR/LLM) | Processor only |
| HTTP schemas/routers | API only |

Both services may share a private Python package later (`ports`, settings types, job enums). Until then, **duplicate the contract docs** and keep payloads stable.

---

## Infra expectations

| | API backend | Job processor |
|---|---|---|
| Scale on | request rate | queue depth / processing time |
| Instance size | small/medium | medium/large (CPU/RAM) |
| Public ingress | yes | no (internal only) |
| Timeouts | short (5–30s) | long (minutes) OK |
| Concurrency | many light workers | few heavy workers |
| Health | `/health` `/ready` | `/health` + queue lag metrics |

---

## Anti-patterns

- Running OCR inside a FastAPI route “just for MVP”  
- Processor exposing full public CRUD API  
- No `job_id` / status table (client can’t track work)  
- API waiting synchronously on queue completion  
- Two different ad-hoc payload shapes per job type with no schema
