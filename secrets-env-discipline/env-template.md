# `.env.example` starter

Copy into each service repo and trim unused adapters.

```bash
# --- core (both) ---
ENV=local
SERVICE_NAME=api
DEBUG=true

# --- api auth ---
JWT_SECRET=changeme-use-long-random-string
JWT_ACCESS_TTL_SECONDS=900
JWT_REFRESH_TTL_SECONDS=1209600
JWT_ISSUER=api
CORS_ORIGINS=["http://localhost:3000","http://localhost:5173"]

# --- postgres (both) ---
DATABASE_URL=postgresql+asyncpg://app:app@localhost:5432/app

# --- mongo (both, optional) ---
MONGO_URL=mongodb://localhost:27017
MONGO_DB=app

# --- redis (both when queue/cache on) ---
REDIS_URL=redis://localhost:6379/0

# --- s3 / minio (both, optional) ---
S3_ENDPOINT_URL=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=app
S3_REGION=us-east-1

# --- elasticsearch (optional) ---
ELASTICSEARCH_URL=http://localhost:9200

# --- observability ---
SENTRY_DSN=
LOG_LEVEL=INFO
```

Worker copy: set `SERVICE_NAME=worker`; omit `JWT_*` / `CORS_*` if unused.
