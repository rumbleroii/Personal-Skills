# WebSockets

Realtime transport for the **API process**. Optional adapter — enable when clients need push updates (job progress, presence, live feeds).

Heavy work still runs in `async-job-processor`. WS only **notifies**; it does not process files/LLMs.

```text
Client ←──WS──→ fastapi-backend (ConnectionManager)
                      │ publish/subscribe (multi-instance)
                      ▼
                    Redis pub/sub
                      ▲
 async-job-processor ─┘  (optional: publish job events)
```

## When to enable

| Use WS | Prefer instead |
|---|---|
| Job progress / live status | — (better UX than poll-only) |
| Collaborative presence / typing | — |
| Server-push notifications | — |
| One-shot request/response | REST |
| Simple status every few seconds | Polling `GET /jobs/{id}` is fine for MVP |
| Uni-directional server→client only | SSE is an alternative |

Flag: `websockets_enabled` (default on when Redis is available for scale-out; local single-process can run without Redis pub/sub).

## Settings

```python
websockets_enabled: bool = True
ws_path: str = "/ws"
ws_heartbeat_seconds: int = 30
ws_max_connections_per_user: int = 5
# reuse redis_url for pub/sub channel fanout across API replicas
ws_redis_channel_prefix: str = "ws"
```

`.env.example`:

```bash
WEBSOCKETS_ENABLED=true
WS_PATH=/ws
WS_HEARTBEAT_SECONDS=30
WS_MAX_CONNECTIONS_PER_USER=5
WS_REDIS_CHANNEL_PREFIX=ws
```

## MVC placement

| Piece | Path | Role |
|---|---|---|
| WS routes | `app/api/ws.py` (or `api/v1/ws.py`) | accept/connect, parse client messages |
| Schemas | `app/schemas/ws.py` | envelope types (`subscribe`, `event`, `error`) |
| Service | `app/services/realtime.py` | authorize channel, business fanout rules |
| Port | `app/ports/realtime.py` | `RealtimeBus` publish/subscribe |
| Adapter | `app/adapters/realtime/memory.py` | single-process local |
| Adapter | `app/adapters/realtime/redis_pubsub.py` | multi-instance |
| Manager | `app/core/ws_manager.py` | local socket registry + heartbeat |

Routers stay thin: auth → subscribe → forward to service/manager. No SQL/OCR in WS handlers.

## Message envelope

Keep one JSON shape both ways:

```json
{
  "type": "subscribe | unsubscribe | event | error | ping | pong",
  "channel": "jobs:{job_id}",
  "request_id": "optional-correlation",
  "payload": {}
}
```

Server → client job update example:

```json
{
  "type": "event",
  "channel": "jobs:0f3e…",
  "payload": {
    "job_id": "0f3e…",
    "status": "running",
    "progress": 0.4
  }
}
```

## Auth (Supabase JWT)

Browsers can’t always set `Authorization` on WS upgrade. Prefer:

1. **Query param on connect:** `ws://host/ws?token=<access_token>`  
2. Or first message `{ "type": "auth", "payload": { "token": "…" } }` before any subscribe  

Flow:

1. Accept connection  
2. Verify token via `AuthTokenVerifier`  
3. Bind `user_id` / `auth_subject` on the socket  
4. Reject/close `4401` if invalid  
5. On `subscribe`, **authorize channel** in `RealtimeService` (ownership/roles)  

Never trust client-supplied user ids in payloads.

## ConnectionManager (local)

```python
class ConnectionManager:
    def __init__(self) -> None:
        self._by_user: dict[str, set[WebSocket]] = {}
        self._channels: dict[str, set[WebSocket]] = {}

    async def connect(self, ws: WebSocket, user_id: str) -> None: ...
    def disconnect(self, ws: WebSocket) -> None: ...
    async def join(self, ws: WebSocket, channel: str) -> None: ...
    async def leave(self, ws: WebSocket, channel: str) -> None: ...
    async def send_channel(self, channel: str, message: dict) -> None: ...
```

Enforce `ws_max_connections_per_user`. Heartbeat: client `ping` / server `pong` every `ws_heartbeat_seconds`; drop silent sockets.

## RealtimeBus port (scale-out)

Single API instance: memory bus is enough.  
Multiple API replicas: **Redis pub/sub** required so a publish on instance A reaches sockets on B.

```python
class RealtimeBus(Protocol):
    async def publish(self, channel: str, message: dict) -> None: ...
    async def subscribe(self, handler: Callable[[str, dict], Awaitable[None]]) -> None: ...
```

Lifespan: start Redis subscriber task → `ConnectionManager.send_channel`.  
Worker (optional): publish job status events to `jobs:{job_id}` via same Redis channel convention — API does not poll worker.

## Channel naming

| Channel | Who may subscribe | Publisher |
|---|---|---|
| `jobs:{job_id}` | Job owner / permitted roles | API or worker on status change |
| `user:{user_id}` | That user only | API services |
| `org:{org_id}` | Org members | API services |

Document new channel patterns in the app; authorize every subscribe.

## Route sketch

```python
@router.websocket(settings.ws_path)
async def websocket_endpoint(ws: WebSocket, token: str | None = Query(None)):
    await ws.accept()
    user = await authenticate_ws(token)  # or wait for auth message
    await manager.connect(ws, user.id)
    try:
        while True:
            raw = await ws.receive_json()
            await realtime_service.handle_client_message(user, ws, raw)
    except WebSocketDisconnect:
        manager.disconnect(ws)
```

## Job + WS flow (recommended)

1. Client `POST /jobs` → `202` + `job_id`  
2. Client opens WS (if not already) and `subscribe` → `jobs:{job_id}`  
3. Worker updates Postgres status and **publishes** event on Redis  
4. API bus delivers to subscribed sockets  
5. Client still can `GET /jobs/{id}` as fallback  

## Hard rules

1. WS is transport — **authz in services**, same as HTTP.  
2. No heavy processing on the socket loop.  
3. Multi-instance ⇒ Redis pub/sub (or equivalent bus).  
4. Cap connections per user; heartbeat idle sockets.  
5. Envelope + channel conventions stay stable (shared contract with clients).  
6. Prefer notify-on-change over streaming giant payloads — point to REST/Mongo for bulk data.

## Packages

No extra package required beyond FastAPI/Starlette WebSocket support.  
Redis adapter reuses `redis.asyncio` already used for cache/queue.

## Tests

- Unit: `RealtimeService` authorize/subscribe with fake manager  
- Integration: `httpx`/`websockets` client against TestClient or running app  
- Assert unauthorized channel subscribe closes or returns `error` envelope
