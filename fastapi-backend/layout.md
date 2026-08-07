# MVC layout (easy map)

FastAPI is not classic MVC, but we keep the **same mental model** so every file has one obvious home:

| Classic MVC | This backend | Folder | Job in one line |
|---|---|---|---|
| **Controller** | **Routers** | `app/api/` | HTTP in/out only |
| **Model** | **Models** | `app/models/` (+ `app/domain/`) | DB shape + core business types |
| **View** | **Schemas** | `app/schemas/` | Request/response JSON contracts |
| *(use-cases)* | **Services** | `app/services/` | Business logic |
| *(infra)* | **Adapters** | `app/adapters/` | Talk to Postgres/Mongo/S3/ES/Redis/Supabase JWT |
| *(contracts)* | **Ports** | `app/ports/` | Interfaces services depend on |

**Rule of thumb:** Router validates HTTP → Service does work → Model/Adapter persists → Schema shapes the response.

```text
Client (web/mobile)
        │  HTTP JSON
        ▼
   Routers (api/)          ← Controller
        │  calls
        ▼
   Services (services/)    ← business logic
        │  uses ports
        ▼
   Adapters (adapters/)    ← Postgres / Mongo / S3 / ES / Redis / Supabase
        │
        ▼
   Models (models/)        ← DB tables / documents
```

Schemas sit beside routers (input/output). They are not models.

---

## Where does each thing go?

### Routers → `app/api/`
- Declare paths, methods, status codes
- Depend on `schemas` + `services` + `deps` (auth)
- **No** SQL, Mongo queries, boto3, business rules

```python
# app/api/v1/items.py
@router.post("", response_model=ItemRead, status_code=201)
async def create_item(body: ItemCreate, svc: ItemServiceDep, user: CurrentUser):
    return await svc.create(user_id=user.id, data=body)
```

### Services → `app/services/`
- Use-cases: create user, upload file, search, etc.
- Talk to **ports** only (not vendor SDKs)
- Enforce authz (ownership, roles) here

```python
# app/services/items.py
class ItemService:
    def __init__(self, db: RelationalStore, storage: ObjectStorage): ...
    async def create(self, user_id: str, data: ItemCreate) -> ItemRead: ...
```

### Models → `app/models/`
- **Postgres:** SQLAlchemy ORM table models
- **Mongo:** Beanie `Document` models (or keep under `adapters/mongo/models.py` if you prefer; re-export from `app/models` for discoverability)
- Reflect **how data is stored**, not how the API looks

```python
# app/models/item.py  (SQLAlchemy)
class Item(Base):
    __tablename__ = "items"
    id: Mapped[uuid.UUID] = ...
    owner_id: Mapped[uuid.UUID] = ...
    title: Mapped[str] = ...
```

Optional pure domain types (enums, value objects, domain errors) go in `app/domain/` when they have zero DB/framework imports.

### Schemas → `app/schemas/`
- Pydantic DTOs for **API boundary** only
- `Create` / `Update` / `Read` / `List` naming
- Never import SQLAlchemy/Beanie models into response models blindly—map explicitly in services

```python
# app/schemas/items.py
class ItemCreate(BaseModel):
    title: str

class ItemRead(BaseModel):
    id: UUID
    title: str
```

### Ports → `app/ports/`
- `Protocol` interfaces: `RelationalStore`, `DocumentStore`, `ObjectStorage`, `SearchIndex`, `Cache`, `AuthTokenVerifier`

### Adapters → `app/adapters/`
- Concrete vendors implementing ports
- Auth verify lives here (`adapters/auth/supabase_jwt.py`; local JWT only as fallback)

### Middleware + deps → `app/core/middleware.py` + `app/api/deps.py`
- Cross-cutting: request ID, CORS, security headers, auth context
- Per-route auth via `Depends` (preferred for “current user”)
- See [adapters.md](adapters.md) Auth section

---

## Full tree

```text
app/
  main.py                     # create_app, lifespan, mount middleware + routers
  settings.py
  deps.py                     # bind ports from app.state → Depends
  api/                        # CONTROLLERS (routers)
    router.py                 # includes v1 + health
    health.py
    deps.py                   # CurrentUser, require_roles, etc.
    v1/
      auth.py
      ...
    ws.py                     # WebSocket endpoint(s)
  schemas/                    # VIEWS (API DTOs)
    auth.py
    ws.py                     # WS envelope schemas
    ...
  models/                     # MODELS (persistence)
    base.py                   # SQLAlchemy DeclarativeBase
    user.py
    ...
  domain/                     # optional pure types / errors
    errors.py
  services/                   # use-cases
    auth.py
    realtime.py               # channel authz + fanout rules
    ...
  ports/
    relational.py
    documents.py
    storage.py
    search.py
    cache.py
    tokens.py
    realtime.py               # RealtimeBus
  adapters/
    postgres/
    mongo/
    s3/
    local_storage/
    elasticsearch/
    redis/
    realtime/
      memory.py               # single-process bus
      redis_pubsub.py         # multi-instance bus
    auth/
      supabase_jwt.py         # default
      jwt.py                  # local_jwt fallback
      password.py             # local_jwt fallback
  core/
    logging.py
    errors.py                 # exception handlers
    middleware.py             # RequestId, auth-context, security headers
    ws_manager.py             # ConnectionManager + heartbeats
alembic/
tests/
docker-compose.yml
.env.example
pyproject.toml
```

---

## Request flow (memorize this)

1. **Middleware** — request id, CORS, optional auth header parse  
2. **Router** — parse body → schema, inject deps  
3. **Auth dep** — verify Supabase JWT (adapter), load/provision `CurrentUser`  
4. **Service** — business rules, call ports  
5. **Adapter + Model** — read/write Postgres/Mongo/S3/ES/Redis  
6. **Schema** — return `*Read` model as JSON  

---

## Module import rules

| Layer | May import | Must not import |
|---|---|---|
| `api` (routers) | `schemas`, `services`, `api.deps` | `adapters`, ORM, beanie, boto3 |
| `services` | `domain`, `ports`, `schemas`, `models` (mapping ok) | FastAPI routers, vendor SDKs |
| `models` | SQLAlchemy / Beanie | FastAPI, schemas |
| `schemas` | Pydantic only | models, adapters |
| `ports` | typing / small domain types | vendors |
| `adapters` | vendors, `models`, `ports`, `settings` | routers |
| `core.middleware` | settings, light auth helpers | services, heavy business logic |

---

## Naming cheatsheet

| Thing | Name like |
|---|---|
| Router file | `api/v1/users.py` |
| Service | `UserService` in `services/users.py` |
| SQL model | `User` in `models/user.py` |
| Mongo doc | `UserDocument` or domain name in `models/` |
| Schemas | `UserCreate`, `UserUpdate`, `UserRead` |
| Port | `ObjectStorage` |
| Adapter class | `S3ObjectStorage`, `SupabaseJwtVerifier` |

---

## Minimal `main.py` shape

```python
def create_app() -> FastAPI:
    settings = get_settings()
    app = FastAPI(title=settings.app_name, lifespan=lifespan)
    register_middleware(app)              # CORS, RequestId, security headers
    register_exception_handlers(app)
    app.include_router(api_router)        # /health, /ready, /api/v1/...
    return app
```

Mount versioned routes under `/api/v1`. Keep `/health` and `/ready` at root.
