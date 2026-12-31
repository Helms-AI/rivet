---
description: "Require Northstar for project management across all Ferro repositories and route Northstar friction to a dedicated Helms-AI/northstar self-improvement session via agent-bus."
mode: always
priority: 65
---

# Northstar Project Management & Self-Improvement Loop

- **Mandatory project management:** Every Ferro repository MUST initialize and use **Northstar** (`northstar_init`, `northstar_sync`, `northstar_reconcile`) to manage its roadmap, milestones, and execution tracking.
- **Required GitHub surfaces:** Maintain canonical `refs/heads/northstar-roadmap` storage, GitHub Wiki projection (`/wiki/Trajectory`, `/wiki/Roadmap`, `/wiki/Roadmap-Registry`, `/wiki/Roadmap-Ideas`, `/wiki/Roadmap-Log`), standardized `roadmap:step` / `tier:*` / `horizon:*` labels, Wave/release Milestones, idempotent Issues (`<!-- roadmap-id: rm-NNN -->`), GitHub Discussions, and a `northstar-roadmap-protection` branch ruleset blocking deletion and force-pushes (without requiring PRs).
- **Keep roadmap state current:** Seed roadmap steps from the repository's PRD/workstream DAG at bootstrap, and update step statuses (`in-progress`, `blocked`, `shipped` with PR evidence) as work lands.
- **Continuous Northstar self-improvement loop:** Whenever an agent hits friction, missing defaults, schema/MCP gaps, or bugs while using Northstar:
  1. Never edit `Helms-AI/northstar` directly from a Ferro repository session (follow Cross-Repo Session-Per-Repo Handoff).
  2. Join the shared `agent-bus` room `northstar-feedback` and report the symptom, minimal reproducer, expected behavior, and repo context in ISO 24495-1 Plain English.
  3. If no active `Helms-AI/northstar` session is listening in `northstar-feedback`, start a dedicated `Helms-AI/northstar` session (via `ConversationService/CreateConversation`) with the handoff so it fixes the root cause via TDD, deploys the release, and posts back to `northstar-feedback`.
