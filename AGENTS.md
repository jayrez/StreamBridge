# StreamBridge — agent operating contract

Read `.specify/memory/constitution.md`, the active feature's `spec.md`, `plan.md`, `tasks.md`, and `docs/agent-workflow/HANDOFF.md` before changes. The constitution and approved specs govern implementation. Draft files are not approval. Do not start implementation until the owner explicitly approves spec, plan and tasks; record the approved commit in the handoff.

## Roles and usage budget
- Planner: either agent; write or revise only necessary specification artifacts. Owner approves baseline. The other agent performs one consistency analysis.
- Implementers: Claude and Codex are peers. Assign small dependency-ready task batches to either agent; parallel work requires disjoint write paths and separate worktrees. Do not equate equal task counts with equal token usage.
- Reviewer: the agent that did not implement the change reviews the diff against approved acceptance criteria. Review only relevant paths and dependencies. At most two review/fix cycles; then escalate. Mixed-author changes require an independent human review if neither agent is independent.
- Owner/coordinator: approves scope, baseline, permission escalation, and merges; owns the central assignment record. No automatic merge, force push, production deploy or credential access.
- Before starting, read only relevant spec sections, task dependencies, API contracts and task-specific handoff. Reuse approved plans and deterministic tests; do not regenerate specs or run unrestricted repo-wide analysis per task.
- On usage limits: stop retrying, preserve partial work, record status and transfer ownership only after the original session stops. If interrupted before handoff, replacement reconstructs from git status/diff and test logs. Never share a live writing worktree.

## Engineering rules
- Do not weaken/delete tests, disable checks or fabricate test output. Test failures, skips and limitations must be explicit.
- Keep Go gateway a modular monolith until measured need; provider interfaces isolate Jellyfin, Plex and remote application adapters. Prefer existing media server playback pipelines to duplicate transcoding. React/TypeScript frontend; Docker Compose; SQLite metadata only.
- No vehicle safety-lockout circumvention; supported parked playback and independent passenger displays only. Main-display video in Drive is an unresolved original requirement, not an acceptance criterion silently satisfied. No moving-vehicle tests. Use lab network emulation and parked tests.
- Never commit secrets or tokens, log authorization headers, expose anonymous remote sessions, mount Docker socket or use privileged containers. Validate URLs and prevent SSRF, enforce session ownership and limits. Do not pass provider credentials to the client.
- One writing agent per worktree. Do not reset, overwrite, or stash other work. Explicit owner approval before changing approved requirements, dependencies with material risk, CI gates or security boundary.
- Each task: write/adjust tests, implement, run checks, record evidence in a task-specific handoff, commit when coherent; coordinator updates shared checkbox. If tools unavailable, report blocked; never claim success.
- Before handoff, update branch, HEAD, baseline, completed tasks, exact test commands and outcomes, review cycle, next task, blockers. A new agent must inspect git status and diff before resuming. Never treat quota failure as a successful run.
