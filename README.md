# Personal-Skills

Personal Cursor Agent skills for rapid MVP prototyping.

## Skills

| Skill | Path | Purpose |
|---|---|---|
| `fastapi-backend` | [fastapi-backend/](fastapi-backend/) | Thin HTTP API: routes, services, **Supabase Auth**, adapters, enqueue jobs |
| `async-job-processor` | [async-job-processor/](async-job-processor/) | Separate worker for file/long-running processing |
| `ai-job-workflows` | [ai-job-workflows/](ai-job-workflows/) | LangChain/LangGraph AI jobs on the worker (extract, tools, RAG) |
| `backend-observability` | [backend-observability/](backend-observability/) | Logs, correlation IDs, metrics, tracing, alerts |
| `secrets-env-discipline` | [secrets-env-discipline/](secrets-env-discipline/) | Secrets, `.env.example`, typed settings hygiene |
| `backend-best-practices` | [backend-best-practices/](backend-best-practices/) | Always-on tech-debt guards while developing |

### System shape

```text
Client → Supabase Auth
      → fastapi-backend (RPS-scaled)
              │ enqueue
              ▼
         Redis queue
              │
              ▼
     async-job-processor (queue-scaled)
              │
              └─ ai-job-workflows (LangChain / LangGraph)

Cross-cutting: observability + secrets discipline + best-practices
```

Boundary details: [async-job-processor/boundary.md](async-job-processor/boundary.md).

## Using skills in Cursor

```powershell
$dest = "$env:USERPROFILE\.cursor\skills"
foreach ($s in @(
  "fastapi-backend",
  "async-job-processor",
  "ai-job-workflows",
  "backend-observability",
  "secrets-env-discipline",
  "backend-best-practices"
)) {
  Copy-Item -Recurse -Force ".\$s" "$dest\$s"
}
```

```bash
for s in fastapi-backend async-job-processor ai-job-workflows backend-observability secrets-env-discipline backend-best-practices; do
  cp -R "$s" ~/.cursor/skills/"$s"
done
```

## Conventions

- Each skill is a folder with `SKILL.md` plus optional reference files
- Keep skills generic; put product domain in the target app
- Progressive disclosure: essentials in `SKILL.md`, detail in linked refs
