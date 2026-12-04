# Feature Specification: StreamBridge Media Gateway MVP
**Feature Branch**: `001-media-gateway` | **Status**: Draft | **Created**: 2026-12-04

## Scope and unresolved original requirement
Self-hosted web entertainment gateway with unified Jellyfin/Plex libraries, supported media playback, authenticated remote application launcher and phone control. Vehicle main-display video in Drive was requested but is not a supported deliverable in this draft; owner must explicitly approve the reduced scope before implementation. Parked playback and independent passenger devices are supported targets. No bypass or driving test. No DRM circumvention, arbitrary URL proxy, or public anonymous access.

## User scenarios & testing
### US1 — Browse and play authorized media (P1)
As an authenticated user I can select a configured Jellyfin library, browse and play a compatible title and resume my session.
Independent test: seeded/mock Jellyfin provider plus authorized synthetic MP4/HLS test asset, in desktop browser.
1. Given valid auth and provider, when browsing, then titles appear with metadata and no provider secrets.
2. Given a playable title, when selected, then provider negotiates playback and frontend supports play/pause/seek, errors and resume.
3. Given incompatible media, then use a supported provider transcode or report unsupported playback clearly.

### US2 — Plex provider (P2)
As a Plex user I can browse authorized libraries and initiate supported playback through the same interface.
Independent test: fixture adapter and real optional Plex lab test; unsupported/unauthorized configurations fail closed.

### US3 — Remote application launcher (P2)
As an authenticated user I can launch a configured Selkies remote application on an ordinary supported browser or parked/independent passenger display.
Independent test: authorized launch succeeds, unapproved route and unauthenticated launch fail; idle sessions expire. No direct anonymous Selkies access.

### US4 — Phone controller (P2)
As an authenticated user I can pair an authorized receiver and control supported playback from a second device.
Independent test: expiring single-use pairing, ownership checks, pause/resume/seek; another account cannot control session.

### US5 — Diagnostics (P1)
As an operator I can distinguish source, gateway and client playback issues with privacy-preserving metrics.
Independent test: synthetic traffic and network impairment produces identifiable startup/stall/error metrics and no tokens in logs.

## Functional requirements
- FR-001 Authenticated access and per-session ownership; fail closed on missing authorization.
- FR-002 Server-side provider registry and fixed allowlisted destinations; no arbitrary server-side fetches.
- FR-003 Normalize provider item IDs, titles, duration, art and resume metadata; namespace IDs by provider.
- FR-004 Provider-negotiated direct playback, remux/transcode or explicit unsupported response. Preserve provider authorization; use bounded authenticated media proxy if required; protect HLS subresources and range requests.
- FR-005 Playback state and resume persist without storing provider media or secrets in SQLite.
- FR-006 Opt-in authenticated remote app launch with static allowlist, session expiry and capacity limits.
- FR-007 Expiring, single-use pairing; authenticated scoped WebSocket controls and rate limits.
- FR-008 Structured redacted logs, health/readiness and metrics; client reports startup, stalls and dropped frames where APIs support them.
- FR-009 Compose deployment with documented optional GPU capabilities and CPU baseline.
- FR-010 Clear capability/error reporting; never claim in-Drive main-display compatibility; no vehicle-state circumvention.

## Key entities
Provider, MediaItem, PlaybackSession, Receiver, PairingToken, RemoteApp, PlaybackEvent. See data-model.md.

## Success criteria (proposed, not measured)
- SC-001 All P1 acceptance cases pass using CI fixtures; one documented local authorized Jellyfin smoke test before release.
- SC-002 No cross-user session control or unauthenticated media access in negative tests.
- SC-003 Local reference test (720p H.264/AAC, 3 Mbps fixture, 20 Mbps link, 50 ms RTT, 0% loss): p95 startup <= 3s over 20 runs; <1% stall time over 10 minutes after startup. Record hardware, client and source mode.
- SC-004 Network interruption (5 seconds) in lab: recover or surface retryable error within 15 seconds of restored link, preserving position within 5 seconds when provider supports it.
- SC-005 Compose starts CPU mode, health checks pass, restart preserves metadata. GPU performance is informational until hardware verification.

## Clarifications required before approval
1. Does owner accept supported parked/independent passenger playback scope, given unresolved Drive requirement?
2. Single-user household or multiple independent accounts? Draft assumes multiple identities with private sessions.
3. Existing Authentik OIDC issuer and reverse proxy? Draft assumes OIDC, local dev mock auth only in test harness.
4. Which Plex libraries and supported API capabilities? Draft defers Plex until Jellyfin baseline.
5. Public access vs private VPN? Draft prefers private access; public deployment requires separate threat review.
