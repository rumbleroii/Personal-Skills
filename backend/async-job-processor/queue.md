# Queue & job contract

## Status machine

```text
queued → running → succeeded
                 → failed → (retry) → queued/running
                 → dead     (max attempts exceeded)
```

## Postgres `jobs` (source of truth)

```python
# conceptual columns
id: UUID
type: str                 # process_file, extract_document, ...
status: str               # queued|running|succeeded|failed|dead
payload: jsonb            # ids/keys/params only
result_ref: jsonb | null  # optional pointers: mongo_id, output_keys
error: text | null
attempts: int
max_attempts: int         # default 3
created_by: UUID | null
created_at, started_at, finished_at
```

API inserts `queued`. Processor claims/updates. API **never** sets `succeeded`.

## Queue message (small)

```json
{
  "job_id": "uuid",
  "type": "process_file"
}
```

Optional: `attempt`, `enqueued_at`. Everything else is loaded from the job row / S3.

## API enqueue flow

```text
Router → Service:
  1. authorize
  2. validate payload (object_key exists, etc.)
  3. INSERT job status=queued
  4. ENQUEUE { job_id, type }
  5. return 202 { "job_id": "..." }
```

If enqueue fails after INSERT: mark job `failed` or run a reconciler that re-enqueues `queued` rows with no worker heartbeat.

## arq default wiring

```python
# worker main (shape)
class WorkerSettings:
    functions = [dispatch_job]
    redis_settings = RedisSettings.from_dsn(settings.redis_url)
    max_jobs = 5              # heavy work: keep low
    job_timeout = 900         # seconds; tune per pipeline
    keep_result = 0           # status lives in Postgres

async def dispatch_job(ctx, job_id: str, type: str):
    handler = HANDLERS[type]
    await handler(ctx, job_id)
```

API side uses arq/redis client (or a `JobQueue` port) to enqueue `dispatch_job`.

## Retries

| Layer | Behavior |
|---|---|
| Handler | raise on retryable errors; catch & mark business failures |
| Queue | exponential backoff |
| Job row | `attempts += 1`; at max → `dead` |
| Ops | alert on `dead` / growing lag |

## Idempotency checklist

- Use `job_id` as artifact key prefix
- Upsert Mongo artifacts by `job_id`
- Overwrite S3 outputs at deterministic keys
- ES index ids derived from entity id, not random

## Local Compose

```yaml
services:
  worker:
    build: .
    command: arq worker_app.main.WorkerSettings
    env_file: .env
    depends_on: [redis, db, mongo, minio]
    deploy:
      resources:
        limits:
          cpus: "2"
          memory: 2G
```

Run **more worker replicas** to scale throughput; keep `max_jobs` modest per replica for file/LLM work.
