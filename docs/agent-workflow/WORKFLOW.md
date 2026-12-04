# Dual-agent workflow

1. Initialize Spec Kit with both integrations and reconcile this overlay with generated files. Keep one shared constitution and feature specification. Record the installed CLI version.
2. One available agent reconciles the draft using the Spec Kit constitution/specify/clarify/plan/tasks commands. The other performs a bounded analyze pass. Owner approves scope and exact baseline commit before implementation.
3. Coordinator assigns dependency-ready tasks, allowed write paths and acceptance criteria in `coordination/ASSIGNMENTS.md`. Do not parallelize tasks that modify the same files or depend on unmerged changes. Create one Git worktree per independent task batch from the approved base.
4. Each agent implements only its batch, tests locally, records outcomes in its own handoff file, and commits scoped changes. Use actual test exit codes. Do not both run the entire Spec Kit implement command without a bounded task selection.
5. Cross-review completed diffs against the approved spec and relevant dependency files. Original implementer remediates if available. At most two cycles; unresolved blockers require owner review. Mixed authorship requires human review if no independent agent remains.
6. Owner authorizes pushes/PRs and merges only after independent review, green CI, and required integration tests. Refresh dependent branches after their prerequisites merge. Coordinator updates assignment record and task checkboxes on a single branch to avoid conflicts.

## Quota fallback
Stop the old writer, checkpoint changes, and inspect branch status. Reassign only remaining work. Never retry a confirmed quota failure repeatedly. Neither agent may approve its own implementation. If both agents are unavailable, stop. No automated deployment or merging.

## Prompt template
Read AGENTS.md, the approved baseline and relevant feature sections. Work only on task IDs and write paths assigned to you. Run the task-specific checks, record evidence in your handoff and commit scoped changes. Stop on quota, conflicting paths, missing dependencies, scope change or security blockers. Do not regenerate the plan or review unrelated code.

## Permissions
Use least-privilege workspace writes and bounded approvals; verify options on installed CLI versions. Do not use bypass-all flags. No production credentials. Human approval remains mandatory for material scope/architecture changes and merge. Agent permission approval is not independent code review.

## Orchestration
Initially use manual scheduling with two terminals, worktrees and deterministic scripts. After two successful task batches, evaluate a separate local Python scheduler with a durable queue, explicit ownership, exit-code/log capture, bounded retries and quota classification. Automatic fallback is not yet implemented; detect actual quota signals rather than assuming all nonzero exits are limits.
