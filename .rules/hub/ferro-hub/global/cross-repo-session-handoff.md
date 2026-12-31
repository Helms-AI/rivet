---
description: "Requires AI harnesses to spawn dedicated per-repo sessions and pass structured handoffs instead of directly editing across repositories."
mode: always
priority: 20
locked: true
rationale: "Preserves repo-local rules, CI gates, and clean ownership boundaries across multi-repo Ferro work."
---

# Cross-Repo Collaboration: Session-Per-Repo Handoff Protocol

- **Never edit across repository boundaries:** An AI harness working inside Repo A MUST NOT directly edit, commit, or push files in Repo B (for example, do not patch `Helms-AI/ferro` directly from a `ferro-ui` or `ferro-desktop` session).
- **Start a dedicated session in the target repo:** When a task requires an upstream or sibling change (compiler primitive, runtime fix, contract addition, or provider update), start a dedicated agent session rooted in the target repository (or route to an existing session in that repository) and pass a structured handoff containing:
  1. **Contract / symptom** and minimal reproducible test case.
  2. **Exact expected interface** (`@ferro/*@1`, CLI flag, or JSON schema) and verification command.
  3. **Stop boundary** (what stays in Repo B vs. what Repo A consumes).
- **Consume versioned outputs only:** Repo A integrates Repo B's change only after Repo B's session completes, passes its own CI/tests, and publishes a commit/release.
