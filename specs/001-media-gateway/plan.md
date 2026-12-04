# Implementation Plan: StreamBridge Media Gateway
**Branch**: `001-media-gateway` | **Status**: Draft / blocked pending owner approval | **Spec**: spec.md

## Summary
Modular Go gateway with React/TypeScript/Tailwind frontend. Existing media servers negotiate streams; gateway normalizes metadata, authorization, session control, and telemetry. Selkies is separate, optional, authenticated remote application service. Start with Jellyfin and CPU-only baseline. Plex, remote applications and controller follow. Use media engine interface, not an additional FFmpeg microservice initially.

## Technical context
- Linux Docker Compose dev/deployment, Go stable and Node LTS pinned at implementation, npm lockfile.
- SQLite for session/resume metadata, migrations and backups. OIDC (Authentik), opaque secure cookies, CSRF for mutations, origin checks for sockets.
- Existing Jellyfin/Plex; optional Selkies, no direct host socket. Nginx Proxy Manager or existing reverse proxy. Prometheus metrics; Grafana optional.
- Browser media using supported HTML5 playback/HLS; parked or ordinary independent screens. No guaranteed compatibility with embedded browser; verify parked.
- Optional P40 NVENC via existing media server first; verify driver and competing workloads in lab. No GPU dependency for CI.

## Constitution check
PASS design only: reused components, explicit tests, independent review, least privilege. BLOCKED: scope approval and unresolved in-Drive requirement. No implementation until owner ratifies scope and baseline. Threat model and real provider tests remain implementation gates.

## Layout
```text
cmd/streambridge/
internal/{auth,providers,playback,sessions,pairing,remoteapps,telemetry,store}/
web/src/{components,pages,api,player}/
tests/{integration,e2e,fixtures}/
deploy/{compose,monitoring}/
.github/workflows/ci.yml
Makefile
```
One gateway service, frontend assets, SQLite volume, external media providers; optional remote service profile. No Kafka, Kubernetes, standalone FFmpeg worker, or MediaMTX in MVP unless approved after measurements. No custom protocol before baseline.

## Phase 0 research
See research.md; validate supported provider APIs, streaming auth and range/HLS behavior, OIDC reverse proxy, Selkies isolation and versions, client compatibility and benchmark method. Record ADRs and blockers; no invented capabilities.

## Phase 1 design
See data-model.md, contracts/api.md and quickstart.md. Gateway owns auth and state; clients receive scoped media URLs not provider credentials. Frontend player owns presentation and reports events. Avoid generic URL proxy; use server-configured provider base URLs, validated paths, redirect restrictions, resource limits and network egress policy. Remote app launch restricted to configured services. Do not expose raw remote service endpoint publicly.

## Phase 2 delivery
Foundation and auth -> US1/US5 vertical slice -> Plex -> remote apps -> phone controller -> optional GPU experiment. Each phase independently testable. CI: go test -race ./..., go vet ./..., npm ci, lint, typecheck, unit, build, integration/e2e, compose config, dependency and secret scan. Required checks and human review protect main. Never fabricate a green CI result; required checks configured by owner.

## Performance and threat gates
Run reference benchmark in spec, distinguish direct/remux/transcode. Add lab network outage and constrained throughput; compare stalls, startup, CPU/GPU and bandwidth. Verify authorization, SSRF, redirect, cross-session, pairing replay, CSRF, WebSocket origins, log redaction and container isolation. Production access and GPU deployment require owner approval.
