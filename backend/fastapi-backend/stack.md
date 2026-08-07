# Stack decisions

Enable the smallest set that unblocks the MVP. Adapters stay in the skill so wiring later is cheap.

## Decision matrix

| Need | Enable | Skip when |
|---|---|---|
| Users, relations, transactions, constraints | **Postgres** | Pure prototype with no durable relational data |
| Variable / nested documents, job artifacts, evolving JSON | **Mongo** | All data fits clean relational tables or object storage only |
| Files, images, PDFs, exports | **S3** (MinIO local) | Tiny ephemeral uploads you can keep on local FS briefly |
| Full-text / faceted / relevance search | **Elasticsearch** | `ILIKE` / Postgres FTS is enough |
| Sessions, rate limits, short-lived locks, queues-lite | **Redis** | Single-instance app with no caching needs |
| Live job progress / push notifications | **WebSockets** (+ Redis pub/sub if multi-instance) | Polling `GET /jobs/{id}` for tiny MVPs |
| Mobile/web login for customer apps | **Supabase Auth** | `local_jwt` only for offline spikes / non-customer demos |

## Common bundles

**API + Postgres only**  
CRUD apps, admin backends, most SaaS MVPs.

**API + Postgres + S3**  
Anything with uploads/downloads.

**API + Postgres + Mongo + S3**  
Relational core + document/processing payloads + binaries.

**API + Postgres + Elasticsearch**  
Catalog/search-heavy products after Postgres FTS stops scaling.

**API + Redis add-on**  
Bolt onto any bundle when you need caching, brute-force limits, or ephemeral job status.

## Defaults vs alternatives

| Default | Acceptable alternative | Notes |
|---|---|---|
| Postgres | SQLite (local demos) | Do not use SQLite as prod target |
| Beanie + PyMongo Async | Thin PyMongo repo | Prefer Beanie when documents have stable shapes |
| aioboto3 S3 | Local filesystem adapter | Same `ObjectStorage` port |
| Elasticsearch | OpenSearch | Same `SearchIndex` port |
| Redis | In-memory fake | Tests / single-process only |
| Supabase Auth + JWT verify | `local_jwt` fallback | Keep `AuthTokenVerifier` port either way |

## Anti-patterns

- Putting PDF/image bytes in Postgres or Mongo
- Querying Elasticsearch as system of record
- Importing boto3/SQLAlchemy inside route modules
- Enabling every adapter “just in case” with no env config
- Dual-writing without a primary store and compensation strategy

## Growth path

1. Start: FastAPI + settings + health + only required adapters  
2. Add ports early even if one adapter exists  
3. Introduce second store only when a concrete need appears  
4. Add Compose services alongside adapter enablement  
5. Domain packs (e.g. healthcare) layer on top of this skill—never into it
