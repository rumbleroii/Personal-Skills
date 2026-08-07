---
name: secrets-env-discipline
description: >-
  Enforce secrets and environment variable discipline for FastAPI APIs and
  workers: .env.example, no committed secrets, typed settings, least privilege,
  and safe logging. Use when configuring env vars, secrets, Settings classes,
  deployment config, or the user mentions .env, credentials, or secret management.
---

# Secrets & Env Discipline

Misconfigured secrets are the fastest way to burn an MVP. Apply this every time settings or deploy config change.

## Goals

1. **No secrets in git** — ever  
2. **One typed Settings object** — no scattered `os.getenv`  
3. **Document every variable** in `.env.example`  
4. **Fail fast** if required secrets missing in non-local envs  
5. **Never log or return secrets**

## Workflow

```
Env / secrets pass:
- [ ] 1. Inventory variables by service
- [ ] 2. Update Settings + .env.example
- [ ] 3. Confirm .gitignore + scan for leaked secrets
- [ ] 4. Wire required-vs-optional rules
- [ ] 5. Document local / staging / prod sources
- [ ] 6. Scrub logs and error trackers
```

### 1. Inventory

Per service (`api`, `worker`), list:

| Name | Secret? | Required in | Example |
|---|---|---|---|
| `DATABASE_URL` | yes | all shared envs | `postgresql+asyncpg://...` |
| `JWT_SECRET` | yes | api | long random |
| `REDIS_URL` | maybe | when queue/cache on | `redis://...` |
| `S3_SECRET_KEY` | yes | when S3 on | … |
| `SENTRY_DSN` | yes-ish | staging/prod | … |
| `ENV` | no | always | `local` |

Keep API and worker inventories separate when values differ (e.g. worker may not need `JWT_SECRET`).

### 2. Settings rules

- Use `pydantic-settings` only (`app/settings.py`)  
- `extra="ignore"` to avoid crashes on unknown ops-injected vars  
- Secrets typed as `str | None` with enablement properties, **or** required when feature on  
- Never hardcode passwords, tokens, keys, DSNs in code  
- Prefer URL forms (`DATABASE_URL`) over 5 separate host/user/pass fields unless needed  

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    env: Literal["local", "staging", "prod"] = "local"
    service_name: str = "api"

    database_url: str | None = None
    jwt_secret: str | None = None
    # ...
```

Validation idea:

- `local`: allow missing optional deps  
- `staging`/`prod`: if feature enabled, required secrets must be non-empty; `jwt_secret` min length enforced  

### 3. Files that exist

| File | Contains secrets? | Committed? |
|---|---|---|
| `.env` | yes | **Never** |
| `.env.example` | placeholders only | yes |
| `.env.local` | yes | **Never** |
| CI secrets / host env / vault | yes | via platform, not git |

`.gitignore` must include `.env`, `.env.*`, `!.env.example`.

`.env.example` rules:

- Every key the app reads appears here  
- Values are fake (`changeme`, `postgres://user:pass@localhost:5432/app`)  
- Group by adapter with comments  
- Note which service uses which keys (`api`, `worker`, `both`)

### 4. Runtime sources

| Env | Where secrets live |
|---|---|
| local | `.env` (developer machine) |
| CI | masked CI secrets |
| staging/prod | platform secret store / sealed env (Render, Railway, AWS Secrets Manager, etc.) |

Do not bake secrets into Docker images. Pass via env at runtime.

### 5. Least privilege

- Separate DB users for api vs worker when practical later  
- S3 scoped credentials (prefix-level) when possible  
- Redis without open internet exposure  
- Rotate `JWT_SECRET` only with a planned invalidation window  

### 6. Logging & errors

- Scrub `Authorization`, `cookie`, `password`, `secret`, `api_key`, connection strings  
- Sentry `before_send` scrubber required when Sentry on  
- Never put secrets in client-facing error `details`  

## Hard rules

1. If a value can access customer data or money, it is a **secret**.  
2. Secrets only via environment / secret manager — not source, not images.  
3. `.env.example` is the contract; Settings must match it.  
4. No `os.getenv` outside Settings.  
5. Prod boot fails loud on missing critical secrets.  
6. Companion skills (`backend-observability`) must scrub the same fields.

## Additional resources

- [env-template.md](env-template.md) — starter `.env.example` layout  
- Companion: `backend-observability`, `backend-best-practices`
