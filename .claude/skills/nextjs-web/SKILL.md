---
name: nextjs-web
description: >-
  Scaffold a boilerplate Next.js App Router web app for the hospital/staff side:
  Supabase Auth, FastAPI BFF-style client, role-aware layouts, and WebSocket-ready
  status UI. Use when building hospital portal, clinician/admin web, or Next.js
  frontend for the backend skills.
---

# Next.js Web (Hospital / Staff)

Boilerplate **hospital-side web app** (clinicians, admins, ops) — not the marketing site, not the patient mobile app.

Stack aligns with `fastapi-backend` + Supabase Auth. Companion mobile: `react-native-app`.

## Product framing

| Audience | This skill |
|---|---|
| Hospital staff / clinicians / admins | **Yes** |
| Public marketing landing | No (separate surface) |
| Patient mobile | Use `react-native-app` |

Treat the UI as an **application shell**: nav + workspace + detail panels. Dashboard-style layouts are appropriate here.

## Defaults

| Concern | Default | Notes |
|---|---|---|
| Framework | **Next.js** App Router | TypeScript strict |
| Hosting target | Node server or Vercel | Avoid relying on Edge for WS |
| Auth | **Supabase Auth** (SSR-friendly) | Cookie/session via `@supabase/ssr` |
| Data API | FastAPI (browser or Route Handlers as BFF) | Bearer or server-side token forward |
| Realtime | Browser WebSocket to API `/ws` | Job/status push |
| Server state | TanStack Query (client) | Server Components for shell where easy |
| Forms | React Hook Form + Zod | |
| Styling | CSS Modules or Tailwind | One system; no random UI kits |
| Env | `NEXT_PUBLIC_*` for public; server secrets server-only | |

## When to use

- Hospital portal MVP (worklists, patient charts summary, uploads, job status)
- Staff login with roles (`clinician`, `admin`, …) enforced with API authz
- Web-only workflows that don’t belong on mobile first

## Workflow

```
Next.js hospital scaffold:
- [ ] 1. Create Next.js TS App Router app
- [ ] 2. Env + Supabase SSR clients (browser/server)
- [ ] 3. Auth routes (login/callback) + middleware session gate
- [ ] 4. App shell layout (sidebar/top nav) for staff roles
- [ ] 5. API client to FastAPI (server + client variants)
- [ ] 6. Example worklist page + detail route
- [ ] 7. Upload → enqueue job → WS/status panel pattern
- [ ] 8. Role-gated admin section stub
```

### 1. Create app

```bash
npx create-next-app@latest <app-name> --typescript --eslint --app --src-dir --import-alias "@/*"
```

Suggested tree:

```text
src/
  app/
    (auth)/
      login/page.tsx
      callback/route.ts
    (staff)/
      layout.tsx              # shell + require session
      page.tsx               # worklist home
      patients/[id]/page.tsx
      jobs/[id]/page.tsx
      admin/page.tsx         # role gate
    layout.tsx
    providers.tsx
  components/
    shell/
    status/
  lib/
    supabase/
      client.ts
      server.ts
      middleware.ts
    api.ts
    ws.ts
  features/
    worklist/
    jobs/
middleware.ts                  # session refresh + route protection
```

### 2. Env

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000/ws
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
# server-only if needed later:
# SUPABASE_SERVICE_ROLE_KEY=   # never expose to client
```

### 3. Auth

- Use `@supabase/ssr` for cookie sessions in App Router  
- `middleware.ts` refreshes session; redirect unauthenticated users from `(staff)/*`  
- Login via Supabase (email/password or SSO later)  
- After login, call FastAPI `GET /api/v1/me` to load **app roles** (Postgres), not only JWT claims  

### 4. Staff shell

Hospital UX baseline:

- Persistent nav: Worklist, Patients/Records, Jobs/Uploads, Admin (if role)  
- Dense, readable typography — clinical apps prioritize scanability over marketing flair  
- Clear page title + one primary action per view  
- Avoid decorative hero/marketing patterns inside the staff app  

Visual direction: calm neutrals, strong contrast for critical alerts, no purple-glow AI aesthetic. Prefer a purposeful font pair (not default Inter-only if easy via `next/font`) but keep the shell restrained.

### 5. API access patterns

**Preferred MVP:** browser calls FastAPI with Supabase access token from session.

```ts
// lib/api.ts — attach Authorization: Bearer <access_token>
```

Optional BFF: Next Route Handlers forward to FastAPI with server session — use when hiding token logic or aggregating calls.

Never put business authz only in Next middleware — **FastAPI still enforces**.

### 6. Example screens (boilerplate)

Ship stubs that compile:

1. **Worklist** — table/list from FastAPI  
2. **Detail** — summary + actions  
3. **Upload / job** — presign or upload metadata → `202` + `job_id` → status panel  
4. **Admin** — gated by role from `/me`  

### 7. Jobs + WebSocket

1. Start job via REST → `job_id`  
2. Connect WS with access token (`fastapi-backend` / `websockets.md`)  
3. Subscribe `jobs:{job_id}`  
4. Show progress; fallback poll `GET /jobs/{id}`  

### 8. Roles

| Role (example) | Can access |
|---|---|
| `clinician` | worklist, patient summary, jobs |
| `admin` | above + admin settings |

Exact role strings must match backend. Hide nav items client-side **and** expect 403 from API.

## Hard rules

1. This skill builds a **staff application shell**, not a landing page.  
2. **Supabase Auth** for identity; FastAPI for data + authz.  
3. No service-role keys in `NEXT_PUBLIC_*`.  
4. No heavy OCR/AI in the browser — enqueue worker jobs.  
5. Middleware gates routes; services/API enforce permissions.  
6. Keep features in `src/features/*`; routes stay thin.  
7. Align envelopes/channels with backend skills.  

## Packages (typical)

```bash
npm i @supabase/supabase-js @supabase/ssr @tanstack/react-query zod react-hook-form @hookform/resolvers
```

## Output expectations

When applying this skill:

1. Scaffold App Router + Supabase SSR + middleware  
2. Staff shell layout with auth gate  
3. `/me`-aware role stub + one worklist page  
4. API client + job status pattern (WS optional but wired)  
5. `.env.example` documented  
6. TODOs only for real hospital domain screens  

## Additional resources

- `fastapi-backend` — `auth.md`, `websockets.md`, error envelope  
- `react-native-app` — patient/mobile client  
- `backend-best-practices` — thin clients, no processing on FE  
- `secrets-env-discipline` — env hygiene  
