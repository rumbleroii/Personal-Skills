---
name: ai-job-workflows
description: >-
  Design and implement AI workflows on the async job processor using LangChain
  and LangGraph: extraction, summarization, tool calling, optional RAG,
  structured outputs, safety, and token/cost tracing. Use when adding LLM
  features, agents, document AI, embeddings, or AI pipelines to the backend.
---

# AI Job Workflows

AI runs in **`async-job-processor`**, never in thin API request handlers.

Default stack: **LangChain + LangGraph** behind small ports. Do **not** hand-roll a full LLM SDK — use LC/LG for models, tools, and graphs; keep boundaries so jobs stay testable and swappable.

Companion skills: `async-job-processor`, `fastapi-backend`, `backend-best-practices`, `backend-observability`, `secrets-env-discipline`.

Read [why-langchain.md](why-langchain.md) for the LangChain/LangGraph rationale.  
Read [patterns.md](patterns.md) for job/graph recipes.

## Placement rule

| Layer | AI responsibility |
|---|---|
| **API** | Authz, validate input, ensure file in S3, create job, return `202` + `job_id`, serve results |
| **Worker** | Load data, run LangGraph/LangChain pipeline, write artifacts, update job status |
| **Postgres** | Job row, entity links, optional pgvector |
| **Mongo** | Prompts-run artifacts, model outputs, traces metadata |
| **S3** | Source files / exported artifacts |
| **ES** (optional) | Keyword/hybrid search; vectors may live in pgvector instead |

## Defaults

| Concern | Default | Notes |
|---|---|---|
| Orchestration | **LangGraph** | Multi-step / tool / branching workflows |
| LC primitives | **LangChain** | Chat models, tools, output parsers, retrievers |
| Provider | Chat model via LC (`ChatOpenAI`, `ChatAnthropic`, …) | Pick per project; configure by env |
| Structured out | Pydantic / JSON schema parsers | Fail job if parse fails (retryable vs dead policy) |
| RAG store | Postgres **pgvector** or existing ES | Don’t add a vector DB unless needed |
| Prompts | Versioned templates in repo (`prompts/`) | Name + version recorded on job result |
| Observability | Job ids + token/cost metrics; optional LangSmith/Langfuse | Scrub PII/secrets |
| API surface | No direct LLM calls in routers | Enqueue only |

## Workflow

```
AI feature scaffold:
- [ ] 1. Define job type + input/output contract
- [ ] 2. Confirm data plane (S3/Mongo/Postgres/vector)
- [ ] 3. Implement LangGraph (or simple LC chain) in worker
- [ ] 4. Wrap providers behind a thin port/factory
- [ ] 5. Add structured output + validation
- [ ] 6. Safety: minimize/redact sensitive fields before model calls
- [ ] 7. Persist artifacts + token/cost on job result_ref
- [ ] 8. API: enqueue + read-only result endpoints
- [ ] 9. Tests with fake/mocked model
```

### 1. Job contract

Shared with API/worker (see best-practices shared contracts):

```json
{
  "job_id": "…",
  "type": "extract_document"
}
```

`jobs.payload` example:

```json
{
  "file_id": "…",
  "object_key": "prod/files/…/input.pdf",
  "prompt_version": "extract_v1",
  "options": { "language": "en" }
}
```

### 2–3. Worker shape

```text
handlers/extract_document.py
  → services/ai/graphs/extract_document.py   # LangGraph
  → services/ai/tools/…                      # LC tools
  → adapters/ai/chat_model_factory.py        # builds LC chat model from settings
```

Handler claims job → runs graph → writes Mongo/S3 → `succeeded` / raises for retry.

### 4. Thin port (not a from-scratch LLM client)

You are **not** rebuilding OpenAI SDKs. You add a narrow boundary:

```python
class ChatModelFactory(Protocol):
    def build(self, *, purpose: str) -> BaseChatModel: ...
```

`LangchainChatModelFactory` returns LangChain `BaseChatModel` from env (`OPENAI_API_KEY`, model name, temperature, timeouts).

Graphs depend on `BaseChatModel` / compiled LangGraph apps — **not** on raw `requests` to provider APIs.

Why a factory/port at all: test fakes, multi-model routing, forbid API-process usage, centralize timeouts/retries/keys.

### 5. Structured outputs

Prefer LC structured output / steeple parsers into Pydantic models.  
On validation failure: retry once if likely transient; otherwise mark failed/dead with safe error.

### 6. Safety (customer data)

- Send **minimum** necessary context to the model  
- Redact tokens, secrets, obvious PII when possible  
- Never put raw secrets in prompts  
- Store full sensitive source in S3/Mongo; prompts may use excerpts  
- Record `model`, `prompt_version`, token usage — not full prompt if it contains sensitive raw data (or store redacted)

### 7. Persist results

- Mongo artifact keyed by `job_id`  
- Postgres `result_ref`: `{ "mongo_id", "model", "prompt_version", "tokens_in", "tokens_out" }`  
- Optional embeddings written via pgvector/ES in the same job  

### 8. API

- `POST …/extract` → `202` + `job_id`  
- `GET /jobs/{id}` + `GET …/artifacts`  
- No `ChatOpenAI` imports under `app/api/`

## Hard rules

1. **AI in worker only** (short classification that is truly &lt;300ms may be debated — default still worker).  
2. **LangChain/LangGraph by default** — no custom HTTP LLM client unless LC lacks a provider.  
3. **Tools must be deterministic side-effect wrappers** (S3/DB/search ports) — graph nodes call tools, tools call ports.  
4. **Idempotent jobs** — reruns overwrite artifacts by `job_id`.  
5. **Queue payloads stay small** — ids/keys only.  
6. **Secrets via env** — provider keys never in git/prompts/logs.  
7. Keep product prompts/graphs in the app; this skill stays generic.

## Packages (worker)

```bash
uv add langchain langchain-core langgraph
uv add langchain-openai          # or langchain-anthropic, etc.
# optional:
uv add langchain-community
uv add langsmith                 # if using LangSmith tracing
```

## Additional resources

- [why-langchain.md](why-langchain.md) — why LC/LG instead of a home-grown client  
- [patterns.md](patterns.md) — extract / RAG / tool graphs  
- Companions: `async-job-processor`, `backend-observability`, `secrets-env-discipline`
