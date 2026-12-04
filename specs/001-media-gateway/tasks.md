# Tasks: StreamBridge MVP (draft)
**Gate**: do not execute implementation until owner approves scope, constitution, spec, plan and task baseline. [P] means independent paths after dependencies; use separate worktrees only if parallel. Tests precede implementation within each story.

## Phase 0 — Approval and research
- [ ] T001 Resolve scope and clarification questions in spec.md; owner records approval or stops project.
- [ ] T002 Record primary-doc API/version/driver findings in research.md; resolve design blockers.
- [ ] T003 Run Spec Kit analyze; resolve critical inconsistencies; record approved baseline SHA and task owner in HANDOFF.md.

## Phase 1 — Foundation (depends T001–003)
- [ ] T004 Scaffold Go module, web app, lockfiles, Makefile and `.gitignore`.
- [ ] T005 [P] Add `deploy/compose/`, root compose.yaml, nonroot containers, health checks and `.env.example` without secrets.
- [ ] T006 [P] Add `.github/workflows/ci.yml` for race tests, vet, frontend lint/typecheck/test/build, fixture integration, e2e, secret/dependency checks, compose validation.
- [ ] T007 Add negative auth/session/CSRF/origin tests; implement `internal/auth/` OIDC, secured sessions and auth middleware.
- [ ] T008 Add migration/restart tests and implement `internal/store/`, typed models and expiry.
- [ ] T009 Add provider contract and HTTP client tests for SSRF, redirects, limits, token redaction; implement `internal/providers/` and OpenAPI contract.

## Phase 2 — US1 and US5 (P1, depends foundation)
- [ ] T010 [US1] Write fixture provider browse/metadata/unauthorized tests; implement Jellyfin adapter.
- [ ] T011 [US1] Write direct/remux/transcode/unsupported tests, including HLS child resources, range and cross-account requests; implement playback routing and session ownership.
- [ ] T012 [US1] Add UI tests; implement sign-in, library, playback/error state, resume and accessible controls in `web/src/`.
- [ ] T013 [US5] Add redaction and metrics tests; implement health, metrics and client events with bounded labels.
- [ ] T014 [US1][US5] Add e2e fixture flow and lab network benchmark for SC-003/004; document results and supported browser limits.
- [ ] T015 Complete P1 smoke test and independent review checkpoint; record evidence, blockers and approval before expansion.

## Phase 3 — US2 Plex (P2, after P1)
- [ ] T016 [US2] Verify documented Plex flows; add fixture/negative contract tests and implement adapter.
- [ ] T017 [US2] Validate provider selection, playback and unsupported error UI; optional authorized real Plex smoke test.

## Phase 4 — US3 remote apps (P2, after foundation and P1)
- [ ] T018 [US3] Threat model remote access; add tests for auth, allowlist, session limits, expiry and direct endpoint denial.
- [ ] T019 [US3] Implement optional isolated Selkies launcher/profile and UI for supported ordinary browser/parked use; test lab only.

## Phase 5 — US4 controller (P2, after P1)
- [ ] T020 [US4] Test pairing expiry, replay, rate limits and cross-owner access; implement receiver/pairing storage.
- [ ] T021 [US4] Test WebSocket origin, control authorization, reconnect and stale commands; implement scoped controls and responsive phone UI.
- [ ] T022 [US4] Add two-device browser e2e tests.

## Phase 6 — hardening/release
- [ ] T023 Run CPU-mode reference benchmark; optionally compare existing media-server GPU acceleration on lab P40. Record measured results, never inferred compatibility.
- [ ] T024 Document backup, restore, configuration, troubleshooting, scope limits and reverse proxy threat model in README/docs.
- [ ] T025 Run complete CI and review baseline diff independently. Fix and re-review at most twice; stop on remaining blockers.
- [ ] T026 Owner confirms required checks/branch protection and approves merge; no autonomous merge/deployment.
