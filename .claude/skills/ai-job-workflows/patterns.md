# AI job patterns

All patterns execute inside **async-job-processor** handlers.

## A. One-shot chain (simple)

Use for: short summarize/classify when context already fits in one prompt.

```text
load excerpt → prompt template (versioned) → chat model → Pydantic parser → save artifact
```

LangChain: `prompt | model | parser`.

Still: enqueue from API; persist tokens/model/prompt_version.

---

## B. Document extract graph (default for files)

```text
[load_from_s3] → [chunk/select] → [extract] → [validate_schema]
                      ↑                │ fail
                      └──── repair ────┘
                            → [persist_mongo] → [update_job]
```

LangGraph state (conceptual):

```python
class ExtractState(TypedDict):
    job_id: str
    object_key: str
    text: str
    extraction: dict | None
    errors: list[str]
    tokens_in: int
    tokens_out: int
```

Nodes call **tools/ports** for S3/Mongo; only `extract`/`repair` call the model.

---

## C. Tool-calling agent (bounded)

Use when the model must choose actions (fetch more pages, lookup entity).

Rules:

- Tools wrap **your ports** (`get_file_slice`, `get_entity`, `search_index`)  
- Cap steps (`max_iterations`)  
- No free-form shell/HTTP tools in MVP  
- Job timeout enforced by worker (`job_timeout`)  

Prefer LangGraph with an explicit tool node over unbounded “auto agents.”

---

## D. RAG (optional)

```text
ingest job:  chunk → embed → upsert vectors (pgvector/ES) + metadata in Postgres/Mongo
query job:   embed question → retrieve top-k → generate answer with citations → save
```

API:

- ingest = async job  
- query = async job **or** fast path only if retrieval+generate is truly short (default: job)

Citations must reference chunk ids / object keys you store — don’t invent sources.

---

## E. Embedding-only job

```text
load text → embed → write vectors → update result_ref
```

No chat model required; still a worker job for bulk/backfill.

---

## Prompt versioning

```text
worker_app/prompts/extract_v1.md
worker_app/prompts/extract_v2.md
```

Job payload includes `prompt_version`. Result stores the same.  
Never edit `v1` in place after production traffic — add `v2`.

---

## Failure policy

| Failure | Action |
|---|---|
| Provider 429/5xx | Retry (queue backoff) |
| Invalid model JSON | Retry once with repair node; then fail |
| Missing S3 object | Fail (no retry storm) |
| Authz should have been checked in API | Fail; fix API |

---

## Result artifact shape (Mongo)

```json
{
  "job_id": "…",
  "type": "extract_document",
  "prompt_version": "extract_v1",
  "model": "gpt-4.1-mini",
  "output": { },
  "usage": { "tokens_in": 0, "tokens_out": 0 },
  "created_at": "…"
}
```

API reads this by `job_id` after status `succeeded`.
