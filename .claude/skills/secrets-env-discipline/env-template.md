# `.env.example` starter

Copy into each service repo and trim unused adapters.

```bash
# --- core (both) ---
ENV=local
SERVICE_NAME=api
DEBUG=true

# --- api auth (Supabase default) ---
AUTH_PROVIDER=supabase
SUPABASE_URL=https://YOUR_PROJECT.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_JWT_SECRET=your-jwt-secret-from-supabase-settings
# SUPABASE_SERVICE_ROLE_KEY=  # server admin only — never ship to clients
CORS_ORIGINS=["http://localhost:3000","http://localhost:5173"]

# --- local_jwt fallback only (AUTH_PROVIDER=local_jwt) ---
# JWT_SECRET=changeme-use-long-random-string
# JWT_ACCESS_TTL_SECONDS=900
# JWT_REFRESH_TTL_SECONDS=1209600
# JWT_ISSUER=api

# --- postgres (both) ---
DATABASE_URL=postgresql+asyncpg://app:app@localhost:5432/app

# --- mongo (both, optional) ---
MONGO_URL=mongodb://localhost:27017
MONGO_DB=app

# --- redis (both when queue/cache/WS fanout on) ---
REDIS_URL=redis://localhost:6379/0

# --- websockets (api) ---
WEBSOCKETS_ENABLED=true
WS_PATH=/ws
WS_HEARTBEAT_SECONDS=30
WS_MAX_CONNECTIONS_PER_USER=5
WS_REDIS_CHANNEL_PREFIX=ws

# --- s3 / minio (both, optional) ---
S3_ENDPOINT_URL=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=app
S3_REGION=us-east-1

# --- elasticsearch (optional) ---
ELASTICSEARCH_URL=http://localhost:9200

# --- AI (worker) ---
OPENAI_API_KEY=
# ANTHROPIC_API_KEY=
AI_CHAT_MODEL=gpt-4.1-mini
AI_REQUEST_TIMEOUT_SECONDS=60
# LANGSMITH_API_KEY=
# LANGCHAIN_TRACING_V2=false

# --- observability ---
SENTRY_DSN=
LOG_LEVEL=INFO
```

Worker copy: set `SERVICE_NAME=worker`; omit `JWT_*` / `CORS_*` if unused.
