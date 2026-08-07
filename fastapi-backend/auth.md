# Auth (Supabase-first)

Customer identity is **hard to get right**. Default to **Supabase Auth** for authentication. Your API still owns **authorization** (roles, ownership, tenant access).

```text
Client
  ├─ sign up / login / OAuth / password reset  →  Supabase Auth
  └─ API calls with Bearer access token       →  FastAPI
                                                ├─ verify Supabase JWT
                                                ├─ load app user profile (Postgres)
                                                └─ enforce authz in services
```

## Split of responsibility

| Concern | Owner |
|---|---|
| Sign up, login, logout, refresh, OAuth, magic link, password reset | **Supabase Auth** |
| Issue/rotate session JWTs | **Supabase Auth** |
| Verify JWT on each API request | **Your API** (`AuthTokenVerifier` adapter) |
| App profile, roles, org membership, domain permissions | **Your Postgres + services** |
| Row-level “can this user touch this resource?” | **Your services** (never only JWT claims) |

Do **not** re-implement password hashing / refresh-token tables in the API when Supabase Auth is enabled.

## Why this for customer data MVPs

- Battle-tested auth flows (less DIY crypto debt)
- Email confirm, recovery, session revocation patterns out of the box
- Clear path to production without rewriting login
- You still control sensitive **authorization** next to your domain data

Supabase Auth is not “all security.” You still need: authz checks, secrets discipline, least-privilege DB/storage, audit logs, and careful PII handling.

## Settings

```python
# Auth provider: supabase (default) | local_jwt (fallback only)
auth_provider: Literal["supabase", "local_jwt"] = "supabase"

# Supabase
supabase_url: str | None = None           # https://xxxx.supabase.co
supabase_anon_key: str | None = None      # browser/client key (not for server secrets)
supabase_jwt_secret: str | None = None    # JWT secret from Supabase project settings (server)
# optional later: supabase_service_role_key for admin ops only — never ship to clients

@property
def supabase_auth_enabled(self) -> bool:
    return self.auth_provider == "supabase" and bool(
        self.supabase_url and self.supabase_jwt_secret
    )
```

Clients talk to Supabase directly (or via official SDK) using the **anon** key.  
API verifies tokens with **JWT secret** (or JWKS if you standardize on that later).

## Port

Prefer a verify-focused port (Supabase issues tokens; you rarely mint them):

```python
class AuthTokenVerifier(Protocol):
    def verify_access_token(self, token: str) -> dict[str, Any]:
        """Return claims; must include stable subject id (sub)."""
```

Optional admin port (server-only, service role):

```python
class IdentityAdmin(Protocol):
    async def get_user(self, subject: str) -> dict[str, Any]: ...
```

Keep `TokenService` (issue/verify) **only** for `auth_provider=local_jwt` fallback.

## Adapter

`app/adapters/auth/supabase_jwt.py`

- Verify Bearer JWT with `supabase_jwt_secret`, audience/issuer checks as recommended by Supabase docs
- Extract `sub` as the stable identity id
- Map optional claims (`email`, `role`, app_metadata) carefully — **do not trust client-editable metadata for authz**

## App user model (Postgres)

On first authenticated request (or via webhook/`/me` bootstrap):

```text
users
  id (uuid, app pk)
  auth_subject (text, unique)  -- Supabase user id (JWT sub)
  email
  ...
```

Roles/memberships live in **your** tables (`roles`, `org_members`, …), not only in Supabase metadata.

## HTTP surface

| Route | When Supabase is default |
|---|---|
| Client login/signup | **Supabase** (not your API) |
| `GET /api/v1/me` | Your API — verify JWT, return profile + roles |
| `PATCH /api/v1/me` | Your API — profile fields you own |
| `/api/v1/auth/login` | **Omit** (or thin proxy only if you must hide Supabase) |

Mobile/web: use Supabase SDK → attach `Authorization: Bearer <access_token>` to API calls.

## Deps (unchanged shape)

```python
async def get_current_user(request: Request) -> CurrentUser:
    verifier: AuthTokenVerifier = request.app.state.auth_verifier
    token = bearer_from(request)
    claims = verifier.verify_access_token(token)
    profile = await users.get_or_provision(auth_subject=claims["sub"], email=claims.get("email"))
    return CurrentUser(id=profile.id, auth_subject=claims["sub"], roles=profile.roles)
```

## Middleware

Same as before: CORS, request-id, security headers.  
Optional auth-context middleware may parse Bearer tokens; **enforcement stays in Depends**.

## Fallback: local JWT

Use only when Supabase is unavailable or for offline spikes:

- `auth_provider=local_jwt`
- `adapters/auth/jwt.py` + password hashing
- Document clearly as non-default for customer-data apps

## Scaffold packages

```bash
uv add PyJWT                    # verify Supabase JWT
# optional admin/server helpers later:
# uv add supabase
```

## Security checklist (auth)

- [ ] Anon key only in clients; service role **never** in mobile/web
- [ ] API verifies JWT on every protected route
- [ ] Authz in services using Postgres roles/membership
- [ ] JWT secret / service role only in server env (see `secrets-env-discipline`)
- [ ] Do not put PHI into JWT claims
- [ ] Provision/link app user by `sub`; never trust email alone as the primary key
