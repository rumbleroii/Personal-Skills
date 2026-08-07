---
name: react-native-app
description: >-
  Scaffold a boilerplate Expo React Native app (iOS/Android) that talks to the
  FastAPI backend with Supabase Auth, typed API client, navigation, and
  WebSocket-ready hooks. Use when starting a mobile app, Expo/React Native
  MVP, or cross-platform client for the backend skills.
---

# React Native App (Expo)

Boilerplate **mobile client** for the backend kit (`fastapi-backend` + Supabase Auth). Prefer **Expo (managed)** + TypeScript. Keep UI simple and product-ready — not a marketing site.

Companion: `nextjs-web` (hospital web), `fastapi-backend`, `secrets-env-discipline`.

## Defaults

| Concern | Default | Notes |
|---|---|---|
| Framework | **Expo** (SDK current stable) | Bare RN only if forced |
| Language | TypeScript | Strict |
| Router | **Expo Router** (file-based) | Deep links ready |
| Auth | **Supabase JS** client | Same project as API |
| API | FastAPI REST via typed fetch/client | Bearer access token |
| Realtime | WS hook (optional) | Job progress / push |
| State | React Query (TanStack Query) + light context | Server state in RQ |
| Forms | React Hook Form + Zod | Shared schemas where possible |
| UI | Minimal custom components | Avoid heavy UI kits unless requested |
| Env | `expo-constants` + `app.config` extra | No secrets in repo |

## When to use

- New mobile MVP (patient, field, or general consumer)
- Need iOS + Android from one codebase
- Must use Supabase login + FastAPI business APIs

## Workflow

```
RN scaffold:
- [ ] 1. Create Expo app (TypeScript + Expo Router)
- [ ] 2. Env + app config (API URL, Supabase URL/anon key)
- [ ] 3. Supabase auth session provider
- [ ] 4. API client (attach Bearer, handle 401 refresh)
- [ ] 5. Auth screens + protected route groups
- [ ] 6. Feature screens (list/detail) via React Query
- [ ] 7. Optional WS hook for job/status channels
- [ ] 8. Basic error/empty/loading patterns
```

### 1. Create app

```bash
npx create-expo-app@latest <app-name> --template tabs
# or blank + add expo-router
```

Prefer Expo Router `app/` layout:

```text
app/
  _layout.tsx              # providers
  (auth)/
    login.tsx
    _layout.tsx
  (app)/
    _layout.tsx            # requires session
    index.tsx
    ...
src/
  lib/supabase.ts
  lib/api.ts
  lib/ws.ts
  providers/auth.tsx
  providers/query.tsx
  features/...
```

### 2. Env

```bash
EXPO_PUBLIC_API_URL=http://localhost:8000
EXPO_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJ...
EXPO_PUBLIC_WS_URL=ws://localhost:8000/ws
```

Only **anon** key on device — never service role.

### 3–4. Auth + API

- `supabase.auth.signInWithPassword` / OAuth / magic link as product needs  
- Persist session (Expo SecureStore adapter recommended)  
- API client reads `session.access_token` → `Authorization: Bearer …`  
- On `401`, `supabase.auth.refreshSession()` once then retry; else sign out  

Do **not** implement DIY JWT login against FastAPI when Supabase is enabled.

### 5. Route protection

- `(auth)` group if no session  
- `(app)` group redirects to login when signed out  
- Bootstrap: wait for `onAuthStateChange` before rendering stacks  

### 6. Data

- React Query for GET/mutations  
- Mutations invalidate related queries  
- Map FastAPI error envelope `{ error: { code, message } }` to toasts/inline errors  

### 7. WebSockets (optional)

- Connect with `?token=<access_token>` after login  
- Subscribe to `jobs:{job_id}` / `user:{user_id}` per `fastapi-backend` / `websockets.md`  
- Reconnect with backoff; pause in background if needed  

### 8. UX baselines

- Loading / empty / error states on every list  
- Pull-to-refresh where lists exist  
- Accessible tap targets; don’t block UI thread with heavy work  

## Hard rules

1. **Expo + TypeScript** unless user forbids.  
2. **Supabase Auth on client**; FastAPI for business data.  
3. **No secrets** beyond public anon/API URL.  
4. **No heavy processing** on device that belongs on the worker.  
5. Keep feature code under `src/features/<name>` — screens stay thin.  
6. Match backend error/auth contracts — don’t invent parallel auth.  

## Packages (typical)

```bash
npx expo install @supabase/supabase-js @react-native-async-storage/async-storage expo-secure-store
npm i @tanstack/react-query zod react-hook-form @hookform/resolvers
```

## Output expectations

When applying this skill:

1. Scaffold Expo Router app structure  
2. Wire Supabase + API client + auth gates  
3. Ship one authenticated home screen + login  
4. Document env vars in `.env.example`  
5. Leave clear TODOs for product screens only  

## Additional resources

- Backend contracts: companion `fastapi-backend` (`auth.md`, `websockets.md`)  
- Hospital **web** staff UI: companion `nextjs-web`
