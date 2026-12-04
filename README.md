# StreamBridge — dual-agent Spec Kit planning overlay

Draft planning artifacts, not an installed Spec Kit project or working application. In a local clone of https://github.com/jayrez/StreamBridge, install Spec Kit, initialize both integrations, then reconcile this overlay (including hidden .specify files) with generated files. Review conflicts, especially CLAUDE.md and the constitution. Do not commit credentials.

```sh
git clone https://github.com/jayrez/StreamBridge.git
cd StreamBridge
uv tool install specify-cli
specify init --here --integration claude
specify integration install codex
specify integration list
specify version
specify check
```

Record and pin the installed version. Read AGENTS.md, docs/agent-workflow/WORKFLOW.md, coordination/ASSIGNMENTS.md and the feature spec. Align the draft feature folder with the actual Spec Kit feature branch convention; reconcile rather than generate duplicates. One agent plans, the other analyzes; both implement independent batches after approval. Do not treat draft artifacts as authorization.

Scope note: original main-display video in Drive requirement remains unsatisfied. Proposed supported scope is parked and independent passenger displays, subject to explicit owner approval; if unacceptable, stop before implementation. No vehicle safety bypass.

No application code, tests, CI configuration or scheduler implementation has been delivered. The orchestrator is deferred until the workflow has been validated manually.
