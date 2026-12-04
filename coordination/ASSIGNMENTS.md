# Task assignment record (coordinator-owned)

Status: draft; no tasks approved or started. Approved baseline: none.

| Batch | Task IDs | Suggested initial agent | Dependencies | Status |
|---|---|---|---|---|
| Planning | T001–T002 | Claude | Owner scope decision | Blocked |
| Analysis | T003 | Codex | Planning complete | Pending |
| Scaffold/contracts | T004, T009 | Codex | Approved baseline; scaffold before contracts | Pending |
| CI and deployment | T005–T006 | Claude | Scaffold, agreed checks | Pending |
| Auth/store | T007–T008 | Either | Scaffold and interfaces | Pending |
| Jellyfin/API | T010–T011 | Codex | Foundation | Pending |
| Frontend | T012 | Claude | Frozen API contracts; mock fixtures | Pending |
| Metrics | T013 | Either | Foundation, agreed interfaces | Pending |
| Integration | T014–T015 | Either | All P1 tasks | Pending |
| Later phases | T016–T026 | Assign when ready | See tasks.md | Pending |

Before assigning each batch, resolve actual dependencies and list exact writable paths, branch, worktree, acceptance criteria, reviewer and base SHA. These suggested assignments do not override tasks.md. Avoid parallel changes to common lockfiles, routing, shared interfaces, task lists and CI configuration. The coordinator alone updates this file and shared task status. Per-batch handoffs are written independently and merged by the coordinator. Switch owners based on availability rather than fixed quotas.
