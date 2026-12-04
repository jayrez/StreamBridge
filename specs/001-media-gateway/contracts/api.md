# API contract (draft)
Base `/api/v1`. Authenticated JSON unless noted; opaque IDs, standard errors `{code,message,requestId}`. 401 unauthenticated, 403 unauthorized, 404 unknown, 409 conflict, 429 limits, 503 unavailable. Validate payload size and fields. Cookie auth with CSRF for state mutations; WebSocket origin and session auth. Never expose provider secrets.

| Method/path | Purpose | Response |
|---|---|---|
| GET /providers | list available providers | id, kind, displayName, status |
| GET /providers/{id}/items | paginated authorized browse | items, nextCursor |
| POST /sessions | start owned playback for provider/item | sessionId, mode, scoped playbackUrl, expiresAt |
| GET /sessions/{id} | owned status | state, positionMs, mode |
| PATCH /sessions/{id} | update progress/controls | state, positionMs |
| DELETE /sessions/{id} | stop owned session | 204 |
| GET /sessions/{id}/media/{resource} | authorized media/manifest | range or media response; resource server-mapped, never arbitrary URL |
| GET /remote-apps | configured allowed applications | id, label, availability |
| POST /remote-apps/{id}/sessions | authorized app launch | scoped session reference, expiry |
| POST /receivers | register owned receiver | receiverId |
| POST /receivers/{id}/pairing | issue short-lived single-use code | code, expiresAt |
| POST /pairing/redeem | authenticate and redeem for same owner | receiverId, scoped control session |
| WS /receivers/{id}/control | scoped control channel | commands/events with sequence IDs and acknowledgement |
| POST /sessions/{id}/events | bounded playback telemetry | 202 |
| GET /healthz, /readyz | minimal status | no sensitive details |
| GET /metrics | private scrape endpoint | Prometheus text |

Pairing: propose 5-minute expiry and <=5 attempts/minute per principal and receiver, review entropy and rate limits before implementation. Validate ranges, HLS nested segments and redirects against configured destinations; authorization every request. WebSocket reconnect invalidates stale control ownership. Publish OpenAPI and contract tests before provider implementation.
