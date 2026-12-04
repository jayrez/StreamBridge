# StreamBridge Constitution

**Version**: 0.2.0 (draft) | **Ratified**: Pending owner approval | **Last amended**: 2026-12-04

## Core principles
### I. Spec-first, independently reviewed
Every product change traces to an approved spec and task. Changes in scope require an amended specification and owner approval. Independent review and CI are mandatory before merge; maximum two automated repair/review cycles. Agents cannot certify their own work as final.

### II. Reuse and simplicity
Reuse Jellyfin/Plex playback negotiation and Selkies for ordinary remote applications. Begin with a single Go service, single web app and SQLite, external media systems and Compose. Add a separate transcoder, streaming server or scheduler only with measured evidence and a documented decision.

### III. Safety and privacy (non-negotiable)
Support authorized media, parked vehicle display and independent passenger devices. Do not bypass vehicle-state safety controls or test while driving. If an endpoint has no supported safe operating path, do not represent it as supported. Authentication, authorization, least privilege, restricted provider destinations, redaction, and bounded sessions are mandatory.

### IV. Tests and observable behavior
Requirements have acceptance tests. Use mock provider fixtures and synthetic media in CI. No test deletion, silent skips or success claims without evidence. Capture playback startup, stalls, network recovery and resource usage with documented methods; mark estimates as estimates.

### V. Reproducible, portable deployment
Use pinned dependencies, validated configuration, health checks, documented startup/shutdown and persistent volumes. GPU acceleration is optional; CPU fallback works. No production credentials in repository or agent environment. Do not deploy to production without explicit owner approval.

### VI. Balanced agent capacity
Both Claude and Codex may plan, implement and review. Planning is shared once per approved baseline; implement independent task batches in separate worktrees, with a single coordinator assigning ownership and tracking dependencies. Bound context and review to task-relevant files. Use local scripts and CI for deterministic checks. Preserve checkpoint and handoff evidence when a quota interrupts work; do not retry indefinitely or treat a partial run as a pass.

## Governance
Constitution supersedes convenience. Planner drafts; owner approves spec/plan/tasks; implementer implements; independent reviewer reviews; owner merges. Amendments require recorded rationale and approval, with version changes. Security and scope violations block release. Unresolved issues after two review cycles are escalated. No waiver of safety controls.
