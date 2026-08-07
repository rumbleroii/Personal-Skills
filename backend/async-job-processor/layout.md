# Job processor layout

```text
worker_app/                    # or `processor/` — separate package from API
  __init__.py
  main.py                      # arq WorkerSettings / run entry
  settings.py
  lifespan.py                  # open/close adapters
  health_app/
    main.py                    # optional tiny FastAPI: /health /ready
  ports/
    relational.py
    documents.py
    storage.py
    search.py
    queue.py                   # optional enqueue port if worker re-queues
  adapters/
    postgres/
    mongo/
    s3/
    elasticsearch/
    redis/
  models/
    job.py                     # Job status ORM (shared contract with API)
  handlers/
    __init__.py                # type → handler registry
    process_file.py
    extract_document.py
    ...
  services/                    # pipeline steps used by handlers
    parsing.py
    extraction.py
    indexing.py
  core/
    logging.py
    errors.py
tests/
  handlers/
  fakes/
docker-compose.yml             # worker service + deps
Dockerfile
.env.example
pyproject.toml
README.md
```

## What each folder means

| Folder | Role |
|---|---|
| `handlers/` | One job type → one module (`async def run(ctx, job_id)`) |
| `services/` | Reusable pipeline steps (no queue knowledge) |
| `models/` | `Job` row + any processor-owned persistence |
| `ports/` / `adapters/` | Same infra contracts as API skill |
| `health_app/` | Optional internal probe server — **not** product routes |

## Handler shape

```python
async def handle_process_file(ctx: WorkerContext, job_id: str) -> None:
    jobs = ctx.jobs   # relational port / repo
    storage = ctx.storage
    docs = ctx.documents

    job = await jobs.claim(job_id)          # queued → running
    try:
        raw = await storage.get(job.payload["object_key"])
        result = await parse_and_extract(raw)   # services/*
        await docs.insert("artifacts", { "job_id": job_id, **result })
        await jobs.mark_succeeded(job_id)
    except Exception as exc:
        await jobs.mark_failed(job_id, error=str(exc))
        raise  # let queue retry policy decide
```

## Registry

```python
HANDLERS = {
    "process_file": handle_process_file,
    "extract_document": handle_extract_document,
}
```

Worker entry loads adapters once, then dispatches `message["type"]` → handler.
