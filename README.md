# Personal-Skills

Personal **Agent Skills** for rapid MVP prototyping — works with **Cursor** and **Claude Code**.

Same `SKILL.md` format (Agent Skills spec). Mirrored for each tool’s discovery path.

## Layout

| Location | For |
|---|---|
| `<skill-name>/` at repo root | **Canonical source** — edit here |
| `.cursor/skills/<name>/` | Cursor project auto-discovery |
| `.claude/skills/<name>/` | Claude Code project auto-discovery |

After editing a skill at repo root, re-copy into `.cursor/skills` and `.claude/skills` (or run the install commands below).

## Skills

| Skill | Purpose |
|---|---|
| `fastapi-backend` | Thin HTTP API: routes, services, **Supabase Auth**, **WebSockets**, adapters, enqueue jobs |
| `async-job-processor` | Separate worker for file/long-running processing |
| `ai-job-workflows` | LangChain/LangGraph AI jobs on the worker |
| `react-native-app` | Expo React Native mobile boilerplate (Supabase + FastAPI) |
| `nextjs-web` | Next.js **hospital/staff** web boilerplate |
| `backend-observability` | Logs, correlation IDs, metrics, tracing, alerts |
| `secrets-env-discipline` | Secrets, `.env.example`, typed settings hygiene |
| `backend-best-practices` | Always-on tech-debt guards while developing |

### System shape

```text
Client (nextjs-web hospital | react-native-app)
      → Supabase Auth
      → fastapi-backend (REST + WebSockets)
              │ enqueue
              ▼
         Redis queue
              │
              ▼
     async-job-processor
              └─ ai-job-workflows

Cross-cutting: observability + secrets discipline + best-practices
```

Boundary details: [async-job-processor/boundary.md](async-job-processor/boundary.md).

## Install (personal — all projects)

### Cursor → `~/.cursor/skills`

```powershell
$skills = @(
  "fastapi-backend","async-job-processor","ai-job-workflows",
  "react-native-app","nextjs-web",
  "backend-observability","secrets-env-discipline","backend-best-practices"
)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.cursor\skills" | Out-Null
foreach ($s in $skills) {
  Copy-Item -Recurse -Force ".\$s" "$env:USERPROFILE\.cursor\skills\$s"
}
```

### Claude Code → `~/.claude/skills`

```powershell
$skills = @(
  "fastapi-backend","async-job-processor","ai-job-workflows",
  "react-native-app","nextjs-web",
  "backend-observability","secrets-env-discipline","backend-best-practices"
)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills" | Out-Null
foreach ($s in $skills) {
  Copy-Item -Recurse -Force ".\$s" "$env:USERPROFILE\.claude\skills\$s"
}
```

```bash
# Cursor
for s in fastapi-backend async-job-processor ai-job-workflows react-native-app nextjs-web backend-observability secrets-env-discipline backend-best-practices; do
  mkdir -p ~/.cursor/skills && cp -R "$s" ~/.cursor/skills/"$s"
done

# Claude Code
for s in fastapi-backend async-job-processor ai-job-workflows react-native-app nextjs-web backend-observability secrets-env-discipline backend-best-practices; do
  mkdir -p ~/.claude/skills && cp -R "$s" ~/.claude/skills/"$s"
done
```

### Sync project mirrors (after editing root skills)

```powershell
$skills = @(
  "fastapi-backend","async-job-processor","ai-job-workflows",
  "react-native-app","nextjs-web",
  "backend-observability","secrets-env-discipline","backend-best-practices"
)
foreach ($s in $skills) {
  Copy-Item -Recurse -Force ".\$s" ".\.cursor\skills\$s"
  Copy-Item -Recurse -Force ".\$s" ".\.claude\skills\$s"
}
```

Restart the Claude Code / Cursor session after installing so skills are re-indexed.

## Invoke

- **Cursor:** mention the skill or rely on description-based discovery  
- **Claude Code:** `/fastapi-backend` (slash by skill name) or automatic match via `description`

## Conventions

- Each skill is a folder with `SKILL.md` + optional refs  
- Keep skills generic; put product domain in the target app  
- Progressive disclosure: essentials in `SKILL.md`, detail in linked refs  
- Frontmatter: `name` + `description` only (portable across Cursor and Claude)
