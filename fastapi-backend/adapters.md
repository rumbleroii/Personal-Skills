# Adapters

Ports live in `app/ports/`. Implementations live in `app/adapters/<vendor>/`. Bind in `app/deps.py`.

## Settings keys

Use optional URLs/flags so unused systems stay off:

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    app_name: str = "api"
    env: str = "local"
    debug: bool = False

    # Auth
    jwt_secret: str | None = None
    jwt_access_ttl_seconds: int = 900
    jwt_refresh_ttl_seconds: int = 60 * 60 * 24 * 14
    jwt_issuer: str = "api"

    # Postgres
    database_url: str | None = None  # postgresql+asyncpg://...

    # Mongo
    mongo_url: str | None = None
    mongo_db: str = "app"

    # S3 / MinIO
    s3_endpoint_url: str | None = None  # None => real AWS
    s3_access_key: str | None = None
    s3_secret_key: str | None = None
    s3_bucket: str | None = None
    s3_region: str = "us-east-1"

    # Elasticsearch / OpenSearch
    elasticsearch_url: str | None = None

    # Redis
    redis_url: str | None = None

    @property
    def postgres_enabled(self) -> bool: return bool(self.database_url)
    @property
    def mongo_enabled(self) -> bool: return bool(self.mongo_url)
    @property
    def s3_enabled(self) -> bool: return bool(self.s3_bucket and self.s3_access_key)
    @property
    def elasticsearch_enabled(self) -> bool: return bool(self.elasticsearch_url)
    @property
    def redis_enabled(self) -> bool: return bool(self.redis_url)
    @property
    def jwt_enabled(self) -> bool: return bool(self.jwt_secret)
```

## Port skeletons

Keep protocols small. Expand only when a use-case needs it.

### RelationalStore

```python
from typing import Protocol, AsyncIterator
from sqlalchemy.ext.asyncio import AsyncSession, AsyncEngine

class RelationalStore(Protocol):
    @property
    def engine(self) -> AsyncEngine: ...
    def session(self) -> AsyncIterator[AsyncSession]: ...
    async def health(self) -> bool: ...
```

**Adapter:** SQLAlchemy 2 async engine (`asyncpg`). Session per request via `async with`. Alembic for migrations. SQLite: `sqlite+aiosqlite:///` for local demos only.

### DocumentStore

```python
from typing import Protocol, Any

class DocumentStore(Protocol):
    async def insert(self, collection: str, doc: dict[str, Any]) -> str: ...
    async def get(self, collection: str, id: str) -> dict[str, Any] | None: ...
    async def update(self, collection: str, id: str, patch: dict[str, Any]) -> bool: ...
    async def delete(self, collection: str, id: str) -> bool: ...
    async def find(self, collection: str, query: dict[str, Any], *, limit: int = 50) -> list[dict[str, Any]]: ...
    async def health(self) -> bool: ...
```

**Preferred adapter:** Beanie on **PyMongo Async** (`AsyncMongoClient`). Define Beanie `Document` models per collection when schema is stable; for highly variable payloads, a thin Motor/PyMongo repository behind this port is fine.

Init once in lifespan:

```python
client = AsyncMongoClient(settings.mongo_url)
await init_beanie(database=client[settings.mongo_db], document_models=[...])
```

Avoid Motor-first new code (deprecated path). Fall back to Motor only if a dependency forces it.

### ObjectStorage

```python
from typing import Protocol, BinaryIO

class ObjectStorage(Protocol):
    async def put(self, key: str, body: bytes | BinaryIO, content_type: str) -> str: ...
    async def get(self, key: str) -> bytes: ...
    async def delete(self, key: str) -> None: ...
    async def presign_get(self, key: str, expires_seconds: int = 3600) -> str: ...
    async def presign_put(self, key: str, expires_seconds: int = 3600) -> str: ...
    async def health(self) -> bool: ...
```

**Adapters:**

1. `S3ObjectStorage` — aioboto3, works with AWS and MinIO (`endpoint_url`)
2. `LocalObjectStorage` — filesystem under `./.data/objects` for offline MVP

Key convention: `{env}/{resource_type}/{resource_id}/{filename}`.

Store only keys/URLs in DB rows; never file bytes in Postgres/Mongo.

### SearchIndex

```python
from typing import Protocol, Any

class SearchIndex(Protocol):
    async def index(self, index: str, id: str, document: dict[str, Any]) -> None: ...
    async def delete(self, index: str, id: str) -> None: ...
    async def search(self, index: str, query: dict[str, Any]) -> list[dict[str, Any]]: ...
    async def health(self) -> bool: ...
```

**Adapter:** official `elasticsearch` async client. For OpenSearch, use `opensearch-py` async client behind the same port. Keep query DSL in the adapter or a dedicated query builder—not in route handlers.

Index naming: `{env}_{domain}` (e.g. `local_products`).

### Cache

```python
from typing import Protocol

class Cache(Protocol):
    async def get(self, key: str) -> bytes | None: ...
    async def set(self, key: str, value: bytes, ttl_seconds: int | None = None) -> None: ...
    async def delete(self, key: str) -> None: ...
    async def health(self) -> bool: ...
```

**Adapter:** `redis.asyncio`. Use for sessions, rate limits, short-lived job status—not primary data.

### TokenService

```python
from typing import Protocol, Any

class TokenService(Protocol):
    def issue_access(self, subject: str, claims: dict[str, Any] | None = None) -> str: ...
    def issue_refresh(self, subject: str) -> str: ...
    def verify(self, token: str, *, refresh: bool = False) -> dict[str, Any]: ...
```

**Adapter:** `app/adapters/auth/jwt.py` — PyJWT + secret from settings. Persist refresh token hashes if rotation/revoke is required (Postgres `refresh_tokens` table via models).

**Password adapter:** `app/adapters/auth/password.py` — hash/verify with argon2 (`pwdlib` or `argon2-cffi`). Only used from `AuthService`, never from routers.

---

## Auth: adapters + middleware + deps

Auth is split on purpose:

| Piece | Where | Does |
|---|---|---|
| JWT issue/verify | `adapters/auth/jwt.py` | crypto only |
| Password hash/verify | `adapters/auth/password.py` | crypto only |
| Login/register/refresh | `services/auth.py` | use-cases |
| HTTP routes | `api/v1/auth.py` | `/login`, `/refresh`, `/me` |
| Request schemas | `schemas/auth.py` | `LoginRequest`, `TokenPair`, … |
| User persistence | `models/user.py` | SQLAlchemy user row |
| Cross-cutting HTTP | `core/middleware.py` | CORS, request-id, security headers |
| “Who is calling?” | `api/deps.py` | `CurrentUser`, `require_roles` |

### Middleware (always register)

In `app/core/middleware.py` + `register_middleware(app)`:

1. **CORSMiddleware** — allow configured origins; credentials if cookie/auth headers needed  
2. **RequestIdMiddleware** — set/propagate `X-Request-ID`  
3. **SecurityHeadersMiddleware** — `X-Content-Type-Options`, `X-Frame-Options`, etc.  
4. Optional **AuthContextMiddleware** — if `Authorization: Bearer …` present, verify access token and stash claims on `request.state.user_claims` (do **not** hard-fail here; public routes must still work)

Prefer **Depends for enforcement**, middleware only for optional context + headers.

```python
# app/core/middleware.py (shape)
def register_middleware(app: FastAPI) -> None:
    settings = get_settings()
    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.cors_origins,
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    app.add_middleware(RequestIdMiddleware)
    app.add_middleware(SecurityHeadersMiddleware)
    if settings.jwt_enabled:
        app.add_middleware(AuthContextMiddleware)  # optional parse only
```

Add settings:

```python
cors_origins: list[str] = ["http://localhost:3000", "http://localhost:5173"]
```

### Auth deps (enforce on protected routes)

```python
# app/api/deps.py
async def get_current_user(request: Request) -> CurrentUser:
    tokens: TokenService = request.app.state.tokens
    header = request.headers.get("Authorization")
    if not header or not header.startswith("Bearer "):
        raise Unauthorized("missing_bearer_token")
    claims = tokens.verify(header.removeprefix("Bearer ").strip())
    return CurrentUser(id=claims["sub"], roles=claims.get("roles", []))

def require_roles(*roles: str):
    async def _inner(user: Annotated[CurrentUser, Depends(get_current_user)]) -> CurrentUser:
        if not set(roles).intersection(user.roles):
            raise Forbidden("insufficient_role")
        return user
    return _inner

CurrentUserDep = Annotated[CurrentUser, Depends(get_current_user)]
```

### Router usage

```python
@router.get("/me", response_model=UserRead)
async def me(user: CurrentUserDep, svc: AuthServiceDep):
    return await svc.get_user(user.id)

@router.get("/admin", dependencies=[Depends(require_roles("admin"))])
async def admin_only(): ...
```

### Auth service responsibilities

- register / login / refresh / logout  
- call password + token adapters  
- load/store user model via relational port/session  
- never read raw `Authorization` headers (router/deps do that)

## Lifespan wiring pattern

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    settings = get_settings()
    app.state.settings = settings

    if settings.postgres_enabled:
        app.state.db = await build_postgres(settings)
    if settings.mongo_enabled:
        app.state.mongo = await build_mongo(settings)
    if settings.s3_enabled:
        app.state.storage = build_s3(settings)
    elif settings.env == "local":
        app.state.storage = LocalObjectStorage()
    if settings.elasticsearch_enabled:
        app.state.search = build_elasticsearch(settings)
    if settings.redis_enabled:
        app.state.cache = build_redis(settings)
    if settings.jwt_enabled:
        app.state.tokens = JwtTokenService(settings)

    yield

    # close clients in reverse order
```

## Deps pattern

```python
def get_storage(request: Request) -> ObjectStorage:
    return request.app.state.storage

StorageDep = Annotated[ObjectStorage, Depends(get_storage)]
```

Services accept ports in `__init__` or as function args from deps—never import `aioboto3` inside a service.

## Cross-store linking

When two stores cooperate:

1. Primary metadata row in Postgres (or your system-of-record)
2. Foreign reference fields: `object_key`, `mongo_id`, `search_index`, `search_id`
3. Writes: DB row first (pending) → blob/doc/index → mark ready; compensate/delete orphans on failure
4. Deletes: mark deleted in primary → async cleanup of blob/doc/index

## Docker Compose snippets

Enable only what the app needs:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    ports: ["5432:5432"]

  mongo:
    image: mongo:7
    ports: ["27017:27017"]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    ports: ["9200:9200"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports: ["9000:9000", "9001:9001"]
```

## Fake adapters for tests

Implement the same Protocols with in-memory dicts / temp dirs. Unit-test services against fakes; reserve integration marks for Compose-backed smoke tests.
