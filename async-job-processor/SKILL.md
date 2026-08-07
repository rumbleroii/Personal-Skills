---
name: async-job-processor
description: >-
  Scaffold a separate async job processor service for file processing and
  long-running work (OCR, parsing, LLM enrichment, indexing). Use when adding
  background workers, queues, job status, separating heavy processing from the
  FastAPI API, or the user mentions async jobs, workers, or file pipelines.
---

# Async Job Processor

Separate deployable worker service. **Not** the public API.

The FastAPI backend stays thin (routes + simple services + enqueue).  
This service **consumes jobs** and runs heavy / retryable work on its own infra.

**Read [boundary.md](boundary.md) first** — what belongs in API vs processor.

## When to use

- File processing pipelines (PDF, images, OCR, transforms)
- LLM/extraction/embedding batches
- Long-running or retryable tasks
- Anything that would block or bloat the API process
- Scaling workers independently from HTTP

Companion skill: `fastapi-backend` (HTTP entry only).

## Defaults

| Concern | Default | Swap via |
|---|---|---|
| Runtime | Python asyncio worker process | — |
| Queue | Redis + **arq** | SQS / Celery / SAQ |
| Job status SoR | Postgres `jobs` table | — |
| Files | S3-compatible via `ObjectStorage` port | local FS in dev |
| Artifacts | Mongo via `DocumentStore` port | omit if unused |
| Search updates | Elasticsearch port | omit if unused |
| HTTP | minimal FastAPI **health only** (optional) | no public API |
| Packaging | `uv` | — |
| Lint/test | `ruff` + `pytest` | — |

Same adapter/port mindset as `fastapi-backend`. Prefer reusing port names/contracts.

## Workflow

```
Job processor scaffold:
- [ ] 1. Confirm job types + enabled adapters
- [ ] 2. Define shared job contract (status enum + queue payload)
- [ ] 3. Create worker layout
- [ ] 4. Wire settings + adapter lifespan
- [ ] 5. Implement handlers (one module per job type)
- [ ] 6. Status updates + retries + dead-letter behavior
- [ ] 7. Compose service + resource sizing notes
- [ ] 8. Smoke test: enqueue from API → worker completes → status readable
```

### 1. Job types + adapters

List concrete `job_type` strings, e.g.:

`process_file | extract_document | generate_embeddings | reindex_search`

Enable only needed adapters: `postgres | mongo | s3 | elasticsearch | redis`.

### 2. Shared contract

Minimum Postgres job fields:

- `id`, `type`, `status`, `payload` (JSON), `error`, `attempts`
- `created_at`, `started_at`, `finished_at`, `created_by`

Statuses: `queued → running → succeeded | failed | dead`

Queue message (small): `{ "job_id": "...", "type": "process_file" }`  
Large inputs live in S3/Postgres/Mongo — **not** in the queue body.

Details: [queue.md](queue.md).

### 3. Layout

See [layout.md](layout.md). Core split:

- `worker/` — process entry, queue consumer
- `handlers/` — one handler per job type
- `services/` — pipeline steps (parse, extract, store)
- `ports/` + `adapters/` — same idea as API skill
- optional `health_app/` — `/health` `/ready` only

### 4–6. Runtime rules

1. Claim job: `queued → running` (optimistic lock / `UPDATE … WHERE status=queued`)
2. Run handler; write artifacts via ports
3. Mark `succeeded` or `failed`; increment `attempts`
4. Retry with backoff until max → `dead`
5. Never crash the whole worker on one bad job
6. Idempotency: re-running the same `job_id` must be safe (overwrite or skip)
7. Optional: after status changes, **publish** `{ job_id, status, … }` to Redis channel `jobs:{job_id}` so the API WebSocket layer can push to clients (see `fastapi-backend` / `websockets.md`)

### 7. Deploy shape

- Separate container/service from API
- Scale on **queue depth**, not HTTP RPS
- Give more CPU/RAM than API instances
- No public ingress (except private health checks)
- Compose: reuse `redis`, `db`, `mongo`, `minio`, `elasticsearch`

## Hard rules

1. **No product CRUD/auth API here** — health only if needed.
2. **API enqueues; processor executes** — never reverse that.
3. **Queue payloads stay small** — pass ids/keys, not file bytes.
4. **Postgres job row is source of truth for status** — API reads it.
5. **Handlers use ports only** — no vendor calls scattered inline without adapters.
6. **Idempotent handlers** — retries will happen.
7. Stay generic — domain pipelines (healthcare, etc.) are handler modules in the app.

## Output expectations

When applying this skill:

1. State job types + enabled adapters
2. Add job contract + worker layout
3. Implement handler stubs that update status
4. Document how API enqueues (`202` + `job_id`)
5. Add Compose worker service with heavier resource notes
6. Cross-link to `fastapi-backend` boundary (do not put heavy work in API routes)

## Additional resources

- [boundary.md](boundary.md) — API vs processor decision matrix
- [layout.md](layout.md) — worker project tree
- [queue.md](queue.md) — payloads, retries, arq wiring
- Companion: `ai-job-workflows` — LangChain/LangGraph pipelines inside handlers
- Companion: `backend-best-practices` — dead jobs, small payloads, shared contracts
- Companion: `backend-observability`, `secrets-env-discipline`
