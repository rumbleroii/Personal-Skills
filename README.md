# Personal-Skills

Personal **Agent Skills** for rapid MVP prototyping — works with **Cursor** and **Claude Code**.

## Layout

```text
backend/          # API, worker, AI jobs, backend practices
frontend/         # Expo RN + hospital Next.js
shared/           # cross-cutting (secrets, observability)
.claude/skills/   # Claude Code mirrors (flat, for discovery)
.cursor/skills/   # Cursor mirrors (flat, for discovery)
```

| Folder | Skills |
|---|---|
| **backend/** | `fastapi-backend`, `async-job-processor`, `ai-job-workflows`, `backend-best-practices` |
| **frontend/** | `react-native-app`, `nextjs-web` |
| **shared/** | `secrets-env-discipline`, `backend-observability`, `hipaa-compliance` |

Canonical source = folders above. Edit there, then sync mirrors (commands below).

## Skills

### Backend

| Skill | Purpose |
|---|---|
| `fastapi-backend` | Thin HTTP API: Supabase Auth, WebSockets, adapters, enqueue |
| `async-job-processor` | Separate worker for file/long-running jobs |
| `ai-job-workflows` | LangChain/LangGraph AI pipelines on the worker |
| `backend-best-practices` | Always-on backend tech-debt guards |

### Frontend

| Skill | Purpose |
|---|---|
| `react-native-app` | Expo React Native mobile boilerplate |
| `nextjs-web` | Next.js **hospital/staff** web boilerplate |

### Shared

| Skill | Purpose |
|---|---|
| `secrets-env-discipline` | Secrets, `.env.example`, typed settings (FE + BE) |
| `backend-observability` | Logs, correlation IDs, metrics, alerts (API + worker) |
| `hipaa-compliance` | HIPAA Privacy/Security/Breach practices for PHI/ePHI systems |

### System shape

```text
Client (frontend/nextjs-web | frontend/react-native-app)
      → Supabase Auth
      → backend/fastapi-backend (REST + WebSockets)
              │ enqueue
              ▼
         Redis queue
              │
              ▼
     backend/async-job-processor
              └─ backend/ai-job-workflows

Cross-cutting: shared/observability + shared/secrets + shared/hipaa-compliance + backend/best-practices
```

## Install (personal — all projects)

Skill dirs stay **flat** under `~/.cursor/skills/<name>` and `~/.claude/skills/<name>` (tool discovery).

```powershell
$map = @{
  "backend\fastapi-backend" = "fastapi-backend"
  "backend\async-job-processor" = "async-job-processor"
  "backend\ai-job-workflows" = "ai-job-workflows"
  "backend\backend-best-practices" = "backend-best-practices"
  "frontend\react-native-app" = "react-native-app"
  "frontend\nextjs-web" = "nextjs-web"
  "shared\secrets-env-discipline" = "secrets-env-discipline"
  "shared\backend-observability" = "backend-observability"
  "shared\hipaa-compliance" = "hipaa-compliance"
}
foreach ($pair in $map.GetEnumerator()) {
  foreach ($root in @("$env:USERPROFILE\.cursor\skills", "$env:USERPROFILE\.claude\skills")) {
    New-Item -ItemType Directory -Force -Path $root | Out-Null
    $dest = Join-Path $root $pair.Value
    if (Test-Path $dest) { Remove-Item -Recurse -Force $dest }
    Copy-Item -Recurse -Force ".\$($pair.Key)" $dest
  }
}
```

### Sync project mirrors

```powershell
$map = @{
  "backend\fastapi-backend" = "fastapi-backend"
  "backend\async-job-processor" = "async-job-processor"
  "backend\ai-job-workflows" = "ai-job-workflows"
  "backend\backend-best-practices" = "backend-best-practices"
  "frontend\react-native-app" = "react-native-app"
  "frontend\nextjs-web" = "nextjs-web"
  "shared\secrets-env-discipline" = "secrets-env-discipline"
  "shared\backend-observability" = "backend-observability"
  "shared\hipaa-compliance" = "hipaa-compliance"
}
foreach ($pair in $map.GetEnumerator()) {
  foreach ($root in @(".\.cursor\skills", ".\.claude\skills")) {
    New-Item -ItemType Directory -Force -Path $root | Out-Null
    $dest = Join-Path $root $pair.Value
    if (Test-Path $dest) { Remove-Item -Recurse -Force $dest }
    Copy-Item -Recurse -Force ".\$($pair.Key)" $dest
  }
}
```

Restart Cursor / Claude Code after installing so skills re-index.

## Invoke

- **Cursor:** mention the skill or description match  
- **Claude Code:** `/fastapi-backend`, `/nextjs-web`, etc.

## Conventions

- Each skill folder has `SKILL.md` + optional refs  
- Keep skills generic; product domain lives in the app  
- Frontmatter: portable `name` + `description` only  
